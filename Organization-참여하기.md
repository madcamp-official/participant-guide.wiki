# Organization 참여하기

몰입캠프 참가자로 확정된 이후, 운영진은 Form을 통해 참가자의 GitHub username을 수합합니다.

제출된 GitHub username을 기준으로 운영진이 `madcamp-official` GitHub Organization과 각 팀 repository에 참가자를 초대합니다.

참가자는 본인이 실제로 사용할 GitHub 계정을 제출하고, 초대가 도착하면 반드시 수락해야 합니다.

---

## 1. GitHub username 제출하기

참가자로 확정된 이후, 운영진이 GitHub username 제출 Form을 안내합니다.

Form에는 본인이 몰입캠프 기간 동안 실제로 사용할 GitHub 계정의 username을 제출해 주세요.

예를 들어 GitHub 프로필 주소가 다음과 같다면:

```text
https://github.com/example-user
```

제출해야 하는 GitHub username은 다음입니다.

```text
example-user
```

이메일 주소가 아니라 **GitHub username**을 제출해야 합니다.

---

## 2. 주로 사용하는 GitHub 계정 제출하기

GitHub 계정이 여러 개 있는 경우, 몰입캠프 기간 동안 실제로 사용할 계정을 제출해 주세요.

가능하면 다음 조건을 만족하는 계정을 제출하는 것을 권장합니다.

- 평소 개발에 사용하는 계정
- 본인이 계속 접근할 수 있는 계정
- 캠프 기간 동안 팀 repository에 commit할 계정
- Organization 초대 메일 또는 GitHub 알림을 확인할 수 있는 계정

사용하지 않는 예전 계정이나, 로그인 정보가 불확실한 계정을 제출하지 않도록 주의해 주세요.

---

## 3. Organization 초대 수락하기

운영진이 초대를 보내면 GitHub 알림 또는 이메일로 Organization 초대가 도착합니다.

초대는 다음 경로에서 확인할 수 있습니다.

```text
GitHub → 오른쪽 위 알림 또는 이메일 확인
```

또는 아래 Organization 페이지에 접속했을 때 초대 수락 안내가 보일 수 있습니다.

```text
https://github.com/madcamp-official
```

초대가 보이면 **Accept invitation**을 눌러 수락해 주세요.

초대를 수락하지 않으면 본인 팀 repository의 관리 권한이 부여되지 않을 수 있습니다.

---

## 4. 팀 repository 접근 확인하기

각 주차별 팀 repository는 해당 주차의 팀 편성이 확정된 이후 생성됩니다.

따라서 캠프 시작 전에는 아직 팀 repository가 보이지 않거나, repository 권한이 부여되지 않은 상태일 수 있습니다. 이는 정상적인 상황입니다.

팀 repository 이름은 보통 다음 규칙을 따릅니다.

```text
{year}-{semester}-w{week}-{class}{teamNumber}
```

예시:

```text
2026-summer-w1-a01
2026-summer-w2-c07
2026-summer-w3-d05
2026-summer-w4-b10
```

본인이 배정된 주차의 팀 repository가 생성된 이후에는, 해당 repository에 접근할 수 있는지 확인해 주세요.

---

## 5. 참가자 repository 공개 범위

몰입캠프 참가자 프로젝트 repository는 기본적으로 **public repository**로 운영됩니다.

이는 각 팀의 산출물을 서로 참고하고, 다른 팀의 결과물을 살펴보며, 캠프 이후에도 포트폴리오와 아카이브로 활용할 수 있도록 하기 위함입니다.

참가자는 다른 팀 repository도 볼 수 있지만, 수정 권한은 본인 팀 repository에만 부여됩니다.

| 대상 | 권한 |
|---|---|
| 본인이 배정된 팀 repository | Maintain |
| 다른 참가자 팀 repository | Read |
| 운영진 repository | 접근 불가 |
| Organization 설정 | 접근 불가 |

본인 팀 repository에 부여되는 `Maintain` 권한은 프로젝트 진행에 필요한 repository 관리 권한을 포함합니다. 다만 repository 삭제, visibility 변경, Organization 설정 변경 등은 운영진 또는 Organization Owner가 관리합니다.

---

## 6. 민감 정보 업로드 금지

참가자 repository는 public으로 운영되므로, 민감 정보가 올라가지 않도록 특히 주의해야 합니다.

다음 정보는 절대 commit하지 마세요.

- `.env`
- API key
- token
- password
- DB 접속 정보
- 개인 정보가 포함된 데이터
- 외부 서비스 secret
- 배포 서비스 secret

필요한 환경변수 이름은 `.env.example`에 값 없이 작성해 주세요.

예시:

```env
DATABASE_URL=
OPENAI_API_KEY=
NEXT_PUBLIC_API_URL=
```

실제 값은 repository에 올리지 않습니다.

---

## 7. 팀 repository 권한이 없는 경우

캠프 기간 중 본인이 배정된 팀 repository가 생성되었는데도 `Maintain` 권한이 없거나, push가 되지 않는 경우 운영진에게 문의해 주세요.

다음과 같은 상황이 발생할 수 있습니다.

- 본인 팀 repository에 push가 되지 않음
- repository 설정을 변경할 수 없음
- clone은 되지만 push가 되지 않음
- 본인 팀 repository가 아닌 다른 repository에 권한이 부여됨
- Organization 초대를 수락했는데도 본인 팀 repository 권한이 없음

먼저 아래 내용을 확인해 주세요.

- 운영진에게 제출한 GitHub username이 정확한가?
- Organization 초대를 수락했는가?
- 다른 GitHub 계정으로 로그인한 것은 아닌가?
- 본인이 해당 주차 팀에 배정된 것이 맞는가?
- 해당 주차의 팀 repository가 이미 생성된 상태인가?

위 내용을 확인한 뒤에도 문제가 해결되지 않으면, 문제 상황 제출 Form에 내용을 작성한 후 분반 운영진에게 알려주세요.

> 문제 상황 제출 Form 링크는 추후 업데이트될 예정입니다.

문의할 때는 다음 정보를 함께 제출해 주세요.

```text
이름:
GitHub username:
분반:
주차:
팀 번호:
repository 이름 또는 링크:
문제 상황:
오류 메시지 또는 화면 캡처:
```

빠른 확인을 위해 Form 제출 후, 본인 분반 운영진에게도 카카오톡으로 알려주세요.

---

## 8. 계정을 바꾸고 싶은 경우

GitHub username을 제출한 뒤 계정을 바꾸고 싶다면, 가능한 한 빨리 운영진에게 알려주세요.

계정을 바꾸면 Organization 초대, 팀 repository 권한, commit 기록 확인 등에 영향이 있을 수 있습니다.

이미 팀 repository가 생성된 이후에는 변경 처리가 늦어질 수 있으므로, 처음부터 주로 사용할 계정을 정확히 제출하는 것이 좋습니다.

---

## 9. 체크리스트

Organization 참여를 위해 아래 항목을 확인해 주세요.

- [ ] 주로 사용하는 GitHub 계정의 username을 제출했다.
- [ ] GitHub username에 오타가 없는지 확인했다.
- [ ] Organization 초대를 수락했다.
- [ ] 본인 팀 repository가 생성된 이후 접근할 수 있는지 확인했다.
- [ ] 본인 팀 repository에 push할 수 있다.
- [ ] 본인 팀 repository의 관리 권한이 정상적으로 부여되었는지 확인했다.
- [ ] public repository에 민감 정보가 올라가지 않도록 `.env`와 secret을 관리했다.
- [ ] 문제가 있을 경우 문제 상황 제출 Form을 작성하고 분반 운영진에게 알렸다.