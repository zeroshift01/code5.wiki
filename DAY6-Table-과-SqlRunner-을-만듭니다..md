```java
Map<String, String> hm = new HashMap<String, String>();
List<Map<String, String>> list = new ArrayList<Map<String, String>>();
list.add(hm);
```

컬랙션 객체는 동적으로 생성되는 객체들을 배열, 맵 등의 형태로 관리할 수 있게 해줍니다. 배열은 배열에 필요한 크기를 알고 있어야 하고 배열을 선언한 만큼 컴퓨터 자원을 사용하지만 컬랙션 객체는 객체를 컬랙션 객체에 담을때만 자원을 사용합니다.

DAY5 에서는 DBMS SQL 을 사용할 수 있는 Connection 객체를 만들었습니다. SQL 집합으로 구성된 데이터를 제어하는 언어로 SELECT 문을 사용한 데이터는 컬럼정보가 있는 레코드의 집합 즉 테이블 형태로 조회됩니다.

테이블 형태의 데이터는 컬랙션 객체중 List 와 Map 을 구성 관리가 가능합니다. 하지만 2개의 컬랙션 객체를 섞으면 코드가 복잡해지고 의도하지 않은 컬랙션 객체에서 반환되는 객체의 형변환 문제가 생깁니다. 더욱 컬렉션 객체로 제어되는 동적으로 생성된 객체중 null 인 객체가 있어 관련 코드는 더 복잡해집니다. 또한 컬랙션 자체의 성능문제와 과도하게 추가되는 객체로 인한 메모리 부족 문제도 만날 수 있습니다.

이번 DAY6 에서는 컬랙션 객체의 단점인 복잡성과 형변환 문제등을 제거하고 장점인 유연함을 가진 Table 클래스를 만들어 보겠습니다.

