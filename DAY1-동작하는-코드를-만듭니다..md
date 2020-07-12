소프트웨어를 개발하기 위한 개발 방법론 중 가장 많이 사용되는 것은 폭포수 개발 방법론 입니다. 사용자의 요구사항을 시작으로 분석/설계/개발/테스트 의 단계를 거처 SW 를 사용자에게 전달하는 방법론입니다. 요구사항의 경험이 있고 유사한 SW 를 만든 사람이 있을때 폭포수 방법론은 성공할 가능성이 높지만 그게 아닐 경우 만든 SW 는 사용되지 않을 가능성이 높습니다. 쉽게 말해 SW를 완벽하게 만든 후 사용자에게 제공하려는 노력이 오히려 사용자가 외면하는 동작하지 않은 SW 가 됩니다.

애자일 선언문이 있습니다. (http://agilemanifesto.org/iso/ko/manifesto.html)

- 공정과 도구보다 개인과 상호작용을
- 포괄적인 문서보다 작동하는 소프트웨어를
- 계약 협상보다 고객과의 협력을
- 계획을 따르기보다 변화에 대응하기를

애자일 선언문의 핵심은 작동하는 소프트웨어 입니다. 작동하는 소프트웨어 즉 동작하는 코드는 어려운 요구사항이나 새로 접하는 기술을 쉽게 풀어 나갈 수 있는 도구가 됩니다. 동작하는 코드를 이해하고 새로운 요구사항을 고민해 적용하고 개발자가 이해하기 쉽게 동작하는 코드를 리펙토링 하는 과정을 반복하면 시간이 지날 수록 SW 의 개발비용과 SW 에 얽혀 있는 이해관계자들의 고민이 줄어들게 됩니다. 

애자일 선언은 SW공학이 주장하는 노력을 부정하는게 아닙니다. 동작하는 코드를 통해 폭포수방법론을 빠르게 반복하는 스프린트 방법론으로 개선시킬 수 있고 높은 응집도와 낮은 결합도를 가진 모듈은 동작하는 코드를 계속 개선시켜 확보함을 애자일 소프트웨어 개발 선언과 이를 지키는 애자일 방법론으로 증명하고 있습니다.

그래서 DAY1 은 가장 먼저 동작하는 코드를 만듭니다.

![](https://postfiles.pstatic.net/MjAyMDA3MDFfMTQz/MDAxNTkzNjA3ODM4MTM0.ZtL4IJiyYkH_NJRt7fWWgzySMi3ymwfrVwxy43zU8PAg.Xekm8arGf2HelFUnvI9-Y3kwSkarfBMlIfI8IgZ16S4g.PNG.skmpro/image.png?type=w966)
- 통합개발도구는 이클립스, WAS 는 톰캣을 사용합니다.
- 서블릿 라이브러리는 톰캣의 servlet-api.jar 를 사용하고 프로젝트에 추가했습니다.
- 동작하는 코드를 위한 준비과정은 따로 이야기 합니다.
 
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

	}
}

```
- MasterController.java 는 앞으로 만들 프레임워크의 뼈대 역할을 하는 클래스입니다.
- MasterController는 HttpServlet 를 상속받았습니다. 상속의 코드를 재사용한다는 의미입니다. HttpServlet 는 인터넷을 통한 서비스를 구현할 수 있는 코드가 이미 있습니다. 그래서 HttpServlet 를 상속받은 MasterController 는 쉽게 인터넷 프로그램을 할 수 있습니다.
- 인터넷 프로그램을 위해선 사용자가 보낸 데이터를 담고 있는 HttpServletRequest 객체와 서비스를 실행하고 처리한 결과를 사용자에게 전달하는 HttpServletResponse 가 필요합니다.
- HttpServletRequest 와 HttpServletResponse 를 사용하기 위해서는 service 메소드를 재구현(override) 합니다. 재구현은 이미 구현된 코드를 부모클래스 수정 없이 자식 클래스에서 수정한다는 뜻과 이미 만들어진 코드가 의도한 미래의 코드를 개발한다는 2가지 의미가 있습니다. 첫번째 의미는 부모클래스가 구체클래스인 경우고 두번째의 의미는 부모클래스가 추상클래스 또는 인터페이스인 경우입니다. 구체클래스, 추상클래스, 인터페이스는 여기에서는 중요하지 않으니 무시하셔도 됩니다.
- service 메소드를 재구현 한다는 뜻은 앞서 이야기한 이미 만들어진 HttpServlet 코드가 의도하는 미래의 코드를 구현했다는 의미입니다.
- HttpServlet 를 상속받은 MasterController 는 service 메소드를 재구현 했고 HttpServlet 가 의도했던 대로 service 메소드를 통해 인터넷 프로그램에 필요한 2개의 객체 HttpServletRequest, HttpServletResponse 를 쉽게 사용할 수 있게 됩니다.


# web.xml
```java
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


