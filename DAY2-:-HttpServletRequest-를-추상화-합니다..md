![](https://cdn.pixabay.com/photo/2016/07/08/15/57/mondrian-1504681_960_720.png)

추상화 그림을 보면 복잡하지 않게 내가 강조하고 싶은 부분을 선, 면, 점을 사용 단순하게 표현합니다. SW에서 추상화도 같은 의미입니다. 복잡하고 사용하기 어려운 모듈을 그대로 제공하지 않고 쉽게 사용할 수 있도록 포장 표현합니다. 추상화가 잘된 모듈은 그 모듈의 내부 흐름을 이해하지 않아도 쉽게 다른 모듈에 사용할 수 있는데 쉽게 추상화가 잘 된 모듈은 높은 재사용성을 가지고 있다고 이야기 할 수 있습니다.

객체지향언어는 추상화를 위해 캡슐화와 정보은닉을 제공합니다. 캡슐화로 구현에 필요한 데이터와 메소드를 하나의 모듈에 모으고 정보은닉으로 필요한 기능만 사용자에게 강조할 수 있습니다. 추상화 그림을 사람이 쉽게 이해하는 것처럼 추상화로 구성된 모듈은 쉽게 이해하고 사용될 수 있습니다.

# BoardC_test.java
```java
package com.code5.biz.board.web;

import javax.servlet.http.HttpServletRequest;

/**
 * @author BoardC_test
 *
 */
public class BoardC_test {

	/**
	 * @param args
	 */
	public static void main(String[] args) {

		BoardC boardC = new BoardC();

		// [1]
		HttpServletRequest request = null;

		// [2]
		request.setParameter("name", "hello world!");

		// [3]
		request.setAttribute("name", "hello world!");

		boardC.welcome(request);

	}

}
```
- 모든일이 그렇지만 개발을 하기 우해 반복되는 행동을 많이 합니다. DAY1 에서 만든 비즈니스 로직이 구현된 BoardC.welcome 메소드를 완성하기 위해서 반복되는 행동을 합니다. 코드를 수정하고 브라우져를 열어 WAS 에 서비스를 요청하고 디버그하고 다시 코드를 수정하는 행동을 반복합니다.
- 반복을 자동화 할 수 있는건 SW 를 개발하는 개발자의 장점입니다. 그 장점을 살려 아직 구현중인 BoardC.welcome 를 테스트 할 수 있는 코드를 먼저 만들겠습니다. 테스트코드를 먼저 만드는 방법은 TDD 라고 이야기를 하는데 이후 TDD 에 대해서 이야기 드리겠습니다.
- 테스트 코드를 만들었는데 문제가 있습니다. 
- [1] HttpServletRequest 는 추상클래스로 추상클래스를 실체화 한 객체가 필요합니다. 문제는 테스트 코드는 WAS 환경에서 수행하지 않기 때문에 HttpServletRequest 를 실체화 한 객체를 가져올 수 없습니다.
- [2] request.setParameter 메소드가 없습니다. 사용자가 넘겨준 값을 가져오는 request.getParameter 를 제공하지만 사용자가 넘겨준 값을 설정하는 set 메소드가 없습니다. 정보은닉 관점에서 잘 구현된 경우이지만 테스트를 위한 코드에서는 사용자가 넘겨준 값을 설정할 방법이 없습니다.
- [3] request.setParameter 대안으로 request.setAttribute 를 사용합니다. 하지만 BoardC.welcome 메소드에 있는 request.getParameter 를 request.setAttribute 로 변경해야 합니다. 형변환 코드도 적용해야 하구요.

- 절반의 코드인 프레임웍을 만들었으니 이제 나머지 절반인 비즈니스로직을 구현하겠습니다. BoardC 에는 3개의 비즈니스로직이 있지만 그중 게시물의 리스트를 가져오는 메소드인 listContents 를 구현하겠습니다.
- 웹기반 업무를 구현하다 보면 반복되는 행동이 많습니다. listContents 를 구현하는 것도 비슷합니다. listContents  를 구현하고 브라우져를 열어서 listContents 를 실행하고 결과를 확인하고 수정하는걸 반복합니다.
- MVC 아키텍처 패턴의 장점은 콘트롤러와 뷰를 분리할 수 있다는 것입니다. 분리가 가능하다는 것은 뷰를 확인하기 위한 브라우져를 사용하지 않아도 컨트롤러를 개발할 수 있다는 의미입니다. 따라서 MVC 의 장점을 살려 listContents 만 실행할 수 있는 프로그램을 만들겠습니다.

#BoardC_test.java : 실행할 수 없는 테스트 코드
```java
public class BoardC_test {

	/**
	 * @param args
	 */
	public static void main(String[] args) {

		BoardC boardC = new BoardC();

		// HttpServletRequest 는 추상화 클래스로 객체로 생성이 불가능
		HttpServletRequest request = null;

		// HttpServletRequest 를 객체로 생성했다 하더라도 setParameter 메소드가 없음
		request.setParameter("pageNo", "1");

		// setParameter 대신 setAttribute 를 썻지만
		// 비즈니스를 구현한 코드에는 getParameter 를 사용한다.
		request.setAttribute("pateNo", "1");

		boardC.listContents(request);

	}

}
```
- WAS 나 브라우져 없이 실행히 가능한 프로그램인 BoardC_test 를 만들었습니다.  BoardC_test 에 있는 main 메소드를 호출 boardC.listContents 메소드를 실행할 수 있습니다. 그런데 컴파일조차 안됩니다.
- HttpServletRequest 는 추상화 클래스로 객체의 생성이 어렵습니다.
- 사용자가 입력한 값인 pageNo 를 입력할 방법이 없습니다. HttpServletRequest 에 캡슐화된 데이터를 꺼내올 수 있는 getParameter 메소드는 있지만 데이터를 입력하는 메소드가 없습니다.
- 대신 setAttribute 으로 pageNo 를 테스트 코드에 입력하고 비즈니스 로직에서 getAttribute 를 사용해 listContents 를 구현할 수 있겠지만 WAS 환경에서는 동작하지 않습니다.

# Box.java
```java
/**
 * @author seuk
 *
 */
public abstract class Box implements Serializable {

	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;

	/**
	 * @param key
	 * @param object
	 */
	public abstract void setAttribute(String key, Object object);

	/**
	 * @param key
	 * @return
	 */
	public abstract Object getAttribute(String key);

	/**
	 * @param key
	 * @param object
	 * @return
	 */
	public abstract String getParameter(String key);
}
```
- 추상화는 복잡한 대상을 이해할 수 있는 방법을 제공해줍니다. 그리고 쉽게 사용할수 있게 해줍니다. HttpServletRequest 는 복잡하지만 이 클래스를 추상화한 Box 를 만들었습니다.
- Box 는 단순합니다. 값을 설정하고 값을 가져오는 메소드 3개만 선언합니다.

# BoxHttp.java
```java
/**
 * @author seuk
 *
 */
public class BoxHttp extends Box {
	
	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;
	
	/**
	 * 
	 */
	private HttpServletRequest request = null;

	/**
	 * @param request
	 */
	public BoxHttp_step01(HttpServletRequest request) {
		request = this.request;
	}

	/**
	 * @param key
	 * @return
	 */
	public String getParameter(String key) {
		return request.getParameter(key);
	}

	/**
	 *
	 */
	public void setAttribute(String key, Object obj) {
		request.setAttribute(key, obj);
	}

	/**
	 *
	 */
	public Object getAttribute(String key) {
		return request.getAttribute(key);
	}

}
```
- 추상화 클래스인 Box 를 구현한 BoxHttp 를 만들었습니다. BoxHttp는 HttpServletRequest를 맴버객체로 가지고 있습니다. Box 에서 추상화한 기능을 구현하기 위해 HttpServletRequest 의 기능을 사용합니다.
- A 에서 B 의 기능을 사용한다는 것을 "A 는 B를 위임한다." 라고 표현합니다. BoxHttp 는 HttpServletRequest 기능을 사용하고 있고 BoxHttp 는 HttpServletRequest 를 위임합니다.

# BoxLocal.java
```java
/**
 * @author seuk
 *
 */
public class BoxLocal extends Box {

	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;

	/**
	 * 
	 */
	private HashMap<String, Object> hm = new HashMap<String, Object>();

	/**
	 * 
	 */
	public BoxLocal_step01() {

	}

	/**
	 * @param key
	 * @return
	 */
	public String getParameter(String key) {
		return (String) hm.get(key);
	}

	/**
	 *
	 */
	public void setAttribute(String key, Object obj) {
		hm.put(key, obj);
	}

	/**
	 *
	 */
	public Object getAttribute(String key) {
		return hm.get(key);
	}

}

```
- BoxHttp 는 HttpServletRequest 구현체가 필요합니다. WAS를 실행하고 브라우져에서 서비스 요청을 해야지 BoxHttp 를 사용할 수 있다는 의미입니다.
- BoxLocal 은 HttpServletRequest 기능을 대신할 HashMap 을 사용합니다. HashMap 는 컬랙션 객체로 객체를 입력하고 꺼내오는데 사용됩니다. BoxLocal 은 HashMap  기능을 사용해 Box 에서 구현하라고 설정한 3개의 메소드를 완성합니다.

#BoardC_test.java  : 실행할 수 있는 테스트 코드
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

		BoardC boardC = new BoardC();
		Box box = new BoxLocal();
		box.put("pageNo", "1");

		boardC.listContents(box);

	}

}
```
- HttpServletRequest 를 추상화한 Box 를 사용한 테스트 코드입니다. main 함수를 실핼할때 WAS 를 구동하지 않기 때문에 BoxHttp 가 아닌 BoxLocal 을 생성했습니다. 사용자가 입력한 pageNo 를 설정하고 listContents 메소드를 호출해 기능을 확인합니다.
- WAS 를 가동하지 않아도 브라우져를 열지 않아도 데이터를 입력하지 않아도 테스트는 반복해서 할 수 있습니다.

#BoardC.java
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
	public String listContents(Box box) {

		String pageNo = box.s("pageNo");

		BoardD dao = new BoardD();
		List<Map<String, String>> listContents = dao.listContents(pageNo);
		box.put("listContents", listContents);

		return "/board/listContents.jsp";
	}

}
```
- 비즈니스로직이 있는 listContents 입니다. 파라메터를 Box 로 교체했고 box.s 를 이용 pageNo를 가져왔습니다. (box.s 메소드는 이후에 설명합니다.)