# Table.java
```java
package com.code5.fw.data;

import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.Iterator;

import com.code5.fw.web.Box;
import com.code5.fw.web.BoxLocal;

/**
 * @author seuk
 * 
 *
 */
public class Table {

	/**
	 * [1]
	 */
	private static int MAX_RECODE_COUNT = 10000;

	/**
	 * 
	 */
	private boolean isNextRecode = false;

	/**
	 * [2]
	 * 
	 * @return
	 */
	public boolean isNextRecode() {
		return isNextRecode;
	}

	/**
	 * @return
	 */
	public static int MAX_RECODE_COUNT() {
		return MAX_RECODE_COUNT;
	}

	/**
	 * 
	 * [3]
	 * 
	 */
	private ArrayList<String[]> recodes = new ArrayList<String[]>();

	/**
	 * 
	 */
	private HashMap<String, BigDecimal> colNameMap = new HashMap<String, BigDecimal>();;

	/**
	 * 
	 * [4]
	 * 
	 * 추가데이터를 관리하는 컬랙션 객체
	 */
	private HashMap<String, String> addDatas = null;

	/**
	 * 
	 * [5]
	 * 
	 * @param colNames
	 */
	public Table(String[] colNames) {

		if (colNames == null) {
			throw new RuntimeException();
		}

		for (int i = 0; i < colNames.length; i++) {
			this.colNameMap.put(colNames[i], new BigDecimal(i));
		}
	}

	/**
	 * 
	 * [6]
	 * 
	 */
	public Table() {
	}

	/**
	 * 
	 * [8]
	 * 
	 * @param data
	 * @return
	 */
	public boolean addRecode(String[] recode) {

		if (recodes.size() + 1 > MAX_RECODE_COUNT) {
			this.isNextRecode = true;
			return false;
		}

		if (recode == null) {
			throw new RuntimeException();
		}

		if (colNameMap.size() != recode.length) {
			throw new RuntimeException();
		}

		recodes.add(recode);
		return true;

	}

	/**
	 * 
	 */
	public boolean addRecode() {

		if (recodes.size() + 1 > MAX_RECODE_COUNT) {
			this.isNextRecode = true;
			return false;
		}

		String[] data = new String[colNameMap.size()];
		recodes.add(data);

		return true;

	}

	/**
	 * @param colName
	 */
	public void addCol(String colName) {

		if (colNameMap.containsKey(colName)) {
			return;
		}

		BigDecimal colPoint = new BigDecimal(colNameMap.size());
		colNameMap.put(colName, colPoint);
	}

	/**
	 * @return
	 */
	public int length() {
		return recodes.size();
	}

	/**
	 * 
	 * [7]
	 * 
	 * @param colName
	 * @param row
	 * @return
	 */
	public String s(String colName, int row) {

		BigDecimal colB = colNameMap.get(colName);
		if (colB == null) {
			throw new RuntimeException();
		}

		int colPosion = colB.intValue();

		String[] recode = recodes.get(row);
		if (recode == null) {
			throw new RuntimeException();
		}

		if (recode.length == 0) {
			return "";
		}

		if (recode.length - 1 < colPosion) {

			if (addDatas == null) {
				return "";
			}

			String key = colPosion + "_" + row;
			String thisData = addDatas.get(key);
			if (thisData == null) {
				return "";
			}
			return thisData;
		}

		String thisData = recode[colPosion];
		if (thisData == null) {
			return "";
		}
		return thisData;

	}

	/**
	 * @param colName
	 * @param row
	 * @return
	 */
	public String getData(String colName, int row) {
		return s(colName, row);
	}

	/**
	 * 
	 * [9] 
	 * 
	 * @param colName
	 * @param row
	 * @param data
	 */
	public void setData(String colName, int row, String data) {

		BigDecimal colB = colNameMap.get(colName);
		if (colB == null) {
			throw new RuntimeException();
		}

		int colPosion = colB.intValue();

		if (recodes.size() <= row) {
			throw new RuntimeException();
		}

		String[] recode = recodes.get(row);
		if (recode == null) {
			throw new RuntimeException();
		}

		if (recode.length - 1 < colPosion) {

			if (addDatas == null) {
				addDatas = new HashMap<String, String>();
			}

			String key = colPosion + "_" + row;
			addDatas.put(key, data);

			return;
		}

		recode[colPosion] = data;
	}

	/**
	 * 
	 * [10]
	 * 
	 * @param row
	 * @return
	 */
	public Box getBox(int row) {

		Box box = new BoxLocal();
		Iterator<String> iterator = colNameMap.keySet().iterator();
		while (iterator.hasNext()) {
			String colName = iterator.next();
			String data = s(colName, row);
			box.put(colName, data);
		}

		return box;

	}

	/**
	 * 
	 * [11]
	 * 
	 * @return
	 */
	public Box getBox() {

		if (recodes.size() != 1) {
			throw new RuntimeException();
		}

		return getBox(0);

	}

}

```
- Table 클래스는 컬럼, 레코드 그리고 셀을 하나의 객체로 사용할 수 있도록 만들었습니다. 하나의 데이터는 레코드로 구성되고 레코드가 모여 테이블이 됩니다. 테이블을 수직으로 바라보면 컬럼이 되고 레코드와 컬럼이 교차하는 하나의 데이터를 셀이라고 합니다.
- Table 클래스는 SQL 을 통해 조회된 테이블 형태의 데이를 제어합니다. 컬럼 정보를 확인하고 한줄의 레코드를 꺼내오고 특정 셀의 데이터를 수정할 수 있습니다.
- [1] 테이블의 최대 레코드 수 입니다. 과도한 객체 입력으로 발생하는 메모리 부족 문제를 방지합니다.
- [2] 테이블에 담을 수 있는 레코드 갯수를 초과할 경우 isNextRecode 는 true 가 됩니다. 페이징 처리를 위한 변수입니다.
- [3] 하나의 레코드는 String[] 입니다. Map 이 아닌 String[] 으로 관리 성능을 향상시킵니다.
- [4] SQL 조회 후 추가되는 데이터를 Map 형태로 관리합니다. 
- [5] [6] 생성자 입니다. 초기 컬럼을 지정할 수 있지만 빈 Table 을 만들 수도 있습니다.
- [7] Table 클래스의 핵심 메소드 입니다. 특정 위치의 셀 데이터를 반환합니다. Box 에서 null 인 String 은 빈 문자열로 사용하도록 약속했고 이 약속을 Table 에도 적용합니다.
- [8] 한 레코드를 추가합니다. SQL 수행후 for 문으로 데이터를 셋팅합니다.
- [9] 셀의 정보를 수정합니다. 레코드가 있을 경우 배열인 레코드의 원소를 수정하고 레코드가 아닌 경우 Map 인 addDatas 를 수정합니다.
- [10] [11] 하나의 레코드는 컬럼과 셀을 Key 와 Value 로 구성된 Box 객체로 관리될 수 있습니다. 프로그램을 쉽게 해주기 위해 제공합니다.

