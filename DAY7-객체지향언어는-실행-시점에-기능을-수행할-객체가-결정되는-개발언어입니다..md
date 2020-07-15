스프링 프레임워크가 많이 사용되면서 스프링 프레임워크를 설명하는 IoC, DI 개념이 많이 알려졌습니다. Ioc, DI 는 스프링 프레임워크에서 만든 기능은 아닙니다. 실행중 객체가 결정되고 결정된 객체의 기능을 선택하는 것이 가능한 객체지향 언어로 만든 프로그램이 가지고 있는 특성입니다. 따라서 이번 DAY7 에서는 객체지향언어 근본 원리이고 장점인 DI(의존성주입) 과 IoC(제어의 역전) 개념을 구현해 보겠습니다.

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
- xml 이나 DB 테이블이 아닌 properties 파일을 사용한 이유는 의존성 정보로 전달된 DBMS_NAME 은 WAS 가 처음 구동될때 한번만 필요하기 때문입니다. 실행중 DBMS_NAME 이 변경된다는 건 서비스의 장애로 발전될 수 있습니다. 따라서 한번 읽은 정보를 변경 없이 재사용 할 수 있는 properties 을 사용 합니다.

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
- 따라서 InitProperty 클래스는 모니터링을 통한 오류확인으로 관리합니다. WAS 구동시 DBMS 연결이 안되거나 첨부파일이 저장 안됨을 확인해야 합니다. InitProperty 클래스와  InitProperty 에서 제공되는 데이터를 믿는게 아닌 InitProperty 를 사용한 모든 서비스가 정상인지 확인하는 방법으로 InitProperty 클래스로 발생될 수 있는 오류를 제거합니다.


 
# 
```java
	@Override
	protected void service(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {

		Box box = new BoxHttp(request);
		Box.setThread(box);

		// [1]
		String DBMS_NAME = InitProperty.DBMS_NAME();
		Transaction transaction = Transaction.getTransaction(DBMS_NAME);
		TransactionContext.setThread(transaction);

```
- [1] InitProperty 클래스를 통해 실행중 사용될 DBMS 를 결정했습니다. DBMS 변경을 위해 MasterController 클래스를 컴파일을 하지 않아도 됩니다.
- DI(의존성주입) 개념은 쉽습니다. 실행중 사용할 객체를 선택하고 객체의 기능을 이용하는 개념입니다. DI 구현을 위해선 실행 중인 프로그램에 사용할 기능의 정보를 전달할 방법이 필요합니다. 사용할 DBMS 객체 정보를 전달하기 위해 init.properties 파일과 파일을 읽을 InitProperty 클래스를 만들었습니다. 그리고 의존성정보를 MasterController 에 주입해 MasterController 가 실행될때 DBMS 기능을 선택 사용했습니다.
- 그런데 의존성 주입을 위해 properties 파일을 사용하는건 문제가 있습니다. properties 정보는 한번 읽어 들이면 변경하기 어렵습니다. 또한 경우에 따라 관련 프로그램을 재 수행 해야 합니다. 그래서 properties 파일에는 아까 사용한 DBMS 정보, 첨부파일이 저장될 위치, 로그가 기록될 위치등 프로그램이 실행될때 한번만 제공되는 정보가 기록됩니다.




IoC, DI 키워드는 스프링프레임워크를 통해 많이 알려졌는데 해당 개념은 프로그램이 실행될때 원하는 기능을 실행할 객체가 선택할 수 있다는 객체지향언어 장점을 프레임워크의 기능으로 체계화 한 것입니다.


그런데 DI(의존성주입) 은 이미


SW공학에서 이야기하는 SW 위기를 해결하는 방법중 하나는 높은 응집도와 낮은 결합도를 가진 모듈을 재사용 하는데 있습니다. 그런데 모듈을 잘 만드는 것보다 잘 만들어진 모듈을 다시 사용하는게 어렵습니다. Box 와 Transaction 을 AOP 로 리펙토링 하는 과정을 보면 Box, Transaction 클래스를 만드는 것보다 Box, Transaction 객체를 잘 사용할 수 있게 개발하는게 더 어렵습니다.

두번째 모듈을 재사용하기 어려운 것은 재사용된 모듈의 교체가 어렵운 점입니다. 개발자가 재사용할 모듈을 선택해 코드를 만들고 컴파일을 합니다. 컴파일을 하는 순간 그 모듈은 개발자가 만든 코드와 하나가 됩니다. 물론 다양한 모듈을 실행 시점에 선택할



하지만 프레임워크는 객체를 쉽게 재사용 할 수 있는 방법을 제공합니다. Box.getThread(), TransactionContext.getThread() 를 제공 개발자가 횡단관점의 공통기능을 쉽게 재사용 할 수 있게 하는 것처럼 프레임워크의 역할은 IoC, DI 로 포장된 실행 시점

그런데 문제는 Box, Transaction 객체가 실행시점에 결정되고 사용되지만 비즈니스 수행중 Box, Transaction 기능을 변경할 수 없습니다.

프레임워크는 

IoC, DI 는 잘 만들어진 모듈을 쉽게 재 사용할 수 있게 해줍니다. 그리고 재 사용하기 위한 기능을 결정하는 방법도 제공합니다. 스프링의 어노테이션이나 외부에 저장된 xml 파일을 이용 실행 시점에 사용할 기능을 알려줍니다.

