# 알림

상품 일정을 이메일로 알려줍니다. 흐름은 세 단계입니다.

1. 이메일 등록과 인증: [POST /notifications/email/send-verification](#post-notifications-email-send-verification)으로 알림 받을 이메일을 등록합니다. 새 주소면 인증 메일을 보내고, 사용자가 메일의 링크([GET /notifications/email/verify](#get-notifications-email-verify))를 누르면 회원 이메일이 그 주소로 바뀌고 인증이 끝납니다. 인증할 때까지는 기존 이메일과 인증 상태를 그대로 씁니다. 한 이메일은 한 회원만 쓸 수 있습니다(대소문자 무시).
2. 알림 설정: [POST /notifications/settings](#post-notifications-settings)로 대상과 알림 종류를 등록하면 발송 일정(`schedules`)이 만들어집니다. 가입 상품을 등록하면([POST /joined-products](#post-joined-products)) 만기 알림은 자동으로 설정됩니다.
3. 발송: 매일 09:00(Asia/Seoul)에 발송일이 오늘이고 설정이 `ACTIVE`인 일정을 보냅니다. 받는 주소는 회원 이메일입니다.

구글 로그인 사용자는 구글이 확인한 이메일을 계정 이메일로 기억합니다. 그 주소가 지금 회원 이메일과 같으면 로그인할 때 인증된 것으로 처리하고, 나중에 계정 이메일로 되돌릴 때는 인증 메일 없이 바로 적용합니다.

**발송 규칙**

- 이메일이 없거나, 인증 전이거나, 전체 알림이 꺼진 주소([GET /notifications/global](#get-notifications-global), 메일의 수신거부 포함)면 보내지 않고 일정을 `SKIPPED`로 둡니다.
- 발송할 때 대상을 다시 확인합니다. 회차 일정이 바뀌어 설정한 날짜에 시작하거나 마감하는 회차가 없거나, 가입 상품이 지워졌으면 보내지 않고 `SKIPPED`로 둡니다.
- 한 회원에게 같은 날 보낼 알림이 2건 이상이면 메일 한 통으로 묶습니다. 마감(가까운 순), 시작, 만기 순으로 최대 10건을 보여주고 나머지는 건수만 적습니다.
- 발송에 실패한 일정은 `FAILED`로 두고 다시 보내지 않습니다.
- 이메일이 인증되지 않았고 인증 링크로 인증한 적도 없는 회원이 마지막으로 인증 메일을 보낸 지 7일이 지나면, 매일 08:50(Asia/Seoul)에 그 회원의 알림 설정 중 만든 지 7일이 지난 것을 지웁니다.

알림 메일 아래의 수신거부 링크는 [GET /notifications/unsubscribe](#get-notifications-unsubscribe)를, 메일 헤더의 원클릭 수신거부(`List-Unsubscribe`)는 [POST /notifications/unsubscribe](#post-notifications-unsubscribe)를 가리킵니다.

이 문서의 엔드포인트는 응답을 `data`로 감싸지 않습니다.

## GET /notifications/email

알림 받을 이메일의 상태를 조회합니다.

- 인증: 로그인

### 요청

요청 값은 없습니다.

### 응답

`200 OK`

```json
{
  "email": "fin@example.com",
  "verified": true,
  "pendingEmail": "new@example.com"
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `email` | string | 지금 회원 이메일. 알림은 이 주소로 갑니다. 없으면 `null` |
| `verified` | boolean | `email`이 인증됐는지 |
| `pendingEmail` | string | 인증 메일을 보내고 아직 인증하지 않은 이메일. 가장 최근에 보낸 인증 메일 기준이며, 링크가 만료됐어도 보낸 지 7일 안이면 남습니다. 인증했거나, 7일이 지났거나, 인증된 `email`과 같으면 `null` |

### 오류

| 상태 | 코드 | 상황 |
|---|---|---|
| 404 | `N001` | 회원을 찾을 수 없음 |

## POST /notifications/email/send-verification

알림 받을 이메일을 등록합니다. 새 주소면 인증 메일을 보냅니다. 메일의 링크는 서버의 [GET /notifications/email/verify](#get-notifications-email-verify)를 가리키고, 24시간 동안 한 번 쓸 수 있습니다.

- 인증: 로그인

### 요청

| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `email` | string | O | 알림 받을 이메일. 이메일 형식이어야 합니다. |

```json
{ "email": "fin@example.com" }
```

- 지금 인증된 회원 이메일이나 계정 이메일과 같으면(대소문자 무시) 메일을 보내지 않고 바로 적용합니다. 계정 이메일이면 회원 이메일을 그 주소로 바꾸고 인증된 상태로 만듭니다. 이때 인증을 기다리던 다른 주소의 링크는 모두 무효가 됩니다.
- 그 밖의 주소는 인증 메일을 보냅니다. 주소는 앞뒤 공백을 지우고 소문자로 바꿔 쓰므로, 인증하면 회원 이메일도 소문자 주소가 됩니다. 회원 이메일은 인증이 끝날 때 바뀝니다.
- 인증 메일 발송 제한은 아래와 같고, 이 엔드포인트와 [POST /notifications/email/resend-verification](#post-notifications-email-resend-verification)으로 보낸 메일을 함께 셉니다. 메일 없이 바로 적용한 요청은 세지 않습니다.
  - 회원이 마지막으로 인증 메일을 보낸 지 60초가 지나지 않았으면 주소와 상관없이 `N003`입니다.
  - 최근 24시간 동안 그 회원이 보낸 인증 메일이 5통이거나, 그 주소로 간 인증 메일이 회원과 상관없이 5통이면 `N024`입니다. 가장 오래된 발송이 24시간을 넘기면 다시 보낼 수 있습니다.
- 다시 보내도 앞서 보낸 링크는 만료되거나 쓰이기 전까지 유효합니다.

### 응답

`200 OK`

```json
{ "verified": false }
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `verified` | boolean | 인증 메일 없이 바로 적용했으면 `true`, 인증 메일을 보냈으면 `false` |

### 오류

| 상태 | 코드 | 상황 |
|---|---|---|
| 404 | `N001` | 회원을 찾을 수 없음 |
| 409 | `U002` | 다른 회원이 이미 쓰는 이메일 |
| 429 | `N003` | 마지막으로 인증 메일을 보낸 지 60초가 지나지 않음 |
| 429 | `N024` | 최근 24시간 동안 이 회원이나 이 주소로 보낸 인증 메일이 5통 |
| 500 | `N004` | 메일 발송 실패 |

## POST /notifications/email/resend-verification

받은 인증 링크의 토큰으로 같은 주소에 인증 메일을 다시 보냅니다. 링크가 만료된 화면에서 로그인 없이 쓰는 용도입니다.

- 인증: 공개

### 요청

| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `token` | string | O | 받은 인증 링크의 `token` 값. 만료된 토큰도 됩니다. |

```json
{ "token": "q1w2e3r4..." }
```

- 그 주소로 가장 최근에 보낸 인증 링크의 토큰만 받습니다. 다시 보낸 뒤 이전 링크의 토큰으로 요청하면 `N002`입니다. 이전 링크로 인증([GET /notifications/email/verify](#get-notifications-email-verify))하는 것은 24시간 안이면 그대로 됩니다.
- 로그인하지 않은 요청이므로 인증 메일만 다시 보내고 회원 이메일, 인증 상태, 인증을 기다리는 다른 주소는 바꾸지 않습니다. 그 주소가 계정 이메일이나 인증된 회원 이메일이어도 메일을 보냅니다.
- 발송 제한(60초, 24시간 5통)은 [POST /notifications/email/send-verification](#post-notifications-email-send-verification)과 같고 함께 셉니다.

### 응답

`200 OK`

```json
{ "maskedEmail": "fi***@example.com" }
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `maskedEmail` | string | 인증 메일을 보낸 주소. `@` 앞은 두 글자만 보여주고 나머지는 `***`로 가립니다. |

### 오류

| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `N002` | 없는 토큰, 8자보다 짧은 토큰, 그 주소로 더 최근에 보낸 링크가 있는 토큰 |
| 400 | `N005` | 이미 인증에 쓴 토큰 |
| 400 | `N021` | 이 토큰의 인증 메일을 보낸 지 7일이 지나 알림 신청이 취소됨 |
| 409 | `U002` | 다른 회원이 이미 쓰는 이메일 |
| 429 | `N003` | 이 회원이 마지막으로 인증 메일을 보낸 지 60초가 지나지 않음 |
| 429 | `N024` | 최근 24시간 동안 이 회원이나 이 주소로 보낸 인증 메일이 5통 |
| 500 | `N004` | 메일 발송 실패 |

## GET /notifications/email/verify

인증 메일의 링크입니다. 토큰을 확인해 이메일 인증을 끝내고 프론트로 이동시킵니다. XHR이 아니라 브라우저 이동으로 열립니다.

- 인증: 공개

### 요청

| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| query | `token` | string | O | 인증 메일 링크에 담긴 토큰 |

### 응답

`302 Found`. `Location`은 `<프론트 출처>/verify-success`입니다. 회원 이메일이 인증한 이메일로 바뀌고 인증된 상태가 됩니다.

이미 쓴 링크를 다시 눌러도, 회원 이메일이 여전히 그 주소이고 인증된 상태면 같은 곳으로 이동합니다.

실패하면 이동하지 않고 아래 오류를 JSON으로 반환합니다.

### 오류

| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `N002` | 없는 토큰, 8자보다 짧은 토큰, 이미 쓴 토큰인데 그 뒤 회원 이메일이 바뀌었거나 인증이 풀림 |
| 400 | `N020` | 링크가 만료됨(보낸 지 24시간 지남) |
| 400 | `N021` | 보낸 지 7일이 지났고 회원 이메일이 인증되지 않은 상태. 알림 신청이 취소된 것으로 봅니다. |
| 409 | `U002` | 인증 메일을 보낸 뒤 다른 회원이 같은 이메일을 쓰게 됨 |

## POST /notifications/settings

알림 설정을 등록하고 발송 일정을 만듭니다.

- 인증: 로그인

### 요청

| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `targetId` | number | O | 알림 대상 ID. `ROUND`면 상품 ID(회차 ID가 아님)이고 회차는 `deadlineDate`나 `startDate`로 구분합니다. `SUBSCRIPTION`이면 내 가입 상품 ID([GET /joined-products](#get-joined-products)의 `id`)입니다. |
| body | `targetType` | string | O | `ROUND`(정책 상품 회차), `SUBSCRIPTION`(가입 상품) |
| body | `notificationType` | string | O | `DEADLINE`(마감), `START`(시작), `MATURITY`(만기) |
| body | `deadlineDate` | string (yyyy-MM-dd) | X | 신청 마감일. `ROUND` + `DEADLINE`이면 필수이고 오늘보다 뒤여야 합니다. 그 상품에 이 날 마감하는 회차가 있어야 합니다. |
| body | `startDate` | string (yyyy-MM-dd) | X | 신청 시작일. `ROUND` + `START`이면 필수입니다. 그 상품에 이 날 시작하는 회차가 있어야 합니다. |

```json
{
  "targetId": 101,
  "targetType": "ROUND",
  "notificationType": "DEADLINE",
  "deadlineDate": "2026-12-12"
}
```

**지원하는 알림과 발송 시점**

| `targetType` | `notificationType` | 발송 시점 |
|---|---|---|
| `ROUND` | `DEADLINE` | 마감 7일, 3일, 1일 전 |
| `ROUND` | `START` | 시작 전날, 당일 |
| `SUBSCRIPTION` | `MATURITY` | 만기 30일, 7일 전 |

그 밖의 조합은 `N013`입니다.

- 발송 시각(09:00, Asia/Seoul)이 이미 지난 시점은 빼고 일정을 만듭니다. 발송일이 오늘이면 09:00 전에 등록해야 포함됩니다. 남는 시점이 없으면 `N012`입니다.
- `START`의 발송 시점이 모두 지났으면 같은 회차의 마감 알림으로 바꿔 등록합니다. 이때 응답의 `notificationType`은 `DEADLINE`이고, 마감 알림의 규칙(마감일이 오늘보다 뒤, 남은 시점)을 그대로 따릅니다.
- 같은 `targetId`, `targetType`, `notificationType`의 설정이 이미 있으면, 아직 보낼 일정이 남아 있을 때는 `N009`입니다. 일정이 모두 끝난 설정이면 그 설정을 지우고 새로 만듭니다. 그래서 다음 회차의 알림을 다시 설정할 수 있습니다.
- 받는 중인 알림 설정(`ACTIVE`이고 보낼 일정이 남은 설정)은 회원당 30개까지입니다. 가입 상품을 등록할 때 자동으로 만드는 만기 알림은 이 한도를 검사하지 않지만 개수에는 들어갑니다.

### 응답

`201 Created`

```json
{
  "id": 12,
  "targetId": 101,
  "targetType": "ROUND",
  "notificationType": "DEADLINE",
  "status": "ACTIVE",
  "schedules": [
    { "id": 31, "sendDate": "2026-12-05", "offsetLabel": "D-7", "status": "SCHEDULED" },
    { "id": 32, "sendDate": "2026-12-09", "offsetLabel": "D-3", "status": "SCHEDULED" },
    { "id": 33, "sendDate": "2026-12-11", "offsetLabel": "D-1", "status": "SCHEDULED" }
  ]
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `id` | number | 알림 설정 ID |
| `targetId` | number | 대상 ID |
| `targetType` | string | `ROUND`, `SUBSCRIPTION` |
| `notificationType` | string | `DEADLINE`, `START`, `MATURITY`. 시작 알림이 마감 알림으로 바뀌었으면 `DEADLINE` |
| `status` | string | `ACTIVE`, `INACTIVE`. 등록 직후는 `ACTIVE` |
| `schedules[].id` | number | 발송 일정 ID |
| `schedules[].sendDate` | string (yyyy-MM-dd) | 발송일 |
| `schedules[].offsetLabel` | string | 기준일(마감일, 시작일, 만기일)까지 남은 날. `D-7`, `D-3`, `D-1`(마감), `D-1`, `D-0`(시작), `D-30`, `D-7`(만기) |
| `schedules[].status` | string | `SCHEDULED`(대기), `SENDING`(발송 중), `SENT`(발송함), `FAILED`(발송 실패), `SKIPPED`(조건이 안 맞아 건너뜀) |

### 오류

| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `N010` | `ROUND` + `DEADLINE`인데 `deadlineDate`가 없거나 오늘 또는 그 이전 |
| 400 | `N012` | 남은 발송 시점이 없음 |
| 400 | `N013` | 지원하지 않는 `targetType`, `notificationType` 조합 |
| 400 | `N019` | `ROUND` + `START`인데 `startDate`가 없음 |
| 400 | `N022` | 받는 중인 알림 설정이 이미 30개 |
| 404 | `N001` | 회원을 찾을 수 없음 |
| 404 | `N011` | 날짜에 맞는 회차가 없거나, 없는 가입 상품이거나 다른 회원의 가입 상품 |
| 409 | `N009` | 같은 대상, 같은 종류의 설정에 보낼 일정이 남아 있음 |

## GET /notifications/settings

내 알림 설정 목록을 조회합니다.

- 인증: 로그인

### 요청

요청 값은 없습니다.

### 응답

`200 OK`. 설정 배열이고, 항목은 [POST /notifications/settings](#post-notifications-settings)의 응답과 같습니다. 설정 ID 순으로 정렬합니다. 설정이 없으면 빈 배열입니다.

보낼 일정이 남은 설정만 담습니다. 발송일이 오늘 이후이고 `SCHEDULED`나 `SENDING`인 일정이 하나도 없으면 끝난 설정으로 보고 뺍니다. `INACTIVE`여도 남은 일정이 있으면 담습니다.

```json
[
  {
    "id": 12,
    "targetId": 101,
    "targetType": "ROUND",
    "notificationType": "DEADLINE",
    "status": "ACTIVE",
    "schedules": [
      { "id": 31, "sendDate": "2026-12-05", "offsetLabel": "D-7", "status": "SENT" },
      { "id": 32, "sendDate": "2026-12-09", "offsetLabel": "D-3", "status": "SCHEDULED" }
    ]
  }
]
```

## GET /notifications/settings/{settingId}

알림 설정 하나를 조회합니다. 끝난 설정도 조회할 수 있습니다.

- 인증: 로그인

### 요청

| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| path | `settingId` | number | O | 알림 설정 ID |

### 응답

`200 OK`. [POST /notifications/settings](#post-notifications-settings)의 응답과 같습니다.

### 오류

| 상태 | 코드 | 상황 |
|---|---|---|
| 404 | `N008` | 없는 설정이거나 다른 회원의 설정 |

## DELETE /notifications/settings/{settingId}

알림 설정을 삭제합니다. 발송 일정도 함께 지웁니다.

- 인증: 로그인

### 요청

| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| path | `settingId` | number | O | 알림 설정 ID |

### 응답

`204 No Content`

### 오류

| 상태 | 코드 | 상황 |
|---|---|---|
| 404 | `N008` | 없는 설정이거나 다른 회원의 설정 |

## PATCH /notifications/settings/{settingId}/toggle

알림 설정의 `status`를 `ACTIVE`와 `INACTIVE` 사이에서 바꿉니다. 발송 일정은 그대로 둡니다.

- 인증: 로그인

### 요청

| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| path | `settingId` | number | O | 알림 설정 ID |

`INACTIVE`인 동안 발송일이 지난 일정은 다시 `ACTIVE`로 바꿔도 보내지 않습니다(`SCHEDULED`로 남습니다).

`ACTIVE`로 켤 때는 받는 중인 알림 설정이 30개를 넘지 않는지 확인합니다.

### 응답

`200 OK`. 바뀐 설정입니다. 형태는 [POST /notifications/settings](#post-notifications-settings)의 응답과 같습니다.

### 오류

| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `N022` | 켜려는데 받는 중인 알림 설정이 이미 30개 |
| 404 | `N008` | 없는 설정이거나 다른 회원의 설정 |

## GET /notifications/global

전체 알림이 켜져 있는지 조회합니다. 상태는 회원 이메일 주소 단위이고, 메일의 수신거부와 같은 상태입니다.

- 인증: 로그인

### 요청

요청 값은 없습니다.

### 응답

`200 OK`

```json
{ "enabled": false, "pausedReason": "UNSUBSCRIBE" }
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `enabled` | boolean | 전체 알림이 켜져 있는지. 끄거나 수신거부한 적이 없으면 `true` |
| `pausedReason` | string | 꺼진 이유. `MYPAGE`([PUT /notifications/global](#put-notifications-global)로 끔), `UNSUBSCRIBE`(메일에서 수신거부), `SPAM_COMPLAINT`(스팸 신고. 지금은 이 값으로 바꾸는 곳이 없음). 켜져 있으면 `null` |

### 오류

| 상태 | 코드 | 상황 |
|---|---|---|
| 404 | `N001` | 회원을 찾을 수 없음 |

## PUT /notifications/global

전체 알림을 켜거나 끕니다. 알림 설정과 일정은 그대로 두고 발송만 멈추거나 다시 시작합니다.

- 인증: 로그인

### 요청

| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `enabled` | boolean | O | 켜려면 `true`, 끄려면 `false` |

```json
{ "enabled": false }
```

- 꺼져 있는 동안 발송일이 된 일정은 `SKIPPED`가 되고, 다시 켜도 보내지 않습니다.
- 켜면 메일에서 한 수신거부도 함께 풀립니다.
- 이미 꺼져 있는데 `false`를 보내면 꺼진 이유(`pausedReason`)를 그대로 둡니다.
- 이메일 주소 단위 상태라, 인증된 회원 이메일이 있어야 바꿀 수 있습니다.

### 응답

`200 OK`. 바뀐 상태입니다. 형태는 [GET /notifications/global](#get-notifications-global)의 응답과 같습니다.

### 오류

| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `N023` | 회원 이메일이 없거나 인증되지 않음 |
| 404 | `N001` | 회원을 찾을 수 없음 |

## GET /joined-products

내 가입 상품 목록을 조회합니다. 가입 상품은 사용자가 실제로 가입한 상품을 직접 등록한 것이고, 만기 알림의 대상입니다.

- 인증: 약관 동의

### 요청

요청 값은 없습니다.

### 응답

`200 OK`. 만기일이 가까운 순(같으면 `id` 순)입니다. 없으면 빈 배열입니다.

```json
[
  {
    "id": 7,
    "productId": 512,
    "productPropertyId": 1024,
    "productName": "우리 SUPER주거래 적금",
    "providerName": "우리은행",
    "startDate": "2026-01-15",
    "termMonths": 12,
    "maturityDate": "2027-01-15",
    "dday": 21,
    "matured": false,
    "depositAmount": 300000,
    "notification": {
      "id": 40,
      "targetId": 7,
      "targetType": "SUBSCRIPTION",
      "notificationType": "MATURITY",
      "status": "ACTIVE",
      "schedules": [
        { "id": 81, "sendDate": "2026-12-16", "offsetLabel": "D-30", "status": "SENT" },
        { "id": 82, "sendDate": "2027-01-08", "offsetLabel": "D-7", "status": "SCHEDULED" }
      ]
    }
  }
]
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `id` | number | 가입 상품 ID |
| `productId` | number | 상품 ID |
| `productPropertyId` | number | 등록할 때 고른 상품 옵션 ID. 수집에서 옵션이 지워지면 `null` |
| `productName` | string | 상품명 |
| `providerName` | string | 금융사 이름. 옵션이 지워지면 `null` |
| `startDate` | string (yyyy-MM-dd) | 가입일 |
| `termMonths` | number | 저축 기간(개월) |
| `maturityDate` | string (yyyy-MM-dd) | 만기일. 가입일에 저축 기간을 더한 날이고, 같은 날짜가 없으면 그 달 말일입니다. 휴일은 보정하지 않습니다. |
| `dday` | number | 오늘(Asia/Seoul)부터 만기일까지 남은 일수. 만기일이 지나면 음수 |
| `matured` | boolean | 만기일이 지났는지. 만기 당일은 `false` |
| `depositAmount` | number | 예치 금액(적금은 월 납입액, 원). 입력하지 않았으면 `null` |
| `notification` | object | 만기 알림 설정. 형태는 [POST /notifications/settings](#post-notifications-settings)의 응답과 같습니다. 사용자가 지웠거나, 등록할 때 남은 발송 시점이 없었으면 `null` |

## POST /joined-products

찜한 상품을 가입 상품으로 등록하고 만기 알림을 설정합니다.

- 인증: 약관 동의

### 요청

| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `productPropertyId` | number | O | 찜한 상품 옵션 ID([GET /favorites](favorites.md#get-favorites)의 `productPropertyId`) |
| body | `startDate` | string (yyyy-MM-dd) | O | 가입일. 오늘(Asia/Seoul)이나 그 이전이어야 하고, 5년 전 같은 날보다 앞서면 안 됩니다. |
| body | `termMonths` | number | O | 저축 기간(개월). `1`, `3`, `6`, `12`, `24`, `36` 중 하나 |
| body | `depositAmount` | number | X | 예치 금액(적금은 월 납입액, 원). 보낼 때는 0보다 커야 합니다. |

```json
{
  "productPropertyId": 1024,
  "startDate": "2026-01-15",
  "termMonths": 12,
  "depositAmount": 300000
}
```

- 상품 단위로 한 번만 등록할 수 있습니다. 같은 상품의 다른 옵션으로 등록해도 `N015`입니다.
- 만기 30일, 7일 전 알림을 자동으로 설정합니다. 발송 규칙은 [POST /notifications/settings](#post-notifications-settings)와 같고, 남은 발송 시점이 없으면 알림 없이 등록합니다. 알림 설정 30개 한도는 검사하지 않습니다.
- 찜을 해제해도 가입 상품과 만기 알림은 남습니다.

### 응답

`201 Created`. 등록한 가입 상품입니다. 형태는 [GET /joined-products](#get-joined-products)의 항목과 같습니다.

### 오류

| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `N016` | 찜하지 않은 상품 옵션 |
| 400 | `N017` | 가입일이 미래이거나 5년보다 전 |
| 400 | `N018` | 허용하지 않는 저축 기간 |
| 409 | `N015` | 같은 상품을 이미 등록함 |

## PUT /joined-products/{id}

가입일과 저축 기간을 바꾸고 만기 알림 일정을 다시 잡습니다. 만기가 지난 상품을 다시 가입했을 때도 씁니다.

- 인증: 약관 동의

### 요청

| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| path | `id` | number | O | 가입 상품 ID |
| body | `startDate` | string (yyyy-MM-dd) | O | 가입일. 규칙은 [POST /joined-products](#post-joined-products)와 같습니다. |
| body | `termMonths` | number | O | 저축 기간(개월). `1`, `3`, `6`, `12`, `24`, `36` 중 하나 |
| body | `depositAmount` | number | X | 예치 금액(원). 보내지 않으면 기존 값을 유지하고, 지울 수는 없습니다. |

```json
{ "startDate": "2026-12-20", "termMonths": 6 }
```

만기일이 바뀌면 만기 알림을 다음처럼 맞춥니다.

- 알림 설정이 있으면 아직 보내지 않은(`SCHEDULED`) 일정을 지우고 새 만기일 기준으로 다시 만듭니다. 꺼 둔(`INACTIVE`) 설정은 꺼진 채로 둡니다. 새 기준으로 남은 발송 시점이 없으면 설정을 지웁니다.
- 알림 설정이 없을 때, 이전 만기일 기준으로 아직 보낼 시점이 남아 있었으면 사용자가 지운 것으로 보고 다시 만들지 않습니다. 남은 시점이 없었으면 새 만기일 기준으로 만듭니다.

### 응답

`200 OK`. 바뀐 가입 상품입니다. 형태는 [GET /joined-products](#get-joined-products)의 항목과 같습니다.

### 오류

| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `N017` | 가입일이 미래이거나 5년보다 전 |
| 400 | `N018` | 허용하지 않는 저축 기간 |
| 404 | `N014` | 없는 가입 상품이거나 다른 회원의 가입 상품 |

## DELETE /joined-products/{id}

가입 상품을 삭제합니다. 만기 알림 설정과 일정도 함께 지웁니다.

- 인증: 약관 동의

### 요청

| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| path | `id` | number | O | 가입 상품 ID |

### 응답

`204 No Content`

### 오류

| 상태 | 코드 | 상황 |
|---|---|---|
| 404 | `N014` | 없는 가입 상품이거나 다른 회원의 가입 상품 |

## GET /notifications/unsubscribe

알림 메일의 수신거부 링크입니다. 이 이메일 주소의 전체 알림을 끕니다([GET /notifications/global](#get-notifications-global)의 `pausedReason`은 `UNSUBSCRIBE`). 인증 메일은 막지 않습니다. 브라우저 이동으로 열립니다.

- 인증: 공개

### 요청

| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| query | `email` | string | O | 수신거부할 이메일 |
| query | `sig` | string | O | `email`에 대한 서버 서명. 서버만 만들 수 있으므로 메일 링크에 담긴 값을 그대로 씁니다. |

### 응답

`200 OK`. 본문은 JSON이 아닌 문자열입니다.

```text
수신거부가 완료되었습니다. 더 이상 알림 이메일을 받지 않습니다.
```

### 오류

| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `N006` | `sig`가 `email`과 맞지 않음 |

## POST /notifications/unsubscribe

메일 앱의 원클릭 수신거부(RFC 8058)입니다. 알림 메일의 `List-Unsubscribe` 헤더가 이 주소를 가리키고, 메일 앱의 수신거부 버튼이 호출합니다. 동작은 [GET /notifications/unsubscribe](#get-notifications-unsubscribe)와 같습니다.

- 인증: 공개

### 요청

| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| query | `email` | string | O | 수신거부할 이메일 |
| query | `sig` | string | O | [GET /notifications/unsubscribe](#get-notifications-unsubscribe)와 같은 서명 |

메일 앱은 본문으로 `List-Unsubscribe=One-Click`을 보내지만 서버는 본문을 쓰지 않습니다.

### 응답

`200 OK`. 본문은 없습니다.

### 오류

| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `N006` | `sig`가 `email`과 맞지 않음 |

## POST /notifications/unsubscribe/cancel

수신거부를 해제합니다. 꺼진 이유와 상관없이 이 주소의 전체 알림을 다시 켭니다. 수신거부한 적이 없는 이메일이어도 성공으로 응답합니다.

- 인증: 공개

### 요청

| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| query | `email` | string | O | 수신거부를 해제할 이메일 |
| query | `sig` | string | O | [GET /notifications/unsubscribe](#get-notifications-unsubscribe)와 같은 서명 |

### 응답

`200 OK`. 본문은 JSON이 아닌 문자열입니다.

```text
수신거부가 해제되었습니다.
```

### 오류

| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `N006` | `sig`가 `email`과 맞지 않음 |