#MasterController.java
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

	@Override
	protected void service(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {

		String pathInfo = request.getPathInfo().substring(1);
		String mode = request.getParameter("mode");
		String jsp = "error.jsp";

		Box box = new BoxHttp(request);

		if ("BoardC".equals(pathInfo)) {

			BoardC boardC = new BoardC();

			if ("listContents".equals(mode)) {

				jsp = boardC.listContents(box);

			} else if ("loadContent".equals(mode)) {

				// jsp = boardC.loadContent(request);

			} else if ("saveContent".equals(mode)) {

				// jsp = boardC.saveContent(request);

			}
		}

		RequestDispatcher dispatcher = request.getRequestDispatcher(jsp);
		dispatcher.forward(request, response);

	}

}
```
- BoxLocal 으로 비즈니스로직이 잘 수행된것을 확인했으니 WAS 환경에서도 잘 되도록 수정합니다.
- MasterController.service 메소드에서 BoxHttp 객체를 생성합니다. 생성한 객체는 Box 로 추상화 하고 서브콘트롤러에 사용할 수 있도록 전달해줍니다.
- Box 를 추상화 하고 BoxHttp, BoxLocal 를 구현 WAS 의 유무에 상관 없이 서브콘트롤러를 실행할 수 있게 되었습니다.
- 그리고 HttpServletRequest 의 복잡한 기능중 필요한것만 사용할 수 있게 프레임워크에서 관리됩니다. 개발자는 HttpServletRequest 를 신경쓰지 않고 비즈니스로직에만 집중할 수 있게 되었습니다.

# Box.java : 개션된 String 관리
```
/**
 * @author seuk
 *
 */
