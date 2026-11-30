# 장력센서 2채널 실시간 연동 가이드

이 문서는 로드셀 2개의 장력 임계값 경고를 운영 관제 화면(`https://main.d1cf48ghmi5y5c.amplifyapp.com/`)에 표시하는 구성과 시연 절차를 설명합니다. 2026-11-30 시연 입력을 기준으로 작성했습니다.

## 판정 기준

- 판정 방식은 장력센서 임계값 경고입니다. 화면에서는 카드 제목을 "복합센서 임계값 경고"로 표시합니다(2026-11-30 변경). 아두이노가 센서별 켜짐 기준과 해제 기준으로 경고를 판정합니다.
- 화면은 아두이노가 전송한 센서 상태를 그대로 표시합니다. 화면에서 변화량과 기준값을 다시 비교하지 않습니다.
- 값의 단위는 영점 대비 ADC count 변화량입니다. N, Hz, AI 파단 확률로 환산하지 않습니다.
- 장력 경고는 AI 판정(`riskLevel`)과 분리되어 있습니다. 이벤트 이력, 통계, 관제일지에는 반영되지 않습니다. 이메일과 SMS는 아래 "경고 발송" 규칙으로 발송합니다.
- 상단 KPI의 계류삭 위험, 주의 개수와 선박 단위 위험 표시에는 장력 경고가 포함되지 않습니다.

## 데이터 경로

| 구간 | 구성 요소 | 형식 |
|---|---|---|
| 장치 | Arduino Uno `TensionBluetoothDemo.ino` | AE2 CSV 프레임, HC-06 9600bps 또는 USB 115200bps |
| 게이트웨이 | `edge-iot/publish_tension.py` | `tension.frame.v1` JSON, 토픽 `aesentinel/{clientId}/tension` |
| 수집 | IoT Rule → Lambda `ae-sentinel-app-ingest-tension` | 계류삭 레코드의 `tension` 속성 |
| 전달 | 기존 WebSocket API | `tension.reading.received`, 계류삭별 1건 |
| 화면 | 3D 계류삭, 상단 배너, 오른쪽 열 장력 패널, 사이드바 계류삭 행, 계류삭 상세 | `frontend/src/lib/tension.ts` 규칙 |

계약 스키마는 아래 파일이 기준입니다.

- IoT 프레임: [`tension-frame.v1.json`](../../packages/contracts/schemas/iot/tension-frame.v1.json), 예시 [`iot-tension-frame.v1.json`](../../packages/contracts/examples/iot-tension-frame.v1.json)
- WebSocket 메시지: [`ws-tension-message.v1.json`](../../packages/contracts/schemas/websocket/ws-tension-message.v1.json), 예시 [`ws-tension-message.v1.json`](../../packages/contracts/examples/ws-tension-message.v1.json)
- `GET /v1/lines` 응답의 `LineStatus.tension`은 WebSocket 메시지의 `data.tension`과 같은 구조입니다.

## 센서와 계류삭 매핑

