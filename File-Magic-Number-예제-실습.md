[ SECURITY 네트워크 패킷 포렌식 -최경철- ]을 참고하였습니다.

주제 : 와이어샤크를 통해 메신저 내용을 분석하거나 메신저를 통해 전송된 파일 등을 File Magic Number를 통해 추출한다.
방향 : 
1. [Conversations]를 통해 전체내용을 파악한다.
2. 세션별 [Follow Stream]을 통해 통신내용을 분석한다.
3. 세션별 [Follow Stream]으로 확인되지 않는 정보는 필터링을 통해 상세분석한다.

1. 전체내용 파악

<a href="https://imgur.com/f8XvWgn"><img src="https://i.imgur.com/f8XvWgn.png" title="source: imgur.com" /></a>

1-1. 첫 번째 세션

port 22은 TELNET 등의 평문 데이터를 보호하기 위해 암호화 처리하는 프로토콜이다. (꼭 다음에 암호회통신 네트워크 패킷 분석을 진행한다.) 

<a href="https://imgur.com/jX3UWAU"><img src="https://i.imgur.com/jX3UWAU.png" title="source: imgur.com" /></a>

[Follow Stream]을 통해 패킷 수집 내용을 확인 한 결과. 암호화되어 문자열 확인은 불가능 하다.

1-2. 두 번째 세션

port 80(HTTP)으로 접속한다는 것을 판단 할 수 있다. 

<a href="https://imgur.com/KcGY8hz"><img src="https://i.imgur.com/KcGY8hz.png" title="source: imgur.com" /></a>

[Follow Stream]을 확인해 보았지만 아무런 값이 없다. 이럴 경우 프로토콜 상세분석을 위해 해당 라인을 선택 후, [Apply as Filter]를 사용한다.

<a href="https://imgur.com/ZNycztW"><img src="https://i.imgur.com/ZNycztW.png" title="source: imgur.com" /></a>

192.168.1.2와 192.168.1.157간 세션을 맺는 과정과 세션을 종료하는 과정만 보일 뿐 데이터를 송/수신하는 과정이 없는 이상한 점을 발견할 수가 있다. 이는 전형적인 포트스캔의 특징이며, 단지 포트오픈여부를 확인하는 경우에 흔히 볼 수 있는 유형이다.

1-3. 세 번째 세션

port 443(HTTPS)으로 접속한다는 것을 판단 할 수 있다.

<a href="https://imgur.com/HkMKabN"><img src="https://i.imgur.com/HkMKabN.png" title="source: imgur.com" /></a>

[Follow Steam]을 사용하여 확인한 결과 HTTPS 통신임에도 불구하고 일부 문자열들을 확인 할 수 있다.

1-4 네 번째 세션

포트번호 만으로는 통신 방향을 확인 할 수 없으므로 필터링을 통해서 확인한다.

<a href="https://imgur.com/S9BOSYV"><img src="https://i.imgur.com/S9BOSYV.png" title="source: imgur.com" /></a>

192.168.1.159, 1272 포트에서  192.168.1.158, 5190 포트로 [SYN(연결요청] 플래그로 최초 통신을 요청하였으므로, 통신방향은 1272에서 5190 포트로 접속한다.

<a href="https://imgur.com/uqNUzhL"><img src="https://i.imgur.com/uqNUzhL.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/CoMC8Zz"><img src="https://i.imgur.com/CoMC8Zz.png" title="source: imgur.com" /></a>

[Follow Stream]으로 패킥내역들을 살펴본 결과 OFT2 및 recipe.docx등의 정보를 확인 할 수 있었다. OFT2, OFT2 Packet은 AOL Instant Messenger"라는 정보를 구글에서 확인 할 수 있다. 해당 구조를 Hex Dump를 통해 어떤 정보들의 조합인지 살벼본다.

<a href="https://imgur.com/nl9LC1H"><img src="https://i.imgur.com/nl9LC1H.png" title="source: imgur.com" /></a>

"PK"라는 문자열 Magic Number를 확인 할 수 있다. PCAP 포맷은 파일 포맷마다 고유의 Magic Number를 가지고 있어, 이를 통해 패킷 내에 포함된 파일 종류를 확인하고 추출해낼 수가 있다. 해당 PK 문자열 50 4b 03 04 14 00 06 00를 검색해보면 ZIP 및 OFFICE 등과 같은 파일 포맷이라고 판단 된다.

<a href="https://imgur.com/ELsDVZA"><img src="https://i.imgur.com/ELsDVZA.png" title="source: imgur.com" /></a>

이 패킷에서 파일(recipe.docx)를 추출하기 위해 파일 포맷을 [RAW]로 변환하여 recipe.docx라는 이름으로 저장한다. 파일을 저장 후 불필요한 부분(OFT2)을 삭제하면 파일을 추출 할 수 있게된다.

