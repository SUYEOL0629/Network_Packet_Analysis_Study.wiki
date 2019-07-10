
[ SECURITY 네트워크 패킷 포렌식 -최경철- ]을 참고하였습니다.

TCP 스캔은 3-way handshaking을 이용하여 포트 오픈여부를 확인하는 기법이며, UDP 프로토콜은 포트가 닫혀있는 경우 ICMP Unreachable 메시지를 통해 해당포트가 닫혀있음을 알리게 된다.

TCP 프로토콜은 상대방에게 정확하게 데이터를 전달할 수 있다는 점인데, 데이터를 정확하게 전달하기 위해서는 세션연결이 필수 적이다. 반면 UDP 프로토콜은 데이터 전달에만 목적이 있기 때문에 세션연결이 필요하지 않다.

1. TCP 포트스캔 패킷분석

<a href="https://imgur.com/OfMy0WC"><img src="https://i.imgur.com/OfMy0WC.png" title="source: imgur.com" /></a>

다수의 세션에 대해 [Follow Stream]을 확인하여도 오고간 데이터가 없기 때문에 문자열을 확인 할 수 없다. 첫 번째 패킷에 대해서 상세내용을 확인해 보면 192.168.0.112의 4482 포트에서 192.168.0.15 포트 1번에 [SYN, 연결 요청] 0x02 플래그를 이용하여 최초접속을 시도했으며, 그에대한 응답으로 [RST,ACK ; 강제 세션종료, 응답] 0x14 플래그를 세팅하여 회신하였다.

1-1. Port 25, SMTP 포트

<a href="https://imgur.com/IO2gXc7"><img src="https://i.imgur.com/IO2gXc7.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/lBck4yL"><img src="https://i.imgur.com/lBck4yL.png" title="source: imgur.com" /></a>

[Follow Stream]을 확이해 보면 "220 Welcome trinitsoft"라는 문자열을 확인 할 수 있으며, 해당 세션에 대한 필터링을 적용하면 TCP 3-way handshaking (세션연결) 이후 즉시 세션해제 과정이 수행되는 것을 확인 할 수 있다.

1-2 TCP 플래그 필터링을 통한 분석

<a href="https://imgur.com/MRcLsL9"><img src="https://i.imgur.com/MRcLsL9.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/CUlxtzE"><img src="https://i.imgur.com/CUlxtzE.png" title="source: imgur.com" /></a>

공격성공의 여부를 분석하기 위해서는 TCP 3-way handshaking 기법대로 확인 한다. 이중 [SYN,ACK] 플래그를 필터링 한다. 상단의 메뉴에서 [expression] 창을 팝업시켜 TCP 항목의 syn과 ack를 선택하여 relation 값은 "==", Value 값은 "1(True)"을 클릭하고 두개의 플래그가 같이 있어야 하기 때문에 &&(AND 조건)이 들어가야 한다.
> tcp.flags.syn == 1 && tcp.flags.ack == 1

공격 실패의 여부에서는 [RSK, ACK] 0x14로 응답되는 패킷을 필터링 한다.
> tcp.flags.rsk == 1 && tcp.flags.ack == 1

1-3 UDP 프래그 필터링을 통한 불석

<a href="https://imgur.com/H5oBHmA"><img src="https://i.imgur.com/H5oBHmA.png" title="source: imgur.com" /></a>

UDP 프로토콜은 TCP 처럼 세션접속 과정은 없으나, ICMP 프로토콜이 보인다. 이는 응답 메시지로 ICMP 프로토콜에서 Port Unreachable이라는 메시지를 보내고 있으며, 즉 3계층(L3)에 존재하는 ICMP 프로토콜에서 포트가 오픈되어 있지 않다라는 메시지를 대신 처리해 준다.

추출하기 위한 방법으로는 4가지 절차로 접근한다.

(1) 접속자 IP 필터링
(2) 서버 IP 필터링
(3) 프로토콜 UDP 필터링
(4) 프로토콜 ICMP 필터링

<a href="https://imgur.com/xs5haif"><img src="https://i.imgur.com/xs5haif.png" title="source: imgur.com" /></a>

pcap 파일에 여러 IP가 섞여있으므로, 해당 접속자와 수신자 IP만을 따로 필터링 할 필요가 있으며, 여러 프로토콜이 섞여 있으므로 UDP만을 필터링 한다. 또한 마지막으로 접속 실패여부를 판단하기 위해 ICMP 프로토콜 만을 필터링 한다.
> ip.src == 192.168.0.112 && ip.dst == 192.168.0.15 && udp && icmp

UDP 포트 스캔에 성공 하였을 시에는 icmp 프로토콜을 사용하지 않기 때문에 icmp 프로토콜을 사용하지 않는다(not)을 추가한다.
> ip.src == 192.168.0.112 && ip.dst == 192.168.0.15 && udp && not icmp

