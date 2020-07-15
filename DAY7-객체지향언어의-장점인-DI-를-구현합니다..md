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
DBMS_NAME=com.code5.fw.db.Transaction_SQLITE_POOL

# 기본 DBMS 클래스
DBMS_DEFAULT_NAME=com.code5.fw.db.Transaction_SQLITE_POOL

# 첨부파일이 저장될 위치
UPLOAD_FILE_URL = C:/public/files/
```
- 의존성은 A 모듈이 B 모듈의 기능을 사용할때 A 는 B 를 의존한다고 합니다. 그리고 의존성을 주입한다는 이야기는 A 모듈이 B 모듈의 기능을 사용할 수 있도록 함을 의미합니다.
- init.properties 파일에 DBMS_NAME 는 MasterController 가 실행될때 사용할 DBMS 의존성 정보를 가지고 있습니다. 이를 활용 MasterController 클래스가 컴파일 되지 않아도 실행 시점에 유연하게 DBMS 객체를 지정할 수 있습니다.
- 의존성 정보는 xml, text 또는 DB 테이블등 어떤 형태라도 관리가 가능합니다. 쉽게 읽을 수 있고 변경이 가능한 형태로 선택하세요. 개인적인 취향은 xml 을 가장 싫어하고 DB 테이블을 좋아합니다
- xml 이나 DB 테이블이 아닌 properties 파일을 사용한 이유는 의존성 정보로 전달된 DBMS_NAME 은 WAS 가 처음 구동될때 한번만 필요하기 때문입니다. 실행중 DBMS_NAME 이 변경된다는 건 서비스의 장애로 발전될 수 있습니다. 따라서 한번 가져온 정보가 변경될 걱정이 없는 properties 를 사용 합니다.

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

	public static void main(String[] xx) {
		System.out.println(InitProperty.DBMS_NAME());
	}

	/**
	 * 
	 */
	private static String DBMS_NAME = null;

	/**
	 * 
	 */
	private static String DBMS_DEFAULT_NAME = null;
	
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

			DBMS_NAME = properties.getProperty("DBMS_NM");

			DBMS_DEFAULT_NAME = properties.getProperty("DBMS_DEFAULT_NAME");

		} catch (Exception ex) {
			ex.printStackTrace();
		}
	}

	/**
	 * @return
	 */
	public static String DBMS_NAME() {
		return DBMS_NAME;
	}

	/**
	 * @return
	 */
	public static String DBMS_DEFAULT_NAME() {
		return DBMS_DEFAULT_NAME;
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
- 오류가 없는 프로그램은 없습니다. 그리고 모든 오류에 대한 대안을 구성하는 것도 불가능합니다.
- InitProperty 클래스도 오류가 발생할 수 있습니다. init.properties 를 찾지 못하거나 의존성 정보로 활용될 DBMS_NAME, DBMS_DEFAULT_NAME 값이 null 이거나 값 자체가 잘못 될 수 있습니다.
- 따라서 InitProperty 클래스는 모니터링을 통한 오류확인으로 관리합니다. WAS 구동시 DBMS 연결이 안되거나 첨부파일이 저장 안됨을 확인해야 합니다. InitProperty 클래스와  InitProperty 에서 제공되는 데이터를 믿는게 아닌 InitProperty 를 사용한 모든 서비스가 정상인지 확인하는 방법으로 InitProperty 클래스로 발생될 수 있는 영향을 제거합니다.

 
# 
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
- [1] init.properties 에 있는 의존성정보를 InitProperty 클래스에서 읽어와 MasterController 클래스에 DBMS 의존성 주입을 하였습니다.
- 앞서 이야기한 것 처럼 한번 결정된 DBMS_NAME_WAS 는 WAS 실행중에서는 변경되지 않음을 알 수 있습니다.

# DAY7 마무리
DI(의존성주입) 은 어려운 개념이 아닙니다. 객체지향언어로 개발하다 보면 자연스럽게 사용되는 개념입니다. 이번 DAY7 에서는 WAS 가 의존하는 DBMS 기능을 init.properties 과 InitProperty  클래스로 유연하게 구성했습니다. 개발자 PC 에서 개발을 하거나 테스트 서버에서 WAS 를 동작하거나 JDBC DBMS 을 쓰건 WAS 의 DBMS POOL 을 사용하건 코드의 변경, 컴파일 없이 init.properties 만 수정하면 됩니다.
