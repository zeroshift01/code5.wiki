지금까지 만든 프레임워크는 아키텍처 중 하나의 패턴인 MVC 를 구현한 코드입니다. 비즈니스 로직을 구현한 컨트롤러와 컨트롤러에 필요한 모델을 관리하는 DAO 그리고 사용자에게 비즈니스 결과를 보여주는 뷰 3가지를 쉽게 구현할 수 있게 개발했습니다.
아직 인증, 접근제어, 그리고 에러표현등 구현하지 못한 기능들이 많지만 먼저 실제 CRUD 가 들어간 비즈니스 코드를 구현하겠습니다.

# Mng001.java
```java
package com.code5.biz.mng001;

import com.code5.fw.web.Box;
import com.code5.fw.web.MasterController;

/**
 * 
 * FW 테이블 관리
 * 
 * @author seuk
 * 
 */
public class Mng001 {

	/**
	 * 
	 * [1]
	 * 
	 * FW_SQL 조회
	 * 
	 * @param box
	 * @return
	 */
	public String mng00110() throws Exception {

		Box box = Box.getThread();

		// [3]
		if ("".equals(box.s("KEY"))) {
			return "mng00110";
		}

		// [4]
		Mng001D dao = new Mng001D();
		Box thisBox = dao.mng00110();

		// [5]
		box.put("thisBox", thisBox);

		return "mng00110";
	}

	/**
	 * 
	 * [2]
	 * 
	 * FW_SQL 등록/수정
	 * 
	 * @return
	 * @throws Exception
	 */
	public String mng00111() throws Exception {

		Mng001D dao = new Mng001D();

		// [6]
		if (dao.mng00111_1() == 0) {

			// [7]
			dao.mng00111_2();
		}

		// [8]
		return MasterController.execute("mng00110");
	}
```
- 비즈니스 로직의 구현을 하다보면 구현의 흐름이 비슷한걸 알 수 있습니다. 특정 데이터를 조회하고 조회한 데이터를 수정하거나 새로운 데이터를 입력합니다. 그리고 결과를 확인하는 CRUD 패턴이 반복됩니다.
- [1] [2] FW_SQL 테이블을 조회하고 입력 또는 수정하는 비즈니스 업무를 구현합니다. FW_SQL 은 DBMS 에 직접 접속해 관리해도 되지만 개발자의 편의를 위해 웹 환경에서 쉽게 데이터를 변경할 수 있도록 선택했습니다. 이후 프레임웍의 기능이 개선되고 기능 개선에 필요한 정보 관리가 필요할때 Mng001 클래스의 내용은 추가됩니다.
- [3] FW_SQL 데이터를 조회하고 뷰에 전달하는 코드입니다. KEY 는 사용자가 전달한 파라메터로 없을 경우 조회를 하지 않고 뷰를 바로 호출합니다.
- [4] DAO 를 생성하고 mng00110() 메소드를 호출합니다. mng00110() 메소드에 필요한 데이터는 AOP 형태로 자동 제공됩니다. 따라서 개발자는 파라메터에 신경 쓰지 않고 비즈니스 로직에 필요한 코드만 나열하면 됩니다.
- [5] mng00110 메소드의 결과를 thisBox 라는 이름으로 받았습니다. 개발을 하다보면 받는 값에 대한 이름의 고민을 많이 하는데 이름은 중요하지 않습니다. 처리 흐름과 처리 흐름을 바로 알수 있는 간단한 코드가 중요합니다. 쉽게 알아 볼수 있는 이름을 선택하세요.
- [6] [7] 특정 레코드 데이터를 수정 후 수정 결과가 없으면 입력을 하는 코드입니다.
- [6] 