- 웹에서 센서 1, 2를 계류삭에 연결할 수 있습니다. 계류삭 추가 또는 수정 폼의 "장력센서(로드셀) 연결"이나 볼라드 상세의 계류삭별 "장력센서" 선택을 사용하십시오. 연결 정보는 설정 테이블 `tension-binding`에 저장되고(`GET/PUT /v1/settings/tension-binding`), 노트북 게이트웨이를 다시 실행할 필요가 없습니다.
- 웹 연결이 게이트웨이 실행 인자 `--s1-line`, `--s2-line`보다 우선합니다. 웹 연결이 없는 채널만 실행 인자를 사용합니다. 실행 인자의 계류삭이 다른 채널의 웹 연결과 겹치면 그 채널 프레임은 반영하지 않습니다.
- 한 계류삭에는 센서 하나만 연결됩니다. 센서를 다른 계류삭으로 옮기면 이전 계류삭의 장력 표시는 즉시 지워집니다.
- 웹 연결은 계류삭을 IoT Core 장치 `factorypulse_gateway_01`에 정식으로 연결합니다(2026-12-01). 계류삭은 `sensorMode=DEVICE`, `sensorId=factorypulse_gateway_01#1`(센서 2는 `#2`)이 되고, 연결을 해제하면 `PENDING`으로 돌아갑니다. 피에조 센서가 이미 연결된 계류삭에는 장력센서를 연결할 수 없습니다.
- 온라인 상태는 장력 프레임 수신 시각(`lastSeenAt`)과 IoT Core 접속·해제 이벤트로 갱신합니다. 120초 동안 프레임이 없으면 1분 점검에서 오프라인이 됩니다. 온라인인 동안 KPI "계류삭 정상"에 포함되고 "관제 대기"에서 빠집니다.
- 피에조 수집 경로는 센서 ID가 정확히 같은 계류삭만 찾으므로 `#채널` 계류삭과 섞이지 않습니다.
- 게이트웨이 실행 인자의 두 ID가 같으면 게이트웨이와 Lambda가 모두 거부합니다.
- 이 경로는 "payload에 `lineId`를 넣지 않는다"는 [IoT 전달 규격](../contracts/iot-to-lambda-quick-contract.md)의 시연용 예외입니다. 아두이노 1대가 센서 2개를 보내므로 IoT Thing 단위 배정을 사용하지 않습니다.
- 2026-11-29 시연 전용 선박을 운영 DB에 생성했습니다. 시연에는 아래 계류삭을 사용하십시오.

| 항목 | 값 |
|---|---|
| 선박 | `vessel-tension-demo`, "장력센서 시연선", 컨테이너선, LOA 150 m, 접안 |
| 선석 | 자성대부두 1선석(3D 트윈의 자성대부두 구간, 다른 선박 없음) |
| 센서 1 계류삭 | `TENSION-S1`, 볼라드 `tension-demo-b1`(TS-B1) |
| 센서 2 계류삭 | `TENSION-S2`, 볼라드 `tension-demo-b2`(TS-B2) |

- 시연 선박에는 호출부호가 없습니다. Port-MIS 동기화는 호출부호로 선박을 찾으므로 이 선박을 자동 계류하거나 자동 출항 처리하지 않습니다.
- Port-MIS 자동 계류 계류삭(`pml-` 접두사)에 매핑하는 경우에도 장력 프레임을 받은 계류삭은 출항 신고 때 삭제되지 않습니다. 해당 선박에는 출항 처리 필요 알림만 표시됩니다.
- 지정한 계류삭이 없으면 Lambda 결과에 `NO_LINE`이 기록되고 해당 센서의 화면 표시는 갱신되지 않습니다. 다른 센서는 계속 반영됩니다.

## 게이트웨이 실행

1. 노트북에 Python 3.10 이상을 설치한 뒤 `pip install pyserial awsiotsdk`를 실행하십시오.
2. Thing `factorypulse_gateway_01`의 `device.pem.crt`, `private.pem.key`, `AmazonRootCA1.pem`을 저장소 밖 경로에 두고 `--cert`, `--key`, `--ca`로 지정하십시오. 인자를 생략하면 `edge-iot/certs/`를 사용하며 이 폴더는 git 제외 대상입니다.
3. 같은 시리얼 포트와 같은 MQTT clientId를 사용하는 `publish_sensor.py`, Arduino IDE 시리얼 모니터를 종료하십시오.
4. 포트 이름을 확인하십시오. Windows는 Bluetooth 설정의 추가 옵션에서 HC-06의 "보내는 중" COM 포트를 사용합니다. macOS는 `ls /dev/cu.*`로 확인합니다.
5. AWS로 보내기 전에 `--dry-run`으로 프레임 해석을 확인하십시오.

