# Repository 사용 규칙

몰입캠프에서는 각 주차별 팀 프로젝트를 GitHub repository를 통해 관리합니다.

이 문서는 팀 repository를 어떤 기준으로 사용하고, 최종 산출물을 어떻게 정리하면 되는지 안내합니다.

---

## 1. 기본 원칙

각 주차별 팀에는 하나의 팀 repository가 제공됩니다.

팀 repository는 해당 주차 프로젝트의 공식 산출물 저장소입니다. 팀은 이 repository를 중심으로 코드를 공유하고, README와 배포/시연 자료를 정리합니다.

기본 원칙은 다음과 같습니다.

- 프로젝트는 배정된 팀 repository 하나에 정리합니다.
- 최종 제출 기준은 팀 repository의 `main` branch입니다.
- 프로젝트 구조는 팀 자율입니다.
- Frontend, Backend, Mobile App, AI Server 등이 나뉘어도 가능한 한 하나의 repository 안에 정리합니다.
- 배포 링크, 앱 패키지, 게임 빌드, 시연 영상 등은 README에 정리합니다.
- repository를 처음 보는 사람이 README만 보고 프로젝트를 이해하고 확인할 수 있도록 정리합니다.

---

## 2. Repository 이름 규칙

팀 repository 이름은 보통 다음 형식을 따릅니다.

```text id="7d0w99"
{year}-{semester}-w{week}-c{class}-{teamNumber}
```

예시:

```text id="uayb9l"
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

각 주차별 팀 repository는 팀 편성이 확정된 이후 생성됩니다.

---

## 3. 권한과 공개 범위

몰입캠프 참가자 팀 repository는 기본적으로 public repository로 운영됩니다.

| 대상 | 권한 |
|---|---|
| 본인 팀 repository | Maintain |
| 다른 참가자 팀 repository | Read |
| 운영진 repository | 접근 불가 |
| Organization 설정 | 접근 불가 |

본인 팀 repository에서는 코드 push, branch 생성, Pull Request merge, Issue 관리, README 수정, Release 생성 등 프로젝트 진행에 필요한 일반적인 작업을 할 수 있습니다.

다른 팀 repository는 읽고 참고할 수 있지만, 직접 수정할 수는 없습니다.

---

## 4. 권장 repository 구조

특정 폴더 구조를 강제하지는 않습니다.

다만 프로젝트를 처음 보는 사람이 구조를 이해할 수 있도록, 구성요소별로 폴더를 나누고 README에 설명을 적어 주세요.

### Frontend + Backend 프로젝트 예시

```text id="pu3mlm"
.
├── frontend/
├── backend/
├── docs/
├── README.md
└── .env.example
```

### 여러 구성요소가 있는 프로젝트 예시

```text id="qqf708"
.
├── apps/
│   ├── web/
│   ├── server/
│   └── mobile/
├── packages/
│   └── shared/
├── docs/
├── README.md
└── .env.example
```

### AI / LLM 기능이 있는 프로젝트 예시

```text id="9llk6q"
.
├── frontend/
├── backend/
├── ai-server/
├── prompts/
├── data_sample/
├── docs/
├── README.md
└── .env.example
```

### Unity / Unreal / Game 프로젝트 예시

```text id="66dn1i"
.
├── game/
├── docs/
├── README.md
└── .gitignore
```

또는 Unity 프로젝트라면 다음처럼 구성할 수 있습니다.

```text id="e2o709"
.
├── Assets/
├── Packages/
├── ProjectSettings/
├── docs/
├── README.md
└── .gitignore
```

---

## 5. Repository에 포함하면 좋은 것

repository에는 프로젝트를 이해하고 실행하는 데 필요한 핵심 자료를 정리해 주세요.

### 기본 항목

- 주요 소스 코드
- `README.md`
- 실행 방법 또는 확인 방법
- 팀원 및 역할
- 사용 기술 스택
- 배포 링크 또는 시연 링크
- 필요한 환경변수 이름을 정리한 `.env.example`

### 필요에 따라 추가할 항목

- 기획 문서
- 시스템 구조 설명
- API 명세
- DB 스키마
- 배포 방법
- 회고 문서
- 발표 자료 링크
- 시연 영상 링크

문서가 필요한 경우 `docs/` 폴더를 만들어 정리하는 것을 권장합니다.

```text id="r7aaui"
docs/
├── planning.md
├── architecture.md
├── api-spec.md
├── db-schema.md
├── deployment.md
└── retrospective.md
```

모든 문서를 반드시 작성할 필요는 없습니다. 프로젝트를 이해하는 데 필요한 문서만 선택적으로 작성해도 됩니다.

---

## 6. README 작성 기준

`README.md`는 repository의 입구입니다.

README에는 프로젝트를 처음 보는 사람이 “무엇을 만들었고, 어떻게 실행하거나 확인할 수 있는지” 알 수 있도록 내용을 정리해 주세요.

권장 구조는 다음과 같습니다.

```md id="8sii59"
# 프로젝트 이름

