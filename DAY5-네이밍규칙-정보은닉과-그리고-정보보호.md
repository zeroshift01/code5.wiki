프로그램을 개발하다보면 가장 많이 하는 것은 내가 만들 클래스, 메소드의 이름을 뭘로 하는지에 대한 고민입니다. 게시판의 경우 loadContent, listContents 처럼 처음 시작은 단순하지만 새로운 업무가 생기고 새로 생긴 업무의 의미가 기존 의미와 비슷할 경우 이름결정하기가 어려워입니다. infoLoadContent, infoListContents 와 같이 새로 생긴 업무와 기존 업무를 추가 단어를 적용하다보면 클래스와 메소드 이름은 복잡해지고 그만큼 코드를 이해하기 어려워집니다.
보통 이런 어려움을 해결하기 위해 개발조직은 조직에 맞는 단어사전을 가지고 있고 단어사전에서 제공되는 단축어를 사용합니다. 단어사전은 훌륭한 도구이기는 하지만 실시간으로 의미가 생성되는 비즈니스에는 맞지 않을수도 있습니다. 
다르게 접근을 하겠습니다. 바로 네이밍규칙을 의미없는 일련번호로 단순화 하는 겁니다.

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
