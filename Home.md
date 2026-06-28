# 몰입캠프 참가자 가이드

몰입캠프 참가자를 위한 GitHub Organization 사용 가이드입니다.

몰입캠프에서는 팀별 프로젝트 repository를 GitHub Organization 안에서 관리합니다. 각 팀은 배정된 repository를 중심으로 코드를 공유하고, README와 배포/시연 링크를 정리하여 최종 산출물을 제출합니다.

이 문서는 참가자가 Organization에 참여하고, 팀 repository를 사용하고, 최종 산출물을 정리하는 방법을 안내합니다.

---

## 먼저 읽기

처음이라면 아래 순서대로 확인해 주세요.

1. [GitHub 계정 준비](GitHub-계정-준비)
2. [Organization 참여하기](Organization-참여하기)
3. [권한 안내](권한-안내)
4. [Repository 사용 규칙](Repository-사용-규칙)
5. [프로젝트 유형별 제출 가이드](프로젝트-유형별-제출-가이드)
6. [배포와 시연 링크](배포와-시연-링크)
7. [최종 제출 체크리스트](최종-제출-체크리스트)

필요한 경우 아래 문서도 함께 확인해 주세요.

- [환경변수와 보안](환경변수와-보안)
- [대용량 파일과 Git LFS](대용량-파일과-Git-LFS)
- [참고 자료](참고-자료)

---

## 기본 운영 방식

몰입캠프 GitHub Organization은 팀 프로젝트의 코드와 산출물을 한곳에 정리하기 위한 공간입니다.

기본 운영 방식은 다음과 같습니다.

- 참가자는 운영진이 안내한 Form에 GitHub username을 제출합니다.
- 운영진은 제출된 username을 기준으로 Organization에 참가자를 초대합니다.
- 각 주차별 팀에는 하나의 repository가 제공됩니다.
- 팀 repository는 해당 주차 프로젝트의 공식 산출물 저장소입니다.
- 최종 제출 기준은 팀 repository의 `main` branch입니다.
- 다른 팀 repository는 읽을 수 있지만, 수정은 본인 팀 repository에서만 가능합니다.

3주차와 4주차처럼 자유 팀 구성이 있는 주차에는 팀 신청이 마감된 뒤 repository가 생성됩니다.

- 팀 신청 마감: 해당 주 수요일 23:59
- 팀 repository 생성: 보통 목요일 오후 중

팀 편성 조정, 신청 누락 확인, 운영 상황에 따라 repository 생성 시각은 달라질 수 있습니다. repository 생성 공지 이후에도 본인 팀 repository가 보이지 않거나 push가 되지 않으면 분반 운영진에게 문의해 주세요.

---

## 왜 GitHub Organization을 사용하나요?

몰입캠프 GitHub Organization은 단순히 최종 코드를 올리는 제출함이 아닙니다.

팀별 repository를 한곳에서 관리하면 프로젝트 코드, 실행 방법, 배포 링크, 발표 자료, 시연 영상 등을 같은 기준으로 정리할 수 있습니다. 또한 캠프가 끝난 뒤에도 각 팀의 산출물을 안정적으로 보존하고, 후속 기수나 외부인이 프로젝트를 참고하기 쉬워집니다.

또한 실제 개발 환경에서는 개인이 원하는 방식으로 repository를 무제한 만들고 관리하기보다, 조직의 권한 구조와 운영 정책 안에서 프로젝트를 정리해야 하는 경우가 많습니다. 몰입캠프에서는 이런 제한된 협업 환경 안에서 GitHub를 단순 코드 저장소가 아니라 프로젝트 관리 도구로 활용해 보는 것을 목표로 합니다.

따라서 각 팀은 주어진 repository 하나를 중심으로 코드, 문서, 실행 방법, 배포/시연 자료를 최대한 명확하게 정리해 주세요.

---

## 팀 repository 사용 원칙

프로젝트 구조는 팀 자율입니다.

다만 Frontend, Backend, Mobile App, AI Server 등 여러 구성요소가 있더라도 가능한 한 배정된 하나의 팀 repository 안에 정리해 주세요.

예시:

```text
.
├── frontend/
├── backend/
├── docs/
├── README.md
└── .env.example
```

또는:

```text
.
├── apps/
│   ├── web/
│   ├── server/
│   └── mobile/
├── packages/
│   └── shared/
├── docs/
└── README.md
```

