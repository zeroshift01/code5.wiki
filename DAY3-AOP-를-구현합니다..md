![](http://www.jidum.com/upload/ckeditor/2016/08/2016080514374088.png)
AOP(관점지향프로그래밍)은 트렌젝션, 인증, 로그등 반복되는 코드를 신경쓰지 않아도 사용할 수 있도록 하는 프로그램 기법입니다. 그중 스프링 프레임워크에서 구현된 AOP 를 많이 사용합니다. AOP 를 잘 사용하다가 개념이 궁금해 내용을 검색으로 내용을 확인하지만 횡단관심, 어노테이션, 역전제어등의 단어로 어렵게 느껴 이해하는걸 포기합니다.

사실 AOP 는 쉬운 개념입니다. String 객체의 기능을 모은 Util 클래스도 AOP 관점에서 훌륭한 코드이고 비즈니스 로직이 반복되는 핵심 로직을 메소드로 재사용 할 수 있게 구성한 것도 AOP 가 적용된 코드입니다.

문제는 AOP 가 적용된 모듈을 사용할수 있게 만드는 코드가 어렵습니다. 공통되는 기능을 메소드 또는 객체로 구현했는데 이 기능을 사용하려면 공통 기능을 전역 객체로 사용하거나 공통기능이 있는 객체를 다른 객체에 파라메터로 전달해야 합니다. 공통기능을 잘 뽑아서 구현했는데 이를 사용하는 코드가 복잡해지는 문제가 있습니다.

따라서 AOP 를 사용하기 쉽도록 Aspect, Target, JointPoint 등의 개념을 정의했고 이를 어노테이션으로 구성하다 보니 AOP 가 어렵게 보여지는 겁니다.

그래서 이번 DAY3 은 AOP 를 이해하기 어렵게 만드는 어노테이션 없이  DAY2 에서 추상화한 Box 를 AOP 개념으로 리펙토링 해보겠습니다.

![](https://postfiles.pstatic.net/MjAyMDA3MTNfMjM1/MDAxNTk0NjA3NDg0MzMy.fM_owDff3aUClGy835wIfFh-yq9nAaEnzUiXiQe08mgg.5PDVRhEjWrfo6miNTWuHmXnzH7R7juJlmURPHMkWvEgg.PNG.skmpro/image.png?type=w966)

어노테이션 없이 AOP 를 구현하기 전에 멀티쓰레드 환경의 전역 객체/변수 문제를 생각해 보겠습니다.

WAS 는 여러개의 서비스 요청을 하나씩 처리하지 않고 멀티쓰레드를 동시에 처리해 성능을 향상시킵니다. 성능 향상을 위한 멀티쓰레드는 동시성 문제발생합니다. 전역 객체/변수로 공유되는 데이터는 무결성/일관성이 위배될 가능성이 있습니다. 쉽게 이야기해 전역 객체/변수를 사용한 비즈니스 로직의 결과는 이상할 수 있다는 의미입니다.

그래서 웹프로그래밍을 할때 가능한 전역 객체/변수를 사용하면 안되고 AOP 를 구현하기 위해 공통 기능이 제공되는 객체를 전역객체로 설정해서도 안됩니다. 

# Box.java
```java
package com.code5.fw.web;

import java.io.Serializable;

/**
 * @author seuk
 *
 */
public abstract class Box implements Serializable {

	/**
	 * [1]
	 */
	private static ThreadLocal<Box> TL = new ThreadLocal<Box>();

	/**
	 * @param box
	 * 
	 *            [2]
	 */
	public static Box getThread() {

		Box box = TL.get();

		// [3]

		if (box != null) {
			return box;
		}
		box = new BoxLocal();
		setThread(box);
		return box;
	}

	/**
	 * @param box
	 */
	static void setThread(Box box) {
		TL.set(box);
	}

	/**
	 * 
	 */
	static void removeThread() {
		TL.remove();
	}
```
- [1] AOP 구현을 위해 ThreadLocal 를 사용합니다. ThreadLocal 는 어노테이션 없이, 전역 객체 없이 AOP 를 구현하는데 필요한 컬렉션 객체입니다.
- [2] ThreadLocal 은 공통기능이 제공되는 객체를 기존 코드의 큰 변경 없이 어떤 형태이던 사용할 수 있게 해줍니다. 또한 하나의 쓰레드에서 안전하게 객체의 상태값을 변경할 수 있게 해줘 수행된 비즈니스 로직의 결과는 항상 일정합니다.


# MasterController.java
```java
package com.code5.fw.web;

import java.io.IOException;

import javax.servlet.RequestDispatcher;
import javax.servlet.ServletException;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.code5.biz.board.web.BoardC;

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

		// [3]
		try {

			Box box = new BoxHttp(request);
			// [1]
			Box.setThread(box);

			BoardC boardC = new BoardC();
			String jsp = boardC.welcome();

			RequestDispatcher dispatcher = request.getRequestDispatcher(jsp);
			dispatcher.forward(request, response);

		} catch (Exception ex) {

			throw new ServletException(ex);

		} finally {

			// [2]
			Box.removeThread();
		}

	}

}
```
- 공통기능을 제공하는 Box 클래스를 AOP 개념을 적용했으니 이를 사용할 수 있게 구성하겠습니다.
- [1] 생성된 Box 객체를 ThreadLocal 에 추가합니다. ThreadLocal 에 추가된 객체는 쓰레드아이디를 키로 가지고 있어 하나의 쓰레드가 수행하는 동안 똑같은 Box 객체를 사용할 수 있습니다.
- [2] 쓰레드가 종료되는 시점에 ThreadLocal 에 있는 Box 를 제거합니다. 제거한다는 의미는 Box 객체가 생성되고 Box 객체에서 사용한 메모리를 WAS 에서 사용할 수 있게 설정한다는 뜻입니다.
- [3] try-catch-finally 를 사용했습니다. 비즈니스 로직 또는 service 메소드에서 예외 발생하더라도 Box.removeThread 를 호출하도록 구성했습니다.
- MasterController 는 쓰레드의 시작과 끝을 알수 있는 service 메소드를 가지고 있습니다. 공통기능이 있는 객체의 생성과 제거를 구현할 수 있는 최적의 메소드로 트렌젝션, 인증 등의 공통기능이 있는 객체의 생성과 제거 코드가 들어갈 예정입니다.

# BoardC.java
```java
package com.code5.biz.board.web;

import com.code5.fw.web.Box;

/**
 * @author seuk
 *
 */
public class BoardC {

	/**
	 * @param box
	 * @return
	 * 
	 *         [1]
	 */
	public String welcome() {

		Box box = Box.getThread();

		String name = box.getString("name");

		String ret = "welcome:" + name;

		box.put("ret", ret);

		return "/biz/board/welcome.jsp";
	}

}
```

# welcome.jsp
```jsp
<%@page import="com.code5.fw.web.Box"%>
<%@ page contentType="text/html; charset=UTF-8"%>
<%

	// [2]
	Box box = Box.getThread();

	String ret = (String) request.getAttribute("ret");

	out.println(ret);
%>
```
- 공통기능이 있는 Box 를 ThreadLoacal 을 이용 AOP 형태로 발전 시켰습니다.
- [1] 파라메터 없이 welcome 메소드에서 Box 객체를 가져올 수 있습니다.
- [2] jsp 도 똑같은 형태로 Box 객체를 가져와 사용할 수 있습니다.


# BoardC_test.java
```java
package com.code5.biz.board.web;

import com.code5.fw.web.Box;

/**
 * @author seuk
 *
 */
public class BoardC_test {

	/**
	 * @param args
	 */
	public static void main(String[] args) {

		// [1]
		Box box = Box.getThread();

		box.put("name", "hello world!");

		BoardC boardC = new BoardC();
		boardC.welcome();

	}

}

```

# Box.getThread()
```java
	/**
	 * @param box
	 * 
	 *            [2]
	 */
	public static Box getThread() {

		Box box = TL.get();

		// [3]

		if (box != null) {
			return box;
		}
		box = new BoxLocal();
		setThread(box);
		return box;
	}
```
- BoardC_test 는 WAS 가 없어도 비즈니스 로직인 BoardC.welcome 메소드를 실행 할 수 있는 테스트 코드입니다.
- [1] MasterController 하고는 다르게 setThread, removeThread 가 없습니다. BoardC_test 는 단일 쓰레드로 수행되고 BoxHttp 가 아닌 BoxLocal 을 사용합니다.
- [2] 단일 쓰레드, BoxLocal 필요한 경우도 getThread 에서 해결할 수 있도록 구성했습니다. 이런 노력은 AOP 를 이용한 공통기능 사용을 쉽게 해줍니다.

# DAY3 마무리
AOP 는 프레임워크를 쉽게 사용할 수 있는 동기를 제공해 줍니다. 개발자는 인증, 트렌젝션, 로그 등의 기능을 신경쓰지 않고 비즈니스 로직에만 집중할 수 있게 해줍니다. 그리고 비즈니스 로직에 집중할 수 있도록 전역 객체, 파라메터를 사용하지 않는 ThreadLocal 을 통해 공통기능을 제공합니다. 스프링에서 구현된 AOP 내부를 보면 Threadlocal 이 있습니다. ThreadLocal 은 AOP 의 핵심 클래스이고 멀티쓰레드 환경에서 안전한 전역 객체(의미상 전역 객체)를 제공하는 핵심 클래스입니다.
DAY3 에서 사용자가 전달한 데이터를 담고 비지스 로직의 처리결과를 담는 횡단관점의 저장소인 Box 를 AOP 개념으로 리펙토링 했고 리펙토링의 중심에는 ThreadLocal 이 있었습니다. AOP 개념은 절대로 어려운게 아니니 과감하게 반복되는 코드가 있으면 AOP 개념을 적용해보세요.