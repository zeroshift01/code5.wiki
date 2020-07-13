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
- 모든 일이 그렇지만 개발을 할때도 반복되는 행동을 많이 합니다. DAY1 에서 만든 BoardC.welcome 를 완성할때도 반복되는 행동을 합니다. 코드를 수정하고 브라우져를 열어 WAS 에 서비스를 요청하고 디버그하고 다시 코드를 수정하는 행동을 반복합니다.
- 하지만 SW 를 개발할때 들어가는 반복은 쉽게 자동화 할 수 있습니다. 자동화는 SW 개발의 장점이고 그 장점을 살려 아직 완성이 안된 BoardC.welcome 를 테스트 할 수 있는 코드를 먼저 만들겠습니다. 구현되지 않은 코드에 대한 테스트 코드를 먼저 만드는 기법을 TDD 라고 이야기를 하는데 이후 TDD 에 대해서 이야기 드리겠습니다.
- 그런데 테스트 코드에 문제가 있습니다. 
- [1] HttpServletRequest 는 추상클래스로 추상클래스를 실체화 한 객체가 필요합니다. 테스트 코드는 WAS 와 관계 없이 수행되기 때문에 HttpServletRequest 를 실체화 한 객체를 사용할 수 없습니다.
- [2] request.setParameter 메소드가 없습니다. 사용자가 넘겨준 값을 가져오는 request.getParameter 를 제공하지만 사용자가 넘겨준 값을 설정하는 set 메소드가 없습니다. 정보은닉 관점에서 잘 구현된 경우이지만 테스트를 위한 코드에서는 사용자가 넘겨준 값을 설정할 방법이 없습니다.
- [3] request.setParameter 대안으로 request.setAttribute 를 사용하지만 BoardC.welcome 도 같이 수정해야 합니다. 테스트 코드때문에 어려운 비즈니스 로직도 수정해야 하는 문제가 생깁니다.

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
- 추상화 그림처럼 단순하게 HttpServletRequest 를 추상화 하겠습니다.
- Box 는 HttpServletRequest 를 단순하게 사용할 수 있도록 구성한 추상화 클래스입니다.
- 추상화는 불필요한 부분은 과감하게 제거합니다. HttpServletRequest 에 있는 많은 메소드와 데이터를 제거하고 setAttribute, getAttribute, getParameter 3개의 메소드만 사용가능하게 제한 합니다.


# BoxHttp.java
```java
/**
 * @author seuk
 *
 *         [1]
 */
public class BoxHttp extends Box {
	
	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;
	
	/**
	 * [2]
	 */
	private HttpServletRequest request = null;

	/**
	 * @param request
	 */
	public BoxHttp (HttpServletRequest request) {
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
- [1] 추상화 클래스인 Box 를 실체화 한 BoxHttp 를 만들었습니다. 실체화 했다는 의미는 코드로 구현되어 있는 기능을 사용할 수 있는 형태로 다시 구현했다는 뜻입니다. 추상화 클래스인 HttpServletRequest 처럼 Box 도 추상화 클래스이고 추상화 클래스인 Box 를 사용할 수 있는 코드로 구성한 BoxHttp 를 만듭니다.
- [2] BoxHttp는 HttpServletRequest를 맴버객체로 가지고 있습니다.
- A 클래스에서 객체인 B 를 사용할때 "A 는 B를 위임한다." 라고 표현합니다. 클래스인 BoxHttp 는 객체로 생성된 HttpServletRequest 를 멤버 객체로 가지고 있고 기능을 사용하고 객체인 HttpServletRequest 의 기능을 클래스 내부에서 사용합니다. 

# BoxLocal.java
```java
package com.code5.fw.web;

import java.util.HashMap;

/**
 * @author seuk
 * 
 *         [1]
 */
public class BoxLocal_step01 extends Box_step01 {

	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;

