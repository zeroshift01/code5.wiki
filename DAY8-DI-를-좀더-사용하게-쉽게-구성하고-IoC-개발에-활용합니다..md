DAY7 에서 init.properties 를 이용해 의존성 정보를 기록하고 기록된 의존성 정보에 따라 의존성을 주입하는 코드를 개발했습니다. 그런데 properties 파일은 한번 읽으면 의존성 정보를 변경하기 어려운 특성이 있습니다. 따라서 이번장에서는 properties 가 아닌 DB 테이블 통해 의존성 정보를 관리하겠습니다. 그리고 관리되는 의존성 정보로 IoC(제어의 역전) 개념을 구현하겠습니다.

# 의존성 정보를 담고 있는 테이블
```sql
-- SQL 정보
DROP TABLE FW_SQL;

DROP TABLE FW_CONTROLLER;

DROP TABLE FW_VIEW;

CREATE TABLE FW_SQL (
KEY PRIMARY KEY
, SQL
);

CREATE TABLE FW_CONTROLLER (
KEY PRIMARY KEY
, CLASS_NAME
, METHOD_NAME
);

CREATE TABLE FW_VIEW (
KEY PRIMARY KEY
, JSP
);

INSERT INTO FW_SQL VALUES (
'MASTERCONTROLLERD_01'
, 'SELECT
KEY
, CLASS_NAME
, METHOD_NAME
FROM FW_CONTROLLER
WHERE KEY = [KEY]'
);

INSERT INTO FW_SQL VALUES (
'MASTERCONTROLLERD_02'
, 'SELECT
KEY
, JSP
FROM FW_VIEW
WHERE KEY = [KEY]'
);


INSERT INTO FW_CONTROLLER VALUES (
'comm00201'
, 'com.code5.biz.comm002.Comm002'
, 'comm00201'
);


INSERT INTO FW_VIEW VALUES (
'comm00201'
, '/WEB-INF/classes/com/code5/biz/comm002/jsp/comm00201.jsp'
);
```
- 프로그램 실행에 필요한 의존성 정보를 담고 있는 3개의 테이블을 만들었습니다. 의존성은 필요한 기능을 사용한다는 걸 의미하고 실행해 필요한 SQL, 컨트롤러 그리고 뷰에 대한 의존성 정보를 DB 테이블저장하고 KEY 를 사용 가져옵니다.
- 테이블 사용을 원치 않으면 xml 로 구성해도 무방합니다. 그런데 xml 은 xml 에 추가되는 정보가 거대해 질 수 있고 데이터 변경 이력을 한눈에 보기 어렵습니다. 의도하지 않은 xml 파싱 오류도 발생하구요. 물론 xml 은 변경이 유연한 장점이 있지만 의존성 데이를 구성하는 구조는 쉽게 변경되지 않습니다. 따라서 xml 이 아닌 테이블을 사용합니다.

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
	 * [1]
	 * 
	 * @param KEY
	 * @return
	 * @throws SQLException
	 */
	Box getController(String KEY) throws SQLException {

		Box box = Box.getThread();
		box.put("KEY", KEY);
		return Sql.getSql().getTable(FORM_NO_01).getBox();
	}

	/**
	 * 
	 * [2]
	 * 
	 * @param KEY
	 * @return
	 * @throws SQLException
	 */
	Box getView(String KEY) throws SQLException {

		Box box = Box.getThread();
		box.put("KEY", KEY);
		return Sql.getSql().getTable(FORM_NO_02).getBox();
	}

}
```
- 처음 개발하는 DAO 입니다. DAO 는 MVC 아키텍쳐 패턴에서 모델(데이터)를 관리하는 역할을 합니다. 관리하는 모델은 Table 또는 Box 형태로 생성되고 컨트롤러와 뷰에 전달합니다.
- [1] [2] 컨트롤러와 뷰의 의존성 정보를 Box 로 가져옵니다. 가져온 의존성 정보는 의존성 주입에 사용됩니다.
- 필자는 DB 에 전달되는 데이터는 카멜표현법이 아닌 DB표현법을 사용합니다. 오타 가능성도 적고 DB 테이블에서 java 코드로 쉽게 복사도 가능합니다. 카멜표현법을 선호하는 분들에게 익숙치 않게 코드를 구현하는 걸 양해 바랍니다.

# MasterController.java
```java
package com.code5.fw.web;

import java.io.IOException;
import java.lang.reflect.Constructor;
import java.lang.reflect.Method;

import javax.servlet.RequestDispatcher;
import javax.servlet.ServletException;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.code5.fw.data.InitProperty;
import com.code5.fw.db.Transaction;

/**
 * @author seuk
 *
 */
public class MasterController extends HttpServlet {

	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;

