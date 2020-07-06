추상화클래스는 추상화클래스를 상속한 객체가 어떤 행동을 할건지 예상할 수 있게 해주고 예상한 만큼 사용을 간결하게 해줍니다. 상속과 인터페이스의 장점을 가지고 있습니다.

먼저 추상화 대상은 비즈니스로직을 구현한 BoardC.java, InformationC.java 서브콘트롤러 입니다. 먼저 추상화 클래스를 만들고 서브클래스에 적용합니다.

# SubController.java, BoardC.java, InformationC.java
```

/**
 * @author seuk
 *
 */
public abstract class SubController {
  // 선언만 함
}

/**
 * @author seuk
 *
 */
public class BoardC {

	/**
	 * @return
	 */
	private void start() {
		Box box = Box.getThread();
		box.put("NAME", "BoardC");
	}

	/**
	 * @param request
	 * @return
	 */
	public String listContents() {

		start();

		// listContents 구현

		return "/biz/board/listContents.jsp";
	}


/**
 * @author seuk
 *
 */
public class InformationC extends SubController{

	/**
	 * @return
	 */
	private void start() {
		Box box = Box.getThread();
		box.put("NAME", "InformationC");
	}

	/**
	 * @param request
	 * @return
	 */
	public String infoListContents() {

		start();

		// infoListContents 구현

		return "/biz/board/listContents.jsp";
	}

/**
 * @author seuk
 *
 */
public class InformationC extends SubController {

```
추상화 클래스인 SubController 에는 어떤 코드도 없습니다.  BoardC.java, InformationC.java 를 SubController로 추상화 했으니 공통코드를 뽑아봅시다. 공통코드는 start 입니다. 각각의 리스트를 뽑기 전 이름을 셋팅하는 로직이 구현되어 있고 호출하는걸 발견합니다.  비즈니스로직에서 전처리, 후처리는 중요합니다. 하나의 의미로 응집화된 기능들이 모여있는 비즈니스로직에서 전처리, 후처리메소드가 자동 호출되면 코드는 더욱 간결해집니다. start 메소드를 전처리로 취급하고 후처리 기능을 추가해 end 메소드 2개를 SubController 재사용할 코드로 판단합니다.

```java
package com.code5.fw.web;

/**
 * @author seuk
 *
 */
public abstract class SubController {

	/**
	 * 
	 */
	protected void start() {
	}
	
	/**
	 * 
	 */
	protected void end() {
	}

}
```
SubController 에 start, end 메소드가 protected 로 선언되었고 아무런 구현을 하지 않았습니다. 이 의미는 SubController 를 상속받는 클래스는 필요할 경우 start, end 를 구현하고 실행시점에 start, end 를 호출해줄거라는 의미입니다.
이제 start, end 를 호출해주기 위한 코드를 수정해 봅시다.

```java

	/**
	 * @param className
	 * @param methodName
	 * @return
	 * @throws Exception
	 */
	private String execSubController(String className, String methodName) throws Exception {

		@SuppressWarnings("rawtypes")
		Class newClass = Class.forName(className);

		@SuppressWarnings({ "rawtypes", "unchecked" })
		Constructor constructor = newClass.getConstructor();

		// [1]
		SubController instance = (SubController) constructor.newInstance();

		// [2]
		instance.start();

		Method method = instance.getClass().getDeclaredMethod(methodName);
		String invoke = (String) method.invoke(instance);

		// [3]
		instance.end();

		return invoke;
	}
```
SubController 의 start, end 를 호출하는 코드는 SubController 를 상속받은 비즈니스로직이 있는 코드가 MasterController의 execSubController  메소드에서 처리합니다. 
[1] SubController 를 생성하고 SubController 로 추상화 합니다.  BoardC.java, InformationC.java 는 SubController 를 상속받았기 때문에 추상화가 가능합니다. 
[2] start() 메소드를 호출합니다. BoardC.java 또는 InformationC.java 클래스에서 start 를 오버라이딩했으면 오버라이딩 한 코드가 실행됩니다.
[3] BoardC.java 또는 InformationC.java  의 메소드가 실행 후 end 메소드를 호출합니다. start 와 같이 오버라이딩 되어 있는 코드가 실행됩니다.

```
/**
 * @author seuk
 *
 */
public class BoardC extends SubController {

	/**
	 * @return
	 */
	public void start() {
		Box box = Box.getThread();
		box.put("NAME", "BoardC");
	}

	/**
	 * @param request
	 * @return
	 */
	public String listContents() {

		// listContents 구현

		return "/biz/board/listContents.jsp";
	}


/**
 * @author seuk
 *
 */
public class InformationC extends SubController {

	/**
	 * @return
	 */
	protected void start() {
		Box box = Box.getThread();
		box.put("NAME", "InformationC");
	}

	/**
	 * @param request
	 * @return
	 */
	public String infoListContents() {

		// infoListContents 구현

		return "/biz/board/listContents.jsp";
	}
```
각각의 서브콘트롤러를 리펙토링한 결과입니다. 기존 start 메소드 접근범위를 private 에서 protected 로 변경하고 listContents, infoListContents 메소드의 start 호출 부분이 없어졌습니다. 이후 구현되는 다른 SubController에도 동일한 패턴으로 개발하라는 약속이 될 수 있습니다.


# 결론
추상화는 유사한 코드의 중복을 제거하고 이후 추가되는 코드에 재사용 될 수 있는 기회를 제공해줍니다. 더욱 명시적으로 호출하는것이 아닌 필요시점에 사용할 수 있게 해줍니다.