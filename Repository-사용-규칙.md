# Repository 사용 규칙

몰입캠프에서는 각 주차별 팀 프로젝트를 GitHub repository를 통해 관리합니다.

이 문서는 팀 repository를 어떻게 사용하면 좋은지, 어떤 파일을 올려야 하는지, 어떤 파일을 올리면 안 되는지에 대한 기본 규칙을 안내합니다.

---

## 1. 기본 원칙

몰입캠프의 GitHub repository는 단순히 최종 코드를 제출하는 공간이 아니라, 팀 프로젝트를 관리하고 산출물을 정리하기 위한 협업 공간입니다.

각 팀은 프로젝트 구조를 자유롭게 정할 수 있습니다. 다만 가능한 한 카카오톡, 개인 repository, 압축 파일 공유만으로 코드를 관리하기보다는, 배정된 팀 repository를 중심으로 프로젝트를 진행해 주세요.

이렇게 관리하면 팀원들이 같은 기준으로 코드를 공유할 수 있고, 작업 과정과 최종 산출물이 한곳에 남습니다. 또한 발표, 평가, 포트폴리오 정리, 후속 기수 참고 자료로 활용하기 쉬워집니다.

최종 제출은 **배정된 팀 repository의 `main` branch에 있는 소스 코드**를 기준으로 합니다.  
마감 전에는 최종 동작 버전이 `main` branch에 반영되어 있는지 반드시 확인해 주세요.

또한 하나의 팀 프로젝트는 원칙적으로 **하나의 repository에 정리하는 monorepo 방식**을 권장합니다. Frontend와 Backend가 분리된 프로젝트, Mobile app과 Server가 함께 있는 프로젝트, AI/LLM 기능이 포함된 프로젝트도 가능한 한 하나의 팀 repository 안에 함께 정리해 주세요.

배포가 필요한 프로젝트의 경우, 배포 링크나 실행 파일, 앱 패키지, 게임 빌드 파일, 시연 영상 등 부가 자료를 README에 알기 쉽게 정리해 주세요. GitHub에 직접 올리기 어려운 파일은 외부 링크나 GitHub Release를 사용할 수 있으며, 이 경우에도 README에 파일의 용도와 사용 방법을 명확히 작성해야 합니다.

---

## 2. 팀 repository 제공 방식

각 주차별 팀에는 **하나의 팀 repository만 제공**됩니다.

팀별로 제공된 repository가 해당 주차 프로젝트의 공식 산출물 저장소입니다.

따라서 다음과 같은 방식으로 운영해 주세요.

- 팀 프로젝트는 제공된 하나의 repository 안에 정리합니다.
- Frontend, Backend, Mobile app, Server, AI/LLM, 문서 등을 가능한 한 하나의 repository 안에 함께 관리합니다.
- 프로젝트 일부가 외부 서비스에 배포되더라도, 주요 코드와 설명은 팀 repository에 정리합니다.
- 외부 링크, 배포 링크, 빌드 파일 링크, 시연 영상 링크 등은 README에 정리합니다.

몰입캠프 Organization 안에서 참가자가 임의로 추가 repository를 생성할 수는 없습니다.

추가 repository가 필요한 상황처럼 보이더라도, 먼저 제공된 팀 repository 안에서 정리할 방법을 찾아보는 것을 권장합니다. 실제 개발 환경에서도 조직의 repository 정책과 권한 구조 안에서 프로젝트를 관리해야 하는 경우가 많기 때문입니다.

예를 들어 Frontend와 Backend가 분리되어 있다면, 별도 repository를 만드는 대신 다음과 같은 구조를 사용할 수 있습니다.

```text
frontend/
backend/
docs/
README.md
.env.example
```

또는 monorepo 도구를 사용하는 경우 다음과 같은 구조도 가능합니다.

```text
apps/
  web/
  server/
packages/
  shared/
docs/
README.md
.env.example
```

특정 폴더 구조를 강제하지는 않습니다.  
다만 repository를 처음 보는 사람이 프로젝트 구조를 이해할 수 있도록 README에 설명을 남겨 주세요.

---

## 3. Repository 공개 범위와 권한

몰입캠프 참가자 팀 repository는 기본적으로 **public repository**로 운영됩니다.

이는 각 팀의 산출물을 서로 참고하고, 다른 팀의 결과물을 살펴보며, 캠프 이후에도 포트폴리오와 아카이브로 활용할 수 있도록 하기 위함입니다.

| 대상 | 권한 |
|---|---|
| 본인이 배정된 팀 repository | Maintain |
| 다른 참가자 팀 repository | Read |
| 운영진 repository | 접근 불가 |
| Organization 설정 | 접근 불가 |

본인 팀 repository에는 `Maintain` 권한이 부여됩니다.  
다른 팀 repository는 볼 수 있지만 수정할 수 없습니다.

`Maintain` 권한이 있더라도 Organization 전체 설정, 다른 팀 repository 권한, 운영진 repository에는 접근할 수 없습니다.

---