public abstract class Box implements Serializable {

	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;

	/**
	 * @param key
	 * @param object
	 */
	abstract void setAttribute(String key, Object object);

	/**
	 * @param key
	 * @return
	 */
	abstract Object getAttribute(String key);

	/**
	 * @param key
	 * @return
	 */
	public String getString(String key) {

		Object s = getAttribute(key);

		if (s == null) {
			return "";
		}

		if (!(s instanceof String)) {
			return "";

		}

		return (String) s;
	}

	/**
	 * @param key
	 * @param obj
	 */
	public void put(String key, Object obj) {
		setAttribute(key, obj);
	}

	/**
	 * @param key
	 * @return
	 */
	public Object get(String key) {
		return getAttribute(key);
	}

	/**
	 * @param key
	 * @return
	 */
	public String s(String key) {
		return getString(key);
	}
}
```
- 추상화 클래스인 Box 를 개선합니다. 개발을 하다 쓸때없이 String 의 null 을 null 로 관리할건지 아니면 빈문자열로 취급할건지에 대한 고민입니다. 사실 정답은 없습니다. null 은 컴퓨터환경에서 의미 있는 형태이고 빈문자열은 사람이 이해하는 형태의 데이터입니다. 여기서는 String 이 null 일 경우 빈 문자열로 취급하기로 합니다.
- 대부분 개발자는 컬랙션유틸에 익숙해져 있고 비즈니스 로직을 구현할때 익숙한 메소드를 사용할 수 있게 구성합니다. 따라서 put, get 메소드와 문자열을 위한 getString 메소드를 Box에 구현합니다.
- getString 은 꺼내오려는 String 값이 null 이거나 String객체가 아닐때 빈문자열을 전달합니다. Box 를 사용하는 개발자는 업무에 필요한 문자열의 null 처리 여부를 고민하지 않아도 됩니다.
- HttpServletRequest 느낌이 나는 setAttribute, getAttribute 메소드는 외부에 감추기 위해 디폴트 접근선언을 합니다. 디폴트 접근선언은 다른 패키지(디렉토리)에 있는 객체에만 접근을 허용합니다. 따라서. 비즈니스로직이 구현되어 있는 다른 패키지에서는 setAttribute, getAttribute 를 사용할 수 없습니다.

# BoxHttp.java : getAttribute 와 getParameter 를 하나로 합침
```java
/**
 *
 */
