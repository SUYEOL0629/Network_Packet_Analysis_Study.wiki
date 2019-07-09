
[ SECURITY 네트워크 패킷 포렌식 -최경철- ]을 참고하였습니다.

HTTP 패킷 내에 포함된 그림파일을 추출하는 방법인데, 와이어샤크의 기본기능과 NetworkMiner라는 툴을 이용하여 파일을 추출한다. 

1. 컨텐츠 분석

<a href="https://imgur.com/80pll71"><img src="https://i.imgur.com/80pll71.png" title="source: imgur.com" /></a>

[Conversations] 메뉴를 통해 전체적인 세션정보 확인. 모든 통신은 80번 포트 HTTP 접속 형태이며, [Follow Stream]을 보면 웹 페이지 접속정보만 확인할 수 있다.

2 와이어샤크의 HTTP 파일추출 기능

<a href="https://imgur.com/tIDKUvr"><img src="https://i.imgur.com/tIDKUvr.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/rNfrysc"><img src="https://i.imgur.com/rNfrysc.png" title="source: imgur.com" /></a>

와이어샤크 메뉴 중 상단 [File] 의 [Export]의 [Objects]의 [HTTP]메뉴를 클릭하면 HTTP 관련된 접속정보를 접속순대로 제공한다. 2번째 필드에 "Content Type"으로 접속한 페이지의 종류를 알려주고 Image/jpeg 부분이 패킷 내에 포함된 그림파일임을 알 수 있다.

3. NetworkMiner 툴을 이용한 파일 추출

<a href="https://imgur.com/P5jcBNp"><img src="https://i.imgur.com/P5jcBNp.png" title="source: imgur.com" /></a>

NetworkMiner는 PCAP 세션을 분석하여 통신내용 및 통신내용 중 파일 등을 추출할 수 있는 기능과 와이어샤크와 같이 직접 패킷을 수집할 수 있는 기능을 가진 툴이다.

<a href="https://imgur.com/fJyJfiG"><img src="https://i.imgur.com/fJyJfiG.png" title="source: imgur.com" /></a>

해당 통신내용(패킷) 중 파일들 추출하기 위해서 해당 하인 선택 후, 마우스 오른 쪽 버튼을 클리하여 [Open Folder]를 클릭하여 추출 할 수 있다. 경로는 (NetworkMiner 설치 경로)\NetworkMiner_2-4\AssembledFiles\10.1.1.1\TCP-80\Websidan\images
이다.

<a href="https://imgur.com/nuassLw"><img src="https://i.imgur.com/nuassLw.png" title="source: imgur.com" /></a>

[Image] 메뉴에서는 웹 서버에 요챙했던 모든 그림파일들이 추출되어 있으며, 직접 확인해 볼 수 있다.