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
- Table 클래스의 사용방법을 알기 위해 Table 클래스를 만들때 사용했던 테스트 코드를 보여 드립니다. 테스트 코드를 먼저 만들고 Table 클래스를 만들었습니다. 테스트 코드는 Table 클래스가 변경될때 발생되는 파급효과를 줄여주고 Table 클래스를 디버깅 할 수 있는 실행도구가 됩니다.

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
	 * [1]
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
	 * [2]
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
	 * [3]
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
	 * [4]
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

			boolean isAddRecode = table.addRecode(recode);
			if (!isAddRecode) {
				break;
			}
		}

		return table;
	}

	/**
	 * [5]
	 */
	public int executeSql(Transaction transaction, Box box, String FORM_NO) throws SQLException {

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

		return ps.executeUpdate();
	}

}
```
- 사실 Table 클래스는 지금 만들 SQLRunner 클래스를 위해 먼저 만들었습니다. 비즈니스로직은 DBMS 가 없이는 구현이 불가능하고 DBMS 는 SQL 을 사용해 데이터가 제어됩니다. Table 클래스는 조회 SQL 결과를 어렵게 컬랙션객체로 사용하지 않기 위해 만들었습니다. 
- SQLRunner 클래스의 입력/수정/삭제를 수행하는 executeSql 과 테이블형태의 데이터를 가져오는 getTable로 구성됩니다. 
- SQL 은 FRAME_SQL 이라는 테이블에 저장되어 있습니다. 파라메터로 넘긴 KEY 를 가지고 SQL 을 DB 에 읽어옵니다. 이후 읽어온 SQL 은 바인드변수를 처리할 수 있는 형태로 가공되고 같이 전달된 파라메터를 설정해 SQL 을 수행합니다.
- SQL 은 개발자의 코드와 분리되어 있습니다. 이런 유연함은 SQL 의 수정비용이 개발자의 코드까지 가는걸 차단합니다.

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
/**
 * @author seuk
 *
 */
/**
 * @author seuk
 *
 */
public class Sql {

	/**
	 * 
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
	 * @return
	 */
	public static Sql getSql() {
		return sql;
	}

	/**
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
- SQL 을 제어하는 SQLRunner 과 이를 사용하는 코드간 결합도를 낮추기 위해 Sql 클래스를 만들었습니다. Sql 클래스는 싱글톤 클래스이고  SQLRunner를 맴버객체로 가지고 있습니다. SQLRunner 의 기능을 사용하면서 외부에는 SQLRunner 를 감추는 역할을 합니다.
- 또한 AOP 개념이 적용된 Transaction, Box 를 개발자가 신경쓰지 않아도 사용할 수 있게 합니다.

```java
package com.code5.fw.web;

import java.sql.SQLException;

import com.code5.fw.db.Sql;

/**
 * @author seuk
 *
 */
public class MasterControllerD {

	/**
	 * 
	 */
	private static String FORM_NO_01 = "MASTERCONTROLLERD_01";

	/**
	 * 
	 */
	private static String FORM_NO_02 = "MASTERCONTROLLERD_02";

	/**
	 * @return
	 * @throws SQLException
	 */
	Box getSubController(String URL) throws SQLException {

		Box box = Box.getThread();
		box.put("URL", URL);

		Sql sql = Sql.getSql();

		return sql.getTable(FORM_NO_01).getBox(0);

	}

	/**
	 * @param key
	 * @return
	 * @throws Exception
	 */
	Box getJspByKey(String KEY) throws SQLException {

		Box box = Box.getThread();

		box.put("KEY", KEY);

		Sql sql = Sql.getSql();

		return sql.getTable(FORM_NO_02).getBox(0);
	}

}

```
```java
package com.code5.biz.comm001;

import java.sql.SQLException;

import com.code5.fw.data.Table;
import com.code5.fw.db.Sql;
import com.code5.fw.web.Box;

/**
 * @author seuk
 * 
 *         게시판
 *
 */
public class Comm001D {

	/**
	 * 
	 */
	private Sql sql = Sql.getSql();

