# 발표 중 장력센서 역치 설정

운영 화면 환경 설정 탭의 `복합센서 역치 실시간 설정`(2026-11-30 관제 화면 카드 아래에서 이동)에서 `역치 실시간 설정`을 열어 센서 1·2의 켜짐/꺼짐 기준을 입력하고 적용한다. 낮은 역치는 더 민감하다. 단위는 영점 대비 ADC count이며 힘 단위로 보정한 값이 아니다.

## 연결과 확인

- 기존 Cognito 로그인 → `GET/PUT /v1/settings/tension-thresholds` → 지정된 IoT 명령 토픽 → USB 게이트웨이 → `TH1/TH2` → 실제 AE2 프레임 → 기존 AWS 수집/관제.
- 두 센서의 실제 역치가 요청값과 일치하고 요청 이후의 새 데이터인 경우에만 적용 완료를 표시한다. 파일 저장이나 MQTT 발행 성공을 기기 적용으로 표시하지 않는다.
- `100 <= ON <= 1000000`, `0 <= OFF < ON`, 정수만 허용한다. 프런트·백엔드·게이트웨이에서 각각 검증한다.
- 명령 유효기간은 15초이며 retained 메시지는 사용/수용하지 않는다. 연결 끊김, 만료, 중복, 다른 장치, 역순 요청을 걸러낸다. 서버는 기존 역치와 expected 값도 비교한다.
- 게이트웨이는 양쪽 적용을 확인한 뒤 thresholds.json에 저장한다. 적용 미확인 상태에서 USB가 끊기면 원격 요청을 폐기한다. 적용 확인 기한을 넘기면 기존 저장값으로 복귀한다.
- 역치 변경은 TARE, ARM, TEST 또는 오류 해제 명령을 보내지 않는다. 센서 잡음 문제를 해결한 것으로 해석하지 않는다.

## 게이트웨이 실행

`publish_tension.py --port COM10 --transport usb --s1-line TENSION-S1 --s2-line TENSION-S2 --interactive --thresholds-file thresholds.json --remote-thresholds --log-file logs/tension-gateway.log`

COM 포트는 실제 Uno에 맞춘다. `USB_실행.cmd`의 실제 전송 선택 시 원격 설정 수신을 켠다. `[원격 역치] 운영 화면의 설정 요청 수신 준비 완료`를 확인한다. 115200bps 명령 글자 사이 4ms 간격을 두어 SoftwareSerial 송신 중 USB 명령 누락을 줄인다.

## 배포 원본 보존

공개 분리 Frontend 저장소는 운영 버전보다 오래되었다. Edge-IoT 통합 브랜치도 11월 29일 장력 UI 소스를 포함하지 않았다. 따라서 오래된 프런트를 재빌드하지 않고, Amplify main job 16의 34개 운영 파일을 기준으로 index.html에 독립 설정 모듈 한 개를 추가한다. 기존 React/3D/Port-MIS/AI 자산은 바이트 단위로 유지한다. 모듈은 `.pn-tension` 뒤에 자체 Shadow DOM 패널을 붙이며 기존 Cognito SDK 세션을 사용한다.

`frontend-addon/`에 모듈 원본과 빌드 스크립트가 있다. 전체 프런트 소스를 최신화할 때 이 패널을 정식 React 컴포넌트로 옮기는 것이 후속 유지보수 항목이다. 운영 기능을 건드리는 minified bundle 수정은 하지 않는다.

운영 Lambda ZIP에서 누락되었던 장력 수집 관련 6개 파일의 변경을 복원했다. 실제 REST 배포 ZIP은 원본과 비교해 handlers/rest_api.py 변경 및 services/tension_control.py 추가만 허용한다. ingest Lambda는 변경하지 않는다.

CloudShell의 `/tmp/ae-threshold-work`에 원본 프런트 ZIP, REST ZIP, 기존 함수 설정과 IoT 정책 버전을 보관한다. `scripts/deploy_tension_controls.py`는 계정·리전·원본 해시·배포 job·JWT 보호를 확인하고 실행한다. 전체 SAM 배포는 수행하지 않아 AlertEmail 등 기존 스택 파라미터가 바뀌지 않는다.

## 권한

REST 역할에 `iot:Publish`를 다음 토픽 하나로 제한해 추가한다. 게이트웨이 인증서 정책에는 같은 토픽의 `iot:Receive`와 해당 topicfilter의 `iot:Subscribe`만 추가한다. 기존 텔레메트리 발행 권한은 유지한다.

