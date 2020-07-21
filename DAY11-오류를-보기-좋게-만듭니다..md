어느덧 프레임워크를 이용해 비즈니스 로직을 구현할 정도로 프레임워크 코드를 만들었습니다. 

![](https://postfiles.pstatic.net/MjAyMDA3MjFfMTg0/MDAxNTk1MzM0MDU1MDQz.zlbFoDkSqoj4XPpXh-5iJTVk7MQtnd0W_4JeZ_2tgoEg.o7amQ3_3vUrSpWxQCeeO1T8rnkM-xPbqNBacrCBGLqMg.PNG.skmpro/image.png?type=w966)

- 사용자는 내부 서버 오류, 특히 500 에러를 보기 싫어합니다. 완성되지 않은 서비스로 생각할 수 있습니다.
- 에러정보로 공격에 필요한 정보를 얻을 수 있습니다. 서버는 tomcat 을 사용하고 있고 com.code5.fw 패키지를 사용하는 프로그램임을 알 수 있습니다. tomcat 서버와 com.code5 프레임워크 취약점을 노려 공격할 가능성이 있습니다.