# SAD v1.2 → v1.3 변경 내역

- 대상: `SAD_v1.2.docx`(2026-11-27, 팀 검토 전) → `SAD_v1.3.docx`(2026-11-29, 팀 검토 완료·최종 확정)
- 기준: main 브랜치 코드(f9b8d44)와 팀 검토 의견 다섯 가지(`plans/docs/sad-v1.3.md`)
- 원본 `SAD_v1.2.docx`는 수정하지 않았다. v1.0~v1.2 개정 이력 행도 쓰인 그대로 두었다.

## 한눈에 보기

| 절 | 변경 정도 | 요약 |
| --- | --- | --- |
| 문서 관리·개정 이력 | 수정·추가 | 버전 v1.3, 수정일, 개정 이력 v1.3 행 |
| 1.2 시스템 범위 | 1항목 수정 | 5V LED → GPIO 17에 연결한 LED |
| 2.2 기술적 제약사항 | 1항목 수정 | LED 배선을 저항·3.3V GPIO 신호로 정정 |
| 2.3 요구사항 추적 매트릭스 | FR-02, FR-05 수정 | main의 손동작 이름 |
| 3.1 종합 아키텍처 | 2문단 수정, 그림 1 교체 | frame_ack DROPPED, HELP(손바닥 펴기), 그림 1의 손동작·LED |
| 4.1 서비스/모듈 구성 | 5행 수정 | 손동작 인식·의도 판단·매핑·IoT 기기 제어부·통합 웹 대시보드 |
| 4.3 의도 판단 로직 | 1문단 수정, 그림 2 교체 | THUMB_UP·THUMB_DOWN·HELP |
| 4.4 핵심 시나리오 | 5단계 수정 | THUMB_UP·THUMB_DOWN |
| 4.5 통합 웹 대시보드 화면 구성 | 신규 | 화면 표, 실시간 제어 패널 설명, 그림 3 |
| 5.2, 7.1 그림 | 번호 변경, 그림 5 교체 | ERD 그림 3 → 4, 인프라 배치도 그림 4 → 5 |
| 9 ADR | ADR-002, ADR-003, ADR-008 수정 | 손동작 판정 규칙, LED 표기 |
| 10 부록 | 구현 현황·검토 필요 사항 수정 | 손동작 목록, 테스트 수, 미결 사항 |

---

## 문서 관리 (Document Control)

| 항목 | v1.2 | v1.3 |
| --- | --- | --- |
| 문서 버전 | v1.2 | v1.3 |
| 최종 수정일 | 2026-11-27 | 2026-11-29 |

## 개정 이력 (Revision History)

- **추가:** v1.3 행 (2026-11-29, 이민형)
  - 내용: 팀 검토 결과 반영. `feat/change-gesture`가 main에 병합되지 않아 main 기준 손동작으로 복원(THUMB_UP=ON, THUMB_DOWN=OFF, HELP=손바닥 펴기, v1.1·v1.2의 OPEN_PALM·FIST·V_SIGN 지정 철회), LED 표기 정정, frame_ack DROPPED 추가, 테스트 수 갱신, 4.5 추가(그림 3), 그림 1·2·5 수정과 그림 번호 변경
- v1.1 행의 "5V LED", "손동작 지정 변경(OPEN_PALM=ON, FIST=OFF, V_SIGN=HELP)"은 당시 기록이므로 그대로 두었다.

---

## 손동작 (검토 의견 4)

v1.1은 `feat/change-gesture` 브랜치가 병합된다고 보고 OPEN_PALM·FIST·V_SIGN을 적었고, v1.2는 이를 확정했다. 그러나 이 브랜치는 병합되지 않았고, main·웹 대시보드·시연 영상 3종은 모두 엄지 올림 = 켜기, 엄지 내림 = 끄기, 손바닥 펴기 = 도움 요청을 쓴다.