```bash
cd edge-iot
# 사전 점검: AWS 연결 없이 발행 내용을 출력
python publish_tension.py --port COM5 --transport hc06 \
  --s1-line TENSION-S1 --s2-line TENSION-S2 --dry-run

# 운영 발행
python publish_tension.py --port COM5 --transport hc06 \
  --s1-line TENSION-S1 --s2-line TENSION-S2 \
  --cert <경로>/device.pem.crt --key <경로>/private.pem.key --ca <경로>/AmazonRootCA1.pem

# 블루투스가 안 될 때 USB 115200bps 사용
python publish_tension.py --port COM3 --transport usb --s1-line TENSION-S1 --s2-line TENSION-S2 --cert ... --key ... --ca ...
```

| 로그 | 의미 |
|---|---|
| `[MQTT] 연결 완료` | AWS IoT 연결 성공 |
| `[장치] #READY: ...` | 아두이노 안내 줄. 발행하지 않음 |
| `[프레임] 폐기(CRC 불일치)` | 전송 중 손상된 프레임. 발행하지 않음 |
| `... 수신 끊김 발행` | 3초 이상 유효 프레임 없음. 3초마다 다시 발행 |
| `[시리얼] 열기 실패, 2초 후 재시도` | 포트 없음 또는 다른 프로그램이 사용 중 |

## 임계값 원격 설정

- 환경 설정 탭(`/settings`)의 "복합센서 역치 실시간 설정"에서 센서 1, 2의 켜짐 기준과 해제 기준을 변경할 수 있습니다(2026-11-30 관제 화면에서 이동). 로그인한 사용자만 사용할 수 있습니다.
- 경로는 `PUT /v1/settings/tension-thresholds` → IoT 토픽 `aesentinel/factorypulse_gateway_01/tension/config/set` → USB 게이트웨이 → 아두이노 `TH1`, `TH2`입니다. 아두이노가 보낸 새 프레임에서 기준값이 바뀐 것을 확인해야 적용 완료로 표시됩니다.
- HC-06은 송신 전용이므로 원격 설정은 USB 연결 게이트웨이(`--remote-thresholds`)에서만 동작합니다. 게이트웨이는 Edge-IoT main의 `publish_tension.py --remote-thresholds`이고, 실행 방법과 검증 기록은 [발표 중 장력센서 역치 설정](tension-threshold-controls.md)이 기준입니다.
- 화면 모듈은 팀원 번들 `frontend/tension-controls/`를 부착 위치만 바꿔 다시 빌드한 `frontend/public/assets/tension-controls-v3.js`(SHA256 `8f6625bd…`)입니다. React 컴포넌트 통합은 후속 작업입니다.

## 경고 발송

- 센서가 감시 중에서 경고(상태 4)로 바뀌는 순간 이메일과 SMS를 1회 발송합니다. 같은 계류삭은 5분 안에 다시 발송하지 않습니다(DynamoDB 조건부 쓰기로 중복 방지).
- 이메일은 SNS 경보 토픽의 확인된 구독자(관리 메뉴 "이메일 수신자")에게 갑니다. SMS는 SMS 수신자 중 활성, 수신 동의, 사이트·선석 조건이 계류삭과 맞는 사람에게 갑니다.
- 본문에는 센서 번호, 계류삭, 선박, 변화량, 켜짐·해제 기준, 경광등 릴레이 출력, 측정 시각과 "실제 장력(N)이나 AI 파단 확률이 아님" 안내가 들어갑니다.
- 발송은 화면 WebSocket 전송 뒤에 실행하므로 화면 표시는 지연되지 않습니다. 발송이 실패해도 프레임 저장과 화면 표시는 유지됩니다.
- 경보 테이블에 `channel=TENSION_EMAIL+SMS` 기록을 남기고, AI 이벤트는 만들지 않습니다.
- SMS는 계정이 SMS 샌드박스 상태라 샌드박스에 인증한 번호로만 전달됩니다. 운영 번호로 보내려면 번호 인증 또는 프로덕션 전환(AWS 지원 요청)이 필요합니다. 월 지출 한도는 1 USD입니다.

## 화면 표시 규칙

