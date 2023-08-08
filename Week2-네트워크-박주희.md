# 2회차 스터디

### OSI 7 Layer 또는 TCP/IP Layer에서 계층화하는 이유가 무엇인가요?

- 계층구조를 가짐으로써 데이터자체의 흐름을 각 구간별로 **데이터의 움직임**을 알 수 있

다. 또한 **트러블슈팅** 자체가 용이해지며 각기 다른 벤더사 와의 **호환성**도 해결될 수 있 다.

- TCP/IP 프로토콜이 OSI 모델보다 먼저 개발 되었다.
- 두 모델 모두 계층형 이라는 공통점을 가지고 있으며 TCP/IP는 인터넷 개발 이후 계속 표준화되어 신뢰성이 우수인 반면, OSI 7 Layer는 표준이 되기는 하지만 실제적으로 구현되는 예가 거의 없어 신뢰성이 저하되어있다.
- OSI 7 Layer는 장비 개발과 통신 자체를 어떻게 표준으로 잡을지 사용되는 반면에 실 질적인 통신 자체는 TCP/IP 프로토콜을 사용한다.
- 통신이 일어나는 과정을 단계 별로 파악할 수 있기 때문이다. 흐름을 한 눈에 알아보기 쉽고, 사람들이 이해하기 쉽고, 7단계 중 특정한 곳에 이상이 생기면 다른 단계의 장비 및 소프트웨어를 건드리지 않고도 이상이 생긴 단계만 고칠 수 있다.

> https://steady-coding.tistory.com/504

### 현대 웹 에서는 비연결성을 해결방법을 설명해주세요.

비 연결성: HTTP 요청과 응답을 한번 맺으면 연결을 바로 끊어낸다.

비 상태성 : HTTP는 요청과 응답을 교환하는 동안 상태를 저장하지 않는다. 따라서 HTTP 레벨 이전에 보냈던 리퀘스트나 리스폰스를 기억하지 못한다. 

쿠키와 세션

- 쿠키(비 상태성을 보완하기 위해 등장했다)
- 세션

을 활용한다

- HTTP 지속 연결(Persistent Connections)
    - 일정시간 동안 연결을 유지해서 요청과 응답이 모두 끝날때까지 연결해준다.
    - TCP 연결의 재사용
    - Connection : keep-alive : 서버의 HTTP요청시, 요청 message 헤더 추가

https://hudi.blog/cookie-and-session/

### 로드 밸런싱이란 무엇인가요

- 서가 처리해야할 업무 혹은 요청을 여러대의 서버로 나누어 처리하는 것을 의미한다.
- 한대의 서버로 부하가 집중되지 않도록 트랙픽을 관리하는 것이다.

서비스 규모에 대처하는 방법 :

- Scale - up : 기존의 서버 성능을 확장
- scale - out : 기존의 서버 성능과 동일하거나 낮은 성능의 서버를 증설

이때 scale - out의 경우 증설된 서버에 트래픽을 균등하게 분산해 주어야 한다.

이렇게 여러대의 서버로 분산해주는것을 로드 밸런싱 이라한다.

로드 밸런싱 기법

- 라운드 로빈
    - 서버에 들어온 요청을 순서대로 돌아가며 배정하는 방식
- 가중 라운드 로빈
    - 각각의 서버마다 가중치를 매기고 가중치가 높은 서버에 우선적 배분
- IP 해시
    - 클라이언트의 IP주소를 특정 서버로 매칭하여 요청을 처리하는 방식
    - 한 IP 동일 서버 접속 보장
- 최소 연결 방식
    - 요청이 들어온 시점에 가장 적은 연결을 가진 서버에 우선적 배분
    - 서버에 분배된 트래픽이 일정하지 않은 경우 적합
- 최소 응답 시간 방식
    - 가장 적은 연결 상태와 가장 짧은 응답 시간을 보이는 서버에 우선적으로 로드를 배분하는 방식

L4/ L7 로드 밸런싱 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f83f53d8-372a-4731-bca5-9e8d046a610b/Untitled.png)

