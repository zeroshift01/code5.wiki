비즈니스 로직을 구현하고 테스트 하다보면 자주 접하는 화면입니다.

![](https://postfiles.pstatic.net/MjAyMDA3MjFfMTg0/MDAxNTk1MzM0MDU1MDQz.zlbFoDkSqoj4XPpXh-5iJTVk7MQtnd0W_4JeZ_2tgoEg.o7amQ3_3vUrSpWxQCeeO1T8rnkM-xPbqNBacrCBGLqMg.PNG.skmpro/image.png?type=w966)

우리가 만드는 프레임워크은 오류가 발생시 단순하게 Exception 발생시켰습니다. java 에서 Exception 처리는 간단합니다. Exception 이 발생한 위치와 관련된 클래스, 메소드 정보를 


오류는 2가지가 있습니다. 개발자가 만든 로직
오류가 발생하면 발생한 이후 코드는 실행되지 않도록 종료하거나 Exception 을 발생시키

java 는 바로 Exception 정보를 보여주는 화면입니다. Exception 은 java 코드가 실행
오류화면은 개발자가 쉽게 오류에 대한 정보를 쉽게 확인할 수 있도록 발생한 시점과 관련된 클래스, 메소드 정보를 표현합니다. 이런 정보를 stack trace 라고 하고 WAS 는 오류가 발생하면 기본으로 stack trace 정보를 출력하게 되어 있습니다.

그런데 stack trace 는 개발자만 필요한 정보입니다. 개발자가 아닌 사용자에게 보여줄때 여러가지 문제가 있습니다.

1. 내가 이용할 서비스가 아직 개발중이고 오류가 많은 서비스로 보일 수 있습니다.
3. 에러정보로 공격에 필요한 정보를 얻을 수 있습니다. stack trace 를 통해 tomcat 을 사용하고 있고 com.code5.fw 패키지를 사용하는 프로그램임을 알 수 있습니다. tomcat 서버와 com.code5 프레임워크 취약점을 노려 서비스를 공격할 수 있습니다.

오류



# Mng001.java
```java

	/**
	 * 
	 * [1]
	 * 
	 * @param box
	 * @return
	 */
	public String mng00110() throws Exception {
		
		Box box = Box.getThread();

		if ("".equals(box.s("KEY"))) {
			return "mng00110";
		}

		Mng001D dao = new Mng001D();
		Box thisBox = dao.mng00110();

		box.put("thisBox", thisBox);

		return "mng00110";
	}
```
# MasterController.java
```java

	@Override
	protected void service(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {

		// [2]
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

			// [3]
		} catch (Exception ex) {

			TransactionContext.getThread().rollback();
			throw new ServletException(ex);

			// [4]
		} finally {
			TransactionContext.removeThread();
			Box.removeThread();
		}

	}
```
- 
- 메소드에 try-catch 코드를 쓰거나 메소드를 호출한 곳에서 처리하도록 Exception 을 전달하는 코드를 써야 합니다.

1. RunTimeException (UnChecked Excption)

# BizException.java
```
package com.code5.fw.exception;

import java.io.PrintWriter;
import java.io.StringWriter;

/**
 * 
 * [1]
 * 
 * @author seuk
 */
public class BizException extends Exception {

	/**
	 * 
	 */
	private Exception exception = null;

	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;

	/**
	 * @param exception
	 */
	public BizException(Exception exception) {
		this.exception = exception;
	}

	/**
	 * 
	 * [2]
	 * 
	 * @return
	 */
	public String printError() {
		PrintWriter pw = new PrintWriter(new StringWriter());
		try {
			this.exception.printStackTrace(pw);
		} catch (Exception ex) {
			ex.printStackTrace();
		} finally {
			pw.close();
		}
		return pw.toString();
	}
}
```
# SessionException.java
```java
package com.code5.fw.exception;

/**
 * [3]
 * @author seuk
 */
public class SessionException extends Exception {

	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;

}
```
- [1] BizException 은 콘트롤러에서 비즈니스 로직을 수행중 발생하는 Exception 을 처리하는 클래스 입니다. 콘트롤러에서 발생시킨 Exception 객체를 멤버 객체로 가지고 있습니다.
- [2] 콘트롤러에서 발생시킨 Exception 의 printStackTrace() 정보를 String 문자로 출력하는 메소드 입니다. 해당 메소드를 실행하면 어디에서 어떤 기능을 수행하다 오류가 발생했는지 확인 가능합니다.
- [3] SessionException 은 로그인 하지 않은 사람이 서비스를 호출 했을때 발생하는 오류에 사용됩니다.
- Exception 종류는 