이번장에서는 DBMS 사용을 위한 Transaction 을 추상화 하고 횡돤관심으로 제공될 수 있는 코드를 개발합니다.

트랜잭션은 한번에 수행되어야 할 연속적인 연산을 의미합니다. 1개 이상의 CRUD SQL 문이 실행되고 비즈니스 로직의 처리 결과에 따라 commit 또는 rollback 이 적용됩니다.

java 에서는 DBMS 의 Transaction 을 제어하기 위해 JDBC 를 정의합니다. JDBC 는 인터페이스로 구성된 라이브러리로 DBMS 를 개발하는 업체는 java 에서 업체가 개발한 DBMS 를 사용할 수 있도록 JDBC 가 정의한 인터페이스를 구현한 클래스를 제공합니다.

JDBC 라이브러리는 DBMS 솔류션 업체와 개발자 사이에서 DBMS 기능을 추상화 해주고 추상화된 기능을 이용 개발자는 쉽게 DBMS 를 사용할 수 있습니다.

![출처 : http://itwiki.kr/w/%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98](http://itwiki.kr/images/1/1e/%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98_%EC%83%81%ED%83%9C%EC%A0%84%EC%9D%B4%EB%8F%84.png)
- Transaction 은 5개의 상태로 구분할 수 있습니다. Transaction 활성 상태로 시작합니다. DBMS 에 연결하고 SQL 을 실행할 준비가 된 상태입니다.이후 SQL 을 사용 비즈니스 로직을 처리하고 비즈니스 로직이 처리 결과를 성공 또는 실패로 판단 후 완료(commiitted) 또는 철회(Aborted) 로 Transaction 상태를 변경합니다.
- JDBC 라이브러리는 Transaction 5개 상태를 쉽게 확인하고 이용할 수 있는 기능을 제공합니다. 하지만 비즈니스 로직에 JDBC 라이브러리를 이용한 코드가 있으면 코드가 복잡해지는 문제가 있습니다. 이를 해결하기 위해 이미 훌륭하게 추상화된 JDBC 를 프레임워크 관점에서 추상화 하겠습니다.

# Transaction.java
```java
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

# Transaction_SQLITE_JDBC.java
```java
package com.code5.fw.db;

import java.sql.Connection;

import org.sqlite.SQLiteConfig;

/**
 * @author seuk
 *
 */
public class Transaction_SQLITE_JDBC extends Transaction {

	/**
	 * 
	 */
	private Connection conn = null;

	/**
	 *
	 */
	protected Connection getConnection() throws Exception {

		// [1]
		if (this.conn != null) {
			return this.conn;
		}

		// [2]
		SQLiteConfig config = new SQLiteConfig();
		this.conn = org.sqlite.JDBC.createConnection("jdbc:sqlite:C:\\onedrive\\public\\sqlitecode5.db",
				config.toProperties());

		return this.conn;

	}

}
```
- 추상화된 Transaction 를 상속받아 구현한 클래스 중 하나입니다.
- [1] DBMS 솔류션이 제공하는 방법에 맞게 Connection 객체를 생성합니다. 새로운 DBMS 가 추가되거나 Connection 생성 방식이 변경되면 새로운 클래스를 작성해 해결합니다.
- [2] 한번 생성된 Connection 은 재사용합니다. 생성된 Connection 은 비즈니스 로직이 종료될때까지 똑같은 Connection 를 제공합니다.
- DAY5 부터는 sqlite DBMS를 사용합니다. 작은 프로그램 이지만 Transaction 의 5개 상태를 사용할 수 있습니다. 설치도 쉽고 DBMS 실행 없이도 java 프로그램만으로 DBMS 을 사용할 수 있습니다.
- 오라클이나 MySql 처럼 동시처리, 회복기능은 약하거나 없지만 프레임워크를 구현하고 프레임워크를 이용한 비즈니스 로직을 개발할때 문제가 없어 선택합니다.


# Transaction_SQLITE_POOL.java
```java
package com.code5.fw.db;

import java.sql.Connection;
import java.sql.Driver;

/**
 * @author seuk
 *
 */
public class Transaction_SQLITE_POOL extends Transaction {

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

		// [1]
		Driver driver = (Driver) Class.forName("tomct.jdbc.pool.Driver").getConstructor().newInstance();
		this.conn = driver.connect("jdbc:tomcat:pool:sqlite", null);

		return this.conn;

	}

}