README에는 프로젝트를 처음 보는 사람이 이해할 수 있도록 다음 내용을 정리해 주세요.

- 프로젝트 소개
- 팀원과 역할
- 사용 기술 스택
- 실행 방법
- 배포 링크 또는 시연 링크
- 필요한 경우 앱 패키지, 게임 빌드, 발표 자료, 시연 영상 링크

---

## Organization 사용 시 참고할 점

몰입캠프 Organization은 기수별 산출물을 안정적으로 관리하기 위해 일부 기능이 제한되어 있을 수 있습니다.

주요 기준은 다음과 같습니다.

| 항목 | 기준 |
|---|---|
| 팀 repository | 주차별 팀마다 하나 제공 |
| 본인 팀 repository | Maintain 권한 |
| 다른 팀 repository | Read 권한 |
| 새 repository 생성 | 참가자 직접 생성 불가 |
| repository 삭제 / 이전 / 공개 범위 변경 | 참가자 직접 수행 불가 |
| GitHub App / OAuth App 연결 | 승인 필요할 수 있음 |
| Git LFS | 미지원 |

이 설정은 프로젝트 진행을 막기 위한 것이 아니라, 팀별 산출물을 하나의 기준으로 관리하고 캠프 이후에도 안정적으로 아카이브하기 위한 것입니다.

GitHub App 연동이나 배포 서비스 연결이 제한되는 경우에는 CLI 기반 배포, 수동 배포, GitHub Release, Google Drive 링크, 시연 영상 등 다른 제출 방식을 사용할 수 있습니다.

---

## 문서별 안내

| 문서 | 내용 |
|---|---|
| [GitHub 계정 준비](GitHub-계정-준비) | 사용할 GitHub 계정과 username 확인 |
| [Organization 참여하기](Organization-참여하기) | Organization 초대 수락, 팀 repository 접근 확인 |
| [권한 안내](권한-안내) | 참가자 권한, 제한 사항, App access request 안내 |
| [Repository 사용 규칙](Repository-사용-규칙) | 팀 repository 구조, README, branch 기준 안내 |
| [프로젝트 유형별 제출 가이드](프로젝트-유형별-제출-가이드) | Web, Mobile, Game, AI/LLM 등 유형별 정리 방식 |
| [환경변수와 보안](환경변수와-보안) | 환경변수와 secret 관리 방식 |
| [대용량 파일과 Git LFS](대용량-파일과-Git-LFS) | 대용량 파일, 빌드 파일, 모델 파일 제출 방식 |
| [배포와 시연 링크](배포와-시연-링크) | 배포 URL, API 문서, 앱 패키지, 시연 영상 정리 |
| [최종 제출 체크리스트](최종-제출-체크리스트) | 마감 전 확인할 최종 점검 항목 |
| [참고 자료](참고-자료) | Git, GitHub, 개발, 배포 관련 참고 링크 |

---

## 문제가 발생한 경우

다음과 같은 문제가 있으면 먼저 [권한 안내](권한-안내)를 확인해 주세요.

- 본인 팀 repository가 보이지 않음
- 본인 팀 repository에 push할 수 없음
- 팀원 권한이 잘못 부여된 것으로 보임
- GitHub App / OAuth App access request가 발생함
- Vercel, Netlify 등 배포 서비스 연결 중 Organization 승인이 필요함
- GitHub Actions, Pages, repository secrets, Release 사용 중 권한 문제가 발생함

Organization 권한이나 설정 문제로 보이는 경우, 문제 상황 제출 Form을 작성한 뒤 분반 운영진에게 알려주세요.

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

---

## 마감 전 빠른 확인

마감 전에는 최소한 아래 항목을 확인해 주세요.

- [ ] 최종 코드가 팀 repository의 `main` branch에 반영되어 있다.
- [ ] README에 프로젝트 소개, 실행 방법, 팀원과 역할이 정리되어 있다.
- [ ] 배포 링크, 앱 패키지, 게임 빌드, 시연 영상 등 필요한 링크가 README에 정리되어 있다.
- [ ] 외부 링크 접근 권한이 열려 있다.
- [ ] 대용량 파일은 repository가 아닌 Release 또는 외부 링크로 정리되어 있다.
- [ ] 다른 사람이 README만 보고 프로젝트를 이해하거나 확인할 수 있다.