[[로드 밸런싱에 대해 알아보자!](https://tecoble.techcourse.co.kr/post/2021-11-07-load-balancing/)](https://tecoble.techcourse.co.kr/post/2021-11-07-load-balancing/)

### 프록시에 대해서 설명해주세요

내부 네트워크에서 인터넷 접속을 할때에 빠른 액세스나 안전한 통신등을 확보하기 위한 중계서버이다.

- 개인정보 보호
- 접속 우회(다른나라에서 접속한것 처럼) → Proxy Chaining

**`포워드 프록시`**

- 클라이언트 대신 프록시 서버가 목적 서버에 통신해주는 구성을 포워드 프록시 라고 한다.
    - 장점
        - 캐시 저장 (엑세스 고속화 ) : 동일 리퀘스트 시에 캐시에 남아있는 정보를 준다
        - URL 필터링 :  엑세스 필터링을 제공

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5976d3cc-bf8a-4637-b8ab-fb0ab55b645f/Untitled.png)

`리버스 프록시` 

- 웹 서버쪽에 위치하여 클라이언트의 접근을 최초로 받아 리퀘스트에 해당하는 웹 서버에 배분해주는 역할
- 장점
    - 부담 분산
    - 캐시의 저장
    - 시큐리티 대책, 바이러스 대책

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ad948728-5b2f-475c-869e-a978bb788776/Untitled.png)

