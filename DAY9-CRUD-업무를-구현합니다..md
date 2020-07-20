지금까지 만든 프레임워크는 아키텍처 중 하나의 패턴인 MVC 를 구현한 코드입니다. 비즈니스 로직을 구현한 컨트롤러와 컨트롤러에 필요한 모델을 관리하는 DAO 그리고 사용자에게 비즈니스 결과를 보여주는 뷰 3가지를 쉽게 구현할 수 있게 개발했습니다.

아직 인증, 접근제어, 그리고 에러표현등 구현하지 못한 기능들이 많지만 먼저 실제 CRUD 가 들어간 비즈니스 코드를 구현하겠습니다.

# Mng001.java
```java
package com.code5.biz.mng001;

import com.code5.fw.web.Box;
import com.code5.fw.web.MasterController;

/**
 * 
 * FW 테이블 관리
 * 
 * @author seuk
 * 
 */
public class Mng001 {

	/**
	 * 
	 * [1]
	 * 
	 * FW_SQL 조회
	 * 
	 * @param box
	 * @return
	 */
	public String mng00110() throws Exception {

		Box box = Box.getThread();

		// [3]
		if ("".equals(box.s("KEY"))) {
			return "mng00110";
		}

		// [4]
		Mng001D dao = new Mng001D();
		Box thisBox = dao.mng00110();

		// [5]
		box.put("thisBox", thisBox);

		return "mng00110";
	}

	/**
	 * 
	 * [2]
	 * 
	 * FW_SQL 등록/수정
	 * 
	 * @return
	 * @throws Exception
	 */
	public String mng00111() throws Exception {

		Mng001D dao = new Mng001D();

		// [6]
		if (dao.mng00111_1() == 0) {

			// [7]
			dao.mng00111_2();
		}

		// [8]
		return MasterController.execute("mng00110");
	}

	/**
	 * 
	 * [12]
	 * 
	 * FW_CONTROLLER 조회
	 * 
	 * @return
	 * @throws Exception
	 */
	public String mng00120() throws Exception {

		Box box = Box.getThread();

		if ("".equals(box.s("KEY"))) {
			return "mng00120";
		}

		Mng001D dao = new Mng001D();
		Box thisBox = dao.mng00120();

		box.put("thisBox", thisBox);

		return "mng00120";
	}

	/**
	 * 
	 * FW_CONTROLLER 등록,수정
	 * 
	 * @return
	 * @throws Exception
	 */
	public String mng00121() throws Exception {

		Mng001D dao = new Mng001D();
		if (dao.mng00121_1() == 0) {
			dao.mng00121_2();
		}

		return MasterController.execute("mng00120");
	}

	/**
	 * 
	 * FW_VIEW 조회
	 * 
	 * @return
	 */
	public String mng00130() throws Exception {

		Box box = Box.getThread();

		if ("".equals(box.s("KEY"))) {
			return "mng00130";
		}

		Mng001D dao = new Mng001D();
		Box thisBox = dao.mng00130();

		box.put("thisBox", thisBox);

		return "mng00130";

	}

	/**
	 * 
	 * FW_VIEW 등록/수정
	 * 
	 * @return
	 * @throws Exception
	 */
	public String mng00131() throws Exception {

		Mng001D dao = new Mng001D();
		if (dao.mng00131_1() == 0) {
			dao.mng00131_2();
		}

		return MasterController.execute("mng00130");

	}
}
```
# Mng001D.java
```java
package com.code5.biz.mng001;

import java.sql.SQLException;

import com.code5.fw.db.Sql;
import com.code5.fw.web.Box;

/**
 * 
 * FW 테이블 관리
 * 
 * @author seuk
 * 
 */
public class Mng001D {

	/**
	 * [9]
	 */
	private Sql sql = Sql.getSql();

	// [10]
	private static String FORM_NO_01 = "MNG001D_01";
	private static String FORM_NO_02 = "MNG001D_02";
	private static String FORM_NO_03 = "MNG001D_03";
	private static String FORM_NO_04 = "MNG001D_04";
	private static String FORM_NO_05 = "MNG001D_05";
	private static String FORM_NO_06 = "MNG001D_06";
	private static String FORM_NO_07 = "MNG001D_07";
	private static String FORM_NO_08 = "MNG001D_08";
	private static String FORM_NO_09 = "MNG001D_09";

	/**
	 * 
	 * [11]
	 * 
	 * @return
	 * @throws SQLException
	 */
	Box mng00110() throws SQLException {
		return sql.getTable(FORM_NO_01).getBox();
	}

	/**
	 * @return
	 * @throws SQLException
	 */
	int mng00111_1() throws SQLException {
		return sql.executeSql(FORM_NO_02);
	}

	/**
	 * @throws SQLException
	 */
	void mng00111_2() throws SQLException {
		sql.executeSql(FORM_NO_03);
	}

	/**
	 * @return
	 * @throws SQLException
	 */
	Box mng00120() throws SQLException {
		return sql.getTable(FORM_NO_04).getBox();
	}

	/**
	 * @return
	 * @throws SQLException
	 */
	int mng00121_1() throws SQLException {
		return sql.executeSql(FORM_NO_05);
	}

	/**
	 * @throws SQLException
	 */
	void mng00121_2() throws SQLException {
		sql.executeSql(FORM_NO_06);
	}

	/**
	 * @return
	 * @throws SQLException
	 */
	Box mng00130() throws SQLException {
		return sql.getTable(FORM_NO_07).getBox();
	}

	/**
	 * @return
	 * @throws SQLException
	 */
	int mng00131_1() throws SQLException {
		return sql.executeSql(FORM_NO_08);
	}

	/**
	 * @throws SQLException
	 */
	void mng00131_2() throws SQLException {
		sql.executeSql(FORM_NO_09);
	}

}
```
# mng00110.jsp
```jsp
<%@page import="com.code5.fw.web.Box"%>
<%@ page contentType="text/html; charset=UTF-8"%>
<%

	Box box = Box.getThread();
	
	// [13]
	Box thisBox = box.getBox("thisBox");
	
%>
<html><head>
<script type="text/javascript">

function mng00110(){
	var form = document.form1;
	form.action = '/waf/mng00110';
	form.submit();
} 

function mng00111(){
	var form = document.form1;
	form.action = '/waf/mng00111'; 
	form.submit();
}

</script>
<body>

<form name="form1" method="post">

<br>KEY
<br><input type="text" name="KEY" value = "<%=thisBox.s("KEY")%>">

<br>SQL
<br><textarea rows="10" cols="90%" name="SQL"><%=thisBox.s("SQL")%></textarea>
</form>

<button onclick="mng00110()">조회</button>
<button onclick="mng00111()">등록/수정</button>

</body>
</head></html>


```
- 비즈니스 로직의 구현을 하다보면 구현의 흐름이 비슷한걸 알 수 있습니다. 특정 데이터를 조회하고 조회한 데이터를 수정하거나 새로운 데이터를 입력합니다. 그리고 결과를 확인하는 CRUD 패턴이 반복됩니다.
- [1] [2] FW_SQL 테이블을 조회하고 입력 또는 수정하는 비즈니스 업무를 구현합니다. FW_SQL 은 DBMS 에 직접 접속해 관리해도 되지만 개발자의 편의를 위해 웹 환경에서 쉽게 데이터를 변경할 수 있도록 선택했습니다. 이후 프레임웍의 기능이 개선되고 기능 개선에 필요한 정보 관리가 필요할때 Mng001 클래스의 내용은 추가됩니다.
- [3] FW_SQL 데이터를 조회하고 뷰에 전달하는 코드입니다. KEY 는 사용자가 전달한 파라메터로 없을 경우 조회를 하지 않고 뷰를 바로 호출합니다.
- [4] DAO 를 생성하고 mng00110() 메소드를 호출합니다. mng00110() 메소드에 필요한 데이터는 AOP 형태로 자동 제공됩니다. 따라서 개발자는 파라메터에 신경 쓰지 않고 비즈니스 로직에 필요한 코드만 나열하면 됩니다.
- [5] mng00110 메소드의 결과를 thisBox 라는 이름으로 받았습니다. 개발을 하다보면 받는 값에 대한 이름의 고민을 많이 하는데 이름은 중요하지 않습니다. 처리 흐름과 처리 흐름을 바로 알수 있는 간단한 코드가 중요합니다. 쉽게 알아 볼수 있는 이름을 선택하세요.
- [6] [7] "FW_SQL 에 KEY 를 키로 한 데이터가 있으면 수정하고 없으면 입력한다." 라는 요구사항을 구현한 코드입니다. 요구사항 그대로 이해하고 구현하는건 중요합니다. 하지만 불필요한 요구사항을 제외 하는 것도 개발자가 가지고 있어야 할 능력입니다. 요구사항 그대로 구현을 하면 SELECT SQL 수행후 결과가 있으면 UPDATE SQL, 없으면 INSERT SQL 3개를 개발해야 합니다. 하지만 SELECT SQL 은 필요 없습니다. UPDATE SQL 수행 후 결과가 0 이면 데이터가 없은 것이고 INSERT SQL 을 수행하면 됩니다.
- 비즈니스 로직을 구현한다는 건 어떤게 필요 없는지 확인하고 구현하는 과정입니다. 요구사항을 잘 이해하고 필요 없는 코드는 과감하게 제거하세요.
- [8] 앞에서 구현한 Ioc 를 활용합니다. "mng00110" 서비스 호출은 개발자의 코드가 아닌 프레임워크에서 서비스에 필요하는 객체와 기능을 찾고 수행하게 합니다. 컴파일 시점에 기능이 결정되는게 아닌 실행 시점에 기능이 실행되는 유연한 코드입니다.
- [9] 싱글톤 패턴인 Sql 객체를 맴버 객체로 선언합니다.
- [10] SQL 의 KEY 를 나열합니다. private 으로 DAO 내부에서만 사용합니다.
- [11] DAO 의 메소드 접근 범위는 default 입니다. 같은 디렉토리에 있는 콘트롤러만 DAO 를 사용할 수 있습니다. 이렇게 되면 DAO 를 수정할때 같은 디렉토리의 자원만 확인하면 되기 때문에 수정하기 편합니다. (다른 말로 파급표과를 줄인다고 합니다.)
- [12] FW_SQL 테이블을 조회하고 입력/수정할 수 있는 기능을 만들었으니 다른 테이블을 관리할 수 있는 코드를 구현합니다. 이처럼 비즈니스 로직은 유사한 코드가 반복됩니다.
- [13] FW_SQL 테이블을 조회하고 입력/수정할 수 있는 기능을 가진 뷰 입니다. 비즈니스 로직에서 만든 모델인 thisBox 를 받아 화면을 구성합니다.조회를 위한 뷰와, 입력을 위한 뷰 그리고 입력/수정을 위한 결과 뷰를 분리해야 하지만 비즈니스 로직을 설명하기 위해 하나로 만들었습니다. 이 글의 목적은 프레임웍에 있기 때문에 가능한 뷰로 구성되는 자원은 줄일 생각입니다. 
- url 은 사용자에게는 기능을 제공 받을 수 있는 주소이지만 개발자는 자원을 추적할 수 있는 식별자 역할도 합니다. 이전에 이야기한 네이밍 규칙에 따라 url 은 콘트럴러, DAO, 뷰 3개의 자원을 한번에 식별할 수 있습니다. 또한 서비스 의미가 아닌 단순한 일련번호체계로 새로운 기능이 추가되거나 기존 기능에 의미가 달라졌을때도 리펙토링이 필요 없습니다.
- 또한 FW_SQL 관리하는 코드를 만들고 난 후 유사한 코드를 쉽게 만들 수 있는 것처럼 생산성도 높혀 줍니다.