</web-app>
```
- WAS 는 인터넷프로그램의 서버 역할을 합니다. 영어 그대로 읽어보면 웹 어플리케이션 서버로 웹 프로그램이 구현된 코드를 24시간 수행할 수 있는 환경을 의미합니다.
- WAS 가 시작될때 web.xml 을 읽습니다. web.xml 은 WAS 수행에 필요한 다양한 정보를 담을 수 있지만 지금 알 필요는 없습니다. 우리는 당장 동작하는 코드를 만들어야 합니다. 
- WAS 를 이용 MasterController 를 동작시키려 합니다. 사용자가 인터넷으로 요청한 정보를 WAS 를 통해 받고 처리한 결과를 WAS 를 이용 사용자에게 전달하고자 합니다.
- web.xml 에는 서블릿으로 등록된 MasterController 정보와 url 을 통해 MasterController 을 호출할 수 있는 정보를 기록했습니다.
- WAS 는 web.xml 를 읽어 MasterController 를 서블릿 프로그램으로 등록합니다. 이후 WAS 는 사용자가 인터넷으로 서비스 요청을 하면 HttpServletRequest, HttpServletResponse 객체를 생성하고 MasterController 의 service 메소드를 실행합니다.
- MasterController.java 와 web.xml 2개의 파일로 동작하는 코드를 만들었습니다.

# 아키텍쳐 패턴 MVC
![](https://mblogthumb-phinf.pstatic.net/MjAxNzAzMjVfMjUw/MDAxNDkwNDM4NzI4MTIy.4ZtITJJKJW_Nj1gKST0BhKMAzqmMaYIj9PobYJMFD4Ig.xTHT-0qyRKXsA4nZ2xKPNeCxeU2-tLIc-4oyrWq5WBgg.PNG.jhc9639/mvc_role_diagram.png?type=w800)

java 와 서블릿을 사용한 인터넷 프로그램은 단순한 jsp 로 구성된 model1, 비즈니스 로직을 java 로 모듈화한 model2, 아키텍쳐 패턴인 MVC 를 적용한 model3 으로 발전했습니다. MVC 는 사용자 UI 와 비즈니스 로직의 분리, 모델을 통한 데이터 결합도의 확보등 다양한 장점이 있지만 여기선 모듈의 응집도를 집중을 이야기 하고 싶습니다.

MasterController 클래스는 인터넷프로그램의 대문역할을 합니다. 사용자 요청과 실제 업무코드의 연결, 인증, 접근제어, 트랜젝션 제어등 개발자가 신경쓰지 않아도 되는 기능을 



# SubController :  BoardC.java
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

		return "/board/listContents.jsp";
	}

	/**
	 * @param request
	 * @return
	 */
	public String loadContent(HttpServletRequest request) {

		return "/board/loadContent.jsp";
	}

	/**
	 * @param request
	 * @return
	 */
	public String saveContent(HttpServletRequest request) {

		return "/board/saveContent.jsp";
	}

}

```
- MVC 패턴에서 Controller 역할을 하는 클래스 입니다. 서블릿을 구현하지 않아도 웹 프로그램의 요청을 처리할 수 있습니다. MasterController 구분하기 위해 SubController 로 이야기 하겠습니다.
- 요청을 처리후 응답할 view 를 리턴합니다.

# MasterController 와 SubController 연결
```java
@Override
protected void service(HttpServletRequest request, HttpServletResponse response)
		throws ServletException, IOException {

	String pathInfo = request.getPathInfo().substring(1);
	String mode = request.getParameter("mode");
	String jsp = "error.jsp";

	if ("BoardC".equals(pathInfo)) {

		BoardC boardC = new BoardC();

		if ("listContents".equals(mode)) {

			jsp = boardC.listContents(request);

		} else if ("loadContent".equals(mode)) {

			jsp = boardC.loadContent(request);

		} else if ("saveContent".equals(mode)) {

			jsp = boardC.saveContent(request);

		}
	}

	RequestDispatcher dispatcher = request.getRequestDispatcher(jsp);
	dispatcher.forward(request, response);

}
```
- http://localhost:11119/waf/BoardC  의 url 과 함께 데이터를 WAS 에 전송합니다. 사용자가 전송한 데이터는 HttpServletRequest (이후 request 로 이야기합니다.) 로 캡슐화 되고 web.xml 에 기록된것 처럼 MasterController 를 찾아 service 메소드를 실행합니다.
- 사용자의 데이터는 캡슐화 되었습니다. 쉽게 이야기 하면 복잡한 데이터 구조를 이해하지 않아도 필요한 데이터를 꺼내올 수 있다는 의미입니다. 캡슐화된 request를 활용해 getPathInfo() 로 /listContents 를 가져오고 getParameter("mode") 로 mode 의 값을 가져옵니다.
- MasterController 와 SubController 연결할 준비는 끝났습니다. pathInfo 로 SubController를 찾고 mode 로 SubController의 메소드를 호출하면 됩니다.
- SubController 의 수행 결과는 View 의 정보입니다. jsp 를 지정하고 jsp 로 forward 한 후 요청의 처리는 종료됩니다.

![사용자의 요청을 디버그로 확인했습니다. pathInfo 의 값은 "BoardC" 인것을 확인할 수 있습니다.](https://postfiles.pstatic.net/MjAyMDA3MDFfMjY5/MDAxNTkzNjA4ODI4NDQ5.tbtc5OiYhqTx3sNSHfI0eoaW5td4jHlXcd9cYabQN98g.E263_YfAivtiTsREMxAQxlKVggFZ0NjtTTnN5wjn2rEg.PNG.skmpro/SE-24c7f22c-0812-4951-9653-b8a3db8cccc5.png?type=w966)


# DAY1 마무리
- 프레임워크의 정의는 다양하지만 제가 가장 좋아하는 정의는 "절반만 만들어진 동작하는 소프트웨어" 입니다. DAY1을 통해 프레임워크 개발을 시작했고 동작까지 되는걸 확인했습니다. 비록 프레임워크라고 보이는 클래스는 MasterController 하나밖에 없지만 MasterController 를 중심으로 프레임워크는 개발됩니다. 이 글은 프레임워크의 결과가 아닌 과정을 동작하는 코드로 알아가도록 구성됩니다. 멈추지 말고 차근 차근 프레임워크의 개발 과정을 읽어주세요.