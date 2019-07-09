[ SECURITY 네트워크 패킷 포렌식 -최경철- ]을 참고하였습니다.

파일전송 프로토콜(FTP) File Transfer Protocol은 TCP/IP 프로토콜을 가지고 서버와 클라이언트 사이의 파일 전송을 하기 위한 프로토콜이며, TCP/IP 프로토콜 테이블의 응용계층에 속한다.

FTP의 통신 방식은 접속 시 서버배너정보가 리턴되고, 접속 계정을 요구하는 User : 프롬프트가 떨어진다. 사용자는 계정을 입력하고 마찬가지고 패스워드를 요구하는 프롬프트가 떨어지고, 다시 입력하고 접속 프로프트가 떨어진다.

아래 실습에서는 FTP관련 Packet을 분석한다.

<a href="https://imgur.com/eoG3hL0"><img src="https://i.imgur.com/eoG3hL0.png" title="source: imgur.com" /></a>

어떤 IP에서 어떤 대상으로 접속했는지에 대한 전체정보를 보기 위해 [Statistics]의 [Conversations]을 클릭하여 상단 메뉴의 [TCP]를 확인하여 세션에 대한 정보를 확인한다.

해당 세션의 Port B가 21번(FTP)인 라인을 선택하여 [Apply as Filter]의 [Selected]의 [A<->B]를 선택한다. 

<a href="https://imgur.com/YbDTQiG"><img src="https://i.imgur.com/YbDTQiG.png" title="source: imgur.com" /></a>

해당 패킷의 이더넷 헤더를 살펴보면 목적지의 MAC 주소(Destination)과 송신지의 MAC 주소(Source)를 확인 할 수 있으며, IPv4 헤더에서는 헤더길이 정보(Header Length) 및 패킷소속 고유번호(Identification), Fragment Offset(조각의 순서), 패킷의 분할 유무를 알수 있는 Flag값과 패킷수명 최대홉수(TTL; Time to live), 헤더의 오류검증 정보(Header Checksum), Source(송신자 IP), Destination(수신자 IP)를 확인 할 수 있다.

<a href="https://imgur.com/TLi4QhT"><img src="https://i.imgur.com/TLi4QhT.png" title="source: imgur.com" /></a>

TCP 헤더에서는 송신자의 포트번호(Source Port), 수신자의 포트번호(Destination Port)와 순서를 나타내는 번호 Sequence Number, 다음에 수신할 데이터번호를 셋팅하는 Acknowledge Number(Sequence Number가 0이기 때문에 해당 패킷은 값이 없음), 헤더의 길이를 확인 할 수 있다.

<a href="https://imgur.com/I64Ryhd"><img src="https://i.imgur.com/I64Ryhd.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/zmVRJOu"><img src="https://i.imgur.com/zmVRJOu.png" title="source: imgur.com" /></a>

해당 필드에 포함된 FTP 관련 인증과 데이터전송정보를 파악하는 방법 중 [Follow TCP Stream] 명령어를 이용하는 방법이 있다. 이 방법을 사용하면 여러 패킷에 포한된 정보를 수집하여 FTP 인증에 사용하는 정보 및 명령어 등을 1개의 화면에서 보여준다.
