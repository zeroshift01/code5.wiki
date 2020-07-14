# 이름과 기능을 분리한 네이밍 규칙을 사용합니다.

```
게시판 클래스 - Board.java
게시판 리스트 - boardList()
게시판 쓰기 - boardWrite()
게시판 삭제 - boardDelete()
```
java 는 카멜표기를 사용하고 있고 클레스의 이름과 메소드를 카멜표기법을 사용 표현하는건 어렵지 않습니다.

```
긴급 게시판 클래스 - EmergencyBoard.java
긴급 게시판 리스트 - emergencyboardList()
긴급 게시판 쓰기 - emergencyboardWrite()
긴급 게시판 삭제 - emergencyboardDelete()
```
요구사항은 복잡해지고 복잡해진 요구사항에 맞는 기능도 다양해 집니다.
기존 게시판 기능과 다른 긴급한 내용을 관리하는 요구사항이 생겼고 이에 맞게 이름도 결정합니다.

```
긴급 게시판 클래스 - EmBd.java
긴급 게시판 리스트 - emBdL()
긴급 게시판 쓰기 - emBdW()
긴급 게시판 삭제 - emBdD()
```
물론 길게 쓰는게 힘들면 글자를 줄여 표현합니다. 프로젝트에서 관리하는 단어사전을 활용할 수도 있구요.

프로그램을 개발하다 보면 의외로 많은 고민을 하게 되는 부분은 내가 만든 클래스, 메소드, 변수명을 짓는 겁니다. 위의 예처럼 기능에 대해 영어표현지 쉬울경우 문제는 없습니다. 그리고 java 프로그램을 배울때는 관습적으로 사용되는 카멜표현법을 이용하는 것도 맞습니다.

