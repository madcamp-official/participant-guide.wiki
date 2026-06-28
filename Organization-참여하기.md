# Organization 참여하기

몰입캠프 참가자는 `madcamp-official` GitHub Organization 안에서 팀별 repository를 사용합니다.

운영진은 제출된 GitHub username을 기준으로 참가자를 Organization에 초대하고, 각 주차별 팀 repository에 권한을 부여합니다.

---

## 1. GitHub username 제출

참가자는 운영진이 안내한 Form에 몰입캠프 기간 동안 사용할 GitHub username을 제출합니다.

GitHub username은 프로필 URL에서 확인할 수 있습니다.

```text
https://github.com/example-user
```

위 주소에서 GitHub username은 다음과 같습니다.

```text
example-user
```

Form에는 이메일 주소가 아니라 GitHub username을 작성해 주세요.

GitHub 계정이 여러 개 있다면, 실제로 팀 repository에 commit할 계정의 username을 제출해 주세요.

---

## 2. Organization 초대 수락

운영진이 초대를 보내면 GitHub 알림 또는 이메일로 Organization 초대가 도착합니다.

초대는 보통 다음 경로에서 확인할 수 있습니다.

```text
GitHub → 오른쪽 위 알림
```

또는 아래 Organization 페이지에 접속했을 때 초대 수락 안내가 보일 수 있습니다.

```text
https://github.com/madcamp-official
```

초대가 보이면 `Accept invitation`을 눌러 수락해 주세요.

Organization 초대를 수락해야 본인 팀 repository 권한이 정상적으로 부여될 수 있습니다.

---

## 3. 팀 repository 생성

각 주차별 팀 repository는 팀 편성이 확정된 이후 생성됩니다.

따라서 캠프 시작 전이나 팀 편성 직후에는 아직 repository가 보이지 않을 수 있습니다. 이는 정상적인 상황입니다.

3주차와 4주차처럼 자유 팀 구성이 있는 주차에는 팀 신청 마감 이후 repository가 생성됩니다.

- 팀 신청 마감: 해당 주 수요일 23:59
- 팀 repository 생성: 보통 목요일 오후 중

팀 편성 조정, 신청 누락 확인, 운영 상황에 따라 repository 생성 시각은 달라질 수 있습니다.

---

## 4. 팀 repository 이름

팀 repository 이름은 다음 형식을 기준으로 합니다.

```text
{year}-{semester}-w{week}-c{class}-{teamNumber}
```

예시:

```text
2026-summer-w1-c1-01
2026-summer-w2-c3-07
2026-summer-w3-c4-05
2026-summer-w4-c2-10
```

각 항목의 의미는 다음과 같습니다.

| 항목 | 의미 |
|---|---|
| `2026` | 연도 |
| `summer` | 학기 |
| `w1` | 1주차 |
| `c1` | 1분반 |
| `01` | 팀 번호 |

본인이 배정된 팀 repository가 생성된 이후에는 해당 repository에 접근할 수 있는지 확인해 주세요.

---

## 5. 참가자 권한

몰입캠프 참가자 팀 repository는 기본적으로 public repository로 운영됩니다.

참가자는 본인 팀 repository에는 프로젝트 진행에 필요한 권한을 가지고, 다른 팀 repository는 읽을 수 있습니다.

| 대상 | 권한 |
|---|---|
| 본인 팀 repository | Maintain |
| 다른 참가자 팀 repository | Read |
| 운영진 repository | 접근 불가 |
| Organization 설정 | 접근 불가 |

`Maintain` 권한으로는 일반적인 코드 push, branch 생성, Pull Request merge, Issue 관리, README 수정, Release 생성 등을 할 수 있습니다.

다만 repository 삭제, visibility 변경, Organization 설정 변경 등은 참가자가 직접 수행할 수 없습니다.

---

## 6. 팀 repository 접근 확인

팀 repository가 생성된 이후에는 아래 항목을 확인해 주세요.

- 본인 팀 repository가 보이는지
- repository를 clone할 수 있는지
- 본인 계정으로 push할 수 있는지
- 팀원들이 모두 올바르게 접근할 수 있는지

repository가 보이지 않거나 push가 되지 않는 경우, 먼저 아래 내용을 확인해 주세요.

- 제출한 GitHub username이 맞는지
- Organization 초대를 수락했는지
- 현재 로그인한 GitHub 계정이 제출한 계정과 같은지
- 해당 주차의 팀 repository가 이미 생성되었는지
- 본인이 해당 팀에 배정된 것이 맞는지

---

## 7. 권한 문제가 있는 경우

다음과 같은 문제가 있으면 문제 상황 제출 Form을 작성한 뒤 분반 운영진에게 알려주세요.

- 본인 팀 repository가 보이지 않음
- 본인 팀 repository에 push할 수 없음
- 본인 팀이 아닌 repository에 권한이 부여됨
- 팀원 권한이 잘못 부여된 것으로 보임
- Organization 초대를 수락했는데도 repository 권한이 없음
- GitHub App / OAuth App access request가 발생함
- 배포 서비스 연결 중 Organization 승인이 필요함

문의할 때는 가능하면 아래 정보를 함께 정리해 주세요.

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

문제 상황 제출 Form이 아직 공개되지 않은 경우, 위 정보를 정리해 본인 분반 운영진에게 먼저 알려주세요.

---

## 8. GitHub 계정을 바꾸고 싶은 경우

GitHub username 제출 이후 사용할 계정을 바꾸고 싶다면 가능한 한 빨리 운영진에게 알려주세요.

계정 변경은 Organization 초대, 팀 repository 권한, commit 기록 확인 등에 영향을 줄 수 있습니다.

이미 팀 repository가 생성된 이후에는 변경 처리가 늦어질 수 있으므로, 처음부터 실제로 사용할 계정을 제출하는 것을 권장합니다.

---

## 체크리스트

Organization 참여를 위해 아래 항목을 확인해 주세요.

- [ ] 실제로 사용할 GitHub username을 제출했다.
- [ ] Organization 초대를 수락했다.
- [ ] 본인 팀 repository가 생성된 이후 접근할 수 있다.
- [ ] 본인 팀 repository를 clone할 수 있다.
- [ ] 본인 팀 repository에 push할 수 있다.
- [ ] 팀원들의 repository 접근 권한이 정상적으로 부여되어 있다.