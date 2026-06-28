# GitHub 계정 준비

몰입캠프에서는 팀별 프로젝트 repository를 GitHub Organization 안에서 관리합니다.

참가자는 캠프 시작 전까지 사용할 GitHub 계정을 정하고, 운영진이 안내한 Form에 정확한 GitHub username을 제출해야 합니다.

---

## 1. 사용할 GitHub 계정 정하기

몰입캠프 기간 동안 실제로 사용할 GitHub 계정을 정해 주세요.

이미 사용 중인 GitHub 계정이 있다면 새로 만들 필요는 없습니다. GitHub 계정이 없다면 아래 링크에서 생성할 수 있습니다.

[GitHub 가입하기](https://github.com/signup)

가능하면 다음 조건을 만족하는 계정을 사용하는 것을 권장합니다.

- 캠프 기간 동안 계속 접근할 수 있는 계정
- 팀 repository에 commit할 계정
- GitHub 알림 또는 초대 메일을 확인할 수 있는 계정

---

## 2. GitHub username 확인하기

운영진은 GitHub username을 기준으로 참가자를 Organization과 팀 repository에 초대합니다.

GitHub username은 프로필 URL에서 확인할 수 있습니다.

예를 들어 GitHub 프로필 주소가 다음과 같다면:

```text
https://github.com/example-user
```

GitHub username은 다음입니다.

```text
example-user
```

Form에는 이메일 주소가 아니라 GitHub username을 작성해 주세요.

---

## 3. GitHub username 제출하기

운영진이 안내한 Form에 본인의 GitHub username을 제출해 주세요.

제출 전에 아래 항목을 확인해 주세요.

- GitHub 이메일이 아니라 username을 작성했는지
- username에 오타가 없는지
- 실제로 사용할 계정이 맞는지
- GitHub에 정상적으로 로그인할 수 있는지

GitHub username이 잘못 제출되면 Organization 초대와 팀 repository 권한 부여가 지연될 수 있습니다.

---

## 4. Organization 초대 확인하기

운영진이 초대를 보내면 GitHub 알림 또는 이메일로 Organization 초대가 도착합니다.

초대는 보통 다음 경로에서 확인할 수 있습니다.

```text
GitHub → 오른쪽 위 알림
```

또는 Organization 페이지에 접속했을 때 초대 수락 안내가 보일 수 있습니다.

```text
https://github.com/madcamp-official
```

초대가 보이면 `Accept invitation`을 눌러 수락해 주세요.

Organization 초대를 수락해야 본인 팀 repository 권한이 정상적으로 부여될 수 있습니다.

---

## 5. Git 설치 확인하기

로컬에서 Git을 사용할 예정이라면 Git이 설치되어 있는지 확인해 주세요.

```bash
git --version
```

버전이 출력되면 Git이 설치된 상태입니다.

Git이 설치되어 있지 않다면 아래 링크를 참고해 설치할 수 있습니다.

[Git 설치하기](https://git-scm.com/downloads)

터미널 사용이 익숙하지 않은 경우 GitHub Desktop을 사용해도 됩니다.

[GitHub Desktop 다운로드](https://desktop.github.com)

---

## 6. Clone 방식

GitHub repository를 clone하고 push하는 방식은 HTTPS와 SSH 중 편한 방식을 사용하면 됩니다.

| 방식 | 설명 |
|---|---|
| HTTPS | 별도 SSH key 설정 없이 사용할 수 있습니다. |
| SSH | SSH key를 등록해 두면 이후 인증이 편합니다. |

이미 SSH key를 사용하고 있다면 그대로 사용해도 됩니다. 처음 설정하는 경우에는 HTTPS로 시작해도 충분합니다.

---

## 캠프 전 체크리스트

캠프 시작 전까지 아래 항목을 확인해 주세요.

- [ ] 사용할 GitHub 계정을 정했다.
- [ ] GitHub username을 확인했다.
- [ ] 운영진이 안내한 Form에 GitHub username을 제출했다.
- [ ] GitHub에 정상적으로 로그인할 수 있다.
- [ ] Organization 초대 알림 또는 이메일을 확인할 수 있다.
- [ ] 필요한 경우 로컬에 Git을 설치했다.