## 4. Repository 이름 규칙

팀 repository 이름은 보통 다음 규칙을 따릅니다.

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

각 이름은 다음 의미를 가집니다.

| 항목 | 의미 |
|---|---|
| `2026` | 연도 |
| `summer` | 학기 |
| `w1` | 1주차 |
| `c1` | 1분반 |
| `01` | 팀 번호 |

각 주차별 팀 repository는 해당 주차의 팀 편성이 확정된 이후 생성됩니다.

---

## 5. Repository에 포함해야 하는 것

프로젝트 유형은 팀마다 다를 수 있으므로, 특정 폴더 구조를 강제하지는 않습니다.

다만 repository만 보고도 프로젝트를 이해하고 실행하거나 확인할 수 있도록 다음 항목은 포함해 주세요.

### 필수 항목

- 주요 소스 코드
- `README.md`
- 실행 방법 또는 확인 방법
- 배포 링크, 앱 설치 파일 링크, 게임 빌드 링크, 시연 영상 링크 중 해당되는 것
- 팀원 및 역할
- 사용 기술 스택
- 필요한 환경변수 이름을 정리한 `.env.example`

### 권장 항목

- 기획 문서
- 시스템 구조 설명
- API 명세
- DB 스키마
- 배포 방법
- 회고 문서
- 발표 자료 링크
- 시연 영상 링크

문서가 필요한 경우 `docs/` 폴더를 만들어 정리하는 것을 권장합니다.

```text
docs/
├── planning.md
├── architecture.md
├── api-spec.md
├── db-schema.md
├── deployment.md
└── retrospective.md
```

모든 문서를 반드시 작성해야 하는 것은 아닙니다.  
프로젝트에 필요한 문서만 선택적으로 작성해도 됩니다.

---

## 6. README 작성 규칙

`README.md`는 repository의 첫인상입니다.

다른 참가자, 운영진, 후속 기수, 외부인이 repository를 보았을 때 프로젝트를 이해할 수 있도록 README를 정리해 주세요.

README에는 최소한 다음 내용을 포함하는 것을 권장합니다.

```md
# 프로젝트 이름

## 팀원

| 이름 | GitHub | 역할 |
|---|---|---|
|  |  |  |
|  |  |  |

## 프로젝트 소개

한 줄 소개와 프로젝트 목표를 작성합니다.

## 주요 기능

- 기능 1
- 기능 2
- 기능 3

## 기술 스택

- Frontend:
- Backend:
- Database:
- Deployment:
- 기타:

## 실행 방법

프로젝트를 로컬에서 실행하는 방법을 작성합니다.

## 배포 / 시연 링크

- 서비스 URL:
- 발표 자료:
- 시연 영상:
- 앱 패키지 또는 빌드 파일:

## 환경변수

필요한 환경변수는 `.env.example`을 참고하도록 안내합니다.
```

README는 완벽한 보고서가 아니어도 됩니다.  
다만 프로젝트를 처음 보는 사람이 “무엇을 만들었고, 어떻게 실행하거나 확인할 수 있는지”를 알 수 있어야 합니다.

---

## 7. 올리면 안 되는 것

참가자 팀 repository는 public으로 운영되므로 민감 정보가 올라가지 않도록 특히 주의해야 합니다.

다음 항목은 절대 commit하지 마세요.

- `.env`
- API key
- access token
- password
- DB 접속 정보
- private key
- secret key
- 개인 정보가 포함된 데이터
- 외부 서비스 인증 정보

필요한 환경변수 이름은 `.env.example`에 값 없이 작성해 주세요.

예시:

```env
DATABASE_URL=
OPENAI_API_KEY=
NEXT_PUBLIC_API_URL=
```

실제 값은 repository에 올리지 않습니다.

---

## 8. 대용량 파일과 빌드 파일

GitHub repository에는 소스 코드와 문서를 중심으로 올리는 것을 권장합니다.

다음과 같은 파일은 repository에 직접 commit하지 않는 것이 좋습니다.

- `.apk`
- `.ipa`
- `.aab`
- `.exe`
- `.dmg`
- `.zip`
- 대용량 영상 파일
- 대용량 음원 파일
- 대형 데이터셋
- AI 모델 weight
- Unity / Unreal Engine 빌드 결과물

이런 파일은 다음 방식으로 제출하는 것을 권장합니다.

| 파일 종류 | 권장 제출 방식 |
|---|---|
| 앱 설치 파일 | GitHub Release 또는 Google Drive 링크 |
| 게임 빌드 파일 | GitHub Release 또는 Google Drive 링크 |
| 시연 영상 | YouTube unlisted 또는 Google Drive 링크 |
| 대형 데이터셋 | Google Drive, Hugging Face, S3 등 외부 링크 |
| 모델 weight | Hugging Face, Google Drive 등 외부 링크 |

외부 링크를 사용하는 경우, README에 링크와 설명을 반드시 적어 주세요.

---

## 9. `.gitignore` 사용