	/**
	 * 
	 */
	private static String FORM_NO_01 = "COMM001D_01";

	/**
	 * 
	 */
	private static String FORM_NO_02 = "COMM001D_02";

	/**
	 * 
	 */
	private static String FORM_NO_03 = "COMM001D_03";

	/**
	 * @return
	 */
	Table comm00101() throws SQLException {

		return sql.getTable(FORM_NO_01);
	}

	/**
	 * @return
	 * @throws SQLException
	 */
	Box comm00102() throws SQLException {
		return sql.getTable(FORM_NO_02).getBox();
	}

	/**
	 * @throws SQLException
	 */
	int comm00103() throws SQLException {
		return sql.executeSql(FORM_NO_03);
	}
}

```
- SQL 의 결과를 받아올 수 있는 Table 을 만들었으니 SQL 을 실행할 클래스를 만듭니다.
- SQLRunner 은 2개의 public 메소드인 getTable(), executeSql() 가지고 있습니다.
- [1] SELECT SQL 을 실행하고 결과를 Table 객체로 반환합니다.
- [2] SELECT 를 제외한 나머지 INSERT, UPDATE, DELETE SQL 을 실행하고 수행 갯 수를 반환합니다.
- [1] [2] SELECT, INESRT, UPDATE, DELETE 를 줄여 CRUD 라고 합니다. CRUD SQL 은 FRAME_SQL 테이블에 저장되어 있습니다. Connection 를 사용가능하게 하는 Transaction, SQL 작성에 필요한 데이터를 담고 있는 Box , 그리고 SQL 문을 FRAME_SQL 에서 꺼내올 수 있는 String 이 필요합니다.
- SQLRunner 의 나머지 메소드는 테스트 코드에서 수행하기 위해서 private 이 아닌 디폴트 접근자로 선언했습니다. 같은 패키지에 있는 테스트 코드만이 SQLRunner 클래스의 디폴트 메소드에 접근 가능합니다.
- SQLRunner 는 SQL 실행시 바인드 변수를 사용하는 PreparedStatement 만 사용합니다. PreparedStatement 는 DBMS 의 하드파싱 문제를 해결하고 Sql Injection 을 방어하는 역할을 합니다.
- PreparedStatement 문제점은 디버깅이 어렵다는데 있습니다. 바인드 변수(String 객체) 와 바인드 변수로 구성된 SQL 이 따로 관리되다 보니 SQL 오류가 발생했을때 바인드 변수 문제인지 SQL 문제인지 알 기 어렵습니다. SQLRunner 는 이런 문제를 해결합니다. 바인드 변수와 SQL 이 수행 될때 수행되는 SQL 을 만들어 출력합니다.
- 지금 SQLRunner 는 기본 기능만 구현되어 있습니다. 실제 제가 사용하는 SQLRunner 는 이보다 더 많은 기능이 있습니다. 하지만 SQLRunner 근본 원리인 SQL 과 실행의 분리는 동일합니다.

```SQL
여기에 관련 SQL 이 들어감
```
- SQL 을 쉽게 사용할 수 있는 Table 과 Sql 을 만들었으니 비즈니스 로직을 수정합니다.
- 비즈니스로직에 필요한 SQL 을 작성하고 수행만 하면 됩니다. 그리고 SQL 의 commit 과 rollback 은 신경쓰지 않아도 TransactionContext 와  MasterController 에서 제어를 해줍니다. 


- AOP 는 개발자가 비즈니스로직의 구현에만 집중할 수 있도록 횡단관점의 기능을 자동화 해줍니다. 데이터, 트랜젝션, 인증, 보안 등의 기능은 프레임워크의 기능으로 흡수하고 구현해 개발자에게 제공합니다.
- DAY6, DAY7 은 그중 트랜젝션과 트렌젝션을 이용한 SQL 수행을 AOP 관점으로 구현했습니다. 유명한 프레임웍크도 비슷한 패턴으로 구현됩니다. 이글을 보시고 구현된 코드가 이해되고 코드를 개선시킨다면 어떤 프레임워크를 사용하더라도 쉽게 응용이 가능할겁니다.