	/**
	 * [2]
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
- BoxHttp 는 HttpServletRequest 를 구현한 객체가 필요합니다. WAS를 실행하고 웹서비스 요청을 해야지 BoxHttp 를 사용할 수 있습니다.
- [1] 그래서 HttpServletRequest 의 문제점을 해결할 BoxLocal 을 만듭니다.
- [2] BoxLocal 은 HttpServletRequest 기능을 대신할 HashMap 을 사용합니다. HashMap 는 Key 와 Value 로 구성된 객체 집합을 사용할 수 있는 컬렉션 객체로 HttpServletRequest 에서 제공되는 기능과 유사합니다.
- WAS 구동 없이 사용할 수 있는 BoxLocal 을 만들고 HttpServletRequest 추상화는 완성 되었습니다. 이제 관련된 코드를 수정합니다.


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

		// [1]
		Box box = new BoxHttp(request);
		request.setAttribute("com.code5.fw.web.Box", box);

		BoardC boardC = new BoardC();

		String jsp = boardC.welcome(box);

		RequestDispatcher dispatcher = request.getRequestDispatcher(jsp);
		dispatcher.forward(request, response);

	}

}
```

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
	 *         [2]
	 */
	public String welcome(Box box) {

		String name = box.getParameter("name");

		String ret = "welcome:" + name;

		box.setAttribute("ret", ret);

		return "/biz/board/welcome.jsp";
	}

}
```

# welcome.jsp
```jsp
<%@ page contentType="text/html; charset=UTF-8"%>
<%

	// [3]
	Box box = (Box) request.getAttribute("com.code5.fw.web.Box");

	String ret = (String) request.getAttribute("ret");

	out.println(ret);
%>
```
- [1] MasterController 는 WAS 에서 생성된 HttpServletRequest 객체를 service 메소드로 전달받을 수 있는 클래스입니다. 전달받은 객체를 Box 로 추상화 하는 코드가 추가됩니다. 추상화된 Box 객체는 컨트롤러와 뷰에 전달됩니다.
- [2] 컨트롤러 관련 코드도 수정합니다.
- [3] 뷰에서도 추상화된 Box 를 사용 가능하도록 코드를 수정합니다.

# BoardC_test.java
```java
package com.code5.biz.board.web;

import com.code5.fw.web.Box;
import com.code5.fw.web.BoxLocal;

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

		// [1]
		box.setAttribute("name", "hello world!");

		BoardC boardC = new BoardC();

		boardC.welcome(box);

	}

}
```
- 이제 추상화가 필요했던 테스트코드를 수정합니다.
- [1] 사용할 수 없었던 HttpServletRequest 를 제거하고 BoxLocal 을 사용합니다. BoxLocal 은 BoxHttp 와 기능은 똑같지만 내부 처리는 다릅니다. 추상화는 개발자가 내부 처리 흐름을 신경쓰지 않아도 사용을 쉽게 해줍니다. BoxLocal, BoxHttp 의 구현코드는 다르지만 Box 로 추상화 한 코드는 똑같이 사용할 수 있게 해줍니다.
- 똑같이 사용할 수 있다는 의미는 MasterController 에서 호출하나 BoardC_test 를 실행시켜도 비즈니스 로직인 BoardC.welcome 은 똑같은 기능을 수행한다는 뜻입니다.

# DAY2 마무리
- 추상화는 코드를 쉽게 해줍니다. 추상화가 적용된 모듈은 사용을 간결하게 해줍니다. 그리고 추상화가 적용된 모듈이 변경되더라도 그 모듈을 사용해 개발한 코드를 수정하지 않아도 됩니다.
- Box 는 비즈니스 로직인 BoardC.welcome 사용을 유연하게 해줬습니다. WAS, 테스트 코드에 상관없이 BoardC.welcome 를 호출 결과를 확인할 수 있습니다.
- 추상화는 신중하게 해야 합니다. 리펙토링이 어려운 환경에서 추상화는 어렵습니다. HttpServletRequest 를 Box 로 추상화 할때 모든 관련 코드를 수정했던 것처럼 동료 개발자, 팀 리더와 충분하게 이야기 해야 합니다.
- Box 는 프레임워크의 또 다른 핵심 모듈입니다. 그래서 미리 기능을 개선하겠습니다.

# Box.java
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