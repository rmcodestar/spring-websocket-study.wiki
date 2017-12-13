# [Spring Websocket in a tomcat cluster ](https://www.google.co.kr/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwikjK2t-IbYAhUCoZQKHYj2DGsQFggpMAA&url=https%3A%2F%2Fstackoverflow.com%2Fquestions%2F26853745%2Fspring-websocket-in-a-tomcat-cluster&usg=AOvVaw2dAZV3mI3tDn0ED_UDdryo)

### 수평 적으로 WebSocket 앱 확장 

 WebSocket 연결이 설정되면 서버는 클라이언트와의 연결을 유지하여 양방향으로 데이터를 교환 할 수 있어야합니다. 클라이언트가 "/topic/public.messages"와 같은 대상을 청취 할 때 클라이언트가이 대상에 가입되어 있다고합니다. Spring에서 simpleBroker 접근 방식을 사용하면 구독이 메모리에 보관되므로 Client1이 ServerA에서 서비스를 제공하고 ServerB에서 제공하는 ClientS2에 WebSocket을 사용하여 메시지를 보내려면 어떻게됩니까? 당신은 이미 그 해답을 알고 있습니다! Server1은 Client2의 가입에 대해 알지 못하기 때문에 메시지는 Client2에 전달되지 않습니다.

  따라서 이 문제를 해결하려면 다시 WebSockets 구독을 외부화해야합니다. STOMP를 서브 프로토콜로 사용하면 외부 STOMP 브로커 역할을 할 수있는 외부 구성 요소가 필요합니다. 이 작업을 수행 할 수있는 도구가 많이 있지만 RabbitMQ를 제안합니다. 이제는 Spring의 설정을 변경하여 메모리 내에서 subscription을 유지하지 않도록해야합니다. 대신 구독을 외부 STOMP 중개자에게 위임합니다. enableStompBrokerRelay와 같은 몇 가지 기본 구성으로이 작업을 쉽게 수행 할 수 있습니다. 중요한 점은 HTTP 세션이 WebSocket 세션과 다른 점입니다. Redis에서 HTTP Session을 저장하기 위해 Spring Session을 사용하면 WebSocket을 수평 확장하는 것과 아무런 관련이 없습니다.

필자는 RabbitMQ를 Full External STOMP Broker로 사용하는 Spring Boot (그리고 훨씬 더 많은 것)와 함께 완벽한 웹 채팅 응용 프로그램을 작성했습니다. GitHub에 공개되어 있으므로 복제하고 컴퓨터에서 응용 프로그램을 실행하고 코드 세부 정보를 확인하십시오.

WebSocket 연결이 끊어 질 때 Spring이 할 수있는 일은별로 없습니다. 사실 재 연결은 재 연결 콜백 함수를 구현하는 클라이언트 측에서 요청해야합니다 (예 : WebSocket 핸드 셰이크 흐름, 클라이언트가 서버가 아닌 핸드 셰이크를 시작해야 함). 이 부분을 투명하게 처리 할 수있는 클라이언트 측 라이브러리가 있습니다. 그건 SockJS 사건이 아닙니다. 채팅 응용 프로그램에서이 재 연결 기능도 구현했습니다.