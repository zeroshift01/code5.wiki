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
```java
- 절반의 코드인 프레임웍을 만들었으니 이제 나머지 절반인 비즈니스로직을 구현하겠습니다. BoardC 에는 3개의 비즈니스로직이 있지만 그중 게시물의 리스트를 가져오는 메소드인 listContents 를 구현하겠습니다.
- 웹기반 업무를 구현하다 보면 반복되는 행동이 많습니다. listContents 를 구현하는 것도 비슷합니다. listContents  를 구현하고 브라우져를 열어서 listContents 를 실행하고 결과를 확인하고 수정하는걸 반복합니다. 