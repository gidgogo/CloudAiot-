# 소프트웨어 아키텍처 명세서

승인된 SAD 원본과 변경 이력을 관리한다. 버전마다 별도 파일로 두고, 이전 버전 파일은 고치지 않는다.

| 파일 | 버전 | 날짜 | 상태 | 내용 |
| --- | --- | --- | --- | --- |
| `SAD_v1.0.docx` | v1.0 | 2026-10-24 | 팀 검토 완료, 초판 확정 | 설계 기준 초판 |
| `SAD_v1.1.docx` | v1.1 | 2026-11-23 | 팀 검토 전 | 구현 코드(main) 기준 갱신 |
| `SAD_v1.2.docx` | v1.2 | 2026-11-27 | 팀 검토 전 | v1.1 검토 결과 반영(Nginx 포트, MediaPipe 명칭) |
| `SAD_v1.3.docx` | v1.3 | 2026-11-29 | 팀 검토 완료, 최종 확정 | 팀 검토 반영: main 손동작 복원, LED 표기, frame_ack DROPPED, 테스트 수, 웹 대시보드 화면(4.5) 추가 |

v1.1의 주요 변경

- 공통 인터페이스 규격 v1.0 반영: MQTT Topic `aiot/v1/{home_id}/{device_id}/{cmd|ack|state|status}`, Edge 프레임 WebSocket(`/ws/v1/frames`), 실시간 이벤트 10종
- ESP32·릴레이 모듈을 쓰지 않고 Raspberry Pi GPIO 17에 저항을 거쳐 연결한 LED로 IoT 기기 제어부 구성(Pi LED 에이전트). v1.1의 "5V LED" 표기는 v1.3에서 정정
- 손동작 지정 변경(OPEN_PALM=ON, FIST=OFF, V_SIGN=HELP)을 적었으나 `feat/change-gesture`가 main에 병합되지 않아, v1.3에서 main의 엄지 올림(THUMB_UP)=ON, 엄지 내림(THUMB_DOWN)=OFF, 손바닥 펴기(HELP)=HELP로 되돌림
- 의도 판단 파라미터와 상태 전이, Cookie JWT·CSRF 인증, DB 스키마(7개 테이블), 구현 현황·미결 사항 갱신
- ADR-006(웹 인증), ADR-007(도움 요청 분리), ADR-008(Raspberry Pi LED 제어부) 추가, 그림 1~4 재작성

버전별 상세 변경 내용은 각 문서의 "개정 이력" 표에 있다.
