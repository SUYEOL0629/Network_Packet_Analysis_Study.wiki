[ SECURITY 네트워크 패킷 포렌식 -최경철- ]을 참고하였습니다.

텔넷(TELNET)은 Telecommunication Network Protocol의 약자로, 원격지 컴퓨터를 액세스하기 위한 사용자 명령들과 TCP/IP 기반의 프로토콜을 말한다.

TELNET의 통신방식은 아래와 같다.
(1) 접속시 서버 배너정보가 리턴된다.
(2) 접속 계정을 요구하는 login 프롬프트가 떨어진다.
(3) 계정을 입력한다.
(4) 패스워드를 요구하는 Password 프로프트가 떨어진다.
(5) 패스워드를 입력한다.
(6) 접속시간과 함께 프롬프트가 떨어진다. (접속시간을 알 수 있다.)

해당 .PCAP 파일을 오픈 후, 어떤 프로토콜이 있는지 확인한다.

<a href="https://imgur.com/N16tSrs"><img src="https://i.imgur.com/N16tSrs.png" title="source: imgur.com" /></a>

TELNET의 PORT는 23번이며 TELNET 프로토콜을 이용하여 통신하였단 것을 확인 할 수 있다.

<a href="https://imgur.com/GUWdwS1"><img src="https://i.imgur.com/GUWdwS1.png" title="source: imgur.com" /></a>

192.168.0.2 에서 19.168.0.1 23번 포트로 요청하였으며 이에 대해서 다시 응답,연결 하였으며 이에대해 다시 응답 한 것을 보아 3 Way Handshaking이 이루어 졌다. 세션이 연결되었다 확인 할 수 있다.

<a href="https://imgur.com/UmrziVJ"><img src="https://i.imgur.com/UmrziVJ.png" title="source: imgur.com" /></a>

또한 269~272번 라인을 살펴보면 TELNET 프로토콜을 종료하기 위해 서로 통신한 패킷을 확인 할 수있다. 정상적으로 세션이 종료될 때에 통신을 먼저 시작한 쪽에서 먼저 FIN+ACK 방식을 통해 요청하며 상호간 합의하는 식으로 통신종료를 하게된다.

와이어샤크의 관련패킷을 조합하여 관련내용을 제공하는 [Follow Stream] 기능을 사용하여 살펴본다.

<a href="https://imgur.com/YLhiWR7"><img src="https://i.imgur.com/YLhiWR7.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/xXpAmM4"><img src="https://i.imgur.com/xXpAmM4.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/0CbGvh4"><img src="https://i.imgur.com/0CbGvh4.png" title="source: imgur.com" /></a>

관련 패킷을 살펴본 결과, echo 현상으로 1개의 문자열이 2개로 보이고 있다.

fake라는 계정으로 접속하였으며 암호는 user를 입력하였다. 또한 ls 및 ls -al 명령어를 사용하여 디렉토리 목록들을 살폈으며, /sbin/ping www.yahoo.com 명령어를 입력하여 해당 주소에 PING 요청, exit 명령어로 TELNET 통신을 종료하였다.


