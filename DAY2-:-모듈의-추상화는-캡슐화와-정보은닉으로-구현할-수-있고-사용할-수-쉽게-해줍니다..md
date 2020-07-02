추상화로 만든 그림을 보면 그림의 대상을 사실 그대로 전달하는게 아닌 표현하고자 하는 부분을 강조해 선, 면, 점등을 사용해 단순하게 표현한걸 발견합니다. 프로그램언어에서 추상화도 같은 의미입니다. 복잡하게 구현된 기능을 사용자에게 그대로 제공하는게 아닌 필요한 기능만 이해하기 쉽게 포장해서 제공합니다. 추상화가 잘되어 있으면 사용하는 기능을 이해하지 않아도 구현하고자 하는 코드에 쉽게 적용할 수 있고 그 모듈은 높은 재사용성을 제공한다고 이야기 합니다.

추상화를 위해 객체지향언어는 캡슐화와 정보은닉을 제공합니다. 캡슐화를 통해 복잡한 구현 내용을 하나로 모을 수 있고 정보은닉을 통해 필요한 기능만 강조해 제공할 수 있습니다. 추상화로 표현된 그림을 쉽게 이해하는 것처럼 추상화가 적용된 모듈은 쉽게 이해할 수 있고 쉽게 기능을 이용 개발할 수 있습니다.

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
	public String listContents(HttpServletRequest request) {

		String pageNo = request.getParameter("pageNo");

		BoardD dao = new BoardD();
		List<Map<String, String>> listContents = dao.listContents(pageNo);
		request.setAttribute("listContents", listContents);

		return "/board/listContents.jsp";
	}
```
- 절반의 코드인 프레임웍을 만들었으니 이제 나머지 절반인 비즈니스로직을 구현하겠습니다. BoardC 에는 3개의 비즈니스로직이 있지만 그중 게시물의 리스트를 가져오는 메소드인 listContents 를 구현하겠습니다.
- 웹기반 업무를 구현하다 보면 반복되는 행동이 많습니다. listContents 를 구현하는 것도 비슷합니다. listContents  를 구현하고 브라우져를 열어서 listContents 를 실행하고 결과를 확인하고 수정하는걸 반복합니다.
- MVC 아키텍처 패턴의 장점은 콘트롤러와 뷰를 분리할 수 있다는 것입니다. 분리가 가능하다는 것은 뷰를 확인하기 위한 브라우져를 사용하지 않아도 컨트롤러를 개발할 수 있다는 의미입니다. 따라서 MVC 의 장점을 살려 listContents 만 실행할 수 있는 프로그램을 만들겠습니다.

#BoardC_test.java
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

# Box.java
```java
/**
 * @author seuk
 *
 */
public class BoxHttp_step01 extends Box_step01 {
	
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
	public BoxLocal() {
	}

	/**
	 * @param key
	 * @return
	 */
	String getParameter(String key) {
		return (String) hm.get(key);
	}

	/**
	 *
	 */
	void setAttribute(String key, Object obj) {
		hm.put(key, obj);
	}

	/**
	 *
	 */
	Object getAttribute(String key) {
		return hm.get(key);
	}

}
```
- BoxHttp 는 HttpServletRequest 구현체가 필요합니다. WAS를 실행하고 브라우져에서 서비스 요청을 해야지 BoxHttp 를 사용할 수 있다는 의미입니다.
- BoxLocal 은 HttpServletRequest 기능을 대신할 HashMap 을 사용합니다. HashMap 는 컬랙션 객체로 객체를 입력하고 꺼내오는데 사용됩니다. BoxLocal 은 HashMap  기능을 사용해 Box 에서 구현하라고 설정한 3개의 메소드를 완성합니다.

