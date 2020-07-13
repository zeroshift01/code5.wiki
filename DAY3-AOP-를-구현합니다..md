![](http://www.jidum.com/upload/ckeditor/2016/08/2016080514374088.png)
AOP(관점지향프로그래밍)은 트렌젝션, 인증, 로그등 반복되는 코드를 신경쓰지 않아도 사용할 수 있도록 하는 프로그램 기법입니다. 그중 스프링 프레임워크에서 구현된 AOP 를 많이 사용합니다. AOP 를 잘 사용하다가 개념이 궁금해 내용을 검색으로 내용을 확인하지만 어노테이션, 역전제어 새로운 개념이 있어 금방 포기합니다.

사실 AOP 는 쉽게 구현할 수 있습니다. String 객체의 기능을 모은 Util 클래스도 AOP 가 적용된 코드이고 비즈니스 로직이 반복되는 핵심 로직을 메소드로 재사용 할 수 있게 구성한 것도 AOP 가 적용된 코드입니다.

문제는 AOP 가 적용된 모듈을 사용하는 코드가 어렵습니다. 공통되는 기능을 메소드 또는 객체로 구현했는데 이 기능을 사용하려면 공통 기능을 전역 객체로 사용하거나 공통기능이 있는 객체를 다른 객체에 파라메터로 전달해야 합니다. 공통기능을 잘 뽑아서 구현했는데 이를 사용하는 코드가 복잡해지는 문제가 있습니다.

따라서 Aspect, Target, JointPoint 등의 개념이 적용된 어노테이션 개념이 생겼고 어노테이션을 이용 복잡한 코드 없이 쉽게 AOP 가 적용된 모듈을 사용할 수 있게 되었습니다. 어노테이션은 코드의 개념을 확장시킬 수 있지만 새로운 어노테이션을 만드는건 어렵습

이번 DAY3 은 사용은 쉽지만 구현이 어려운 어노테이션 없이  DAY2 에서 추상화한 Box 에 AOP 개념을 적용해 보겠습니다.

![](https://postfiles.pstatic.net/MjAyMDA3MTNfMjM1/MDAxNTk0NjA3NDg0MzMy.fM_owDff3aUClGy835wIfFh-yq9nAaEnzUiXiQe08mgg.5PDVRhEjWrfo6miNTWuHmXnzH7R7juJlmURPHMkWvEgg.PNG.skmpro/image.png?type=w966)

어려운 어노테이션을 사용하지 않기로 했지만 또 다른 문제를 확인해 보겠습니다.

WAS 는 여러개의 서비스 요청을 하나씩 처리하지 않고 멀티쓰레드를 동시에 처리해 성능을 향상시킵니다.

성능 향상을 위한 멀티쓰레드는 동시성 문제가 있습니다. 쓰레드간 공유되는 객체/변수는 무결성/일관성이 위배될 가능성이 있기 때문에
 웹프로그래밍을 할때 가능한 전역객체/변수를 사용하지 말라고 합니다. 전역 객체/변수는 동시성 문제가 있고 멀티쓰레드 환경에서 실행되는 웹 프로그래밍에서 전역 객체/변수를 사용한 비즈니스 로직의 결과는 이상할 수 있습니다.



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

- 


사용 성능을 위해 사용한  멀티쓰레드는 일관성,무결성이 위배되는 동시성 문제가 발생할 수 있습니다.

- 웹프로그래밍에서는 전역객체/변수를 사용하지 말라고 합니다. 전역 객체/변수는 동시성 문제가 있고 멀티쓰레드 환경에서 실행되는 웹 프로그래밍에서 전역 객체/변수를 사용한 비즈니스 로직의 결과는 이상할 수 있습니다.
- 동시성 문제는 보통 전역 객체/변수를 사용할때 발생합니다. 그렇게 때문에 웹프로그램은 전역 객체/변수를 사용을 금지하고 있습니다.
- AOP 가 적용된 모듈은 파라메터 없이 제공됩니다.

- DAY2 에서 Box 로 HttpServletRequest 추상화를 했습니다. 하지만 Box 를 비즈니스 로직에 파라메터로 전달해야 하는 불편함은 그대로인 것처럼 전역 객체가 금지된 웹프로그램은 코드가 불편하고 불편한 만큼 코드가 복잡해 집니다.
- AOP 구현의 핵심은 로그, 트렌젝션, 인증정보등 횡단관점의 기능을 종단관점의 비즈니스 로직에 코드 수정 없이 제공할 방법을 찾는 것입니다. AOP 가 적용된 코드가 어떤 형태이던지 기존 코드의 틀은 변경하지 않고 AOP 모듈을 가져와 사용해야 합니다.
- 그래서 AOP 구현을 위해 ThreadLocal 를 사용합니다. ThreadLocal 쓰레드가 실행되는 동안 필요한 전역 객체를 안전하게 제공하는 클래스입니다.
- [1] ThreadLocal 을 사용하기 위해 static 으로 객체를 생성햇습니다. static 은 객체가 한번만 생성되고 재사용 된다는 의미입니다. 전역 객체/변수를 생성할때 사용하는데 멀티스레드의 공유를 위해 ThreadLocal 를 전역 객체로 선언합니다.
- [2] AOP 를 위한 메소드입니다. getThread 는 static 메소드 입니다. AOP 가 필요한 코드가 어떤 형태이던지 getThread 메소드를 사용할 수 있습니다. ThreadLocal 저장된 Box 객체를 getThread 꺼내와 사용할 수 있게 해줍니다.

- 멀티쓰레드 문제점은 동시성 문제입니다. 어려운 개념이기는 한데 전역객체는

멀티쓰레드로 처 처리합니다. 동시사용자의 요청을 프로세스가 가지고 있는 쓰레드그룹중 하나에 할당하고 쓰레드를 통해 실행합니다.
- ThreadLocal 는 전역객체의 문제점인 동시성문제를 해결해줍니다.
- ThreadLocal 관리를 위해 ThreadLocal 을 static 으로 생성하고 setThread, removeThread 그리고 getThread 를 구현합니다. 
- 정보은닉을 위해 setThread, removeThread 는 디폴트접근설정을 했습니다.


# MasterController.java
```java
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
	 * @return
	 */
	private String execSubController() throws Exception {

		MasterControllerD dao = new MasterControllerD();
		String[] str = dao.getSubController();
		String className = str[0];
		String methodName = str[1];

		@SuppressWarnings("rawtypes")
		Class newClass = Class.forName(className);

		@SuppressWarnings({ "rawtypes", "unchecked" })
		Constructor constructor = newClass.getConstructor();
		Object instance = constructor.newInstance();

		Method method = instance.getClass().getDeclaredMethod(methodName);
		return (String) method.invoke(instance);
	}

	@Override
	protected void service(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {

		Box box = new BoxHttp(request);
		Box.setThread(box);

		try {

			String pathInfo = request.getPathInfo().substring(1);

			box.put("pathInfo", pathInfo);

			String jsp = execSubController();

			RequestDispatcher dispatcher = request.getRequestDispatcher(jsp);
			dispatcher.forward(request, response);

		} catch (Exception ex) {
			throw new ServletException(ex);
		} finally {
			Box.removeThread();
		}

	}

}

```
- MasterController 의 형태를 리펙토링 했습니다. 먼저 execSubController 메소드를 만들어 서브콘트롤러의 실행과정을 이동시켰습니다. 그리고 DAO 역할을 하는 MasterControllerD.java 를 만들어 서브컨트롤러 정보를 가져오도록 하였습니다.
- 하드코딩으로 되어있는 서브콘트롤러 실행과정을 동적로딩 방식으로 변경했습니다. 객체지향의 가장 큰 장점인 실행시점에 객체가 결정됨을 코드로 구현했습니다.
- Box.setThread(box); 쓰레드 로컬을 사용한 AOP 구현의 핵심입니다. 생성된 Box 는 setThread 메소드를 통해 쓰레드 실행동안 공유됩니다.
- Box.removeThread(); 사용자의 요청을 처리한 쓰레드는 종료되지 않고 다른 요청을 받기위해 재사용됩니다. 따라서. service 가 종료시 removeThread 를 호출해 쓰레드의 전역객체로 저장된 Box 를 제거합니다. 또한 finally 에 위치시켜 Exception 발생하더라도 removeThread 를 실행하도록 합니다.
- SuppressWarnings 는 컴파일 시점의 경고표시를 제거하기 위해 사용했습니다. 코드는 오류가 없어야 하고 경고표시도 제거해야 합니다.

# BoardC.java
```java
/**
 * @author seuk
 *
 */
public class BoardC {

	/**
	 * @param request
	 * @return
	 */
	public String listContents() {

		// http://localhost:11118/waf/listContents?pageNo=2

		BoardC.checkPageNo();

		Box box = Box.getThread();

		String pageNo = box.s("pageNo");

		BoardD dao = new BoardD();
		List<Map<String, String>> listContents = dao.listContents(pageNo);
		box.put("listContents", listContents);

		return "/biz/board/listContents.jsp";
	}

	/**
	 * 
	 */
	private static void checkPageNo() {

		Box box = Box.getThread();
		String pageNo = box.s("pageNo");
		if ("".equals(pageNo)) {
			throw new RuntimeException();
		}

	}
```
- 파라메터로 Box 를 받지 않아도 사용자가 전송한 데이터를 필요할때 꺼내 쓸 수 있습니다.
- BoardC.checkPageNo와 같은 static 메소드에서도 같은 쓰레드의 흐름안에 있기 때문에 파라메터를 받지 않아도 동일하게 사용 가능합니다.
- AOP 는 종단관점의 객체를 필요할때 가져오는 기능을 제공합니다. 
- 스프링등 어노테이션을 사용하는 프레임워크와 동작은 유사합니다.

# BoardC_test
```java
/**
 * @author seuk
 *
 */
public class BoardC_test {

	/**
	 * @param args
	 */
	public static void main(String[] args) {

		Box box = new BoxLocal();
		Box.setThread(box);

		BoardC boardC = new BoardC();

		box.put("pageNo", "1");

		boardC.listContents(box);

	}
```
- 쓰레드 로컬을 사용한 AOP 를 구현했으니 테스트 코드를 수정하겠습니다.
- 그런데 문제가 생겼습니다. Box.setThreadLocal 는 디폴트접근자로 com.code5.fw.web 패키지와 다른 com.code5.biz.board.web 에서는 사용할 수 없습니다.
- 쓰레드로컬을 이용할때 주의할 점은 쓰레드로컬에 전역객체를 저장할때와 저장한 전역객체를 제거하는 부분을 알고 있어야 한다는 점입니다.
- setThread, removeThread 가 public 으로 선언되면 다른 코드에 사용될 수 있고 호출되면 의도했던 AOP 기능에 문제가 생길 수 있습니다.
#
```java
/**
 * @author seuk
 *
 */
public abstract class Box implements Serializable {

	/**
	 * @param box
	 */
	public static Box getThread() {
		Box box = TL.get();
		if (box != null) {
			return box;
		}
		box = new BoxLocal();
		setThread(box);
		return box;
	}

```
- Box.getThread 를 수정합니다. WAS 처럼 멀티스레드환경은 진입과 종료시점을 명확하게 알 수 있는 service 같은 메소드가 있지만 BoardC_test 같은 단일쓰레드 환경의 프로그램은 종료시점을 시작과 종료시점을 신경쓰지 않아도 됩니다.
- 따라서 단일 쓰레드일 경우 getThread 만 사용해도 되도록 코드를 구성합니다.

# BoardC_test 
```java
/**
 * @author seuk
 *
 */
public class BoardC_test {

	/**
	 * @param args
	 */
	public static void main(String[] args) {

		Box box = Box.getThread();
		box.put("pageNo", "1");

		BoardC boardC = new BoardC();
		boardC.listContents();

	}

}
```
- 개션된 테스트 코드입니다. 테스트 코드와 같은 단일 쓰레드일 경우 쓰레드로컬에 전역객체를 저장하는 걸 신경쓰지 않아도 Box 를 필요할때 사용할 수 있습니다.