# MasterControllerD.java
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
	 * 
	 * @param KEY
	 * @return
	 * @throws SQLException
	 */
	Box getController(String KEY) throws SQLException {

		// [1]
		// Box box = Box.getThread();
		Box box = new BoxLocal();

		box.put("KEY", KEY);
		return Sql.getSql().getTable(box, FORM_NO_01).getBox();
	}

	/**
	 * @param KEY
	 * @return
	 * @throws SQLException
	 */
	Box getView(String KEY) throws SQLException {

		// [2]
		Box box = new BoxLocal();
		box.put("KEY", KEY);
		return Sql.getSql().getTable(box, FORM_NO_02).getBox();
	}

}
```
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

	...

	/**
	 * 
	 * [2]
	 * 
	 * @param box
	 * @param FORM_NO
	 * @return
	 * @throws SQLException
	 */
	public Table getTable(Box box, String FORM_NO) throws SQLException {

		Transaction transaction = TransactionContext.getThread();

		return sqlRunner.getTable(transaction, box, FORM_NO);
	}
}

```
- [1] AOP 로 제공된 Box 는 코드를 쉽게 만들지만 원하지 않는 값이 공유된다는 문제가 있습니다.  MasterControllerD.getController() 에서 사용하는 KEY 문자열과 Mng001D.mng00110() 에서 필요로 하는 KEY 의 값은 다르지만 AOP 로 제공되는 Box 때문에 똑같은 값을 사용하는 오류가 발생합니다. 그래서 이를 해결하기 위해 MasterControllerD.getController() 에서 Box 를 직접 생성 후 KEY 값을 전달합니다.
- [2] Sql 클래스에서 AOP 가 아닌 외부에서 만든 Box 객체를 파라메터로 받는 메소드를 추가합니다.
- 비즈니스 로직에 사용되는 KEY 값과 콘트롤러의 기능을 주입하기 위해 사용하는 값은 KEY 가 같지만 다른 값을 사용하게 됩니다.

- DAY9 마무리

절반의 코드인 프레임웍을 개발하고 이제 나머지 절반인 비즈니스 로직을 구현했습니다. 프레임웍에서 제공하는 AOP, DI, Ioc 개념은 비즈니스 로직을 직관적이고 단순하게 구현할 수 있게 해줍니다.

하지만 AOP, DI, IoC 등의 개념에 문제가 생겼을때 개발자는 해결이 어렵습니다. 그래서 프레임워크를 구현한 소스코드는 공유되고 개선해야 합니다. AOP 로 공유되는 Box 객체의 문제를 해결하기 위해 BoxLocal 을 파라메터로 받는 Sql.getTable() 메소드를 만들었습니다. 이처럼 프레임웍은 소스코드와 함께 사용해야 합니다. 그리고 소스코드를 개선하면서 더 쉽게 개발할 수 있는 환경을 만들어야 합니다.