## 팀원

| 이름 | GitHub | 역할 |
|---|---|---|
|  |  |  |
|  |  |  |

## 프로젝트 소개

프로젝트의 한 줄 소개와 목표를 작성합니다.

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

## 폴더 구조

| 경로 | 설명 |
|---|---|
| `frontend/` | 사용자 웹 프론트엔드 |
| `backend/` | API 서버 |
| `docs/` | 프로젝트 문서 |

## 실행 방법

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Backend

```bash
cd backend
npm install
npm run dev
```

## 배포 / 시연 링크

| 항목 | 링크 |
|---|---|
| 서비스 URL |  |
| Backend API |  |
| 발표 자료 |  |
| 시연 영상 |  |
| 앱 패키지 또는 빌드 파일 |  |

## 환경변수

필요한 환경변수는 `.env.example`을 참고하세요.
```

README는 완벽한 보고서일 필요는 없습니다.  
다만 프로젝트의 목적, 실행 방법, 확인 가능한 링크는 명확히 적어 주세요.

---

## 7. 환경변수 파일

프로젝트 실행에 필요한 환경변수 이름은 `.env.example`에 정리해 주세요.

예시:

```env id="p4k7g1"
DATABASE_URL=
OPENAI_API_KEY=
NEXT_PUBLIC_API_URL=
```

실제 값은 각 팀의 로컬 환경이나 배포 플랫폼에서 관리하면 됩니다.

자세한 내용은 [환경변수와 보안](환경변수와-보안)을 참고해 주세요.

---

## 8. 대용량 파일과 빌드 파일

GitHub repository에는 소스 코드와 문서를 중심으로 정리하는 것을 권장합니다.

다음과 같은 파일은 GitHub Release 또는 외부 링크로 제출하는 것이 좋습니다.

| 파일 종류 | 권장 제출 방식 |
|---|---|
| Android APK / iOS 패키지 | GitHub Release 또는 Google Drive 링크 |
| 게임 빌드 파일 | GitHub Release 또는 Google Drive 링크 |
| 데스크톱 실행 파일 | GitHub Release 또는 Google Drive 링크 |
| 시연 영상 | YouTube unlisted 또는 Google Drive 링크 |
| 대형 dataset | Google Drive, Hugging Face, S3 등 |
| AI 모델 weight | Hugging Face, Google Drive 등 |
| 발표 자료 | Google Drive, Notion, PDF 링크 등 |

외부 링크를 사용하는 경우 README에 링크와 사용 방법을 함께 적어 주세요.

자세한 내용은 [대용량 파일과 Git LFS](대용량-파일과-Git-LFS)를 참고해 주세요.

---

## 9. `.gitignore`

프로젝트에 맞는 `.gitignore`를 설정해 주세요.

일반적인 예시는 다음과 같습니다.

```gitignore id="vhg0gk"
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