| 상태 | 화면 라벨 | 3D 계류삭, 상태 배지 | 상단 배너 |
|---|---|---|---|
| 0 | 센서 대기 | 회색 | 없음 |
| 1 | 영점 설정 중 | 회색 | 없음 |
| 2 | 경보 비활성 | 회색 | 없음 |
| 3 | 감시 중 | 초록 | 없음 |
| 4 | 복합센서 경고 | 빨강, 깜빡임, 태그 고정 표시, 볼라드에 기준 반경 30 m 표시, 반경 안 작업자 대피 | 빨강 경고 배너 |
| 5 | 센서 오류 | 주황 | 주황 테두리 배너 |
| 6 | 경광등 테스트 | 주황 | 없음 |
| `link=LOST` | 수신 끊김 | 회색, 값 "—" | 주황 테두리 배너 |
| 5초 무수신 | 통신 끊김 | 회색, 마지막 값을 회색으로 표시 | 주황 테두리 배너 |

- 장력 패널은 센서별 변화량, 켜짐 기준, 해제 기준, 경고 상태를 표시합니다. 패널 하단에는 경광등 릴레이 출력 명령, 자동 경보 활성 여부, 전송 경로, 마지막 수신 시각을 표시합니다.
- 켜짐 기준과 해제 기준 사이 구간에서는 아두이노가 이전 경고 상태를 유지합니다. 예를 들어 경고 중 변화량이 3,000이면 화면도 장력 경고를 유지합니다.
- 경광등 ON/OFF는 릴레이 출력 명령입니다. 경광등이 실제로 점등했는지는 확인하지 않습니다.
- 장력 경고의 위험 반경 30 m는 ADC count로 계산한 값이 아닌 표시용 기준값입니다(AI 스냅백 반경 기본값과 같음). 배너와 장력 패널에 표시용임을 표기합니다. AI 판정, KPI, 통계에는 반영하지 않습니다.
- 3D 작업자 60명은 센서(장력, 피에조)가 연결된 계류삭의 볼라드 주변에 모입니다. 센서 계류삭이 없으면 전체 볼라드에 흩어집니다. 안벽이 약 5 km(선박 18척)로 늘어 전체에 흩어지면 83 m마다 1명꼴이라 보이지 않았기 때문입니다(2026-11-30 변경).
- 마지막 프레임 수신 후 30분이 지나면 3D 계류삭 색상과 상단 배너의 장력 표시를 끕니다. 해당 계류삭은 기존 AI 판정 표시로 돌아갑니다.
- 화면 표기는 모두 "복합센서"로 통일했습니다(카드 제목, 경고·끊김 배너, 상태 이름 "복합센서 경고", 사이드바, 볼라드 상세, 계류삭 폼, 역치 모듈). 2026-12-01 변경입니다.
- 관제 화면의 센서값 카드("복합센서 임계값 경고")는 항상 표시합니다. 수신이 끊기면 마지막 값을 회색으로 두고 "통신 끊김"을 표시하며, 받은 데이터가 없으면 센서 1, 2를 "수신 대기"로 표시합니다(2026-12-01 변경).
- `/demo` 시연 모드에는 장력 패널을 표시하지 않습니다.

## 끊김 판정

| 구간 | 판정 위치 | 기준 | 표시 |
|---|---|---|---|
| 센서 → 아두이노 | 아두이노 | 1초 이상 샘플 없음 | 센서 오류, 릴레이 OFF, 자동 경보 해제 |
| 아두이노 → 노트북 | 게이트웨이 | 유효 프레임 3초 없음(`--lost-after`) | 수신 끊김 |
| 노트북 → AWS → 화면 | 브라우저 | 장력 메시지 5초 없음 | 통신 끊김 |

- 브라우저는 메시지를 받은 시각으로 통신 끊김을 판정합니다. 서버와 브라우저의 시계 차이는 판정에 영향을 주지 않습니다.
- 새로고침 직후에는 `GET /v1/lines`의 `tension.receivedAt`(서버 시각)을 기준으로 판정합니다.
- 통신 끊김 중에도 아두이노는 경광등을 독립적으로 제어합니다.

