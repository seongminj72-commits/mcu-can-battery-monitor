# firmware — MCU 센서 노드 (3단계)

AUTOSAR 계층 개념을 작게 흉내 낸 구조입니다 (실제 AUTOSAR 스택이 아님).

```
app/      batt_monitor.c   판정 로직, 상태 결정
service/  signal_pack.c    물리값 ↔ CAN 바이트 변환
          scheduler.c      10 ms / 100 ms 주기 실행
driver/   adc_drv.c, can_drv.c, timer_drv.c
```

MCU 보드는 아직 선정 전입니다. 1차는 타이머 인터럽트 + 슈퍼루프, 2차(4단계)는 RTOS 태스크로 구현합니다.
