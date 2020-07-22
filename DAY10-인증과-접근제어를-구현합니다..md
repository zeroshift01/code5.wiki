인증과 접근제어는 웹서비스 먼저 인증과 접근제어의 개념을 설명하면

- 인증 : 사용자가 누군지 확인
- 접근제어 : 사용자가 사용할 자원이 맞는지 확인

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
- [3] [4] 인증정보인 SessionB 객체는 AOP 로 쉽게 사용되어야 합니다. 그래서 AOP 로 제공되는 Box 객체를 통해 SessionB 를 쉽게 가져올 수 있도록 합니다.
- [5] [6] HttpServletRequest.getSession() 는 HttpSession 객체를 가져오는 메소드로 HttpSession 객체를 통해 서버가 관리하는 세션 영역에 객체를 저장하거나 꺼내 올 수 있는 기능을 제공합니다. 추상화 클래스인 Box 에서 선언한 메소드 구현은 BoxHttp 는 HttpSession 를 이용 개발합니다.
- [7] [8] BoxLocal 은 배치프로그램이나 테스트코드를 위해 SessionB  객체를 저장하고 꺼내오는 메소드를 구현합니다.
- [1] [2] 여태까지 설명을 안했지만 Serializable 를 implements 하고 serialVersionUID 를 멤버변수로 선언한 코드가 보입니다. 서블릿을 구현한 MasterController.java 에도 있고 HttpRequest 를 추상화한 Box.java 에도 똑같이 저장되어 있습니다.
- implements Serializable 을 한글로 표현하면 객체 직렬화 라고 합니다. 객체 직렬화의 의미는 하나의 프로세스에 있는 객체를 네트워크등의 도구를 사용해 다른 프로세스에 전달하기 위해 바이너리 배열로 변환한다는 뜻입니다. 세션에 객체를 저장하기 위해 한줄의 코드를 사용하지만 과정은 복잡합니다. 객체를 한줄의 바이트 배열로 변환하고 서버가 관리하는 세션영역에 이동시키는 과정을 거칩니다. 만약 서버가 2개 이상으로 구성된 클러스터 환경이라면 클러스터 서버에 객체를 이동시키기 위해 네트워크가 사용됩니다. 그래서 이런 과정을 쉽게 하기 위해 다른 저장공간 또는 프로세스로 이동이 쉽도록 직렬화를 합니다.
- 서버가 1개라면 직렬화는 필요없습니다. SessionB 객체가 있는 곳과 서버가 사용하는 메모리는 같은 곳이고 이동이 필요없기 때문입니다. 하지만 대부분의 웹서비스는 장애예방을 위해 2개 이상의 서버가 운영되고 클러스터 서버를 관리합니다.
- 객체직렬화가 안된 SessionB 는 운영환경에서 사용할때 문제가 발생합니다. 인증된 사용자가 보였다 안보이는 경우가 생깁니다. 직렬화가 안되어 있기 때문에 최초 인증된 서버에는 SessionB 객체가 있지만 다른 쪽서버에 전송이 실패되어 SessionB 객체를 가져오지 못하는 문제가 발생합니아.
- 따라서 SessionB 는 Serializable 구현하도록 선언해 객체직렬화 대상임을 알게 해줍니다.
- serialVersionUID 는 직렬화된 객체를 식별할 수 있는 키 정보입니다. 선언하지 않아도 웹서비스 환경에서는 문제가 발생하지 않지만 컴파일 경고를 제거하기 위해 디폴트로 선언합니다.
- 직렬화 된 SessionB 는 BoxHttp 를 통해 서버가 관리하는 세션에 저장됩니다. 추상화된 Box 객체를 사용 개발자는 쉽게 SessionB 를 사용할 수 있습니다.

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
- [1] Com003.com00311() 메소드는 입력한 아이디와 와 패스워드를 가지고  하는 사용자 인증을 하는 비즈니스 로직입니다. 많은 개발자들이 하는 실수중 하나는 아이디와 패스워드를 하나의 SQL 작성하고 검색된 결과에 따라 인증 처리를 하는 것입니다.
- [2] [3] [5] 한번의 SQL 로 인증을 하게 되면 무차별 대입 공격(brute force attack)을 방어하기 어렵습니다. 웹서비스의 특성은 무차별 대입 공격을 차단하기 어렵습니다. 따라서 사용자 인증에서 중요한 건 무차별 대입 공격을 기록하는 것입니다.  아이디에 맞는 정보가 있는지 확인 후 패스워드가 맞는지 확인합니다. 그리고 패스워드가 틀릴경우 인증실패 횟수를 증가시키는 패턴으로 개발해야 합니다. 그래서 공격자가 운이 좋게 패스워드를 맞추더라도 로그인을 할 수 없도록 차단해야 합니다.
- [6] 인증이 된 사용자 정보중 ID 와 AUTH 2가지를 꺼내 SessionB 로 생성 서버 세션에 저장합니다. 서버 세션에 저장된 SessionB 객체는 쉽게 다른 비즈니스 로직에서 사용될 수 있습니다.
- [6] Box.setSessionB() 는 public 메소드이지만 Com003.com00311() 메소드에서만 사용해야 합니다. 다른 비지니스 로직에 사용한다면 인증정보는 무너지게 됩니다.객체지향에서 제공하는 private, protected, default 접근자로 해결하지 못하는 경우가 있습니다. 이런 코드는 잘 사용되는지 확인해야 합니다.

