DAY7 에서 init.properties 를 이용해 의존성 정보를 기록하고 기록된 의존성 정보에 따라 의존성을 주입하는 코드를 개발했습니다. 그런데 properties 파일은 한번 읽으면 의존성 정보를 변경하기 어려운 특성이 있습니다. 따라서 이번장에서는 properties 가 아닌 DB 테이블 통해 의존성 정보를 관리하겠습니다. 그리고 관리되는 의존성 정보로 IoC(제어의 역전) 개념을 구현하겠습니다.

# 의존성 정보를 담고 있는 테이블
```DB
-- SQL 정보
DROP TABLE FW_SQL;

-- 콘트롤러
DROP TABLE FW_CONTROLLER;

-- 뷰
DROP TABLE FW_SQL;


CREATE TABLE FW_SQL (
KEY PRIMARY KEY
, SQL
);

CREATE TABLE FW_CONTROLLER (
URL PRIMARY KEY
, CLASS_NAME
, METHOD_NAME
);

CREATE TABLE FW_VIEW (
KEY PRIMARY KEY
, JSP
);

INSERT INTO FW_SQL VALUES (
'MASTERCONTROLLERD_01'
, 'SELECT
URL
, CLASS_NAME
, METHOD_NAME
FROM FW_CONTROLLER
WHERE URL = [URL]'
);

INSERT INTO FW_SQL VALUES (
'MASTERCONTROLLERD_02'
, 'SELECT
KEY
, KEY
FROM FW_VIEW
WHERE KEY = [KEY]'
);


INSERT INTO FW_CONTROLLER VALUES (
'comm00201'
, 'com.code5.biz.comm002.Comm002'
, 'comm00201'
);


INSERT INTO FW_VIEW VALUES (
'comm00201'
, '/WEB-INF/classes/com/code5/biz/comm002/jsp/comm00201.jsp'
);
```
- 프로그램 실행에 필요한 의존성 정보를 담고 있는 3개의 테이블을 만들었습니다. 의존성은 필요한 기능을 사용한다는 걸 의미하고 실행해 필요한 SQL, 컨트롤러 그리고 뷰에 대한 의존성 정보를 DB 테이블을 통해 가져옵니다.
- 테이블 사용을 원치 않으면 xml 로 구성해도 무방합니다. 그런데 xml 은 xml 에 추가되는 정보가 거대해 질 수 있고 데이터 변경 이력을 한눈에 보기 어렵습니다. 의도하지 않은 xml 파싱 오류도 발생하구요. 물론 xml 은 변경이 유연한 장점이 있지만 의존성 데이를 구성하는 구조는 쉽게 변경되지 않습니다. 따라서 xml 이 아닌 테이블을 사용합니다.

# MasterControllerD.java
```java
package com.code5.fw.web;

import java.sql.SQLException;

import com.code5.fw.db.Sql;

/**
 * @author seuk
 *
 */
public class MasterControllerD {

	/**
	 * 
	 */
	private static String FORM_NO_01 = "MASTERCONTROLLERD_01";

	/**
	 * 
	 */
	private static String FORM_NO_02 = "MASTERCONTROLLERD_02";

	/**
	 * 
	 * [1]
	 * 
	 * @param KEY
	 * @return
	 * @throws SQLException
	 */
	Box getController(String KEY) throws SQLException {

		Box box = Box.getThread();

		// [2]
		box.put("KEY", KEY);

		// [3]
		return Sql.getSql().getTable(FORM_NO_01).getBox();
	}

	/**
	 * 
	 * [2]
	 * 
	 * @param KEY
	 * @return
	 * @throws SQLException
	 */
	Box getView(String KEY) throws SQLException {

		Box box = Box.getThread();

		// [2]
		box.put("KEY", KEY);

		// [3]
		return Sql.getSql().getTable(FORM_NO_02).getBox();
	}

}

```
- 처음 개발하는 DAO 입니다. DAO 는 MVC 패턴중 DBMS나 파일에 있는 모델(데이터)를 관리하는 역할을 합니다. DAO 를 통해 Table 또는 Box 형태로 모델을 생성하고 컨트롤러에 제공합니다.
- [1] [2] 컨트롤러와 뷰의 의존성 정보를 Box 로 가져옵니다. 가져온 의존성 정보는 의존성 주입에 사용됩니다.
- 필자는 DB 에 전달되는 데이터는 카멜표현법이 아닌 DB표현법을 사용합니다. 오타 가능성도 적고 DB 테이블에서 java 코드로 쉽게 복사도 가능합니다. 카멜표현법을 선호하는 분들에게 익숙치 않게 코드를 구현하는 걸 양해 바랍니다.