| 위치 | v1.2 | v1.3 |
| --- | --- | --- |
| 2.3 FR-02 | POINTING·OPEN_PALM(손바닥 펴기)·FIST(주먹)·V_SIGN(V자) | POINTING(검지 포인팅)·THUMB_UP(엄지 올림)·THUMB_DOWN(엄지 내림)·HELP(손바닥 펴기) |
| 2.3 FR-05, 3.1 마지막 문단 | HELP 제스처(V자) | HELP 제스처(손바닥 펴기) |
| 4.1 손동작 인식 모듈 | …·V_SIGN(V자)·UNKNOWN | …·HELP(손바닥 펴기)·UNKNOWN(판별 불가) |
| 4.1 의도 판단 모듈 | OPEN_PALM·FIST로 ON·OFF 확정 | THUMB_UP·THUMB_DOWN으로 ON·OFF 확정 |
| 4.1 제스처·명령 매핑 모듈 | OPEN_PALM→ON, FIST→OFF, V_SIGN→HELP | THUMB_UP→ON, THUMB_DOWN→OFF, HELP→HELP |
| 4.3 | OPEN_PALM이면 ON, FIST이면 OFF, HELP 제스처인 V_SIGN | THUMB_UP이면 ON, THUMB_DOWN이면 OFF, HELP(손바닥 펴기) 제스처 |
| 4.4 5단계 | OPEN_PALM(ON) 또는 FIST(OFF) | THUMB_UP(ON) 또는 THUMB_DOWN(OFF) |
| ADR-002 결정 | 손을 세운 방향(위쪽 ±45°), 엄지는 판정에 사용하지 않음 | 아래 판정 규칙, 엄지는 HELP 판정에서만 보지 않음 |
| ADR-003 결정 | OPEN_PALM 유지 → ON, FIST 유지 → OFF | THUMB_UP 유지 → ON, THUMB_DOWN 유지 → OFF |
| 10 구현됨 | POINTING·OPEN_PALM·FIST·V_SIGN | POINTING·THUMB_UP·THUMB_DOWN·HELP |
| 10 검토 필요 사항 | FIST가 손 방향과 무관하게 인식되는 문제 | HELP(손바닥 펴기)가 인사하는 자세로 잘못 확정되는지 사용자 테스트 필요 |
| 10 검토 필요 사항 | 관절 각도 150°, 세운 방향 허용 45° | 손가락 관절 각도 150°, 엄지 관절 각도 150°, 엄지·손바닥 방향 허용 45° |
| 그림 1 | 검지 포인팅 · 손바닥 · 주먹 · V자 | 검지 포인팅 · 엄지 올림·내림 · 손바닥 펴기 |
| 그림 2 | OPEN_PALM → ON / FIST → OFF, V_SIGN(V자) | THUMB_UP(엄지 올림) → ON / THUMB_DOWN(엄지 내림) → OFF, HELP(손바닥 펴기) |
| 그림 1·2 대체 텍스트 | 5V LED, OPEN_PALM·FIST·V_SIGN | GPIO 17 연결 LED, THUMB_UP·THUMB_DOWN·HELP |

ADR-002의 판정 규칙은 `server/vision/gesture_rules.py`의 `classify_gesture`·`_thumb_gesture` 순서를 따른다.

1. 검지·중지·약지·소지가 모두 접히면 엄지로 판정한다. 엄지가 곧게 펴져 있고(IP 관절 150° 이상) 위쪽 ±45° 안을 향하면 THUMB_UP, 아래쪽 ±45° 안을 향하면 THUMB_DOWN이다.
2. 검지만 펴지면 POINTING이다.
3. 네 손가락이 모두 펴지고 손바닥(손목→중지 뿌리)이 위쪽 ±45° 안으로 세워지면 HELP이다. 이때 엄지는 보지 않는다.
4. 그 밖의 손 모양은 UNKNOWN이다.

- 근거: `shared/constants.py` `GESTURES`, `server/intent/engine.py` `DEFAULT_GESTURE_ACTIONS`, `server/services/device_service.py` `DEFAULT_MAPPINGS`, `web/src/components/DeviceStatus.tsx` `POSE_LABEL`, `docs/demo/README.md`

## LED 표기 (검토 의견 1)

"5V LED"는 5V 전원이나 5V 모듈을 쓰는 것처럼 읽힌다. 시연 LED는 BCM GPIO 17의 3.3V 신호로 저항을 거쳐 켜는 일반 LED다(`docs/pi-led-agent.md` 배선).

| 위치 | v1.2 | v1.3 |
| --- | --- | --- |
| 1.2 FR-03 | Raspberry Pi에 연결한 5V LED의 전원을 켜고 끄는 방식 | Raspberry Pi GPIO 17에 연결한 LED를 켜고 끄는 방식 |
| 2.2 IoT 기기 제어 환경 | GPIO(BCM 17)에 연결한 5V LED의 전원을 … | BCM GPIO 17에 저항을 거쳐 연결한 일반 LED(3.3V GPIO 신호로 제어)를 … |
| 4.1 IoT 기기 제어부 기술 스택 | 5V LED | GPIO 17 연결 LED(저항 직렬) |
| ADR-008 제목 | Raspberry Pi 5V LED로 IoT 기기 제어부 구성 | Raspberry Pi GPIO 제어 LED로 IoT 기기 제어부 구성 |
| ADR-008 결정 | BCM GPIO 17에 연결한 5V LED의 전원을 켜고 끄며 | BCM GPIO 17에 저항을 거쳐 연결한 LED를 켜고 끄며 |
| 그림 1 LED 상자 | 5V LED (시연용 부하) / BCM GPIO 17 · 전원 ON/OFF | LED (시연용 부하) / BCM GPIO 17 · 저항 · 3.3V 신호 |
| 그림 1 하단 문구 | Raspberry Pi에서 LED 전원 직접 제어 | Raspberry Pi GPIO로 LED 직접 제어 |
| 그림 5 IoT 기기 제어부 | BCM GPIO 17 · 5V LED | BCM GPIO 17 · 저항 · LED |