Object getAttribute(String key) {

	Object obj = request.getAttribute(key);
	if (obj != null) {
		return obj;
	}

	String s = request.getParameter(key);
	if (s != null) {
		return s;
	}

	String[] ss = request.getParameterValues(key);
	return ss;
}
```
- HttpServletRequest String 을 가져오는 메소드는 2가지가 있습니다. 브라우져에서 전달한 값을 가져오는 getParameter 와 비즈니스로직에서 설정한 값을 가져오는 getAttribute 가 있습니다. HttpServletRequest 를 가지고 프로그램을 하다보면 getParameter 와 getAttribute 값중 어느걸 사용해야 할지 햇갈리는 경우가 있습니다. 로직이 복잡해질 수록 확인이 여럽고 오류의 원인이 되기도 합니다. 
- BoxHttp.getAttribute 는 getParameter 와 getAttribute 가 동시에 있는 문제를 해결합니다. 가장 먼저 getAttribute 에 객체를 가져오고 없으면 getParameter 에 있는 String 객체를 가져옵니다. getAttribute 를 먼저 한 이유는 사용자가 넘겨준 데이터보다 비즈니스로직에서 결정한 데이터를 우선한다는 의미입니다.

#DAY2 
Box 를 사용하는 개발자는 구현한 비즈니스로직을 WAS 또는 테스트코드에 상관없이 실행할 수 있습니다. 웹서비스를 위해 구현한 비즈니스로직을 배치프로그램등에 그대로 호출해 사용할 수도 있습니다. 이처럼 추상화는 복잡한 기능을 단순하게 사용할 수 있는 방법을 제공해줍니다.