인증을 위한 코드를 구현했으니 접근제어를 구현합니다. 접근제어는 3가지 경우로 구분합니다.
- 인증이 필요없는 서비스 : com00310 / 로그인전화면
- 인증이 필요하지만 접근제어가 필요없는 서비스 : com00320 / 로그인 후 화면
- 인증과 접근제어가 필요한 서비스 : mng00110 / FW_SQL관리 화면

이를 위해 FW_CONTROLLER 테이블의 필드를 추가합니다. SESSION_CHECK_YN 인증 여부를 설정하는 필드고 AUTH 접근제어를 위한 정보를 가지고 있는 필드입니다.

SESSION_CHECK_YN 이 N 이면 인증이 필요없는 서비스이고, SESSION_CHECK_YN 가 Y 이고 AUTH 정보가 있으면 인증과 접근제어가 필요하다는 의미로 사용됩니다.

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
import com.code5.fw.data.SessionB;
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

			String KEY = request.getPathInfo().substring(1);

			String JSP_KEY = execute(KEY);

			MasterControllerD dao = new MasterControllerD();
			Box view = dao.getView(JSP_KEY);
			String JSP = view.s("JSP");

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
	 * @param url
	 * @return
	 * @throws Exception
	 */
	public static String execute(String KEY) throws Exception {

		MasterControllerD dao = new MasterControllerD();

		Box controller = dao.getController(KEY);

		// [1]
		boolean checkUrlAuth = checkUrlAuth(controller);
		if (!checkUrlAuth) {
			throw new Exception();
		}

		String CLASS_NAME = controller.s("CLASS_NAME");
		String METHOD_NAME = controller.s("METHOD_NAME");

		@SuppressWarnings("rawtypes")
		Class newClass = Class.forName(CLASS_NAME);

		@SuppressWarnings({ "rawtypes", "unchecked" })
		Constructor constructor = newClass.getConstructor();

		Object instance = constructor.newInstance();

		Method method = instance.getClass().getDeclaredMethod(METHOD_NAME);
		String JSP_KEY = (String) method.invoke(instance);
		return JSP_KEY;

	}

	/**
	 * @param controller
	 * @return
	 * @throws Exception
	 */
	private static boolean checkUrlAuth(Box controller) throws Exception {

		
		String SESSION_CHECK_YN = controller.s("SESSION_CHECK_YN");
		
		// [2]
		if (!"Y".equals(SESSION_CHECK_YN)) {
			return true;
		}

		Box box = Box.getThread();
		SessionB user = box.getSessionB();
		if (user == null) {
			// [3]
			throw new Exception();
		}

		// [4]
		String AUTH = controller.s("AUTH");

		if ("".equals(AUTH)) {
			return true;
		}

		if (AUTH.indexOf(user.getAuth()) >= 0) {
			return true;
		}

		// [5]
		return false;

	}

	/**
	 * 
	 * [6]
	 * 
	 * @param KEY
	 * @return
	 * @throws Exception
	 */
	public static boolean checkUrlAuth(String KEY) throws Exception {

		MasterControllerD dao = new MasterControllerD();

		Box controller = dao.getController(KEY);

		return checkUrlAuth(controller);

	}
}