## frame_ack 상태 (검토 의견 2)

| 위치 | v1.2 | v1.3 |
| --- | --- | --- |
| 3.1 두 번째 문단 | PROCESSED·INVALID·ERROR | PROCESSED(정상 처리)·DROPPED(프레임 폐기)·INVALID(형식 오류)·ERROR(처리 오류), "DROPPED는 공통 인터페이스 규격과 엣지 처리 코드에만 있고, 현재 서버는 보내지 않는다." |

- 근거: `shared/constants.py` `FRAME_ACK_STATUSES`, `shared/schemas/v1/frame-ack.schema.json`. `server/`에는 DROPPED를 보내는 코드가 없다.

## 테스트 수 (검토 의견 3)

| 위치 | v1.2 | v1.3 |
| --- | --- | --- |
| 10 구현 현황 제목 | 2026-11-23 기준 | 2026-11-29 기준 |
| 10 테스트 행 | pytest 425개 통과(2026-11-23), 웹 단위 테스트(vitest) | pytest 427개 통과, 웹 vitest 27개 통과(main CI, 2026-11-29) |

- 근거: main f9b8d44의 CI 실행 46166119742. ubuntu-latest와 windows-latest 모두 `427 passed, 1 warning`, web 작업 `27 passed (4 files)`. 실행 시각은 2026-11-28 16:37 UTC(한국 시간 2026-11-29 01:37)다.

## 4.5 통합 웹 대시보드 화면 구성 (검토 의견 5, 신규)

- 공통 레이아웃(왼쪽 메뉴, 상단 표시줄)과 역할별 메뉴, `web/src/App.tsx` `PAGES`에서 경로·접근 역할을 정하는 방식
- 화면 표: 로그인, 대시보드, 도움 요청, 제어 이력, 방·기기 설정, 사용자·매핑 관리, 내 계정의 경로·사용 역할·주요 기능·사용하는 API와 이벤트. 각 페이지 컴포넌트(`web/src/pages/`)를 읽고 작성했다.
- 실시간 제어 패널의 5단계(카메라 → 기기 선택 → 제스처 확정 → 명령 전송 → 완료)와 각 단계를 움직이는 이벤트
- 그림 3: 대시보드, 도움 요청, 방·기기 설정 화면. main을 Docker Compose로 실행하고 `scripts/seed_demo_data.py`로 데모 데이터를 넣어 ADMIN 계정으로 1440×900 화면을 캡처했다. 대시보드의 기기 선택·제스처 확정 상태는 `device.selected`·`gesture.confirmed` 이벤트를 화면에 넣어 재현했고, 이 사실을 그림 아래에 적었다.
- 4.1 통합 웹 대시보드 행에 "화면 구성은 4.5 참조"를 덧붙였다.

## 그림 번호

| 그림 | v1.2 | v1.3 |
| --- | --- | --- |
| 종합 아키텍처 구성도 | 그림 1 | 그림 1 (다시 그림) |
| 의도 판단 상태 전이도 | 그림 2 | 그림 2 (다시 그림) |
| 통합 웹 대시보드 화면 | - | 그림 3 (신규) |
| 데이터베이스 ERD | 그림 3 | 그림 4 (이미지 그대로) |
| 인프라 배치도 | 그림 4 | 그림 5 (다시 그림) |

---

## 바꾸지 않은 내용

- **v1.0~v1.2 개정 이력 행:** "5V LED", "OPEN_PALM=ON, FIST=OFF, V_SIGN=HELP", "그림 1~4 재작성"은 당시 기록이므로 고치지 않았다.
- **그림 4(ERD):** 손동작이나 LED 표기가 없어 이미지를 바꾸지 않았다.
- **본문 글꼴:** 문서에 포함된 맑은 고딕은 v1.2부터 일부 글자만 담은 부분 글꼴이다. 맑은 고딕이 설치되지 않은 환경(예: LibreOffice)에서는 v1.2 본문의 "토픽"처럼 일부 글자가 빈 상자로 보이며, v1.3에서 새로 쓴 글자도 같다. 맑은 고딕이 설치된 Word에서는 영향이 없다.