`aesentinel/factorypulse_gateway_01/tension/config/set`

명령 형식: `{schemaVersion:"tension.thresholds.command.v1", deviceId:"factorypulse_gateway_01", requestId:"UUID", issuedAtMs:epoch_ms, expiresAtMs:epoch_ms, values:[{on:int,off:int},{on:int,off:int}]}`

## 2026-11-30 실물 검증 기록

- Amplify main job 17 배포 및 REST GET/PUT 검증 성공. 화면 배치 보완은 job 18, 재연결 안내 복구 보완은 job 19로 최종 배포 완료. 설정 패널을 펼칠 때 오른쪽 패널 내부를 스크롤하도록 하여 아래 최근 이벤트 카드와의 겹침을 해소했다.
- 약 18:05 KST, 로그인된 운영 화면에서 센서 1 ON 5001 / OFF 1000, 센서 2 ON 5002 / OFF 1000을 적용. 실제 Uno AE2 응답과 기존 관제 패널의 새 역치를 확인.
- 이후 화면에서 양쪽 ON 5000 / OFF 1000으로 복원. 원격 요청 ID `1235b0b6-4a16-429c-8fc3-960a408dde80`의 적용 완료 및 로컬 thresholds.json 저장 확인.
- 역치 적용 시험 당시 장치는 센서 오류 후 감시 중지 상태였다. 역치 변경이 감시를 자동 재개하지 않음을 확인. 경광등의 실물 발광/소리 시험은 이 변경 작업에서 수행하지 않았다.
- 이후 COM10에 Windows 장치 오류 31이 발생했으나, 사용자가 USB를 재연결한 뒤 약 18:10 KST 자동 재연결 및 저장 역치 복원을 확인했다. 18:13 최종 운영 화면에서 두 센서 실제 값 수신과 센서 2 임계값 경고 및 릴레이 ON 명령을 확인했다. 센서 2 신호 불안정은 남아 있으며 역치 조절 기능으로 센서 잡음이나 배선 오류가 해결된 것은 아니다.
- 백엔드 6개, 원격 게이트웨이 4개, 기존 역치 8개, USB/프레임 9개 테스트 통과. 프런트 검증 로직 및 화면 입력 오류·적용 대기·실물 응답 확인·오프라인 차단 검증 완료.

## 복구 절차

원본 백업은 세션 종료에도 남도록 CloudShell의 `/home/cloudshell-user/ae-threshold-backup-20261130`에도 보관했다. 디렉터리 0700, 파일 0600이며 함수 설정 등 민감한 항목은 공유 소스 ZIP에 포함하지 않는다. 최종 추가 JS SHA256은 `5500cf279545f263dbccf0b772e6a95c5d8e684288fbca2e550955ab5e86f585`이다.

프런트는 보존한 frontend-original.zip으로 새 Amplify 수동 배포를 만들면 job 16 상태로 돌아간다. 백엔드는 보존한 ae-sentinel-app-rest.zip으로 해당 REST 함수만 복구한다. IoT는 백업한 defaultVersionId로 되돌리고 이 작업의 TensionThresholdPublish20261130 역할 정책만 제거한다. 기존 정책 버전·기존 인증서·데이터 테이블을 삭제하지 않는다. 게이트웨이는 deployed/gateway-before 백업으로 복구할 수 있다.

## Git 공동 작업 위치 (2026-11-30)

브랜치: `feat/live-tension-thresholds`

- [Backend: tension_control.py](https://github.com/AWS-PBL-6/Backend/blob/feat/live-tension-thresholds/application-api/src/services/tension_control.py)
- [Frontend: 운영 설정 모듈](https://github.com/AWS-PBL-6/Frontend/tree/feat/live-tension-thresholds/tension-controls)
- [Edge-IoT: USB 게이트웨이·펌웨어](https://github.com/AWS-PBL-6/Edge-IoT/tree/feat/live-tension-thresholds/edge-iot)

2026-11-30에 Frontend main은 운영 React 소스로 동기화됐다. 이 기능의 추가 모듈은 별도 tension-controls 폴더이며 빌드·통합 방법은 해당 README를 따른다. Backend main은 이전 버전이므로 운영 REST 의존 소스도 함께 복원했다. 이번 Git 공유 작업에서는 운영 사이트를 다시 배포하지 않았다.