## 중복, 역순 프레임 처리

- 게이트웨이는 프레임 수신 시각 `observedAt`을 밀리초 단위로 붙이고 항상 1 ms 이상 증가시킵니다.
- Lambda는 DynamoDB 조건부 쓰기로 저장된 `tension.observedAt`보다 큰 프레임만 저장하고 전송합니다. 같은 시각(MQTT QoS 1 재전송)과 이전 시각(역순 도착) 프레임은 `STALE`로 기록됩니다.
- 아두이노가 재시작해 `seq`가 0으로 돌아가도 `observedAt`은 증가하므로 정상 반영됩니다.
- 10초보다 오래된 프레임은 `IGNORED STALE_FRAME`으로 무시합니다. MQTT 재연결 후 밀린 메시지가 현재값으로 표시되지 않게 하기 위함입니다.
- 5초 이상 미래 시각 프레임은 거부합니다. 노트북 시계를 자동 시간 동기화 상태로 유지하십시오.

## 배포 절차

2026-11-29 사용자 요청으로 Claude Code가 아래 절차를 실행했습니다. 이후 재배포는 AGENTS.md 기준 Kiro가 실행합니다. 변경 범위는 Lambda 1개(`TensionIngestFunction`)와 IoT Rule 1개 추가, 프론트엔드 재배포입니다. 기존 리소스 삭제는 없습니다.

1. `backend/infra/application-account`에서 SAM을 배포하십시오. 명령줄 `--parameter-overrides`는 `samconfig.toml`의 값을 대체하므로 samconfig 값과 `AlertEmail`을 함께 전달하십시오.

```bash
cd backend/infra/application-account
sam build && sam deploy --profile ae-sentinel-v2 --parameter-overrides \
  SageMakerEndpointName=ae-sentinel-port-window \
  KnowledgeBaseId=CPD8VIYV1U \
  GuidanceModelArn=arn:aws:bedrock:ap-northeast-2:814663755627:inference-profile/apac.amazon.nova-lite-v1:0 \
  CallbackUrls=http://localhost:5173/,https://main.d1cf48ghmi5y5c.amplifyapp.com/ \
  LogoutUrls=http://localhost:5173/,https://main.d1cf48ghmi5y5c.amplifyapp.com/ \
  AlertEmail=<운영 경보 이메일>
```

2. 배포 결과를 확인하십시오.

```bash
aws lambda get-function --profile ae-sentinel-v2 --region ap-northeast-2 \
  --function-name ae-sentinel-app-ingest-tension --query 'Configuration.State'
aws iot list-topic-rules --profile ae-sentinel-v2 --region ap-northeast-2 \
  --query "rules[?contains(ruleName, 'Tension')].[ruleName,topicPattern]"
aws sns list-subscriptions-by-topic --profile ae-sentinel-v2 --region ap-northeast-2 \
  --topic-arn <AlertsTopic ARN>   # 이메일 구독 유지 확인
```