# Table_test.java
```java
package com.code5.fw.data;

import junit.framework.TestCase;

/**
 * @author seuk
 *
 */
public class Table_test extends TestCase {

	public void test_Table_생성() {

		String[] cols = { "번호", "이름" };

		Table table = new Table(cols);

		table.addRecode(new String[] { "1", "홍길동" });
		table.addRecode(new String[] { "2", "홍길순" });
		table.addRecode(new String[] { "3", "로버트" });

		assertEquals(3, table.length());
		assertEquals("홍길순", table.s("이름", 1));
		assertEquals("홍길순", table.getBox(1).s("이름"));
	}

	public void test_Table_데이터추가() {

		String[] cols = { "번호", "이름" };

		Table table = new Table(cols);

		table.addRecode(new String[] { "1", "홍길동" });
		table.addRecode(new String[] { "2", "홍길순" });
		table.addRecode(new String[] { "3", "로버트" });

		table.addCol("별명");

		table.addCol("별명");

		table.setData("별명", 1, "홍길동친구");

		assertEquals(3, table.length());
		assertEquals("홍길동친구", table.s("별명", 1));
		assertEquals("홍길동친구", table.getBox(1).s("별명"));
	}

	public void test_Table_데이터추가_2() {

		String[] cols = { "번호", "이름" };

		Table table = new Table(cols);

		table.addRecode(new String[] { "1", "홍길동" });
		table.addRecode(new String[] { "2", "홍길순" });
		table.addRecode(new String[] { "3", "로버트" });

		table.addCol("별명");

		RuntimeException exx = null;
		try {
			table.setData("별명", 5, "홍길동친구");
		} catch (RuntimeException ex) {
			exx = ex;
		}

		assertNotNull(exx);

	}

	public void test_Table_데이터추가_3() {

		String[] cols = { "번호", "이름" };

		Table table = new Table(cols);

		table.addRecode(new String[] { "1", "홍길동" });
		table.addRecode(new String[] { "2", "홍길순" });
		table.addRecode(new String[] { "3", "로버트" });

		table.addCol("별명");

		table.addRecode();
		table.addRecode();
		table.addRecode();

		table.setData("별명", 5, "홍길동친구");

		assertEquals(6, table.length());

		assertEquals("홍길동친구", table.s("별명", 5));
		assertEquals("", table.s("별명", 4));

	}

	public void test_Table_데이터만건추가() {

		String[] cols = { "번호", "이름" };

		Table table = new Table(cols);
		for (int i = 0; i < 10000; i++) {
			table.addRecode(new String[] { "1", "홍길동" });
			assertEquals(table.isNextRecode(), false);
		}

		assertEquals(table.length(), Table.MAX_RECODE_COUNT());
		assertEquals(table.addRecode(new String[] { "1", "홍길동" }), false);
		assertEquals(table.isNextRecode(), true);

	}
}
```
- Table 클래스의 사용방법을 알기 위해 Table 클래스를 만들때 사용했던 테스트 코드를 보여 드립니다. 테스트 코드를 먼저 만들고 Table 클래스를 만들었습니다. 테스트 코드는 Table 클래스가 변경될때 발생되는 파급효과를 알게 해주고 Table 클래스를 디버깅 할 수 있는 실행도구가 됩니다.