불필요한 파일이나 민감한 파일이 repository에 올라가지 않도록 `.gitignore`를 설정해 주세요.

특히 다음 항목은 대부분의 프로젝트에서 ignore하는 것을 권장합니다.

```gitignore
# Environment variables
.env
.env.*
!.env.example

# Dependencies
node_modules/

# Logs
*.log
logs/

# OS
.DS_Store
Thumbs.db

# Build outputs
dist/
build/
out/

# IDE
.vscode/
.idea/
```

Unity, Unreal Engine, Mobile App, AI/ML 프로젝트처럼 특수한 구조가 있는 경우에는 프로젝트 유형별 가이드를 참고해 주세요.

---

## 10. Branch와 Pull Request 사용

Branch와 Pull Request 사용은 필수는 아니지만, 팀 협업을 위해 권장합니다.

간단한 방식은 다음과 같습니다.

```text
main
├── feature/login
├── feature/map
└── fix/api-error
```

권장 흐름:

1. `main` branch에서 새 branch를 만듭니다.
2. 기능을 개발합니다.
3. commit 후 push합니다.
4. Pull Request를 만듭니다.
5. 팀원이 확인한 뒤 merge합니다.

예시:

```bash
git checkout -b feature/login
git add .
git commit -m "feat: add login page"
git push origin feature/login
```

급하게 개발해야 하는 경우에는 팀 상황에 맞게 더 단순한 방식으로 진행해도 됩니다.  
다만 최종 제출 기준 branch는 `main`으로 맞춰 주세요.

---

## 11. Issue 사용

Issue 사용은 필수는 아니지만, 작업을 나누고 진행 상황을 정리하는 데 도움이 됩니다.

예를 들어 다음과 같은 Issue를 만들 수 있습니다.

- 로그인 기능 구현
- 메인 화면 UI 작성
- DB 스키마 설계
- 배포 오류 수정
- README 정리
- 발표 자료 준비

Issue를 사용하면 누가 어떤 작업을 맡았는지 확인하기 쉽고, 프로젝트 진행 상황을 나중에 되돌아보기 좋습니다.

---

## 12. Commit 메시지

Commit 메시지는 너무 복잡하게 작성할 필요는 없습니다.

다만 나중에 변경 내역을 이해할 수 있도록 간단하고 의미 있게 작성하는 것을 권장합니다.

예시:

```text
feat: add login page
fix: resolve API error
docs: update README
style: adjust button layout
chore: add env example
```

자주 쓰는 prefix는 다음과 같습니다.

| Prefix | 의미 |
|---|---|
| `feat` | 새로운 기능 |
| `fix` | 버그 수정 |
| `docs` | 문서 수정 |
| `style` | UI 또는 코드 스타일 수정 |
| `refactor` | 구조 개선 |
| `chore` | 설정, 기타 작업 |

엄격한 규칙은 아니며, 팀 내에서 알아보기 쉬운 방식이면 충분합니다.

---

## 13. 다른 팀 repository 참고

다른 팀 repository는 읽을 수 있습니다.

다른 팀의 코드, README, 배포 방식, 기술 스택을 참고하는 것은 가능합니다.  
다만 다음 사항을 지켜 주세요.

- 다른 팀 repository를 직접 수정하지 않습니다.
- 다른 팀의 코드를 그대로 복사하지 않습니다.
- 참고한 코드나 자료가 있다면 README에 출처를 남깁니다.
- 다른 팀의 작업물을 존중합니다.

몰입캠프의 목적은 경쟁만이 아니라 함께 배우고 성장하는 것입니다.

---

## 14. Repository 문제 발생 시

다음과 같은 문제가 발생하면 운영진에게 문의해 주세요.

- 본인 팀 repository가 보이지 않음
- push가 되지 않음
- 권한이 잘못 부여됨
- 잘못된 파일을 commit함
- 민감 정보를 실수로 올림
- repository 설정을 변경할 수 없음
- 외부 배포 서비스와 연결이 되지 않음

문제 상황 제출 Form 링크는 추후 업데이트될 예정입니다.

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

Form 제출 후, 본인 분반 운영진에게도 카카오톡으로 알려주세요.

---

## 15. 최종 확인

프로젝트 마감 전에는 아래 항목을 확인해 주세요.

- [ ] 주요 코드가 repository에 올라가 있다.
- [ ] 최종 동작 버전이 `main` branch에 반영되어 있다.
- [ ] `README.md`가 작성되어 있다.
- [ ] 실행 방법 또는 확인 방법이 적혀 있다.
- [ ] 배포 링크, 빌드 파일 링크, 시연 영상 링크 중 해당되는 것이 적혀 있다.
- [ ] 팀원과 역할이 적혀 있다.
- [ ] 사용 기술 스택이 적혀 있다.
- [ ] `.env`가 commit되지 않았다.
- [ ] API key, token, password가 commit되지 않았다.
- [ ] 대용량 파일은 외부 링크나 Release로 제출했다.
- [ ] 프로젝트가 하나의 팀 repository 안에 정리되어 있다.