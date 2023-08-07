<details>
<summary>박상도</summary>
<div markdown="1">

# CS 스터디 1주차 질답

- Http는 Stateful 한가요?

→ Stateful 이란?

client랑 서버가 상태에 따른 통신을 나누어 reponse를 보내는 행위

http는 stateless형태를 띄고 있음

http는 stateless한 성격을 가진 프로토콜 이다

- TCP와 UDP의 차이점에 대해서 설명하기
TCP : Transmission Control Protocol의 약자 이므로 전송계층에서 사용됨
신뢰성 있는 데이터 전송ㅇ을 지원하는 연결 지향형 프로토콜. 일반적으로 TCP와 IP가 함께사용되는데 
UDP : User Datagram Protocol의 약자이고 비연결형 프로토콜이다
인터넷 상에서 서로 정보르 주고받을 때 정보를 보낸다는 신호나 받는 신호절차를 거치지 않고 보내는 쪽에서 일방적으로 데이터를 전달하는 통신 프로토콜입니다.

- Synchronous & Asynchronous와 Blocking & Nonblocking의 차이
Synchronous : 서버에 요청하면 동시에 처리하지 못하고 하나의 처리가 끝날 때 까지 기다렸다가
    
    Asynchronous : 서버에 요청을 실행 했을 떄 클라이언트에서 요청을 대기하지 않고 다른 작업을 할 수 있다.
    
    Blocking : 작업의 제어권을 다른사람에게 반환하지 않고 제어권을 가지고 있는 상태에서 동작을 처리 이후 제어권을 풀어준다.
    
    NonBlocking : 제어권을 가지지 않은상태에서 작업을 한다.
    
- 대칭키, 비대칭키 암호화 방식에 대해 설명

대칭키 : 암호화와 복호화에 사용하는 키가 동일한 키이다.
종류 : DES, 3-DES, AES, SEED, ARIA 등등

비대칭키 : 암호화와 복호화에 사용되는 키가 다르다.
종류 : RSA, DSA, a
- GET과 POST 차이를 설명
    
    GET : http Status로써 서버에 데이터를 요청하는 역할
    
    POST : Http status로써 서버에 데이터를 보내는 역할을 한다
   