# SqlRunner.java
```java
package com.code5.fw.db;

import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.ResultSetMetaData;
import java.sql.SQLException;
import java.util.ArrayList;

import com.code5.fw.data.Table;
import com.code5.fw.web.Box;

/**
 * @author seuk
 *
 */
class SqlRunner {

	/**
	 * 
	 * [3]
	 * 
	 * @param transaction
	 * @param SQL
	 * @return
	 */
	String getSQL(Transaction transaction, String KEY) throws SQLException {

		PreparedStatement ps = transaction.prepareStatement("SELECT SQL FROM FRAME_SQL WHERE KEY = ?");
		ps.setString(1, KEY);

		ResultSet rs = transaction.getResultSet(ps);

		if (!rs.next()) {
			throw new RuntimeException();
		}

		String sql = rs.getString("SQL");
		return sql;

	}

	/**
	 * 
	 * @param sql
	 * @return
	 * @throws SQLException
	 */
	SqlRunnerB getSqlRunnerB(String sql) throws SQLException {

		ArrayList<String> param = new ArrayList<String>();

		StringBuffer sqlB = new StringBuffer();

		int fromIndex = -1;
		for (int i = 0; i < 1000; i++) {

			int sp = sql.indexOf("[", fromIndex);
			if (sp == -1) {

				sqlB.append(sql.substring(fromIndex + 1));

				break;
			}

			int ep = sql.indexOf("]", sp + 1);

			param.add(sql.substring(sp + 1, ep));
			sqlB.append(sql.substring(fromIndex + 1, sp) + "?");

			fromIndex = ep;
		}

		SqlRunnerB sqlRunnerB = new SqlRunnerB();
		sqlRunnerB.param = param;
		sqlRunnerB.sql = sqlB.toString();
		sqlRunnerB.sqlOrg = sql;

		return sqlRunnerB;
	}

	/**
	 * 
	 * 
	 * @param sql
	 * @return
	 * 
	 *         SQL 을 분석해서 파라메터 부분을 인식하고 바인트처리를 위한 SQL 변환을 한다.
	 */
	SqlRunnerB getSqlRunnerB(Transaction transaction, String KEY) throws SQLException {

		String sql = getSQL(transaction, KEY);
		SqlRunnerB sqlRunnerB = getSqlRunnerB(sql);
		sqlRunnerB.key = KEY;

		System.out.println(sqlRunnerB.sqlOrg);
		System.out.println(sqlRunnerB.sql);
		System.out.println(sqlRunnerB.key);

		return sqlRunnerB;
	}

	/**
	 * [1]
	 */
	public Table getTable(Transaction transaction, Box box, String FORM_NO) throws SQLException {

		SqlRunnerB sqlRunnerB = getSqlRunnerB(transaction, FORM_NO);

		PreparedStatement ps = transaction.prepareStatement(sqlRunnerB.sql);

		String exeSql = sqlRunnerB.sql;
		for (int i = 0; i < sqlRunnerB.param.size(); i++) {

			String key = sqlRunnerB.param.get(i);
			String data = box.s(key);
			ps.setString(i + 1, data);

			exeSql = exeSql.replace("?", "'" + data + "'");
		}

		System.out.println(exeSql);

		ResultSet rs = transaction.getResultSet(ps);

		ResultSetMetaData metaData = rs.getMetaData();
		int columnCount = metaData.getColumnCount();
		String[] cols = new String[columnCount];

		for (int i = 0; i < cols.length; i++) {
			cols[i] = metaData.getColumnName(i + 1);
		}

		Table table = new Table(cols);

		while (rs.next()) {

			String[] recode = new String[columnCount];

			for (int i = 0; i < cols.length; i++) {
				recode[i] = rs.getString(cols[i]);
			}

			// [3]
			boolean isAddRecode = table.addRecode(recode);
			if (!isAddRecode) {
				break;
			}
		}

		return table;
	}

	/**
	 * [2]
	 */
	public int executeSql(Transaction transaction, Box box, String FORM_NO) throws SQLException {

		SqlRunnerB sqlRunnerB = getSqlRunnerB(transaction, FORM_NO);
		PreparedStatement ps = transaction.prepareStatement(sqlRunnerB.sql);

		String exeSql = sqlRunnerB.sql;
		for (int i = 0; i < sqlRunnerB.param.size(); i++) {

			String key = sqlRunnerB.param.get(i);
			String data = box.s(key);
			ps.setString(i + 1, data);

			// [4]
			exeSql = exeSql.replace("?", "'" + data + "'");
		}

		System.out.println(exeSql);

		return ps.executeUpdate();
	}

}
```
- SQL 의 결과를 받아올 수 있는 Table 을 만들었으니 SQL 을 실행할 클래스를 만듭니다.
- SQLRunner 은 2개의 public 메소드인 getTable(), executeSql() 가지고 있습니다.
- [1] SELECT SQL 을 실행하고 결과를 Table 객체로 반환합니다.
- [2] SELECT 를 제외한 나머지 INSERT, UPDATE, DELETE SQL 을 실행하고 수행 갯 수를 반환합니다.
- [1] [2] SELECT, INESRT, UPDATE, DELETE 를 줄여 CRUD 라고 합니다. CRUD SQL 은 FRAME_SQL 테이블에 저장되어 있습니다. Connection 를 사용가능하게 하는 Transaction, SQL 작성에 필요한 데이터를 담고 있는 Box , 그리고 SQL 문을 FRAME_SQL 에서 꺼내올 수 있는 String 이 필요합니다.
- [3] Table 클래스는 최대 1만건의 레코드를 담을 수 있습니다. ResultSet 은 1만건 이상의 레코드를 조회할 수 있는 객체이고 Table 이 담을 수 있는 1만건 레코드가 넘을때 중단하는 코드를 구현햇습니다.
- [4] PreparedStatement 문제점인 작성한 SQL 추적 문제를 해결하기 위한 코드입니다. 바인드 변수와 SQL 의 ? 구문을 문자열로 치환합니다.
- SQLRunner 의 나머지 메소드는 테스트 코드에서 수행하기 위해서 private 이 아닌 디폴트 접근자로 선언했습니다. 같은 패키지에 있는 테스트 코드만이 SQLRunner 클래스의 디폴트 메소드에 접근 가능합니다.
- SQLRunner 는 SQL 실행시 바인드 변수를 사용하는 PreparedStatement 만 사용합니다. PreparedStatement 는 DBMS 의 하드파싱 문제를 해결하고 Sql Injection 을 방어하는 역할을 합니다.
- PreparedStatement 문제점은 실행되는 SQL 의 추적이 어렵다는데 있습니다. 바인드 변수(String 객체) 와 바인드 변수로 구성된 SQL 이 따로 관리되다 보니 SQL 오류가 발생했을때 바인드 변수 문제인지 SQL 문제인지 알 기 어렵습니다. SQLRunner 는 이런 문제를 해결합니다. 바인드 변수와 SQL 이 수행 될때 수행되는 SQL 을 만들어 출력합니다.
- 지금 SQLRunner 는 기본 기능만 구현되어 있습니다. 실제 제가 사용하는 SQLRunner 는 이보다 더 많은 기능이 있습니다. 하지만 SQLRunner 근본 원리인 SQL 과 실행의 분리는 똑같습니다. SQL 은 자주 변경됩니다. 운영중에도 변경될 수 있습니다. SQL 변경되더라도 SQL 을 사용하는 코드는 변경되지 않아도 됩니다. 바로 이점이 SQLRunner 가 사용되는 이유입니다.

