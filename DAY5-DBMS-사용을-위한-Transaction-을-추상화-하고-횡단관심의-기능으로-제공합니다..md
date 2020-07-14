이번장에서는 DBMS 사용을 위한 Transaction 을 추상화 하고 횡돤관심으로 제공될 수 있는 코드를 개발합니다.

트랜잭션은 한번에 수행되어야 할 연속적인 연산을 의미합니다. 1개 이상의 CRUD SQL 문이 실행되고 비즈니스 로직의 처리 결과에 따라 commit 또는 rollback 이 적용됩니다.

java 에서는 DBMS 의 Transaction 을 제어하기 위해 JDBC 를 정의합니다. JDBC 는 인터페이스로 구성된 라이브러리로 DBMS 를 개발하는 업체는 java 에서 업체가 개발한 DBMS 를 사용할 수 있도록 JDBC 가 정의한 인터페이스를 구현한 클래스를 제공합니다.

JDBC 라이브러리는 DBMS 솔류션 업체와 개발자 사이에서 DBMS 기능을 추상화 해주고 추상화된 기능을 이용 개발자는 쉽게 DBMS 를 사용할 수 있습니다.

![출처 : http://itwiki.kr/w/%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98](http://itwiki.kr/images/1/1e/%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98_%EC%83%81%ED%83%9C%EC%A0%84%EC%9D%B4%EB%8F%84.png)
- Transaction 은 5개의 상태로 구분할 수 있습니다. Transaction 활성 상태로 시작합니다. DBMS 에 연결하고 SQL 을 실행할 준비가 된 상태입니다.이후 SQL 을 사용 비즈니스 로직을 처리하고 비즈니스 로직이 처리 결과를 성공 또는 실패로 판단 후 완료(commiitted) 또는 철회(Aborted) 로 Transaction 상태를 변경합니다.
- JDBC 라이브러리는 Transaction 5개 상태를 쉽게 확인하고 이용할 수 있는 기능을 제공합니다. 하지만 비즈니스 로직에 JDBC 라이브러리를 이용한 코드가 있으면 코드가 복잡해지는 문제가 있습니다. 이를 해결하기 위해 이미 훌륭하게 추상화된 JDBC 를 프레임워크 관점에서 추상화 하겠습니다.

```
package com.code5.fw.db;

import java.sql.Connection;

/**
 * @author seuk
 *
 */
public abstract class Transaction {

	/**
	 * @return
	 * 
	 *         [1]
	 */
	protected abstract Connection getConnection() throws Exception;

	/**
	 * [2]
	 */
	public void commit() {
		try {
			getConnection().commit();
		} catch (Exception ex) {
			ex.printStackTrace();
		}
	}

	/**
	 * [3]
	 */
	public void rollback() {
		try {
			getConnection().rollback();
		} catch (Exception ex) {
			ex.printStackTrace();
		}
	}

	/**
	 * @return
	 * 
	 *         [5]
	 */
	public static Transaction getTransaction() {
		return getTransaction("com.code5.fw.db.Transaction_SQLITE_JDBC");
	}

	/**
	 * @return
	 * 
	 *         [4]
	 */
	public static Transaction getTransaction(String DB_CLASS_NAME) {

		if ("com.code5.fw.db.Transaction_MYSQL_JDBC".equals(DB_CLASS_NAME)) {
			return new Transaction_MYSQL_JDBC();
		}

		if ("com.code5.fw.db.Transaction_MYSQL_POOL".equals(DB_CLASS_NAME)) {
			return new Transaction_MYSQL_POOL();
		}

		if ("com.code5.fw.db.Transaction_SQLITE_JDBC".equals(DB_CLASS_NAME)) {
			return new Transaction_SQLITE_JDBC();
		}

		if ("com.code5.fw.db.Transaction_SQLITE_POOL".equals(DB_CLASS_NAME)) {
			return new Transaction_SQLITE_JDBC();
		}

		throw new RuntimeException();
	}
}
```
- [1] 추상화 클래스인 Transaction 은 getConnection() 메소드를 추상화 하고 Transaction 을 상속받은 클래스는 getConnection() 메소드를 구현하도록 구성합니다.
- [2] [3] commit(), rollback() 메소드를 위임의 형태로 구현했습니다. JDBC 프로그래밍을 복잡하게 만드는 예외처리를 Transaction 클래스에서 처리하도록 했습니다.
- [4] [5] getTransaction() 메소드는 요청에 따라 구현된 Transaction 객체를 반환합니다. Transaction.getTransaction() 형태로 사용 가능하고 개발자는 복잡한 Transaction 생성과정을 이해 하지 않아도 Transaction 객체를 생성해 사용할 수 있습니다.


```java
package com.code5.fw.db;

import java.sql.Connection;
import java.sql.Driver;
import java.util.Properties;

/**
 * @author seuk
 *
 */
public class Transaction_MYSQL_JDBC extends Transaction {

	/**
	 * 
	 */
	private Connection conn = null;

	/**
	 *
	 */
	protected Connection getConnection() throws Exception {

		if (this.conn != null) {
			return this.conn;
		}

		// 실무에서는 아이디/패스워드/url 을 코드에서 알아 볼수 없도록 처리합니다.
		Properties properties = new Properties();
		properties.put("user", "DB이름");
		properties.put("password", "패스워드");
		properties.put("url", "DBURL");

		Driver driver = (Driver) Class.forName("oracal.jdbc.driver.OracleDriver").getConstructor().newInstance();
		this.conn = driver.connect(properties.getProperty("url"), properties);

		return this.conn;

	}

}
```
```java
package com.code5.fw.db;

import java.sql.Connection;
import java.sql.Driver;

/**
 * @author seuk
 *
 */
public class Transaction_MYSQL_POOL extends Transaction {

	/**
	 * 
	 */
	private Connection conn = null;

	/**
	 *
	 */
	protected Connection getConnection() throws Exception {

		if (this.conn != null) {
			return this.conn;
		}

		Driver driver = (Driver) Class.forName("tomct.jdbc.pool.Driver").getConstructor().newInstance();
		this.conn = driver.connect("jdbc:tomcat:pool:DB이름", null);

		return this.conn;

	}

}
```
- JDBC 드라이버는 DBMS 솔류션과 사용자를 분리하는 역할을 합니다. 2개 이상의 DBMS 를 사용하더라도 JDBC 드라이버를 이용한 프로그램은 변경이 없습니다. 따라서 DBMS 솔류션이 변경되더라도 비즈니스 로직은 변함이 없도록 getConnection() 메소드를 재구현 합니다.
- getConnection() 을 재구현 한다는 의미는 새로운 DBMS 추가되거나 DBMS 접속 방법이 변경되더라도 기존 코드는 나두고 추가,변경된 기능을 구현한다는 의미입니다.
- DAY5 부터는 sqlite DBMS를 사용합니다. 작은 프로그램 이지만 Transaction 의 5개 상태를 제어할 수 있습니다. 설치의 문제도 없고 독립적인 실행 없이 DBMS 을 사용할 수 있어서 선택했습니다.
-


DAY5 부터는 DBMS 를 사용합니다. DBMS 는 오라클, MySql, 몽고DB 등 어느걸 사용해도 무방합니다. DBMS 솔류션은 다르더라도 JDBC 드라이버라는 인터페이스를 통해 일관되게 사용할 수 있기 때문입니다. 따라서  필자는 MySql 을 사용합니다. 가지고 계신 DBMS 에 맞게 getConnection 을 재구현 하세요.


DBMS 는 MySQL 를 사용하기로 결정했지만 다른 문제가 있습니다. Connection 객체를 생성하는건 큰 비용이 드는 작업입니다. 멀리 있는 DBMS 의 연결부터 시작해 인증까지 시간이 소요됩니다. 그래서 WAS 에서는 Connection 을 재사용하는 정책을 쓰고 있습니다. WAS 에서 동시에 처리되는 쓰레드 수 만큼 Connection 을 생성하고 POOL 에 등록하고 Connection 생성 요청이 생길때 새로운 Connection 객체를 생성하는게 아닌 POOL 에 등록된 Connection 를 제공합니다.


따라서 Transaction 을 상속받고 getConnection 을 구현한 클래스 Transaction_MYSQL_JDBC, Transaction_MYSQL_POOL 2개를 만듭니다.  Transaction_MYSQL_POOL 는 WAS 에서 사용될 객체이고 Transaction_MYSQL_JDBC 는 테스트 모듈이나 독립적인 프로그램에서 사용될 Transaction 객체입니다.

```java
package com.code5.fw.web;

import com.code5.fw.db.Transaction;

/**
 * @author seuk
 *
 */
public class TransactionContext {

	/**
	 * 
	 */
	private static ThreadLocal<Transaction> TL = new ThreadLocal<Transaction>();

	/**
	 * @return
	 */
	public static Transaction getThread() {
		Transaction transaction = TL.get();
		if (transaction != null) {
			return transaction;
		}

		transaction = Transaction.getTransaction();

		setThread(transaction);
		return transaction;
	}

	/**
	 * @param transaction
	 */
	static void setThread(Transaction transaction) {
		TL.set(transaction);
	}

	/**
	 * 
	 */
	static void removeThread() {
		TL.remove();
	}

}

```

Transaction 을 추상화 하고 Transaction 을 구현한 클래스를 만들었으니 비즈니스로직에 사용할 수 있도록 구현하겠습니다. AOP 개념을 적용 Transaction 을 횡단관점으로 적용하겠습니다.

TransactionContext 는 개발자가 Transaction 에 신경쓰지 않아도 비즈니스로직을 쉽게 구현할 수 있게 해주는 클래스입니다. Transaction 의 생성 Transaction 사용 그리고 commit 과 rollback 의 실행등을 ThreadLocal 을 이용 개발자에게 자동으로 제공됩니다.

```java
/**
 * @author seuk
 *
 */
public class MasterController extends HttpServlet {

	@Override
	protected void service(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {

		Box box = new BoxHttp(request);
		Box.setThread(box);

		Transaction transaction = Transaction.getTransaction("com.code5.fw.db.Transaction_MYSQL_POOL");
		TransactionContext.setThread(transaction);

		try {

			String pathInfo = request.getPathInfo().substring(1);

			box.put("pathInfo", pathInfo);

			MasterControllerD dao = new MasterControllerD();

			Box subController = dao.getSubController();
			String CLASS_NAME = subController.s("CLASS_NAME");
			String METHOD_NAME = subController.s("METHOD_NAME");

			String JSP_KEY = execSubController(CLASS_NAME, METHOD_NAME);

			Box jspByKey = dao.getJspByKey(JSP_KEY);
			String JSP_URL = jspByKey.s("JSP_URL");

			RequestDispatcher dispatcher = request.getRequestDispatcher(JSP_URL);
			dispatcher.forward(request, response);

		} catch (Exception ex) {

			transaction.rollback();

			throw new ServletException(ex);

		} finally {

			transaction.commit();

			Box.removeThread();
			TransactionContext.getThread();
		}

	}

```
Box 를 구현한 패턴과 같이 TransactionContext 클래스를 MasterController 에 적용합니다. MasterController 는 WAS 실행을 해야지만 수행할 수 있는 프로그램이고 WAS 는 Connection  POOL  을 사용하기 때문에 TransactionContext 이 제공하는 Transaction 은 Transaction_MYSQL_POOL 을 사용한다고 지정합니다.


이글을 보시는 분들중에는 하나의 WAS 에 여러개의 DBMS 를 사용하는 분들도 있습니다. 그리고 업무에 따라 2개 이상의 Connection 을 사용해야 하는 경우도 있습니다. 
 물론 여러개의 DBMS 솔류션, 여러개의 Connecion 요구사항을 프레임웍 차원에 구현할 수 있습니다. ThreadLocal 을 여러개 설정한다거나 Transaction 객체를 직접 생성 2개 이상의 트랜젝션처리를 할 수 있습니다.


하지만 하나의 서비스는 하나의 DBMS 만 사용하도록 변경해야 합니다. 비즈니스로직을 구현할때 사용되는 자원이 간단해질수록 개발자는 비즈니스로직에만 집중할 수 있습니다.


MCI, MSA 등의 기술을 사용 분산처리시스템을 쉽게 구축할 수 있습니다. 가상화 기술은 경량화된 컨테이너 개념으로 발전되 쉽게 WAS 를 생성하고 여러개의 WAS 를 하나로 묶을 수 있습니다.
하나의 WAS 는 하나의 DBMS 만 사용하도록 구성합니다. 지금 만들고 있는 프레임워크의 제약입니다.
