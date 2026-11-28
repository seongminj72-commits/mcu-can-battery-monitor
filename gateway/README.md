# gateway — Linux 게이트웨이 (1단계)

SocketCAN으로 프레임을 받아 해석하고, 통신 이상을 감시하고, CSV로 기록하고, 앱으로 전달합니다.

| 예정 파일 | 역할 |
|---|---|
| `can_rx.c` | SocketCAN 소켓 열기, 프레임 수신 |
| `decoder.c` | 신호 정의표로 물리값 변환 |
| `monitor.c` | 타임아웃·카운터·체크섬 검사 |
| `logger.c` | CSV 기록 (시간, ID, raw, 물리값, 상태) |
| `bridge.c` | 앱으로 JSON 전송 (TCP, 2단계) |