# Sql.java
```java
package com.code5.fw.db;

import java.sql.SQLException;

import com.code5.fw.data.Table;
import com.code5.fw.web.Box;
import com.code5.fw.web.TransactionContext;

/**
 * @author seuk
 *
 */
public class Sql {

	/**
	 * [1]
	 */
	private SqlRunner sqlRunner = new SqlRunner();

	/**
	 * 
	 */
	private static Sql sql = new Sql();

	/**
	 * 
	 */
	private Sql() {
		// 싱글톤 패턴입니다.
	}

	/**
	 * 
	 * [2]
	 * 
	 * @return
	 */
	public static Sql getSql() {
		return sql;
	}

	/**
	 * 
	 * [3]
	 * 
	 * @param FORM_NO
	 * @return
	 * @throws SQLException
	 */
	public Table getTable(String FORM_NO) throws SQLException {

		Transaction transaction = TransactionContext.getThread();
		Box box = Box.getThread();

		return sqlRunner.getTable(transaction, box, FORM_NO);
	}

	/**
	 * 
	 * [4]
	 * 
	 * @param FORM_NO
	 * @return
	 * @throws SQLException
	 */
	public int executeSql(String FORM_NO) throws SQLException {
		Transaction transaction = TransactionContext.getThread();
		Box box = Box.getThread();

		return sqlRunner.executeSql(transaction, box, FORM_NO);
	}

}
```
- SqlRunner 를 쉽게 사용할 수 있도록 AOP 개념을 적용합니다.
- [1] Sql 클래스는 SqlRunner 를 맴버객체로 가지고 있습니다. SqlRunner 기능을 외부에 감추고 Sql 클래스에서 포장해 제공합니다. 이런 코드는 SqlRunner 와 개발자의 코드 결합도를 낮추는 역할을 합니다.
- [2] Sql 은 싱글톤 패턴입니다. WAS 또는 배치프로그램에서 단 하나의 객체만 생성됩니다.
- [3] [4] SqlRunner 클래스의 getTable(), executeSql() 메소드 사용을 위해선 3개의 객체를 파라메터로 전달해야 합니다. Sql 클래스는 이런 복잡함을 줄이기 위해 AOP 개념이 적용된 횡단관점의 Transaction, Box 를 ThreadLocal 에 꺼내 전달합니다. 

# DAY6 마무리
- DBMS 는 비즈니스 로직을 구현할때 반드시 필요한 솔류션입니다. 그리고 DBMS 를 사용하기 위한 SQL 은 개발자가 알아둬야 하는 지식입니다. 하지만 SQL 은 java 가 아니기 때문에 SQL 실행을 java 코드로 구현하는건 복잡하고 수정도 어렵습니다.
- SqlRunner 클래스는 SQL 과 코드를 분리시켜 줍니다. 개발자는 SQL 을 작성하고 SQL 을 보관하는 테이블에 입력합니다. 테이블에 보관된 SQL 은 SqlRunner 를 통해 실행되고 결과를 Table 객체 또는 int 변수로 반환합니다.
- SqlRunner 를 끝으로 프레임웍을 사용 비즈니스 로직을 만들 준비는 끝났습니다. 프레임워크는 절반만 개발된 SW 입니다. 절반의 의미는 트랜젝션, 데이터 등의 비즈니스 로직에 필요한 객체가 이미 제공된다는 뜻입니다. 이제 SW 의 절반을 만들었으니 나머지 절반을 만들겠습니다.