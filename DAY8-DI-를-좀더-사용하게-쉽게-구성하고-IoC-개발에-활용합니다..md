DAY7 에서 init.properties 를 이용해 의존성 정보를 기록하고 기록된 의존성 정보에 따라 의존성을 주입하는 코드를 개발했습니다. 그런데 properties 파일은 한번 읽으면 의존성 정보를 변경하기 어려운 특성이 있습니다. 따라서 이번장에서는 properties 가 아닌 DB 테이블 통해 의존성 정보를 관리하겠습니다. 그리고 관리되는 의존성 정보로 IoC(제어의 역전) 개념을 구현하겠습니다.

# CLASS_METHOD
```DB
DROP TABLE FW_SQL;
DROP TABLE FW_CONTROLLER;
DROP TABLE FW_SQL;


CREATE TABLE FW_SQL (
KEY PRIMARY KEY
, SQL
);

INSERT INTO FW_SQL VALUES (
'MASTERCONTROLLERD_01'
, 'SELECT
URL
, CLASS_NAME
, METHOD_NAME
FROM FW_CLASS_METHOD
WHERE URL = [URL]'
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


CREATE TABLE FW_CONTROLLER (
URL PRIMARY KEY
, CLASS_NAME
, METHOD_NAME
);

-- fdjkfdjaskl
INSERT INTO FW_CONTROLLER VALUES (
'comm00201'
, 'com.code5.biz.comm002.Comm002'
, 'comm00201'
);

CREATE TABLE FW_VIEW (
KEY PRIMARY KEY
, JSP
);


INSERT INTO FW_VIEW VALUES (
'comm00201'
, '/WEB-INF/classes/com/code5/biz/comm002/jsp/comm00201.jsp'
);
```

# 