- TCP/IP 프로토콜 4계층 종류와 설명
    
    # **응용 계층**
    
    응용 계층 (Application Layer) 프로토콜은 TCP/IP 프로토콜 (TCP IP protocol)의 범위에 포함되어 있습니다. 이러한 프로토콜은 앱에 구축되기 때문에 사용자가 상호작용하기 가장 쉬운 계층입니다. 응용 계층은 사용자 (사람 또는 소프트웨어)가 네트워크에 접근할 수 있도록 합니다. 게다가, 사용자 인터페이스를 제공할 뿐만 아니라 이메일, 원격 파일 접근 및 전송, 공유 데이터베이스 관리 등의 서비스를 제공합니다.
    
    메일 프로그램에서는 인터넷에서 전자우편을 보낼 때 이용하게 되는 표준 통신 규약인 SMPT (Simple Mail Transfer Protocol)를, 인터넷 브라우저는 웹 서버와 사용자의 인터넷 브라우저 사이에 문서를 전송하기 위해 사용되는 통신 규약인 HTTP (Hypertext Transfer Protocol) 등을 이용합니다. 이외에도 흔히 이용되는 응용 계층 프로토콜로는 파일 전송 규약 (File Transfer Protocol: FTP), 동적 호스트 설정 통신 규약 (Dynamic host Configuration protocol: DHCP), 간이 망 관리 프로토콜(Simple Network Management Protocol: SNMP) 등이 있습니다.
    
    # **전송 계층**
    
    ‘전송 계층 (Transport Layer)’이라는 이름에서 눈치채셨겠지만, 전송 계층은 전송을 담당하는 계층입니다. 전송 계층에는 TCP뿐만 아니라 사용자 데이터그램 통신 규약 (User Datagram Protocol: UDP)도 있습니다. UDP는 TCP보다 단순하며 다른 데이터에 비해 안전하게 보호되어야 할 필요가 없는 실시간 응용 프로그램에서 흔히 이용됩니다. UDP는 TCP보다 신뢰도가 낮고 오류 검출, 흐름 제어 등의 기능을 제공하지 않아 패킷을 빠르게 전송하는 응용 계층에서 이용되고 있습니다.
    
    TCP는 두 네트워크 사이에 연결을 형성하고 효율적인 작업을 위해 데이터를 작은 패킷으로 나눠서 데이터를 전송합니다. TCP는 연결형 서비스이지만, UDP는 비연결형 서비스입니다. TCP는 신뢰도가 높지만 속도가 느리고, 이에 비해서 UDP는 신뢰도가 낮지만 속도가 빠릅니다. TCP의 패킷 교환 방식은 가상 회선 방식인 반면, 반면에 UDP는 데이터그램 방식을 따르고 있습니다. TCP에서는 전송 순서를 보장하지만 UDP의 경우 전송 순서가 바뀔 수 있습니다.
    
    # **인터넷 계층**
    
    인터넷 계층 (Internet Layer) 프로토콜에는 IP뿐만 아니라 주소 변환 규약 (Address Resolution Protocol: ARP), 인터넷 그룹 관리 프로토콜 (Internet Group Management Protocol: IGMP), 인터넷 제어 메시지 프로토콜 (Internet Control Message Protocol: ICMP)도 있습니다. 인터넷 계층은 네트워크 간 데이터 패킷의 전송을 관리합니다.
    
    여기서 ARP는 네트워크 계층 주소와 링크 계층 주소 사이의 변환을 담당하는 프로토콜이며, IGMP는 그룹 멤버십을 구성하거나, 그룹 관리를 위한 프로토콜이며, ICMP는 인터넷 통신 서비스 환경에서 오류에 대한 알림과 관련된 메시지를 전달하는 목적의 프로토콜입니다.
    
    # **데이터 링크 계층**
    
    데이터 링크 계층 (Datalink Layer)은 데이터 전송의 최하위 계층으로, 네트워크 인터페이스 계층(Network Interface Layer)이라고도 부릅니다. 이 계층에서 하는 일은 데이터가 원하는 [[IP 주소](https://nordvpn.com/ko/what-is-my-ip/)](https://nordvpn.com/ko/what-is-my-ip/) (즉, 공유기)에 도달할 뿐만 아니라 해당 네트워크 내의 연결된 기기에 연결되어 있는지 확인하는 역할입니다. 데이터 링크 계층은 원하는 기기의 MAC 주소를 확인하고 이더넷 케이블 및 와이파이를 통한 데이터 전송을 관리하는 등의 작업을 담당합니다.
    
- IP란 무엇인가? IP의 풀네임 및 정의
(Internet Protocol) 인터넷에 연결이 되어 있는 모든 장치들을 식별 할 수 있도록 각각의 장비에 부여하는 고유 주소이다. 
IPv4/IPv6로 두가지 종류를 가지고 있으며 두 차이점은 32비트/64비트로 만들어 져 있다는 점이다.
Ipv4는 32비트방식으로 8비트씩 4자리로 연결이 되어있으며 . 으로 구분이 된다.
Ipv6는 64비트 방식으로 16비트씩 8자리로 연결이 되어있으며 : 으로 구분한다.

- 게이트 웨이란?
네트워크에서 다른 네트워크로 이동하기 위해 거쳐야 하는 지점이다.
서로 다른 네트워크를 연결해준다.

- HTTPS 프로토콜이란?
HTTP는 기본적으로 클라이언트와 서버 사이에서 데이터를 주고받는 통신 프로토콜이다. 그러나 HTTP에는 단점이 존재했는데 주고 받는 데이터가 전송될 때 암호화되지 않기 때문에 보안에 취약하다는 것이었다. 이러한 문제를 해결하기 위해 중요한 정보를 주고 받을 때 도난 당하는 것을 막게 하는 프로토콜이 생성되었다. 이를 HTTPS라고 한다. 기존의 HTTP를 암호화한 버전이 HTTPS가 된 것이다. SSL(Secure Socket Layer)이라는 프로토콜을 사용해 주고 받는 정보를 암호화한다. 이후 SSL은 TLS (Transport Layer Security)로 발전되어 현재는 SSL/TLS라는 단어를 혼용해서 사용하고 있다.

- ARP와 RARP 차이
ARP (Address Resolution Protocol) :  IP주소를 MAC주소로 변환해주기 위해 사용되는 동적 매핑 프로토콜이다.
목적지의 호스트 IP주소를 아는데 Mac주소를 모를 경우 사용하게 된다.

RARP(Reverse Address Resolution Protocol) : MAC주소를 IP주소로 변환해주기 위해 사용되는 동적 매핑 프로토콜이다.

- OSI7계층 각각의 의미와 순서
물리 계층 : 1계층 전송하는데 필요한 기능을 제공한다
데이터 링크 계층 : 2계층 송/수신을 확인하고, MAC Address로 통신한다
네트워크 계층 : 3계층 IP를 기반으로 데이터 전송 겅로를 설정한다.
전송 계층 : 4계층 TCP/UDP 포트 정보를 참조해 데이터를 전송한다.
세션 계층 : 5계층 통신 시스템의 사용자 간 연결을 유지하고 설정한다.
표현 계층 : 6계층 세션간의 주고받는 인터페이스를 일관성 있게 제공한다.
응용계층 : 사용자가 네트워크에 접근 할 수 있도록 서비스를 제공한다.

- 브라우저에 "[www.google.com](http://www.google.com/)" 입력하면 어떤일이 일어날까요? (웹 동작 순서? 원리?)
    
    1) local DNS → 루트 DNS 서버 → .com DNS 서버 → [google.com](http://google.com/) DNS 서버 순서대로 www.google.com에 해당하는 IP주소 요청하고, 있다면 그 서버에서 바로 주소를 받음
    2) TCP 통신을 통해 소켓 개방
    3) HTTP 프로토콜로 요청
    4) 라우팅 중 프록시 서버를 만나면 웹 캐시에 저장된 정보를 response 받음
    5) 프록시 서버를 만나지 못해 www.google.com를 서빙하는 서버까지 가면 요청에 맞는 데이터를 response로 전송함
    6) 브라우저의 loader가 해당 response를 다운로드 할지 말지 결정
    7) 브라우저의 웹 엔진이 다운로드한 .html 파일을 파싱해 DOM 트리를 결정
    8) .html 파싱중 script 태그를 만나면 파싱을 중단함
    9) script 태그에 있는 자원을 다운로드해 처리가 완료되면 다시 파싱 함
    10) CSS parser가 .css 파일을 파싱해 스타일 규칙을 DOM 트리에 추가하고 렌더 트리를 만듦
    11) 렌더트리를 기반으로 브라우저의 크기에 따라 각 노드들의 크기를 결정
    12) 렌더링 엔진이 배치를 시작(페인팅)
    
* RESTful API란 무엇인가요?
Rpresentational State Transfer
자원을 이름으로 구분하여 해당 자원의 상태를 주고 받는 모든 것을 의미
* CORS는 무엇인가요?
Cross-Origin Resource Sharing http 
주어진 헤더에 프로토콜과 도메인, 포트번호 셋 중 하나라도 다른 상태를 말한다.
* CSRF는 무엇인가요?
인증된 사용자가 웹 어플리케이션에 특정 요청을 보내도록 유도하는 공격행위이다.

</div>
</details>