```
타임아웃 트렌젝션의 조회 - timeOutTxRead()
가장 좋아하는 상품 리스트 - myBestProductList()
예수금과 미수금의 비교표 - depositAccountsReceivableComparisonTable()
```
![](https://postfiles.pstatic.net/MjAyMDA3MTRfMjAw/MDAxNTk0Njg3ODc2NTQz.XdZxnpXigazQ_0iwWrdl3nNPXkUGN1OZrIaBXME7qO8g.4xJXsJ0V7IN-8aRtxHbuQKXoHTHPUfAGBJZgNAvTm5Ug.PNG.skmpro/image.png?type=w966)

요구사항은 복잡하고 요구사항을 해결할 클래스 메소드 이름을 결정하는 것도 어려워집니다. 프로젝트에서 잘 관리되는 단어사전을 사용해도 금방 새로운 용어의 벽에 막힙니다. 동작하는 코드를 당장 만들어야 하는데 검색창을 열어 예수금, 미수금의 영어단어를 검색하게 됩니다.

메소드의 이름과 클래스의 이름을 신경써 짓는건 이름만 가지고 메소드, 클래스의 의미를 쉽게 알 수 있기 때문입니다. timeOutTxRead() 메소드는 코드를 보지 않아도 관리를 위한 메소드임을 알 수 있고 depositAccountsReceivableComparisonTable() 메소드는 이름이 길지만 회계 업무에 사용되는 걸 알 수 있습니다.

사실 이름으로 기능을 예측하는건 큰 의미가 없습니다. 이름을 짓는다는건 미래의 코드를 이름대로 만들겠다는 약속인데 약속과 다르게 코드는 변할 수 있습니다. 가장 좋아하는 상품리스트에 내가 가장 싫어하는 상품이 있을 수 있고 예수금과 미수금의 비교표에 정산금도 추가하라는 요구사항이 있을 수 있습니다. 요구사항에 맞게 이름을 변경한다 하더라도 기능을 사용하는 관련 모듈의 수 만큼 수정시간이 필요합니다.

항상 요구사항은 변합니다. 그리고 지금 요구사항에 충실한 클래스, 메소드 이름의 의미도 변할 수 있습니다.
그래서 의미와 이름을 분리해야 합니다.

```
타임아웃 트렌젝션의 조회 - mng023001()
가장 좋아하는 상품 리스트 - usr011001()
예수금과 미수금의 비교표 - exe011001()
```
위의 예는 의미와 이름을 분리한 경우입니다. usr011001() 메소드에 싫어하는 상품을 추가하더라도 기능의 의미는 동일합니다. exe011001() 메소드에 정산금을 추가하더라도 이를 사용하는 코드는 변함이 없습니다.
비즈니스 로직은 유사한 기능을 모을 수 있고 유사한 기능은 순서를 가지고 있습니다. 새로운 기능이 추가되면 모으고 순서로 나열할 수 있습니다. 이런 규칙을 이용 이름과 의미를 분리하면 SW 는 유연해지고 그만큼 재사용성이 높아집니다.

# jsp 위치를 변경합니다.

WAS 는 WEB-INF 디렉토리를 관리합니다. WAS가 수행될때 필요한 자원인 class, jar, properties 등의 파일을 모아둔 디렉토리로 인터넷을 통해 접근이 불가능 합니다. 그래서 다른 말로 WEB-INF는 보안디렉토리의 역할을 한다고 합니다.

![](https://postfiles.pstatic.net/MjAyMDA3MTRfODYg/MDAxNTk0NjkxNTQ2NjMx.ZnkJn4LTkE0nuedZTGrVAQU8bIJf3Fy8upx8riKQnscg.WyQfAWGoZWfauEUpbERASl0Qs58L0dyU_fU0Tu4Y7fcg.PNG.skmpro/image.png?type=w966)

위 오류는 MVC 패턴중 뷰를 직접 호출한 결과입니다.  주소창에 jsp 가 있는 상대 경로를 입력하면 볼 수 있습니다. 일반적인 사용자에게는 관심이 없지만 해커입장에서는 WAS 공격에 사용될 수 있는 정보를 획득할 수 있습니다.

MVC 패턴에서 뷰는 컨트롤러 실행후 호출되어야 합니다. 비즈니스 로직은 콘트롤러에서 잘 구현될 수 있고 뷰인 잘 수행된 결과를 jsp 를 통해 사용자에게 제공됩니다. 따라서 jsp 를 직접 호출하는 것을 방지해야 합니다.






```java
/**
 * @author seuk
 * 
 *         게시판
 *
 */
public class Comm001 extends SubController {

	/**
	 * @return
	 */
	protected void start() {
		Box box = Box.getThread();
		box.put("NAME", "게시판");
	}

	/**
	 * @return
	 * 
	 *         게시판 리스트
	 */
	public String comm00101() {

		Box box = Box.getThread();

		Comm001D dao = new Comm001D();
		List<Map<String, String>> comm00101 = dao.comm00101();

		box.put("comm00101", comm00101);

		return "comm00101";
	}

	/**
	 * @return
	 * 
	 *         게시물 보기
	 * 
	 */
	public String comm00102() {

		return "comm00102";
	}

	/**
	 * @return
	 * 
	 *         게시물 저장
	 */
	public String comm00103() {

		// 공지사항 저장 후 공지사항 리스트로 이동
		return comm00101();
	}
}

/**
 * @author seuk
 * 
 *         공지사항
 *
 */
public class Comm002 extends SubController {

	/**
	 * @return
	 */
	public void start() {
		Box box = Box.getThread();
		box.put("NAME", "공지사항");
	}

	/**
	 * @return
	 * 
	 *         공지사항 리스트 보기
	 */
	public String comm00201() {

		Comm001 comm001 = new Comm001();
		comm001.comm00101();

		return "comm00201";
	}

	/**
	 * @return
	 * 
	 *         공지사항 선택 보기
	 * 
	 */
	public String comm00202() {

		return "comm00202";
	}

	/**
	 * @return
	 * 
	 *         공지사항 저장
	 */
	public String comm00203() {

		// 저장 후 리스트로 이동
		return comm00201();
	}
}
```

BoardC, InformationC 는 공통기능이기 때문에 comm의 접두어를 사용하고 Comm001, Comm002 로 이름을 바꾸겠습니다. 그리고 각각의 메소드도 고민 없이 comm00101, comm00102 로 변경하겠습니다. 메소드수행후 호출할 jsp 도 jsp 의 위치가 아닌 key 로 단순하게 표현하겠습니다. 업무를 표현할때 loadContent 가 아닌 comm00101 로 표현합니다. comm00101 의 클래스는 Comm001 이고 comm00101.jsp 를 사용할수도 있음을 알게 됩니다.
물론 일련번호로 표현할때 문제점은 있습니다. 개발자 입장에서 comm00101 라는 단어를 봤을때 comm00101 의 코드를 열어봐야 한다는 것입니다. 하지만 해당 단점은 장점이 될 수 있습니다. 많은 프로그램은 이름과 다르게 구현되는 경우가 있습니다. 동작하는 코드를 통한 프로그램 개발은 코드의 외부가 아닌 내부를 확인 코드의 흐름을 개발자가 알고 있으야 합니다. 따라서 일련번호로 표현되는 메소드, 클래스는 코드를 열어보고 학습을 하는 과정이 필요하고 학습을 통해 일련번호와 업무가 익숙해지면 됩니다. 


#정보은닉
겍치지향은 재사용이 쉬운 모듈을 개발할 수 있는 개발패러다임입니다. 사용자의 입장에서 재사용이 쉬운 모듈을 개발자의 임장에서 생각해보면 내가 코드를 수정했을때 확인해야 할 범위를 최소화 해야 한다는 겁니다.
DAY2 생성한 BoardD 클래스의 listContents 메소드는 public 입니다. 그리고 BoardC.listContents 에서 사용을 하고 있습니다. 만약 BoardD.listContents 의 메소드를 수정하게 되면 BoardC 만 보면 될까요?
```java
public com.code5.biz.comm001.dao.Comm001D.comm00101
com.code5.biz.comm001.web.Comm001C.comm00101
```
정보은닉의 원칙을 지키는건 쉽습니다. 객체가 필요하는 기능의 접근범위를 private 으로 시작하면 됩니다. 

```java
private com.code5.biz.comm001.dao.Comm001D.comm00101
com.code5.biz.comm001.web.Comm001C.comm00101
```
하지만 BoardC 에서 사용이 불가능 합니다. 이때 사용하는게 디폴트 접근설정입니다.

```java
default com.code5.biz.comm001.Comm001D.comm00101
com.code5.biz.comm001.Comm001C.comm00101
```
com.code5.biz.comm001 패키지에는 Comm001D, Comm001C 2개의 클래스만 있습니다. Comm001D.comm00101 메소드를 수정시 다른 자원은 신경 쓸 필요 없이 같은 패키지에 있는 Comm001D, Comm001C  클래스의 영향도만 확인하면 됩니다.

# 정보보호
정보보호는 기밀성, 무결성, 가용성의 3원칙을 지키는 행동에서 시작합니다. 
WAS 의 WEB-INF 는 실무적으로 보안디렉토리라고 이야기 합니다. WEB-INF 아래 있는 자원은 url 을 통해 접근 또는 실행이 안되기 때문입니다. 그래서 뷰로 사용되는 jsp 를 WEB-INF 밑으로 이동합니다. 자원관리를 위해 업무단위로 구분된 패키지 단위로 이동합니다.
[이미지]이미지. jsp 가 위치한 디렉토리
[이미지]http://localhost:11118/WEB-INF/classes/com/fw2/comm00101.jsp   호출 결과

# 결론
이번장에서는 네이밍규칙, 정보은닉, 정보보호에 대해 이해하고 구현했습니다.