	@Override
	protected void service(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {

		try {

			String DBMS_NAME_WAS = InitProperty.DBMS_NAME_WAS();
			Transaction transaction = Transaction.getTransaction(DBMS_NAME_WAS);
			TransactionContext.setThread(transaction);

			Box box = new BoxHttp(request);
			Box.setThread(box);

			// [1]
			String KEY = request.getPathInfo().substring(1);

			String JSP = execute(KEY);

			RequestDispatcher dispatcher = request.getRequestDispatcher(JSP);
			dispatcher.forward(request, response);

			TransactionContext.getThread().commit();

		} catch (Exception ex) {

			TransactionContext.getThread().rollback();
			throw new ServletException(ex);

		} finally {

			TransactionContext.removeThread();
			Box.removeThread();
		}

	}

	/**
	 * 
	 * [2]
	 * 
	 * @param url
	 * @return
	 * @throws Exception
	 */
	public static String execute(String KEY) throws Exception {

		MasterControllerD dao = new MasterControllerD();
		

		// [3]
		Box controller = dao.getController(KEY);
		String CLASS_NAME = controller.s("CLASS_NAME");
		String METHOD_NAME = controller.s("METHOD_NAME");

		// [4]
		@SuppressWarnings("rawtypes")
		Class newClass = Class.forName(CLASS_NAME);

		@SuppressWarnings({ "rawtypes", "unchecked" })
		Constructor constructor = newClass.getConstructor();

		Object instance = constructor.newInstance();

		Method method = instance.getClass().getDeclaredMethod(METHOD_NAME);
		String JSP_KEY = (String) method.invoke(instance);

		// [5]
		Box view = dao.getView(JSP_KEY);
		return view.s("JSP");
	}

}
```
- 의존성 정보를 사용해 의존성 주입을 MasterController 클래스에서 구현했습니다. 다시 한번 의존성 주입을 풀이하면 실행 시점에 필요한 기능을 지정하고 사용한다는 것입니다. 테이블을 통해 의존성 정보를 지정했으니 이제 사용하는 코드를 구현하겠습니다.
- [1] 웹 서비스 요청은 url 을 사용합니다. url 정보중 서비스를 식별할 수 있는 키를 가져옵니다. http://localhost:11118/waf/comm00201?name=world 호출할 경우 키는 comm00201 가 됩니다.
- [2] 확인된 서비스 키를 가지고 의존성 주입을 하는 execute 메소드를 실행합니다.
- [3] 서비스 키로 사용될 컨트롤러를 DB 테이블에서 가져옵니다. 클래스 이름과 메소드 이름을 알 수 있습니다.
- [4] 동적 바인딩을 구현합니다. 코드에 적지 않아도 원하는 객체를 생성하고 객체의 기능을 실행할 수 있습니다.
- [5] 처리 결과는 호출한 뷰의 정보를 알 수 있는 키 입니다. 마찬가지로 DB 테이블에서 키를 이용 호출할 뷰의 정보를 리턴합니다.

![](https://postfiles.pstatic.net/MjAyMDA3MTVfMTc0/MDAxNTk0NzkwODYxNDc2.2YL1c5QyFJxPGj_SJtKcoLrdpWfIJ2xigfHUwnxwzWkg.RkSYwG3INL53qgJ38fiEPLWMNEVUGjWCBmBib6zosmsg.PNG.skmpro/image.png?type=w966)

# Comm002.java
```java
// [1]
package com.code5.biz.comm002;

import com.code5.fw.web.Box;

/**
 * @author seuk
 * 
 */
public class Comm002 {

	/**
	 * @param box
	 * @return
	 */
	public String comm00201() {

		Box box = Box.getThread();

		String name = box.getString("name");

		String ret = "welcome:" + name;

		box.put("ret", ret);

		// [1]
		return "comm00201";
	}

}
```
- [1] 기존 코드와는 다르게 뷰로 사용할 jsp 경로가 아닌 키를 반환합니다. 해당 키는 MasterController.execute 메소드에서 처리됩니다.
- 사용자가 호출한 서비스는 의존성 주입을 통해 Comm002.comm00201 메소드를 실행시켰습니다. 의존성 주입은 코드 없이 필요한 객체를 지정하고 객체의 기능을 사용하게 해줍니다.

# DAY8 마무리

사실 IoC (제어의 역전) 도 이미 구현되었습니다.

의존성 주입을 위해 MasterController.execute 메소드를 구현했습니다. 개발자의 코드가 DB 테이블의 정보를 이용 수행할 콘트롤러와 기능이 선택되고 실행되는걸 확인했습니다. 바로 이렇게 실행과 구현을 분리하고 서비스 요청이 올때 WAS 가 객체를 선택 객체의 기능을 실행하는 개념을 IoC 라 합니다.

[뭔가 더 이야기 해야 한다.]