Unity, Unreal Engine, Mobile App, AI/ML 프로젝트처럼 자동 생성 파일이나 빌드 산출물이 많은 프로젝트는 해당 스택에 맞는 `.gitignore`를 추가로 설정해 주세요.

---

## 10. Branch와 Pull Request

Branch와 Pull Request 사용 여부는 팀 자율입니다.

빠르게 개발해야 하는 경우에는 `main` branch에 직접 push해도 됩니다. 다만 팀원이 여러 명이고 충돌을 줄이고 싶다면 feature branch와 Pull Request 사용을 권장합니다.

예시:

```text id="641i9c"
main
├── feature/login
├── feature/map
└── fix/api-error
```

기본 흐름은 다음과 같습니다.

1. `main` branch에서 새 branch를 만듭니다.
2. 기능을 개발합니다.
3. commit 후 push합니다.
4. Pull Request를 만듭니다.
5. 팀원이 확인한 뒤 merge합니다.

예시:

```bash id="zrqo2z"
git checkout -b feature/login
git add .
git commit -m "feat: add login page"
git push origin feature/login
```

마감 전에는 최종 동작 버전이 반드시 `main` branch에 반영되어 있어야 합니다.

---

## 11. Issue 사용

Issue 사용은 필수는 아니지만, 작업을 나누고 진행 상황을 정리하는 데 도움이 됩니다.

예시:

- 로그인 기능 구현
- 메인 화면 UI 작성
- DB 스키마 설계
- 배포 오류 수정
- README 정리
- 발표 자료 준비

팀 상황에 따라 GitHub Issue, Notion, README TODO, 카카오톡 등 편한 방식을 사용하면 됩니다.

---

## 12. Commit 메시지

Commit 메시지는 팀원이 변경 내용을 이해할 수 있을 정도로 간단히 작성하면 됩니다.

예시:

```text id="xds63v"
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

다른 팀의 코드, README, 배포 방식, 기술 스택, 프로젝트 구조를 참고할 수 있습니다.

다만 다른 팀 repository에 직접 push하거나 설정을 변경할 수는 없습니다. 참고한 코드나 자료가 있다면 README에 출처를 남기는 것을 권장합니다.

---

## 14. Repository 문제 발생 시

다음과 같은 문제가 발생하면 먼저 [권한 안내](권한-안내)를 확인해 주세요.

- 본인 팀 repository가 보이지 않음
- push가 되지 않음
- 권한이 잘못 부여됨
- repository 설정을 변경할 수 없음
- GitHub App / OAuth App access request가 발생함
- 외부 배포 서비스와 연결이 되지 않음
- GitHub Actions, Pages, Release 사용 중 권한 문제가 발생함

권한 또는 Organization 설정 문제로 보이는 경우, 문제 상황 제출 Form을 작성한 뒤 분반 운영진에게 알려주세요.

문의할 때는 가능하면 아래 정보를 함께 정리해 주세요.

```text id="b97t9w"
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

## 15. 최종 확인

마감 전에는 아래 항목을 확인해 주세요.

- [ ] 프로젝트가 배정된 팀 repository 하나에 정리되어 있다.
- [ ] 최종 동작 버전이 `main` branch에 반영되어 있다.
- [ ] 주요 코드가 repository에 올라가 있다.
- [ ] `README.md`가 작성되어 있다.
- [ ] README에 프로젝트 소개가 있다.
- [ ] README에 팀원과 역할이 있다.
- [ ] README에 사용 기술 스택이 있다.
- [ ] README에 실행 방법 또는 확인 방법이 있다.
- [ ] README에 배포 링크, 빌드 파일 링크, 시연 영상 링크 중 해당되는 것이 정리되어 있다.
- [ ] 외부 링크 접근 권한이 열려 있다.
- [ ] 대용량 파일은 GitHub Release 또는 외부 링크로 정리되어 있다.
- [ ] 다른 사람이 README만 보고 프로젝트를 이해하거나 확인할 수 있다.