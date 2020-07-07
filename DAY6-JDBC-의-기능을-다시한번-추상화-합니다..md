이번장에서는 DBMS 사용을 위한 Transaction 코드를 구현합니다. 트랜잭션은 한번에 수행되어야 할 연속적인 연산을 의미하는데  DML 인 SQL 을 개발하고 JDBC 라이브러리를 사용 Transaction 을 실행합니다.


Transaction 은 그림처럼 5개의 상태로 구분하지만 JDBC 를 사용 프로그램 할때는 [1] Connection 객체 생성 [2] Connection 객체를 이용 SQL 실행 [3] Connection 객체 의 commit or rollback  3단계로 줄일 수 있습니다.


먼저 Transaction 을 3단계로 줄였으니 Connection 을 생성하는 getConnection 메소드만 추상화 하고 commit, rollback 을 수행하는 메소드는 구현합니다.  DBMS 종류나 Connection 유형이 변하더라도 getConnection 에서만 변경되는 코드를 구현하면 됩니다. 


DAY5 부터는 DBMS 를 사용합니다. DBMS 는 오라클, MySql, 몽고DB 등 어느걸 사용해도 무방합니다. DBMS 솔류션은 다르더라도 JDBC 드라이버라는 인터페이스를 통해 일관되게 사용할 수 있기 때문입니다. 따라서  필자는 MySql 을 사용합니다. 가지고 계신 DBMS 에 맞게 getConnection 을 재구현 하세요.


DBMS 는 MySQL 를 사용하기로 결정했지만 다른 문제가 있습니다. Connection 객체를 생성하는건 큰 비용이 드는 작업입니다. 멀리 있는 DBMS 의 연결부터 시작해 인증까지 시간이 소요됩니다. 그래서 WAS 에서는 Connection 을 재사용하는 정책을 쓰고 있습니다. WAS 에서 동시에 처리되는 쓰레드 수 만큼 Connection 을 생성하고 POOL 에 등록하고 Connection 생성 요청이 생길때 새로운 Connection 객체를 생성하는게 아닌 POOL 에 등록된 Connection 를 제공합니다.


따라서 Transaction 을 상속받고 getConnection 을 구현한 클래스 Transaction_MYSQL_JDBC, Transaction_MYSQL_POOL 2개를 만듭니다.  Transaction_MYSQL_POOL 는 WAS 에서 사용될 객체이고 Transaction_MYSQL_JDBC 는 테스트 모듈이나 독립적인 프로그램에서 사용될 Transaction 객체입니다.


Transaction 을 추상화 하고 Transaction 을 구현한 클래스를 만들었으니 비즈니스로직에 사용할 수 있도록 구현하겠습니다. AOP 개념을 적용 Transaction 을 횡단관점으로 적용하겠습니다.


TransactionContext 는 개발자가 Transaction 에 신경쓰지 않아도 비즈니스로직을 쉽게 구현할 수 있게 해주는 클래스입니다. Transaction 의 생성 Transaction 사용 그리고 commit 과 rollback 의 실행등을 ThreadLocal 을 이용 개발자에게 자동으로 제공됩니다.


Box 를 구현한 패턴과 같이 TransactionContext 클래스를 MasterController 에 적용합니다. MasterController 는 WAS 실행을 해야지만 수행할 수 있는 프로그램이고 WAS 는 Connection  POOL  을 사용하기 때문에 TransactionContext 이 제공하는 Transaction 은 Transaction_MYSQL_POOL 을 사용한다고 지정합니다.


이글을 보시는 분들중에는 하나의 WAS 에 여러개의 DBMS 를 사용하는 분들도 있습니다. 그리고 업무에 따라 2개 이상의 Connection 을 사용해야 하는 경우도 있습니다. 
 물론 여러개의 DBMS 솔류션, 여러개의 Connecion 요구사항을 프레임웍 차원에 구현할 수 있습니다. ThreadLocal 을 여러개 설정한다거나 Transaction 객체를 직접 생성 2개 이상의 트랜젝션처리를 할 수 있습니다.


하지만 하나의 서비스는 하나의 DBMS 만 사용하도록 변경해야 합니다. 비즈니스로직을 구현할때 사용되는 자원이 간단해질수록 개발자는 비즈니스로직에만 집중할 수 있습니다.


MCI, MSA 등의 기술을 사용 분산처리시스템을 쉽게 구축할 수 있습니다. 가상화 기술은 경량화된 컨테이너 개념으로 발전되 쉽게 WAS 를 생성하고 여러개의 WAS 를 하나로 묶을 수 있습니다.
하나의 WAS 는 하나의 DBMS 만 사용하도록 구성합니다. 지금 만들고 있는 프레임워크의 제약입니다.
