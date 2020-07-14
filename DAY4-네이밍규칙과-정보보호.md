# 네이밍 규칙은 쉽게 정합니다.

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

# jsp 위치도 변경합니다.

WAS 는 WEB-INF 디렉토리를 관리합니다. WAS가 수행될때 필요한 자원인 class, jar, properties 등의 파일을 모아둔 디렉토리로 인터넷을 통해 접근이 불가능 합니다. 그래서 다른 말로 WEB-INF는 보안디렉토리의 역할을 한다고 합니다.

![](https://postfiles.pstatic.net/MjAyMDA3MTRfMTg5/MDAxNTk0NjkzMzc0ODU1.WpB9vWLMxsTT0aZ8N8RsKpFPWQ7p7Q7z9zeSQGthP2Eg.hVoMCgg8Y92-dTwX8jhX5EEmVAjxDkvSJMJIQUmBXncg.PNG.skmpro/image.png?type=w966)
- 위 오류는 MVC 패턴중 뷰를 직접 호출한 결과입니다.  주소창에 jsp 가 있는 상대 경로를 입력하면 볼 수 있습니다. 일반적인 사용자에게는 관심이 없지만 해커입장에서는 WAS 공격에 사용될 수 있는 정보를 획득할 수 있습니다.
- MVC 패턴에서 뷰는 컨트롤러 실행후 호출되어야 합니다. 비즈니스 로직은 콘트롤러에서 잘 구현될 수 있고 뷰인 잘 수행된 결과를 jsp 를 통해 사용자에게 제공됩니다. 따라서 jsp 를 직접 호출하는 것을 방지해야 합니다.


![](https://postfiles.pstatic.net/MjAyMDA3MTRfMTUz/MDAxNTk0NjkyNjk0MTI1.HQm4UbIM_yJYu1fOxUfIHsTkSmOM-jnpF6HVEAFFDo0g.eelsWzqwWAcBgXOUWZGO35ImeXPZHW2IShogH-87UDQg.PNG.skmpro/image.png?type=w966)

```java
// [1]
package com.code5.biz.comm002;

import com.code5.fw.web.Box;

/**
 * @author seuk
 * 
 *         [2]
 */
public class Comm002 {

	/**
	 * @param box
	 * @return
	 * 
	 *         [3]
	 */
	public String comm00201() {

		Box box = Box.getThread();

		String name = box.getString("name");

		String ret = "welcome:" + name;

		box.put("ret", ret);

		// [4]
		return "/WEB-INF/classes/com/code5/biz/comm002/jsp/comm00201.jsp";
	}
}
```
- 네이밍규칙 변경과 jsp 의 위치변경을 동시에 합니다.
- [1] 업무의 묶음과 일련번호를 적용한 패키지 입니다. 하나의 패키지는 하나의 컨트롤러와 그 컨트롤러가 사용하는 자원이 위치합니다.
- [2][3] 비즈니스 로직이 있는 BoardC 클래스와 welcome() 메소드는 Comm002, comm00201 로 이름을 변경했습니다.
- [4] jsp 를 WEB-INF 밑으로 이동시켰습니다. 관리되기 쉽도록 같은 패키지(디렉토리) 위치에 이동시켰습니다.



![](https://postfiles.pstatic.net/MjAyMDA3MTRfMjgw/MDAxNTk0NjkzMjQyNzY2.RQf6jQ5QqR0qNWwSBeN5p-B_qxy6X8lVZDicq1xIvtgg.HwttleRqNHRHjHckyIViTWHKIul_Xy7YSvIXxSGJvwMg.PNG.skmpro/image.png?type=w966)
- 비즈니스 로직의 그룹명과 일련번호로 리펙토링 한 서비스를 호출했습니다. 메소드는 서비스명으로 사용될 수 있고 서비스 명으로 컨트롤러 메소드 그리고 jsp 이름까지 한번에 알 수 있습니다.



![](https://postfiles.pstatic.net/MjAyMDA3MTRfNTUg/MDAxNTk0NjkzMzkxMzky.0uUHQtm747ARyax8bxX7RIT-ZGz81vV602DT_CwZ1qUg._RqPLQPeQs9Kg2Bxeh-_RP93r3MAkmxqWWeN7UM9O4Qg.PNG.skmpro/image.png?type=w966)
- 보안 디렉토리로 이동 후 인터넷을 통한 뷰 호출이 차단되었습니다. 자원의 외부 공격에 안전해지고 동시에 컨트롤러와 같이 관리하기도 편해졌습니다.

# DAY4 마무리

이미 정해진 네이밍 규칙이 있으면 지켜야 합니다. 카멜표현법은 java 언어로 구현할 수 있는 기능을 잘 표현할 수 있습니다. 하지만 잘 표현하기 위해선 시간이 필요하고 리펙토링도 해야 합니다.
DAY4 에서는 카멜표현법 사용이 어려운 복잡한 비즈니스 기능의 대안으로 업무그룹과 일련번호를 사용했습니다. 업무그룹과 일련번호는 url 이 되어 서비스 호출과 서비스 호출에 사용된 자원을 한번에 알 수 있도록 해줍니다.
동작하는 코드는 불필요한 의미를 과감하게 제거할때 쉽게 작성됩니다. 복잡한 업무를 한줄의 이름으로 표현하는 건 어렵습니다. 따라서 기능의 이름과 기능의 의미는 분리해야 합니다. 업무그룹+일련번호를 기능의 이름으로 사용하고 기능의 의미는 코드로 확인합니다. 하지만 오해하지 마세요. 모든 기능을 기능의 의미와 상관없는 이름으로 지으라는건 아닙니다. 업무그룹+일련번호의 규칙은 웹서비스와 연관된 자원으로 한정합니다. 나머지는 카멜표현법 또는 유용하다고 생각하는 표현법으로 이름을 지으세요.

jsp 위치도 변경했습니다. 뷰의 역할을 하는 jsp 를 웹에서 접근 불가능한 WEB-INF로 이동시켰습니다. 정보보호에서 이야기하는 기밀성은 의도하지 않은 자원을 인가 받지 않은 사용자에게 제공하지 않음을 의미합니다. jsp 를 WEB-INF 로 이동시켜 정보호호의 기밀성을 지켰습니다.