# 📝 메시지 발송 시스템 멀티 벤더 도입 설계서

A사 B2B SaaS 프로젝트
조직(Organization)별 메시지 제공 업체(Message Provider)를 동적으로 선택할 수 있도록 시스템을 확장합니다.

---

# 1. 개요 및 가정

고객사의 요구사항에 따라 **조직별로 서로 다른 메시지 발송 업체를 선택**할 수 있어야 한다.
따라서 메시지 발송 시스템을 **Multi Provider Architecture**로 확장한다.

---

## 가정 사항

* 앱 푸시는 기존 자체 인프라를 사용한다.
* SMS / MMS / 알림톡만 외부 메시지 업체를 사용한다.
* 한 조직은 하나의 활성화된 메시지 업체만 가진다.
* 발송 결과는 각 업체의 Webhook을 통해 비동기로 수신한다.
* 메시지 상태는 업체마다 다르므로 내부 표준 상태로 매핑한다.

---

# 2. 시스템 설계

메시지 발송 업체를 동적으로 선택하기 위해 **Strategy Pattern(Provider Pattern)** 기반 구조를 설계하였습니다.

핵심 아이디어는 다음과 같습니다.

* 메시지 발송 인터페이스를 추상화한다.
* 업체별 API 호출은 Provider 구현체 내부에서 처리한다.
* 실행 시점에 조직 설정을 기반으로 Provider를 선택한다.

---

## Provider 구조

```
MessageService
    │
    ▼
ProviderFactory
    │
 ┌──┴─────────────┐
 ▼                ▼
CloudMsgProvider  SendTalkProvider
```

ProviderFactory는 조직 설정을 기반으로 적절한 Provider 구현체를 반환한다.

---

# 3. 메시지 발송 흐름

메시지 발송 요청이 들어오면 다음 순서로 처리된다.

```
Client
   │
   ▼
MessageController
   │
   ▼
MessageService
   │
   ▼
ProviderFactory
   │
   ▼
Provider 선택
   │
   ▼
외부 메시지 API 호출
```

---

# 4. Webhook 처리 흐름

메시지 발송 결과는 Provider에서 Webhook으로 전달된다.

```
External Provider
      │
      ▼
Webhook API
      │
      ▼
StatusMapper
      │
      ▼
MessageLog 상태 업데이트
```

각 Provider마다 상태 값이 다르므로 **StatusMapper를 통해 내부 표준 상태로 변환한다.**

---

# 5. 프로젝트 구조

```
message-system/
│
├── client
│   ├── src
│   │   ├── components
│   │   │   ├── ProviderCard
│   │   │   └── ConfigForm
│   │   │
│   │   ├── store
│   │   │   └── organizationStore
│   │   │
│   │   └── utils
│   │       └── apiTest
│
├── server
│   ├── app
│   │   ├── controllers
│   │   │   ├── MessageController
│   │   │   └── ConfigController
│   │   │
│   │   ├── providers
│   │   │   ├── CloudMsgProvider
│   │   │   └── SendTalkProvider
│   │   │
│   │   ├── factories
│   │   │   └── ProviderFactory
│   │   │
│   │   ├── services
│   │   │   └── MessageService
│   │   │
│   │   └── mappers
│   │       └── StatusMapper
│
└── README.md
```

---

# 6. 데이터 모델 (ERD)

조직별로 메시지 발송 업체 설정을 관리하기 위해 다음과 같은 테이블 구조를 설계하였다.

```
ORGANIZATION
    │
    ├── MESSAGE_PROVIDER_CONFIG
    │
    └── MESSAGE_LOG
```

---

## MESSAGE_PROVIDER_CONFIG

| 필드            | 설명                    |
| ------------- | --------------------- |
| id            | PK                    |
| org_id        | Organization ID       |
| provider_type | CLOUD_MSG / SEND_TALK |
| config_data   | API 설정 JSON           |
| is_active     | 활성 여부                 |

Provider마다 인증 정보 구조가 다르기 때문에 **config_data를 JSON 타입으로 설계하였다.**

---

## MESSAGE_LOG

| 필드            | 설명              |
| ------------- | --------------- |
| id            | PK              |
| org_id        | Organization ID |
| provider_type | 사용된 Provider    |
| external_id   | Provider 메시지 ID |
| status        | 내부 표준 상태        |

---

# 7. 메시지 상태 표준화

Provider마다 서로 다른 상태 값을 사용하므로 내부 상태로 변환한다.

| Provider | External Status | Internal Status |
| -------- | --------------- | --------------- |
| CloudMsg | ACCEPTED        | PENDING         |
| CloudMsg | SENT            | SUCCESS         |
| CloudMsg | FAILED          | FAILED          |
| SendTalk | queued          | PENDING         |
| SendTalk | SUCCESS         | SUCCESS         |
| SendTalk | ERROR           | FAILED          |

---

# 8. 내부 API 설계

## 메시지 발송

```
POST /api/messages
```

Request

```json
{
  "orgId": 1,
  "type": "SMS",
  "to": "01012345678",
  "content": "안녕하세요"
}
```

---

## 메시지 조회

```
GET /api/messages/:id
```

---

## Provider 설정

```
POST /api/provider-config
```

```json
{
  "orgId": 1,
  "provider": "SEND_TALK",
  "config": {
    "accessToken": "xxxx"
  }
}
```

---

# 9. 기술적 결정

| 항목      | 선택               | 이유                      |
| -----    | ----------------   | -----------------------         |
| 설계 패턴  | Strategy Pattern  | Provider 확장성을 확보하기 위해    |
| 설정 구조  | JSON Config       | Provider마다 다른 인증 필드를 수용  |
| 상태 처리  | Webhook 기반       | 비동기 상태 처리                  |

---

# 10. 보안 고려사항

### Webhook Signature 검증

Webhook 요청 위조를 방지하기 위해 Provider Signature 검증을 수행한다.

### API Key 보호

Provider 인증 정보는 서버 환경 변수 및 보안 저장소로 관리한다.

### 설정 검증

Provider 설정 저장 시 **테스트 발송을 수행하여 인증 정보를 검증한다.**

---

# 11. AI 활용 기록

본 설계 과정에서 AI 도구를 활용하여 다음과 같은 부분을 검토하였다.

### 활용 목적

* 서로 다른 인증 방식(HMAC / Bearer)을 사용하는 메시지 API 통합 구조 검토
* Provider 패턴 기반 시스템 설계 검토
* JSON 기반 설정 스키마 설계
* Webhook 기반 상태 처리 구조 검토

### 사용한 프롬프트 예시

```
CloudMsg(HMAC)와 SendTalk(Bearer) 인증 방식을
통합할 Provider 인터페이스 설계 방법을 설명해줘
```

```
메시지 Provider 설정을 JSON으로 저장할 때
확장성과 보안 측면에서 고려할 사항을 설명해줘
```

### 반영 결과

* Provider 패턴 기반 아키텍처 채택
* 인증 로직 Provider 내부 캡슐화
* JSON 기반 Provider 설정 구조 설계
* Webhook 상태 매핑 구조 도입

AI는 **설계 아이디어 검토 및 구조 검증을 위한 보조 도구로 활용했습니다.
---