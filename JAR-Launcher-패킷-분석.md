[ SECURITY 네트워크 패킷 포렌식 -최경철- ]을 참고하였습니다.

1. 전체 접속 현황

<a href="https://imgur.com/ljdnrXf"><img src="https://i.imgur.com/ljdnrXf.png" title="source: imgur.com" /></a>

2. 세 번째 세션

<a href="https://imgur.com/ndArSJV"><img src="https://i.imgur.com/ndArSJV.png" title="source: imgur.com" /></a>

접속 대상 서버는 csi.gstatic.com이며, 이에 대한 HTTP 응답코드는 204번으로 컨텐츠가 없다 라는 정보를 회신하고 있다.

3. 다섯 번째 세션

<a href="https://imgur.com/Ra24l3t"><img src="https://i.imgur.com/Ra24l3t.png" title="source: imgur.com" /></a>

서버는 lock.cmpxchg8b.com 이며 페이지는 testcase.html 이다. 응답코드는 304로 이미 한번이라도 접속했을 경우 사용되는 응답코드이다. 즉, 서버측에 해당 컨텐츠를 요청하지 않고 자신의 로컬에 저장되어 있는 캐쉬정보를 이용한 경우이다.

ㅁ GET /bb5eafbc6c6e67e11c4afc88b4e1dd22/testcase.html HTTP/1.1
ㅁ Host: lock.cmpxchg8b.com
ㅁ HTTP/1.1 304 Not Modified

위의 정보를 토대로 해당 페이지에 직접 접속하여 어떤 컨텐츠인지 확인한다.
URL > lock.cmpxchg8b.com/bb5eafbc6c6e67e11c4afc88b4e1dd22/testcase.html

* 서버가 사라졌다. ㄷㄷ;

4. 여섯 번째 세션

<a href="https://imgur.com/h5X4Nlv"><img src="https://i.imgur.com/h5X4Nlv.png" title="source: imgur.com" /></a>

[Follow Stream]에서 확인할 정보가 없으므로, 필터링을 통해 분석한다. 접속종료시 사용되는 [FIN,ACK]를 확인 할 수 있으며, "Destination unreachable" 및 "Host administartively prohibited"이라는 메시지를 ICMP에서 보내고 있다.

일반적으로 ICMP의 에러메시지 응답은 UDP와 관련된 정보이나, TCP에서 발생되고 있었으며, 여러가지 원인중 라우터(L3) 등에서 패킷필터링 정책으로 인해 차단되는 경우 해당 메시지가 전송 될 수도 있다.

5. 일곱 번째 세션

<a href="https://imgur.com/Q2bJSfP"><img src="https://i.imgur.com/Q2bJSfP.png" title="source: imgur.com" /></a>

OPTIONs 메소드 요청은 상대방 웹서버에서 지원되는 메소드를 확인하기 위한 방법 중의 하나이며, 서버에서 응답한 내용을 보면 GET, HEAD, POST, OPTIONS, TRACE와 같은 HTTP 메소드를 허용하고 있다는 것을 확인 할 수 있다.

<a href="https://imgur.com/I8odwOw"><img src="https://i.imgur.com/I8odwOw.png" title="source: imgur.com" /></a>

PROPFIND 메소드는 리소스 속성을 검색하기 위한 목적으로, 웹 파일 목록과 속성을 검색하는 역할을 제공한다. 만약 해당 메소드가 지원 되는 경우 207번을 회신하게 된다.

<a href="https://imgur.com/Xc3ZpXR"><img src="https://i.imgur.com/Xc3ZpXR.png" title="source: imgur.com" /></a>

GET 메소드로 calc.jar 파일을 요청하고 있으나, 서버측에서 304로 응답하였기 때문에 이미 1번 이상을 접속한 페이지일 것이다.

6. 여덟 번째 세션

<a href="https://imgur.com/JAKDM7q"><img src="https://i.imgur.com/JAKDM7q.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/x3snO13"><img src="https://i.imgur.com/x3snO13.png" title="source: imgur.com" /></a>

해당 세션을 분석하면 크게 3개의 부분으로 구분된다.

(1) calc.jar를 요청한다.

(2) 해당 요청에 대한 응답으로 200번을 회신했으므로 정상적으로 사용자에게 calc.jar를 다운 받았을 것이다.

(3) File Magic Number, PK Calc.jar 파일이 포함되어 있다.

<a href="https://imgur.com/w7wkWsM"><img src="https://i.imgur.com/w7wkWsM.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/3G7EdKZ"><img src="https://i.imgur.com/3G7EdKZ.png" title="source: imgur.com" /></a>

파일을 추출한 결과 jar 확장자에 대한 Magic Number(50 4B 03 04)라는 것을 확인 할 수 있으며, 실행결과 계산기가 실행되었다. 

<a href="https://imgur.com/eSEpyLs"><img src="https://i.imgur.com/eSEpyLs.png" title="source: imgur.com" /></a>

JAR 파일의 경우 자바 압축파일의 형태이므로, 압축해제 시 META-INF 폴더와 Main.Class 파일로 구성되어 있다라는 것을 확인 할 수 있다.

<a href="https://imgur.com/wZHy6Xg"><img src="https://i.imgur.com/wZHy6Xg.png" title="source: imgur.com" /></a>

자바의 경우, 소스파일인 *.java를 컴파일을 통해 실행파일인 *.class를 생성 할 수 있으며, class 파일을 jad라는 툴로 원래 소스 파일을 복원한다. 해당 폴더에 Main.jad란 파일이 생성된다.

<a href="https://imgur.com/RRJybo7"><img src="https://i.imgur.com/RRJybo7.png" title="source: imgur.com" /></a>

디컴파일된 결과인 Main.jad가 Main.java 파일이며, 해당 파일을 오픈해 보면. 윈도우 cmd.exe를 이용하여 calc.exe를 실행하도록 구성되어 있다.