```
- [1] 코드 가독성을 위해 checkUrlAuth 메소드를 분리했습니다. checkUrlAuth 라 false 일경우 사용할 수 없는 서비스로 판단 Exception 을 발생시킵니다.
- [2] SESSION_CHECK_YN 가 Y 일 경우 접근제어를 수행합니다.
- [3] SessionB 가 null 이라는 것은 사용자가 인증을 안했다는 뜻 입니다.  Exception 처리를 합니다.
- [4] SessionB  에 있는 퀀한코드와 서비스에 등록된 권한코드가 일치하는지 확인합니다.
- [5] 여기까지 오면 서비스에 대한 접근을 할 수 없다는 의미입니다. if return 패턴은 코드를 쉽게 만듭니다.
- [6] 접근할 수 없는 서비스를 미리 알고 있으면 코드가 쉬워집니다. checkUrlAuth() 는 URL 를 통해 로그인한 사용자가 사용할 수 있는 서비스인지 판단할 수 있게 해주는 메소드입니다.
- 인증과 접근제어는 정보처리시스템에서 중요한 기능입니다. 그래서 프레임웍은 인증과 접근제어 기능을 횡단관점에서 제공하고 유연하게 제어할 수 있게 해줍니다. 우리는 Box.getSessionB() 메소드를 통해 횡단관점에서 인증정보를 제공하고 FW_CONTROLLER 테이블을 사용 유연하게 접근제어를 설정할 수 있습니다.


# Com003.java
```java

	/**
	 * 
	 * [8]
	 * 
	 * 로그인 후 화면
	 * 
	 * @return
	 * @throws Exception
	 */
	public String com00320() throws Exception {

		Box box = Box.getThread();
		boolean is_mng00110 = MasterController.checkUrlAuth("mng00110");
		box.put("is_mng00110", is_mng00110);

		return "com00320";
	}
```
``` jsp
<%@page import="com.code5.fw.data.SessionB"%>
<%@page import="com.code5.fw.web.Box"%>
<%@ page contentType="text/html; charset=UTF-8"%>
<%
	Box box = Box.getThread();
	SessionB user = box.getSessionB();
	
	boolean is_mng00110 = box.getBoolean("is_mng00110");
%>
<html><head>
<script type="text/javascript">
</script>
<body>

로그인 후 화면
<br>
<br>ID : <%=user.getId() %>
<br>AUTH : <%=user.getAuth() %>

[9]
<br> 관리자화면 이동 가능 <%=is_mng00110 %>
<%if(is_mng00110) { %>
	<a href="/waf/mng00110">mng00110 서비스 이동</a>
<%} %>

</body>
</head></html>



```

- [8] MasterController.checkUrlAuth() 메소드를 사용 로그인 한 사용자가 관리자 기능을 사용할 수 있는지 확인합니다. 
- [9] 콘트롤러에서 가져온 접근제어 정보를 활용합니다. 접근제어기능을 프레임웍에서 제공하지 않으면 발생하는 문제는 [9] 처럼 링크가 안보이게 하는 로직은 잘 구현하지만 실제 서비스를 사용할때 권한을 체크하는 로직은 누락될 수 있다는 겁니다. MasterController.checkUrlAuth() 메소드는 화면의 제어와 실제 서비스 접근제어를 동시에 해결하는 장점이 있습니다.

실제 화면을 통해 동작 과정을 이해해 보겠습니다.

- 로그인을 합니다. idU0 는 U0 권한을 가지고 있는 사용자 입니다.
![](https://postfiles.pstatic.net/MjAyMDA3MjJfOTIg/MDAxNTk1NDA2Nzc4NDkz.Iojp38idlNuPMCk_HeuMuJ3aJsZwYRwE3TwsEg2bOrQg.R9kzqKYZ_mLX7at7sbKzeZUTlweSQ9XWc1XqQ_tFlyMg.PNG.skmpro/image.png?type=w966)


- 로그인 후 화면입니다. com00320 (com00321 처리후 com00320 으로 이동) 서비스는 인증 정보만 필요합니다.
- 프레임웍에서 제공하는 접근제어 정보를 활용해 관리자 화면으로 이동하는 링크를 제거했습니다.
![](https://postfiles.pstatic.net/MjAyMDA3MjJfNjkg/MDAxNTk1NDA2ODI2Nzg3.d_YpomxIQSCEfqUnsXimGwgenovGH96pcsROjXexuXEg.cfqe_vcnXjWiXVqKecsAncpFfXeKFZ6JInNXSbmK7cIg.PNG.skmpro/image.png?type=w966)

- 인증과 접근제어가 필요한 화면입니다. 해당 화면은 A0 권한을 가진 사용자만 접근 가능합니다.
![](https://postfiles.pstatic.net/MjAyMDA3MjJfNTYg/MDAxNTk1NDA2ODU3Mzcx.7kBkRuQPD7NtJ2wxaVfe8j_cCl0CYI_AIkyFBDWspqQg.ixBh79OrZiNtjhBo21-4GC24Sr2Gh2fyLrZXDq3RqZwg.PNG.skmpro/image.png?type=w966)


- U0 권한을 가진 사용자가 mng00110 서비스를 호출했을때 발생하는 오류입니다. 정상적으로 접근제어가 이루어져 있습니다.
![](https://postfiles.pstatic.net/MjAyMDA3MjJfMTA3/MDAxNTk1NDA2ODk0MDUw.BsEa8uNfEaf9JV51tK_ObykZyQkqVz_WVHfa_jIkYYYg.xHF_jz9M1ritR4bh_oEcwWpoW9iN0UrpaknNoU670_sg.PNG.skmpro/image.png?type=w966)
