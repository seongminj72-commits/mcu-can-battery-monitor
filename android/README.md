# android — 상태 표시 앱 (2단계)

게이트웨이에서 TCP/JSON으로 받은 값을 정상·경고·고장·통신 끊김 상태로 표시합니다.

- `BatterySignalProvider` 인터페이스: `MockProvider`, `NetworkProvider`
- 별도 앱으로 만들지, Pleos DriveFlow의 Provider 구조를 재사용할지는 2단계 시작 전에 결정합니다.
- 에뮬레이터에서 게이트웨이 데이터를 받는 구조이며, Pleos SDK·VHAL 실연동이 아닙니다.
