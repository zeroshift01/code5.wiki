개발을 할때 가장 많이 보게 되는 화면입니다.

![](https://postfiles.pstatic.net/MjAyMDA3MjJfMjY1/MDAxNTk1NDIwMjU4NjAz.wRlHy73eDHNsLTLkXZkZNUKG6I_lIJWVAT7Hu0d3mR4g.iFjnabi-ZEndEi-SvtzTEP1BWy3zigYrPETfRh9zNXIg.PNG.skmpro/image.png?type=w966)


그런데 stack trace 는 개발자만 필요한 정보입니다. 개발자가 아닌 사용자에게 보여줄때 여러가지 문제가 있습니다.

1. 내가 이용할 서비스가 아직 개발중이고 오류가 많은 서비스로 보일 수 있습니다.
3. 에러정보로 공격에 필요한 정보를 얻을 수 있습니다. stack trace 를 통해 tomcat 을 사용하고 있고 com.code5.fw 패키지를 사용하는 프로그램임을 알 수 있습니다. tomcat 서버와 com.code5 프레임워크 취약점을 노려 서비스를 공격할 수 있습니다.

오류

# SessionException.java
```java
package com.code5.fw.exception;

/**
 * 
 * @author seuk
 *
 */
public class SessionException extends Exception {

	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;

}
```
- 로그인을 안한 사용자가 서비스를 호출했을때 발생시킬 Exception 입니다. 프로그램 수행중 예외 발생시 SessionException 일 경우 로그인 화면으로 이동하기 위해 만들었습니다.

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
import com.code5.fw.exception.SessionException;

/**
 * @author seuk
 *
 */
public class MasterController extends HttpServlet {

	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;

	/**
	 * [1]
	 */
	@Override
	protected void service(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {

		String JSP = null;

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
			JSP = view.s("JSP");

			TransactionContext.getThread().commit();

		} catch (SessionException ex) {

			// [2]
			JSP = "/WEB-INF/classes/com/code5/biz/com003/jsp/com00330.jsp";

		} catch (Exception exception) {

			TransactionContext.getThread().rollback();

			// [3]
			request.setAttribute("exception", exception);
			JSP = "/WEB-INF/classes/com/code5/fw/jsp/error500.jsp";

		} finally {

			// [4]
			RequestDispatcher dispatcher = request.getRequestDispatcher(JSP);
			dispatcher.forward(request, response);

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

		boolean checkUrlAuth = checkUrlAuth(controller);
		if (!checkUrlAuth) {
			// [5]
			throw new Exception("사용할 수 없는 서비스 입니다.");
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

		if (!"Y".equals(SESSION_CHECK_YN)) {
			return true;
		}

		Box box = Box.getThread();
		SessionB user = box.getSessionB();
		if (user == null) {
			// [6]
			throw new SessionException();
		}

		String AUTH = controller.s("AUTH");

		if ("".equals(AUTH)) {
			return true;
		}

		if (AUTH.indexOf(user.getAuth()) >= 0) {
			return true;
		}

		return false;

	}

	/**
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
- [1] 모든 예외는 MasterController.service() 에서 처리합니다. Box 를 생성하고 Transaction 을 확보하고 컨트롤러를 선택하고 실행하는 모든 과정에서 발생한 예외를 하나의 메소드에서 처리합니다. 개발자는 Exception 처리를 위한 코드를 만들지 않아도 됩니다. 우리가 만드는 프레임웍에서 자동으로 처리해줍니다.
- [2] SessionException 은 인증이 안된 사용자가 서비스를 접속할 때 발생하는 Exception 입니다. 로그인 창으로 이동할 수 있도록 JSP 를 지정합니다.
- [3] 예외가 발생하면 Transaction 은 rollback 합니다. 그리고 예외가 발생한 정보를 처리할 jsp 를 지정합니다.
- [3] APM(WAS 상태모니터링 툴) 을 사용하다 보면 비즈니스 로직에서 발생시킨 Exception 확인됩니다. 문제는 자주 발생되는 비즈니스 로직의 Exception 때문에 서버 자체의 오류 확인이 어려워지는 경우가 있습니다. 비즈니스 로직에서 발생시킨 Exception 은 프레임워크 영역에서 마무리 해야 합니다. catch (Exception exception) 문은 모든 Exception 을 WAS 가 아닌 프레임워크에서 처리하게 해줍니다.
- [4] Exception 이 발생하건 정상 처리되건 RequestDispatcher.forward() 메소드는 수행됩니다. 
- [5] 접근제어가 실패된 경우입니다. Exception 을 던져 프레임워크에서 알아서 처리하도록 합니다.
- [6] 인증을 안한 사용자가 접속했을때 발생시키는 Exception 입니다. 특정 Exception 을 발생시키고 MasterController 에서 특정 Exception 에 대한 처리흐름이 필요할때 SessionException 경우처럼 Exception 클래스를 만들어 사용하면 됩니다.

# error500.jsp
```jsp
<%@page import="java.io.PrintWriter"%>
<%@ page contentType="text/html; charset=UTF-8"%>
<%
	Exception exception = (Exception) request.getAttribute("exception");

	
	String message = "알수 없는 오류가 발생했습니다.";
	
	if (exception != null) {
		message = exception.getMessage();
	}
%>
[1]
아래는 사용자에게 보이는 정보입니다.
<br>[<%=message %>]

[2]
<pre>
아래는 개발자에게만 보이는 정보입니다.

<%
	if (exception != null) {
		// [3]
		exception.printStackTrace(new PrintWriter(out));	
	}
%>

</pre>
```
- 에러가 발생했을때 사용자에게 보여주는 화면입니다.
- [1] 모든 사용자에게 보여줍니다. 에러의 메세지만 출력합니다.
- [2] 개발자를 위한 에러 메세지 입니다. 에러가 발생한 위치와 관련된 코드를 담고 있는 stackTrace 를 보여줍니다.
- [3] MasterController.service() 에서 넘겨준 Exception 의 stackTrace 를 출력합니다.


![](https://postfiles.pstatic.net/MjAyMDA3MjJfNTEg/MDAxNTk1NDIyNTIzMTk3.txQ6k4q_UqI8j5U-2syfO1Xnr82-z5sONmf-LQTMViwg.adXUkhUJ5stVFIaWbtr6YQjzsGDDP-vLsuzdpgAnId4g.PNG.skmpro/image.png?type=w966)

![](https://postfiles.pstatic.net/MjAyMDA3MjJfNTEg/MDAxNTk1NDIyNTIzMTk3.txQ6k4q_UqI8j5U-2syfO1Xnr82-z5sONmf-LQTMViwg.adXUkhUJ5stVFIaWbtr6YQjzsGDDP-vLsuzdpgAnId4g.PNG.skmpro/image.png?type=w966)

![](https://postfiles.pstatic.net/MjAyMDA3MjJfNzgg/MDAxNTk1NDIyNTUyNzU3.ijhTCtXJvE1u7PoWQyqiSR_qV9VgRl83QqdIaF_kDWUg.q-uwpClEGLjq7xhpbB_22FgIXiTmGyjkL_I-oWYr0yYg.PNG.skmpro/image.png?type=w966)

![](https://postfiles.pstatic.net/MjAyMDA3MjJfMjAg/MDAxNTk1NDIyNTc4MDQy.cMHnplLc0-bcmMS5MlUCURopTr_qyfy3i3xLNslDohYg.9EJ716nJ2X_hj2a4Aefk9DUvuHUdt0cnzVWNJPJ_xGgg.PNG.skmpro/image.png?type=w966)


# web.xml
```xml
<?xml version="1.0" encoding="UTF-8"?>

<web-app>

	<servlet>
		<servlet-name>waf</servlet-name>
		<servlet-class>com.code5.fw.web.MasterController
		</servlet-class>
	</servlet>

	<servlet-mapping>
		<servlet-name>waf</servlet-name>
		<url-pattern>/waf/*</url-pattern>
	</servlet-mapping>


	<error-page>
		<error-code>500</error-code>
		<location>/WEB-INF/classes/com/code5/fw/jsp/error500.jsp</location>
	</error-page>
	
	<error-page>
		<error-code>400</error-code>
		<location>/WEB-INF/classes/com/code5/fw/jsp/error500.jsp</location>
	</error-page>
	
	<error-page>
		<error-code>404</error-code>
		<location>/WEB-INF/classes/com/code5/fw/jsp/error500.jsp</location>
	</error-page>


</web-app>
```
- 프레임워크에서 모든 예외처리를 할 수 없습니다. 서버에 없는 자원을 호출하거나 MasterController 를 사용하지 않고 jsp 를 직접 호출하는 경우도 있습니다. 그런 경우는 서블릿에서 읽어들이는 web.xml 구성중 에러페이지를 아까 만든 에러 페이지로 지정하면 됩니다.
- 잘못된 자원의 호출이나 jsp 오류 발생시 error500.jsp 를 통해 사용자에게 에러 화면을 보여줘 의도하지 않은 서버의 민감정보 조회를 차단하게 합니다.


- DAY11 마무리
프레임웍의 기능 중 하나인 오류 처리를 구현했습니다. 오류처리는 복잡하지 않아야 하고 처리되는 과정은 명확해야 합니다. 그리고 개발자에게 유용한 정보를 보여줘 빨리 오류를 수정할 수 있게 해야 합니다. 또한 사용자에 맞는 필요한 정보만 보여줘 불필요한 정보 유출도 방지해야 합니다.