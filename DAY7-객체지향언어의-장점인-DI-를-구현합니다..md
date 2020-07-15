스프링 프레임워크가 많이 사용되면서 스프링 프레임워크를 설명하는 IoC, DI 개념이 많이 알려졌습니다. Ioc, DI 는 스프링 프레임워크에서 만든 기능은 아닙니다. 실행중 객체와 기능이 결정될 수 있는 객체지향언어의 장점을 체계화 한 개념입니다.
이번 DAY7 에서는 DI(의존성주입) 구현해 보겠습니다.

# 
```java
	@Override
	protected void service(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {

		Box box = new BoxHttp(request);
		Box.setThread(box);

		// [1]
		Transaction transaction = Transaction.getTransaction("com.code5.fw.db.Transaction_SQLITE_POOL");
		TransactionContext.setThread(transaction);
```
- [1] MasterController 에서 AOP 로 제공될 트랜젝션 객체를 생성하는 코드입니다.
- 해당 코드는 객체지향언어의 장점을 살리지 못했습니다. 코드로 트랜잭션의 종류를 결정했기 때문입니다. 이 코드에 DI 개념을 적용시켜 보겠습니다.


# init.properties
```properties
# InitProperty.java

# WAS 가 사용하는 DBMS 클래스
DBMS_NAME_WAS=com.code5.fw.db.Transaction_SQLITE_POOL

# 기본 DBMS 클래스
DBMS_NAME_DEFAULT=com.code5.fw.db.Transaction_SQLITE_POOL

# 첨부파일이 저장될 위치
UPLOAD_FILE_URL = C:/public/files/
```
- 의존성은 A 모듈이 B 모듈의 기능을 사용할때 A 는 B 를 의존한다고 합니다. 그리고 의존성을 주입한다는 이야기는 A 모듈이 B 모듈의 기능을 사용할 수 있도록 함을 의미합니다.
- init.properties 파일은 프레임워크가 실행될때 필요한 정보를 가지고 있습니다. 그중 DBMS_NAME_WAS 는 MasterController 가 수행시 DBMS로 사용될 객체의 정보를 가지고 있습니다. 
- 이정보를 활용 MasterController 클래스의 코드 변경 없이 DBMS 객체를 유연하게 지정할 수 있습니다.
- 의존성 정보는 xml, text 또는 DB 테이블등 어떤 형태라도 관리가 가능합니다. 쉽게 읽을 수 있고 변경이 쉬운 형태로 선택하면 됩니다. 개인적으로 xml 을 가장 싫어하고 DB 테이블을 좋아합니다. 그런데 DB 테이블이 아닌 properties 를 사용한 이유는 properties 특성때문입니다. properties 파일은 한번 읽은 후 properties 파일이 변경되더라도 관련 내용을 다시 읽지 않습니다.
- DBMS_NAME_WAS 는 WAS 수행중 변경되서는 안됩니다. 따라서 properties 특성을 이용 WAS 에서 사용하는 DBMS 의존성 정보를 그대로 유지시킵니다.

# InitProperty.java
```java
package com.code5.fw.data;

import java.io.InputStream;
import java.util.Properties;

/**
 * @author seuk
 * 
 *
 */
public class InitProperty {

	/**
	 * 
	 */
	private static String DBMS_NAME_WAS = null;

	/**
	 * 
	 */
	private static String DBMS_NAME_DEFAULT = null;

	/**
	 * 
	 */
	private static String UPLOAD_FILE_URL = null;

	static {

		try {

			Properties properties = new Properties();
			InputStream input = properties.getClass().getClassLoader().getResourceAsStream("init");
			properties.load(input);
			input.close();

			DBMS_NAME_DEFAULT = properties.getProperty("DBMS_NAME_DEFAULT");

			DBMS_NAME_WAS = properties.getProperty("DBMS_NAME_WAS");

		} catch (Exception ex) {
			ex.printStackTrace();
		}
	}

	/**
	 * @return
	 */
	public static String DBMS_NAME_WAS() {
		return DBMS_NAME_WAS;
	}

	/**
	 * @return
	 */
	public static String DBMS_NAME_DEFAULT() {
		return DBMS_NAME_DEFAULT;
	}

	/**
	 * @return
	 */
	public static String UPLOAD_FILE_URL() {
		return UPLOAD_FILE_URL;
	}

}
```
- 의존성 정보가 있는 init.properties 읽을 클래스를 만들었습니다.
- InitProperty 클래스에 오류가 발생하면 프레임워크 전체적인 기능이 문제가 발생합니다. 따라서 InitProperty 클래스의 관리 정책이 중요합니다.
- 오류가 없는 프로그램은 없기 때문에 InitProperty 클래스도 오류가 발생합니다. init.properties 를 찾지 못하거나 의존성 정보로 활용될 DBMS_NAME_WAS, DBMS_NAME_DEFAULT 값이 null 이거나 값 자체가 잘못 될 수 있습니다.
- 따라서 InitProperty 클래스는 프레임웍이 최초 구동될때 한번만 초기화 되는 특성을 활용 WAS 가 정상 구동될때 InitProperty 클래스의 실행이 정작
 모니터링을 통한 오류확인으로 관리합니다. WAS 구동시 DBMS 연결이 안되거나 첨부파일이 저장 안됨을 확인해야 합니다. InitProperty 클래스와  InitProperty 에서 제공되는 데이터를 믿는게 아닌 InitProperty 를 사용한 모든 서비스가 정상인지 확인하는 방법으로 InitProperty 클래스로 발생될 수 있는 영향을 제거합니다.

 
# MasterController.java
```java

	@Override
	protected void service(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {

		try {

			// [1]
			String DBMS_NAME_WAS = InitProperty.DBMS_NAME_WAS();
			Transaction transaction = Transaction.getTransaction(DBMS_NAME_WAS);
			TransactionContext.setThread(transaction);

```
# Transaction.java
```java

	/**
	 * @return
	 */
	public static Transaction getTransaction() {
		String DBMS_NAME_DEFAULT = InitProperty.DBMS_NAME_DEFAULT();
		return getTransaction(DBMS_NAME_DEFAULT);
	}
```
- [1] init.properties 에 있는 의존성정보를 InitProperty 클래스에서 읽어와 MasterController 클래스에 DBMS 의존성 주입을 하였습니다.
- [2] Transaction 클래스의 디폴트 생성자 코드도 수정 실행시점에 디폴트 DBMS 의존성 주입을 하였습니다.


# DAY7 마무리
DI(의존성주입) 은 어려운 개념이 아닙니다. 객체지향언어로 개발하다 보면 자연스럽게 사용되는 개념입니다. 이번 DAY7 에서는 WAS 가 의존하는 DBMS 기능을 init.properties 과 InitProperty  클래스로 유연하게 구성했습니다. 개발자 PC 에서 개발을 하거나 테스트 서버에서 WAS 를 동작하거나 JDBC DBMS 을 쓰건 WAS 의 DBMS POOL 을 사용하건 코드의 변경, 컴파일 없이 init.properties 만 수정하면 됩니다.