3. 프론트엔드를 [AWS Application 스택 가이드](aws-application-account-guide.md#프론트엔드-수동-배포-amplify)의 zip 수동 배포 절차로 배포하십시오. 2026-11-29 배포는 Job 16이고 롤백 기준은 Job 15입니다.
4. IoT 정책 `factorypulse_gateway_policy`는 리소스 `*`를 허용하므로 정책 변경은 필요하지 않습니다.

## 운영 사이트 검증 순서

시연 전 실물 하드웨어로 아래 순서를 확인하십시오. 각 단계는 프레임 1~2개(약 1초) 안에 화면에 반영되어야 합니다.

| 순서 | 조작 | 경광등 | 화면 예상 결과 |
|---|---|---|---|
| 1 | 두 로프를 놓고 4~5초 대기 | OFF | 영점 설정 중 → 센서 1, 2 감시 중(초록) |
| 2 | 센서 1만 당김 | ON | 센서 1 계류삭 빨강, 경고 배너에 센서 1 표시 |
| 3 | 센서 1 해제 | OFF | 센서 1 감시 중, 배너 사라짐 |
| 4 | 센서 2만 당김 | ON | 센서 2 계류삭 빨강, 경고 배너에 센서 2 표시 |
| 5 | 양쪽 당김 | ON | 두 계류삭 빨강, 배너에 센서 1, 센서 2 표시 |
| 6 | 센서 1만 해제 | ON 유지 | 센서 1만 감시 중으로 복구, 센서 2 경고 유지 |
| 7 | 센서 2도 해제 | OFF | 두 계류삭 감시 중, 배너 사라짐 |
| 8 | HC-06 전원 차단 또는 페어링 해제 | 아두이노 판정 유지 | 3초 뒤 수신 끊김(회색), 주황 테두리 배너 |
| 9 | HC-06 재연결 | 아두이노 판정 유지 | 게이트웨이 자동 재연결 후 감시 중 복귀 |
| 10 | 게이트웨이 종료(Ctrl+C) | 아두이노 판정 유지 | 5초 뒤 통신 끊김(회색) |
| 11 | 게이트웨이 재실행 | 아두이노 판정 유지 | 감시 중 복귀 |

## 검증 기록

2026-11-29 로컬 검증 결과입니다.

- 백엔드 단위 테스트 104건(장력 9건, 동기화 삭제 제외 1건 포함)과 게이트웨이 단위 테스트 6건이 통과했습니다.
- 펌웨어의 `snprintf` 형식과 CRC 함수를 C로 컴파일해 만든 프레임을 게이트웨이가 같은 값으로 해석했습니다.
- 가상 시리얼(pty) → `publish_tension.py` → `tension_ingest` → 로컬 WebSocket → `/demo` 화면 경로로 시나리오를 실행했습니다. 정상 프레임 215건과 수신 끊김 프레임 6건을 처리했습니다. 영점, 감시, 센서 1 경고, 히스테리시스 구간 경고 유지, 센서 2 경고, 양쪽 경고, 한쪽 해제, 전체 해제, 수신 끊김, 재개, 센서 오류, 통신 끊김 화면을 스크린샷으로 확인했습니다.

2026-11-29 배포 후 운영 경로 검증 결과입니다.

- 경로는 가상 시리얼 → `publish_tension.py`(실제 MQTT, clientId `ae-tension-e2e`) → IoT Rule → `ae-sentinel-app-ingest-tension` → DynamoDB → 운영 WebSocket입니다. 계류삭은 `TENSION-S1`, `TENSION-S2`를 사용했습니다.
- 감시, 센서 1 당김, 센서 1 해제, 센서 2 당김, 양쪽 당김, 센서 1만 해제, 모두 해제, 시리얼 끊김, 재연결 9단계에서 계류삭별 상태와 릴레이 값이 모두 기대값과 일치했습니다.
- WebSocket 메시지 182건을 받았습니다. 게이트웨이 수신부터 WebSocket 도착까지 지연은 p50 0.31초, p95 0.50초, 최대 3.69초(Lambda 콜드 스타트 포함)였습니다.
- Lambda 로그에서 처리 96건, 거부 0건, 오류 0건, `NO_LINE` 0건, `STALE` 5건을 확인했습니다. `STALE`은 동시 실행된 Lambda에 이전 프레임이 늦게 도착해 저장하지 않은 경우입니다.
- 2026-11-30 22:27 운영 장력 Lambda에 감시 → 경고 → 감시 프레임을 넣어 경고 발송을 테스트했습니다. 경고 시작 프레임에서만 발송 기록 1건(`TENSION_EMAIL+SMS`)이 생겼습니다. SNS 지표상 이메일은 1건 전달, 실패 0건이었습니다. SMS는 수신 번호가 샌드박스 인증 전이라 1건 실패했습니다. 번호 인증을 마친 뒤 다시 확인해야 합니다.
- 확인하지 않은 항목은 실물 하드웨어 종단 테스트와 로그인 후 운영 화면 표시입니다. 위 검증 순서로 확인하십시오.