[[프록시(Proxy)란?](https://engineer-mole.tistory.com/288)](https://engineer-mole.tistory.com/288)

[[프록시(Proxy)란??](https://velog.io/@younghyun/%ED%94%84%EB%A1%9D%EC%8B%9CProxy%EB%9E%80)](https://velog.io/@younghyun/프록시Proxy란)

### 서브넷 마스크에 대해서 설명해주세요

IP 주소를 네트워크 및 호스트 주소와 분리한다.

서브넷: 네트워크의 성능개선을 위해 네트워크 관리자가 효율적으로 자원을 분배하는 것

서브넷 마스크를 활요해서 효율적으로 자원을 분리하고 네트워크 ID와 호스트 ID를 분리한다.

서브넷 마스크란 클래스리스 기반 IP 주소에서 네트워크 주소와 호스트 주소를 구분하기 위한 구분자이다.

[[IP란?, 클래스, 서브넷마스크, 공인IP/사설IP](https://lahezy.tistory.com/110)](https://lahezy.tistory.com/110)

### 매체 접근 제어 (Media Access Control)에 대해서 설명해주세요

[[맥 어드레스란 무엇인가? IP주소와 맥주소(MAC address) 차이, 맥 주소 확인하는 법 - 네트워크 기초](https://jhnyang.tistory.com/404)](https://jhnyang.tistory.com/404)

[[맥 주소(MAC Address)는 IP 주소처럼 추적 및 증거될까? 변경방법은? | Net x Hack](https://netxhack.com/network/mac-address-trace-evidence/)](https://netxhack.com/network/mac-address-trace-evidence/)

맥 어드레스는 컴퓨터 간에 데이터를 전송하기 위해 있는 컴퓨터의 물리적 주소로 각 기기에 지정된 고유한 주소이다. 

네트워크에 붙는 각 장비들은 48bit(6octet이 됩니다. octet이란 8개의 bit를 묶은 것을 말합니다.)의 주소를 갖게 되는데, 이 주소는 컴퓨터의 하드웨어이 랜카드 또는 네트워크 장비에 이미 고정되어 있는 주소이고 유일한 주소입니다.(전 세계에 유일한 주소)

이 주소를 바로 MAC Address라고 부르거나 하드웨어 주소라고 합니다.

따라서 모든 랜카드 하나하나마다 서로 다른 맥 어드레스가 있고 또 라우터나 스위치에도 맥 어드레스가 들어있습니다.

[[맥 어드레스(MAC Address)란 무엇일까?](https://velog.io/@jybin96/%EB%A7%A5-%EC%96%B4%EB%93%9C%EB%A0%88%EC%8A%A4MAC-Address%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%BC%EA%B9%8C)](https://velog.io/@jybin96/맥-어드레스MAC-Address란-무엇일까)

### patch put post의 차이

**POST(create)**

- 리소스의 생성을 담당한다.
- 요청시마다 새로운 리소스를 할당

**PUT(update)**

- 멱등성을 보장한다 (여러번 보내도 같은 리소스를 반환한다)
- 리소스의 생성과 수정을 담당한다.
- 수정시 전체를 덮어쓴다.

**PATCH**

- 수정만 담당하며 리소스의 일부분만 수정할때 사용한다. (일부만 업데이트)

[[RESTful한 세계에서의 POST와 PUT의 차이, 거기에 PATCH까지](https://velog.io/@53_eddy_jo/RESTful%ED%95%9C-%EC%84%B8%EA%B3%84%EC%97%90%EC%84%9C%EC%9D%98-POST%EC%99%80-PUT%EC%9D%98-%EC%B0%A8%EC%9D%B4-%EA%B1%B0%EA%B8%B0%EC%97%90-FETCH%EA%B9%8C%EC%A7%80)](https://velog.io/@53_eddy_jo/RESTful한-세계에서의-POST와-PUT의-차이-거기에-FETCH까지)

[[PUT vs PATCH & PUT vs POST](https://dev.to/mehmehmehlol/put-vs-patch-put-vs-post-56i9)](https://dev.to/mehmehmehlol/put-vs-patch-put-vs-post-56i9)

### TCP/IP 혼잡 제어 기법이 왜 사용되는가?

송신 측에서 보내는 데이터의 양이 라우터가 처리할 수 있는 양을 초과하면 초과된 데이터는 라우터가 처리하지 못한다. 송신 측은 초과된 데이터를 손실 데이터로 간주하고 계속 재전송하여 네트워크를 혼잡하게 한다. 이런 상황을 예방하기 위해 송신 측의 전송 속도를 적절히 조절하는 혼잡 제어 기법이 사용된다. 대표적으로 AIMD, Slow Start, 빠른 재전송, 빠른 회복 등이 있다.

- 수신측이 송신측 보다 처리속도가 느린경우 패킷 손실과 같은 문제가 발생할 수 있다. 흐름제어는 이와 같은 송신측과 수신측의 TCP버퍼크기 차이로 인해 생기는 데이터 처리 속도 차이를 해결하기 위한 기법이다.
1. STOP AND WAIT
2. Sliding Window
3. 윈도우 크기
4. 혼잡제어 기법
    1. AIMD
    2. slow start
    3. 빠른 재전송
    4. 빠른 회복
5. 혼잡 제어 정책

[[[네트워크] TCP/IP 흐름 제어 & 혼잡 제어](https://steady-coding.tistory.com/507)](https://steady-coding.tistory.com/507)

## TCP 연결 설정 과정과 연결 종료 과정의 단계가 다른 이유?

- 3-Handshaking과 4-Handshaking의 과정을 설명해주세요.

[💡 3-Handshaking과 4-Handshaking의 과정을 설명해주세요.](https://www.notion.so/3-Handshaking-4-Handshaking-4bcd2fd21dee4581834d27e913cce25c?pvs=21) 

3-way Handshaking

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ea6a0c52-399a-43cd-9d74-14fd57d4915b/Untitled.png)

1. 클라이언트는 서버에 접속하는 SYN 패킷을 보낸다. 이때 클라이언트는 SYN 패킷을 보내고 SYN/ACK 응답을 기다리는 SYN_SENT 상태, 서버는 Wait for Client 상태이다.
2. 서버는 SYN 요청을 받고 클라이언트에게 요청을 수락한다는 ACK와 SYN flag가 설정된 패킷을 발송하고 클라이언트가 ACK으로 응답하기를 기다린다. (서버 : SYN_RECEIVED상태)
3. 클라이언트는 서버에게 ACK를 보내고 연결이 이루어져 이제 데이터가 전송된다. (서버 : ESTABLISHED 상태)

- 4-way Handshaking
    
    세션을 종료하기 위해 수행되는 절차
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c2ff8897-91c5-438d-a3e3-164db223d62c/Untitled.png)
    
    1. 클라이언트가 연결을 종료하겠다는 FIN 플래그를 전송한다. (클라이언트 : FIN-WAIT)
    2. 서버는 FIN 플래그를 받고, 일단 확인 메시지 ACK를 보내고 자신의 통신이 끝날 때까지 기다린다.(서버 : CLOSE_WAIT)
    3. 연결을 종료할 준비가 되었다면, 연결 해지를 위한 준비가 되었음을 알리기 위해 클라이언트에게 FIN 플래그를 보낸다. (서버 : LAST-ACK)
    4. 클라이언트는 해지 준비가 되었다는 ACK를 보낸다. (클라이언트 : TIME_WAIT)
    
    [[네트워크]  3-way / 4-way Handshake 란?](https://bangu4.tistory.com/74)
    

- [💡 TCP의 연결 설정 과정(3단계)과 연결 종료 과정(4단계)이 단계가 차이나는 이유?](https://www.notion.so/TCP-3-4-73fda5c8b3bc4f7697567532049e3370?pvs=21)
    - Client가 데이터 전송을 마쳤다고 하더라도 Server는 아직 보낼 데이터가 남아있을 수 있기 때문에 일단 FIN에 대한 ACK만 보내고, 데이터를 모두 전송한 후에 자신도 FIN 메시지를 보내기 때문이다.
    
    [[[Network] TCP 프로토콜 연결/종료 과정](https://velog.io/@ragnarok_code/Network-TCP-%ED%94%84%EB%A1%9C%ED%86%A0%EC%BD%9C-%EC%97%B0%EA%B2%B0%EC%A2%85%EB%A3%8C-%EA%B3%BC%EC%A0%95)](https://velog.io/@ragnarok_code/Network-TCP-프로토콜-연결종료-과정)
    

### Q1: TCP의 연결 설정 과정(3단계)과 연결 종료 과정(4단계)이 단계가 차이나는 이유 ?

- Client가 데이터 전송을 마쳤다고 하더라도 Server는 아직 보낼 데이터가 남아있을 수 있기 때문에 일단 FIN에 대한 ACK만 보내고, 데이터를 모두 전송한 후에 자신도 FIN 메시지를 보내기 때문이다.

### Q2: 만약 Server에서 FIN 플래그를 전송하기 전에 전송한 패킷이 Routing 지연이나 패킷 유실로 인한 재전송 등으로 인해 FIN 패킷보다 늦게 도착하는 상황이 발생하면 어떻게 될까?

- 이러한 현상에 대비하여 Client는 Server로부터 FIN 플래그를 수신하더라도 일정시간(Default 240sec)동안 세션을 남겨 놓고 잉여 패킷을 기다리는 과정을 거친다. (TIME_WAIT 과정)

### Q3: 초기 Sequence Number인 ISN을 0부터 시작하지 않고 난수를 생성해서 설정하는 이유?

- Connection을 맺을 때 사용하는 포트(Port)는 유한 범위 내에서 사용하고 시간이 지남에 따라 재사용된다. 따라서 두 통신 호스트가 과거에 사용된 포트 번호 쌍을 사용하는 가능성이 존재한다. 서버 측에서는 패킷의 SYN을 보고 패킷을 구분하게 되는데 난수가 아닌 순차적인 Number가 전송된다면 이전의 Connection으로부터 오는 패킷으로 인식할 수 있다. 이런 문제가 발생할 가능성을 줄이기 위해서 난수로 ISN을 설정한다.

## LAN과 WAN의 차이

![https://change-words.tistory.com/entry/LAN-WAN](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/adca9922-34f4-4a03-ab08-5a2c076297f9/Untitled.png)

https://change-words.tistory.com/entry/LAN-WAN

### LAN (Local Area Network)

근거리 통신망 

예시로 공유기로 컴퓨터 스마트폰 등을 연결하는 형태가 랜 구성

외부의 WAN을 연결해서 가정 내부로 LAN 연결해주는 역할 

좁은 범위에서 사용되는 네트워크

속도가 빠르다.(가까운 컴퓨터 간의 통식)

오류가 적고 문제 발생시에도 해결이 수월하다.

### WAN(Wide Area Network)

광역 통신망

LAN + LAN

대표적으로 인터넷

ISP(인터넷 서비스 제공자)가 깔아둔 회선으로 연결해서 사용한다.

넓은 범위에서 사용되는 네트워크

속도가 LAN 대비 느리다(멀리있는 노드간의 통신)

오류가 많고 오류발생시 해결이 어렵다.

1. Lan<Man<Wan
2. Lan은 가정집이나 사무실 단위의 네트워크입니다.
3. Wan은 전국, 전세계적인 네트워크입니다.

### VPN

**VPN (Virtual Private Network)**:

- VPN은 공용 네트워크나 인터넷을 통해 안전한 개인 네트워크 연결을 제공하는 기술입니다.
- 보안성을 강화하기 위해 데이터를 암호화하고, 원격지에서 안전한 방식으로 회사 내 리소스에 접근할 수 있도록 합니다.
- 원격 근무자나 지리적으로 분산된 팀이 안전하게 회사의 네트워크에 접속하기 위해 자주 사용됩니다.
    
## Cookie와 Session의 차이

[[[WEB] Cookie와 Session으로 HTTP의 비연결성, 비상태성 보완하기](https://twofivezero.tistory.com/59)](https://twofivezero.tistory.com/59)

[[쿠키와 세션 (ft. HTTP의 비연결성과 비상태성)](https://hudi.blog/cookie-and-session/)](https://hudi.blog/cookie-and-session/)

쿠키와 세션을 이용하여 정보를 저장하게 하여 비 연결성을 해결 하였다.

### **쿠키 : 요청과 응답에 함께 실려가는 정보**

- 치명적인 단점: 헤더가 너무 무거움, 쿠키가 클라이언트에 저장되면서 민감한 개인정보를 해커에게 탈취되기 쉬움 (쿠키 아이디를 접속정보로 사용하는 경우 : 그냥 쿠키 아이디만 바꾸면 다른 사람 이름 등을 다 볼 수 있음, 서버에서 토큰을 관리함)
- 모든 요정에 쿠키 정보가 자동 포함된다.

⇒ 뭐야 쿠키 못쓰겠네 하고 세션이 나옴

- 그래서 간단한 정보들만 쿠키에 저장한다(웹 페이지 다크모드 같은..)

### **세션** **: 브라우저로 웹 서버에 접속한 시점부터 종료하는 시점까지의 일을 하나의 상태로 간주해서 일정하게 유지하는 기술. (쿠키를 사용하는데 서버에서 데이터를 유지하게 하는 방법)**

- 뭐야 세션 어떻게 생성하는데?
    1. 사용자가 요청을 바디에 포함시켜서 서버로 보낸다. 
    2. 서버에서는 이를 식별해서 세션 id를 생성하고 이를 헤더에 set-cookie필드에 실어서 보낸다.
        1. (Spring 에서는 UUID를 이용해서 생성하여 보낸다) 
        2. 서버는 클라이언트에 세션 id만 쿠키에 담아 전달, 클라이언트는 쿠키 저장소에 쿠키 보관
        3. **회원과 관련된 정보는 클라이언트에게 전달하지 않는다.**
        4. **UUID를 이용해서 생성한 추정 불가능한 세션 ID만 쿠키를 통해 전달한다**
    3. 클라이언트는 이를 저장하고 매 요청마다 세션아이디를 싫어서 보낸다
    
    ⇒ 근데 만약 탈취 되면 똑같은거 아니야? → 세션의 만료시간을 설정해서 일정시간이 지나면 사용하지 못하게 한다.**[세션 타임아웃]** → 다양한 사용자 접근 가능(여러 사용자의 세션을 모두 저장하지 않아도 돼서) 
    
- 요즘은 웹페이지를 종료하지 않는다 세션이 끝난걸 어떻게 알지? 그냥 막 종료시키면 클라이언트가 싫어하지 않을까? ⇒ 보통의 접속시간에서 30분정도로 시간을 설정하고 해당 시간동안 접속하지 않으면 세션을 삭제하는 방식으로 진행한다.

## DNS서버란?

### **도메인**

![스크린샷 2023-02-10 오후 6.54.16.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/026e6758-2c4f-48dd-a2c0-861148d55c21/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-02-10_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_6.54.16.png)

ip주소를 일정한 규칙에 따라 문자형태로 표현하여 **사이트의 이름을 지정**하는것

웹 브라우저를 통해 특정 사이트에 진입할 때, IP 주소를 대신하여 사용하는 주소

- 구글 :  [www.google.com](http://www.google.com/)…………

<aside>
💡 hosting : 사이트가 위치할 공간을 빌리는것
</aside>

### **DNS** (Domain Name System)

- 도메인 이름을 IP주소로 변환하거나 IP주소를 도메인 이름으로 변환하는 일을 수행할 수 있도록 개발된 데이터 시스템
- DNS 서버를 통해서 숫자로 이루어진 IP 주소와 일정한 형식을 가진 도메인을 매핑시킨다.
- 이를 통해서 웹 사이트를 편리하게 이용할수 있게 되었다.
- 즉, 전화번호부와 같은 기능
- DNS서버에서 이름을 IP주소로 변환하여 도메인 이름을 웹 브라우저에 입력할 때 최종 사용자를 어떤 서버에 연결할 것인지 제어한다. 이 요청을 쿼리라고 부른다.

- 종류
    1. Local DNS 서버
        - URL에 도메인 이름을 입력했을 때 가장 먼저 탐색되는 DNS서버
        - 자신의 컴퓨터 [[ISP](https://nittaku.tistory.com/8)](https://nittaku.tistory.com/8)가 local DNS 서버를 담당하고 있다.
        - ex) SK 브로드밴드 등 인터넷 제공 업체의 DNS 서버에 DNS쿼리를 보내는 것
    2. Root DNS 서버
        - ICANN이 직접 관리하는 서버로, TLD, DNS 서버 IP를 저장해 두고 안내하는 역할
    3. TLD DNS 서버
        - 도메인 등록 기관이 관리하는 서버
    4. Authoritative DNS 서버
        - 실제 개인 도메인과 IP 주소의 관계가 기록, 저장, 변경되는

[[[네트워크] DNS - local DNS server](https://hi-guten-tag.tistory.com/380)](https://hi-guten-tag.tistory.com/380)
