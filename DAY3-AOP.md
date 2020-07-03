- 관점지향프로그램(AOP)은 프로그램을 간결하게 해줍니다. 
- 횡단관점인 로그, 트랜젝션, 그리고 데이터를 종단관점과 분리 사용할 수 있게 해줍니다.
- 이번장에는 AOP 를 적용해봅니다.

#Box.java
```java
/**
 * @author seuk
 *
 */
public abstract class Box implements Serializable {

	/**
	 * 
	 */
	private static ThreadLocal<Box> TL = new ThreadLocal<Box>();

	/**
	 * @param box
	 */
	public static Box_step01 getThread() {
		return TL.get();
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
- ThreadLocal 은 쓰레드가 실행되는 동안 필요한 전역객체를 제공하는 클래스입니다.
- WAS 는 하나의 프로세스로 실행되지만 요청은 멀티쓰레드로 처리합니다. 동시사용자의 요청을 프로세스가 가지고 있는 쓰레드그룹중 하나에 할당하고 쓰레드를 통해 실행합니다.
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