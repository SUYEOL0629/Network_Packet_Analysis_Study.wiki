[ SECURITY 네트워크 패킷 포렌식 -최경철- ]을 참고하였습니다.

메일전송에 사용되는 프로토콜인 전자 우편 전송 프로토콜(Simple Mail Transfer Protocol, SMTP)은 인터넷에서 이메일을 송/수신하기 위해 이용되는 프로토콜이며, TCP 25번 포트를 사용한다. 

SMTP는 텍스트 기반의 프로토콜로서 요구/응담 메시지뿐 아니라 모든 문자가 7bit ASCII로 되어있어야 한다고 규정되어 있다. 이 때문에 문자 표현에 8비트 이상의 코드를 사용하는 언어나 첨부파일과 자주 사용되는 각종 바이너리는 마임(MIME)이라고 불리는 방식으로 변환되어 전달된다.

주제의 587 Port, 587번 포트의 목적은 내부망에서 보안을 위해 SMTP(메일) 포트 25번을 차단하는 경우에 사용할 수 있는 대체 포트이다.


1. 첫 번째 세션 & 두 번째 세션

<a href="https://imgur.com/RSykttd"><img src="https://i.imgur.com/RSykttd.png" title="source: imgur.com" /></a>

통신방향은 19.168.1.159의 1036포트에서 64.12.102.142의 587 포트(SMTP 대체용)으로 짐작 할 수있다.

<a href="https://imgur.com/sPZDkMR"><img src="https://i.imgur.com/sPZDkMR.png" title="source: imgur.com" /></a>

첫 번째 세션에서는 메일서버에 접속하는 과정과 사용자간 메일을 전송하는 과정을 볼 수 있다. 서버 접속계정 및 암호는 base64 형태로 인코딩 되어있으므로, Cygwin을 이용하여 디코딩한 후 원래의 값을 확인 해 볼 수 있으며, 

<a href="https://imgur.com/6G2iOgZ"><img src="https://i.imgur.com/6G2iOgZ.png" title="source: imgur.com" /></a>

두 번째 세션은 서버 접속과 내용의 중간 부분에 attachment 및 filenaem = secretrendezvous.docx라는 내용을 통해 파일이 첨부되었다라는 사실을 확인 할 수 있다.

<a href="https://imgur.com/okSxfC6"><img src="https://i.imgur.com/okSxfC6.png" title="source: imgur.com" /></a>

Cygwin의 경로는 설치 디렉토리이며, 실행시켰을 때의 기본 위치는 home 디렉토리이다.

<a href="https://imgur.com/JBYR9TH"><img src="https://i.imgur.com/JBYR9TH.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/xa74LVv"><img src="https://i.imgur.com/xa74LVv.png" title="source: imgur.com" /></a>

<a href="https://imgur.com/IHrr3gv"><img src="https://i.imgur.com/IHrr3gv.png" title="source: imgur.com" /></a>

Cygwin에서 제공하는 base64.exe 실행파일을 이용하여 디코딩 한다. 추출된 raw data를 메모장에 복사하여 첨부파일로 추정된 확장자로 변경한다. Cygwin사용법은 Cygwin --help 명령어로 확인 할 수 있으며 디코딩 할 데이터에 공백란(한줄 띄어진 곳)을 무시하고 코딩해주기 위해서 -i 값을 사용 하였으며, 사용된 명령어는 아래와 같다
> base64.exe -d -i *.docx > *_1.docx

