
[ SECURITY 네트워크 패킷 포렌식 -최경철- ]을 참고하였습니다.
[ http://www.ktword.co.kr/abbr_view.php?m_temp1=1889 ]을 참고하였습니다.

1. TCO의 Flow Control

1-1. TCP헤더필드 중 Window와 해당 필드를 이용한 flow control에 대해.

Window 필드는 수신자측에서 수신할 수 있는 최대바이트 수로서, 데이터의 흐름을 제어하기 위해 사용된다. 예를 들어 윈도우의 크기를 0으로 설정하는 경우, 송신자의 패킷전송을 중지시킬 수 있으며, 필요에 따라 윈도우의 크기를 단계저그로 증가시킴으로써 패킷 전송을 재개할 수 있다.

또한 Window 사이즈를 통한 흐름제어(Control Flow)를 위해, TCP는 네트워크 상에서 데이터의 처리량을 극대화하기 위해서 ACK가 도착하기 이전에도 수신측이 정해준 사이즈만큼 패킷을 연속해서 전송할 수 있도록 하는 Sliding Window(슬라이딩 윈도우) 방식을 사용한다.
> Window SIze 만큼 ACK 수신 없이 4,000byte 까지 Segment를 전송할 수 있다.

TCP는 Sliding Window을 사용해서 flow control를 수행할 수 있는데 이때 TCP는 헤더의 (1)Sequence, (2)Acknowledgment, (3)Window 필드를 사용한다.

(1) Sequence Number (32bit)
 : 바이트 단위로 구분되어 순서화 되는 번호이다. 이를 통해, TCP에서는 신뢰성 및 흐름제어 기능 제공

- 순서 가능 범위
 : 32 비트이므로 최대 4기가 바이트(2^32) 크기의 송신 데이터에 순서화된 일련번호를 붙일 수 있음, 임의 값으로 시작하여 최대값(4,294,967,295) 이후에는 '0'으로되어 시작한다.

- 순서번호 의미
 : TCP 세그먼트의 첫번째 바이트에 부여되는 번호

- 초기 순서번호 ( ISN, Initial Sequence Number)
 : 초기 TCP 연결설정을 위함, TCP는 양방향이므로 각 방향 마다 다른 ISN 번호가 사용된다.
 : 난수발생기로 초기순서번호(ISN)를 생성하고, 이를 순서번호 필드에 넣어 보냄
  *난수발생기 : 매 4us 마다 1씩 증가하는 12 비트 카운터에 의해 구현됨

(2) Acknowledgement Number(확인응답번호/승인번호) (32bit)
 : 수신하기를 기대하는 다음 바이트 번호 = (마지막 수신 성공 순서번호 +1)

(3) 윈도우 크기 (Window size, 16bit)
 : 흐름제어를 위해 사용하는 16비트 필드 (2^16, 65,535 bytes까지 가능)
 : TCP 흐름 제어를 위해 송신자에게 자신의 수신 버퍼 여유용량 크기를 지속적으로 통보, TCP 연결은 양방향이므로, 매 TCP 세그먼트를 보낼시 마다, 이 필드에 자신의 수신 버퍼 용량 값을 채워 보내게 됨 (지속적인 현행화). 결국, 수신측에 의해 능동적으로 흐름제어를 수행하게 됨

2. Slow Read Dos 공격 방법

공격자는 TCP 윈도우 크기를 작게 조작하여 데이터 처리율을 감소시킨 상태에서, 공격자는 다시 다수의 HTTP 패킷을 송신하여 웹서버가 정상적으로 응답하지 못하게 하여 DOS 상태를 유발시키게 된다.

2-1. Slow Read DOS 공격 패킷 분석

<a href="https://imgur.com/1Y8XV8Z"><img src="https://i.imgur.com/1Y8XV8Z.png" title="source: imgur.com" /></a>

다양한 포트로 80번 포트로 접속하고 있다.

<a href="https://imgur.com/J9vALmm"><img src="https://i.imgur.com/J9vALmm.png" title="source: imgur.com" /></a>

[Analyze]의 [Expert Info Composite]의 [Warning] 탬을 보면 Acked lost Segment와 Zero Window 정보를 볼 수 있다.

Acked lost Segment는 응답을 받지 못한 세그먼트를 의미하며, Zero window로 인해 수신층 공간이 없다라는 정보를 제공했다고 유추된다.

<a href="https://imgur.com/rXftzBO"><img src="https://i.imgur.com/rXftzBO.png" title="source: imgur.com" /></a>

Zero Window의 TCP 헤더를 살펴보면 Window 필드가 0임을 확인 할 수 있다.

                                                                                                                                                                                                                                                                                        