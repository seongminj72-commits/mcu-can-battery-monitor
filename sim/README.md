# sim — 시뮬레이션 송신기 (1단계)

MCU 대신 vcan에 `0x100 BATT_STATUS`, `0x101 BATT_FAULT`를 보내는 프로그램입니다.

예정 파일: `batt_sim.c` (정상·경계·고장 시나리오 송신)