```
- JDBC 를 이용 Connection 객체를 생성하는건 비용이 큽니다. SW 를 개발할때 비용이 크다는건 개발에 드는 노력과 SW 가 실행되는 시간을 의미합니다. 
- Connection 객체를 생성한다는건 멀리 있는 DBMS 를 찾고 네트워크 회선을 연결한 이후 사용자 인증과 관련 자원을 생성하는 길고 복잡한 과정을 거칩니다. 그래서 WAS 는 한번 생성된 Connection 객체를 버리지 않고 다시 사용합니다. 
- WAS 는 생성된 Connection 을 Connection POOL 에 등록하고 Connection 생성 요청이 오면 POOL 에 있는 Connection을 꺼내 제공합니다.
- [1] Transaction_SQLITE_JDBC 클래스와 다르게 Transaction_SQLITE_POOL 의 JDBC 를 이용 Connection 을 생성하는 코드는 다릅니다.
-  Transaction_SQLITE_JDBC 는 독립적인 프로그램 환경에서 Transaction_SQLITE_POOL 은 WAS 에서 수행되는 비즈니스 로직에 사용하도록 준비했습니다.


# TransactionContext.java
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
	 * 
	 * [1]
	 * 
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
	 * 
	 * [2]
	 * 
	 * @param transaction
	 */
	static void setThread(Transaction transaction) {
		TL.set(transaction);
	}

	/**
	 * [3]
	 */
	static void removeThread() {
		TL.remove();
	}

}
```
- Transaction 을 추상화 하고 Transaction 을 구현해 실제 Connection 객체를 생성하는 클래스를 만들어 횡단관심인 트랜젝션을 개발했습니다. 개발한 횡단관심 기능을 쉽게 사용할 수 있게 TransactionContext 를 만듭니다.
- [1] Box 와 마찬가지로 getThread() 를 구현합니다.
- [2] [3] ThreadLocal 을 제어할 수 있는 메소드를 구현합니다.

# MasterController.java
```java
package com.code5.fw.web;

import java.io.IOException;

import javax.servlet.RequestDispatcher;
import javax.servlet.ServletException;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.code5.biz.comm002.Comm002;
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

			// [1]
			Transaction transaction = Transaction.getTransaction("com.code5.fw.db.Transaction_SQLITE_POOL");
			TransactionContext.setThread(transaction);

			Box box = new BoxHttp(request);
			Box.setThread(box);

			Comm002 comm002 = new Comm002();
			String jsp = comm002.comm00201();

			RequestDispatcher dispatcher = request.getRequestDispatcher(jsp);
			dispatcher.forward(request, response);

			// [2]
			TransactionContext.getThread().commit();

		} catch (Exception ex) {

			// [3]
			TransactionContext.getThread().rollback();
			throw new ServletException(ex);

		} finally {

			// [4]
			TransactionContext.removeThread();
			Box.removeThread();
		}

	}

}
```
- DBMS 사용을 위한 Transaction 을 추상화 하고 횡단관심의 기능으로 제공하기 위해 모든 준비가 끝났습니다.
- MasterController 를 통해 횡단관심의 기능인 Transaction 을 개발자가 신경쓰지 않아도 사용할 수 있도록 구현합니다.
- [1] Transaction 을 생성하고 TransactionContext 을 이용 ThreadLoacal 에 저장합니다. Transaction 은 Connection POOL 을 사용 성능을 높힙니다.
- [2] 비즈니스 로직이 성공적으로 수행되었을때 commit 을 호출합니다. 
- [3] Exception 발생은 비즈니스 로직의 실패를 의미합니다. rollback 을 호출합니다.
- [4] 서비스 처리가 종료되면 ThreadLoacal 에 저장된 횡단관심의 기능을 제거합니다.
- 개발자는 Connection 객체가 필요할 경우 TransactionContext.getThread() 으로 Connection 객체를 호출합니다. 파라메터나 전역객체 사용 없이 횡단관점의 기능을 사용합니다.

# DAY5 마무리
사실 개발자가 TransactionContext.getThread() 코드를 사용할 일은 없습니다. DAY6에서 만들 SqlRunner 클래스가 Transaction 과 Conneciton 객체 사용을 다시한번 추상화 합니다.
DAY2 의 Box , DAY5 의 Transaction 객체는 비즈니스 로직을 구현할때 필요한 핵심 객체이고 공통기능인 횡단관심의 기능입니다. 프레임워크는 이런 객체를 개발자가 신경쓰지 않아도 쉽게 사용할 수 있는 방법을 제공합니다.
DAY5를 통해 AOP 구현이 어렵지 않았으면 합니다.