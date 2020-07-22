웹서비스는

인증 : 사용자가 누군지 확인
접근제어 : 사용자가 사용할 자원이 맞는지 확인

지금 구현할 기능으로 다시 설명하면 인증은 아이디/패스워드를 확인하는 과정이고 접근제어는 인증된 사용자의 정보를 가지고 호출할 서비스가 가능한지 점검하는 과정입니다.

오늘은 인증과 접근제어를 구현하겠습니다.

# SessionB.java
```java
package com.code5.fw.data;

import java.io.Serializable;

/**
 * 
 * [1]
 * 
 * @author seuk
 */
public class SessionB implements Serializable {

	/**
	 * [2]
	 */
	private static final long serialVersionUID = 1L;

	/**
	 * 
	 */
	private String id = null;

	/**
	 * 
	 */
	private String auth = null;

	/**
	 * @return
	 */
	public String getId() {
		return id;
	}

	/**
	 * @return
	 */
	public String getAuth() {
		return auth;
	}

	/**
	 * @param id
	 * @param auth
	 * @param site
	 */
	public SessionB(String id, String auth) {

		this.id = id;
		this.auth = auth;
	}

}

```
# Box.java
```java

	/**
	 * 
	 * [3]
	 * 
	 * @return
	 */
	public abstract SessionB getSessionB();

	/**
	 * 
	 * [4]
	 * 
	 * @param sessionB
	 */
	public abstract void setSessionB(SessionB sessionB);

```
# BoxHttp.java
```java

	/**
	 *
	 * [5]
	 *
	 */
	public SessionB getSessionB() {
		return (SessionB) request.getSession().getAttribute(KEY_SESSIONB);
	}

	/**
	 * 
	 * [6]
	 *
	 */
	public void setSessionB(SessionB sessionB) {
		request.getSession().setAttribute(KEY_SESSIONB, sessionB);
	}

```
# BoxLocal.java
```java

	/**
	 * [7]
	 */
	public SessionB getSessionB() {
		return (SessionB) hm.get(KEY_SESSIONB);
	}

	/**
	 *
	 * [8]
	 *
	 */
	public void setSessionB(SessionB sessionB) {
		hm.put(KEY_SESSIONB, sessionB);
	}

```
- [1] SessionB 는 사용자의 아이디와 권한코드를 가지고 있는 클래스 입니다. 인증이 되면 SessionB 는 객체로 생성되고 서버의 세션에 저장합니다.
- [3] [4] SessionB 는 비즈니스 로직에 자주 사용되는 객체입니다. 쉽게 사용될 수 있도록 추상화 메소드를 선언합니다.
- [5] [6] HttpServletRequest.getSession() 는 HttpSession 객체를 가져오는 메소드로 HttpSession 객체를 통해 서버가 관리하는 세션 영역에 객체를 저장하거나 꺼내 올 수 있는 기능을 제공합니다. BoxHttp 는 HttpSession 를 이용 SessionB 객체를 서버 세션에 저장하고 꺼내오는 기능을 구현합니다.
- [7] [8] BoxLocal 은 HttpServletRequest 가 없지만 서블릿 환경이 아닌 배치프로그램이나 테스트코드를 위해 SessionB  객체를 저장하고 꺼내오는 메소드를 구현합니다.
- [1] [2] 여태까지 설명을 안했지만 Serializable 를 implements 하고 serialVersionUID 를 멤버변수로 선언한 코드가 보입니다. 서블릿을 구현한 MasterController.java 에도 있고 HttpRequest 를 추상화한 Box.java 에도 똑같이 저장되어 있습니다.
- implements Serializable 을 한글로 표현하면 객체 직렬화 라고 합니다. 객체 직렬화의 의미는 하나의 프로세스에 있는 객체를 네트워크등의 도구를 사용해 다른 프로세스에 전달하기 위해 바이너리 배열로 변환한다는 뜻입니다. 
- 세션에 객체를 저장하기 위해 한줄의 코드를 사용하지만 과정은 복잡합니다. 객체를 한줄의 바이트 배열로 변환하고 서버가 관리하는 세션영역에 이동시키는 과정을 거칩니다. 만약 서버가 2개 이상으로 구성된 클러스터 환경이라면 클러스터 서버에 객체를 이동시키기 위해 네트워크가 사용됩니다. 그래서 세션에 저장할 객체는 다른 저장공간 또는 프로세스로 이동이 쉽도록 직렬화가 필요합니다.
- 서버가 1개라면 직렬화는 필요없습니다. SessionB 객체가 있는 곳과 서버가 사용하는 메모리는 같은 곳이고 이동이 필요없기 때문입니다. 하지만 대부분의 웹서비스는 장애예방을 위해 2개 이상의 서버가 운영되고 클러스터 서버를 관리합니다.
- 객체직렬화가 안된 SessionB 는 운영환경에서 사용할때 문제가 발생합니다. 인증된 사용자가 보였다 안보이는 경우가 생깁니다. 직렬화가 안되어 있기 때문에 최초 인증된 서버에는 SessionB 객체가 있지만 다른 쪽서버에 전송이 실패되어 SessionB 객체를 가져오지 못하는 문제가 발생합니아.
- 따라서 SessionB 는 Serializable 구현하도록 선언해 객체직렬화 대상임을 알게 해줍니다.
- serialVersionUID 는 직렬화된 객체를 식별할 수 있는 키 정보입니다. 선언하지 않아도 웹서비스 환경에서는 문제가 발생하지 않지만 컴파일 경고를 제거하기 위해 디폴트로 선언합니다.

# Com003.java
```java

	/**
	 * 로그인 처리
	 * 
	 * [1]
	 * 
	 * @return
	 */
	public String com00311() throws Exception {

		Box box = Box.getThread();

		String PIN = box.s("PIN");

		Com003D dao = new Com003D();

		Table com00311_1 = dao.com00311_1();

		// [2]
		if (com00311_1.size() != 1) {
			box.put("ret", "아이디가 없거나 패스워드가 일치하지 않습니다.");
			return MasterController.execute("com00310");
		}

		Box thisUser = com00311_1.getBox();

		// [3]
		if (!PIN.equals(thisUser.s("PIN"))) {

			box.put("ret", "아이디가 없거나 패스워드가 일치하지 않습니다.");

			// [4]
			if (dao.com00311_2() != 1) {
				throw new Exception();
			}

			return MasterController.execute("com00310");
		}

		// [5]
		int FAIL_CNT = thisUser.getInt("FAIL_CNT");
		if (FAIL_CNT > 5) {
			box.put("ret", "패스워드를 5회 이상 실패하였습니다.");
			return MasterController.execute("com00310");
		}

		String ID = thisUser.s("ID");
		String AUTH = thisUser.s("AUTH");

		// [6]
		SessionB user = new SessionB(ID, AUTH);
		box.setSessionB(user);

		// [7]
		if (dao.com00311_3() != 1) {
			throw new Exception();
		}

		return MasterController.execute("com00320");

	}
```
- [1] Com003.com00311() 메소드는 사용자가 입력한 아이디/패스워드를 가지고 인증을 하는 비즈니스 로직입니다. 로그인은 중요한 프로세스 입니다. 데이터를 확인하는 평범한 처리 흐름이지만 
- [2] 입력한 ID 에 맞는 사용자가 없는 경우입니다. AOP 개념이 적용된 Box 는 사용자가 입력한 ID 를 파라메터로 전달하지 않아도 알아서 SQL 에 전달됩니다.
- [3] BZ_ID 에서 정보를 가져온 후 입력한 패스워드를 비교합니다. [2] [3] 으로 흘러가는 사용자 인증 패턴은 중요합니다.