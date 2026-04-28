# 몰입캠프 참가자 가이드

몰입캠프 참가자를 위한 GitHub 사용법과 프로젝트 산출물 관리 가이드입니다.

이 가이드는 참가자가 팀 repository를 통해 프로젝트를 관리하고, 최종 산출물을 정리하여 제출하는 방법을 안내합니다. GitHub 사용이 익숙하지 않아도 순서대로 따라올 수 있도록 기본 사용법, 권한 안내, 보안 주의사항, 프로젝트 유형별 제출 방법을 함께 정리합니다.

---

## 먼저 읽기

처음이라면 아래 순서대로 읽어 주세요.

1. [GitHub 계정 준비](GitHub-계정-준비)
2. [Organization 참여하기](Organization-참여하기)
3. [권한 안내](권한-안내)
4. [Repository 사용 규칙](Repository-사용-규칙)
5. [프로젝트 유형별 제출 가이드](프로젝트-유형별-제출-가이드)
6. [환경변수와 보안](환경변수와-보안)
7. [대용량 파일과 Git LFS](대용량-파일과-Git-LFS)
8. [배포와 시연 링크](배포와-시연-링크)
9. [최종 제출 체크리스트](최종-제출-체크리스트)

---

## 핵심 원칙

몰입캠프 GitHub Organization은 단순히 최종 코드를 업로드하는 공간이 아니라, 팀 프로젝트를 관리하고 산출물을 정리하기 위한 협업 공간입니다.

각 팀은 프로젝트 구조를 자유롭게 정할 수 있습니다. 다만 가능한 한 카카오톡, 개인 저장소, 압축 파일 공유만으로 코드를 관리하기보다는, 배정된 GitHub repository를 중심으로 프로젝트를 진행해 주세요.

이렇게 관리하면 팀원들이 같은 기준으로 코드를 공유할 수 있고, 작업 과정과 최종 산출물이 한곳에 남습니다. 또한 나중에 발표, 평가, 포트폴리오 정리, 후속 기수 참고 자료로 활용하기 쉬워집니다. 몰입캠프에서는 결과물뿐 아니라 협업 과정 자체도 중요한 경험이므로, GitHub를 단순 제출함이 아니라 팀 프로젝트의 중심 공간으로 사용해 보는 것을 권장합니다.

- 프로젝트 구조는 팀 자율입니다.
- GitHub repository에는 최종 산출물뿐 아니라 주요 개발 과정과 핵심 코드를 함께 정리해 주세요.
- 팀 내 코드 공유, 작업 기록, Issue, Pull Request, README 정리 등을 가능한 한 GitHub 안에서 수행해 보세요.
- 최종 제출은 배정된 팀 repository 하나에 정리하는 것을 원칙으로 합니다.
- 최종 제출 기준은 `main` branch입니다.
- README에는 프로젝트 소개, 팀원, 실행 방법, 기술 스택, 배포 또는 시연 링크를 작성해 주세요.
- `.env`, API key, token, password, DB 접속 정보 등 민감 정보는 commit하지 않습니다.

---

## 문서별 안내

| 문서 | 내용 |
|---|---|
| [GitHub 계정 준비](GitHub-계정-준비) | GitHub 계정 생성, username 확인, Git 설치 확인 |
| [Organization 참여하기](Organization-참여하기) | GitHub username 제출, Organization 초대 수락, 팀 repository 접근 확인 |
| [권한 안내](권한-안내) | 참가자 권한, repository 생성/삭제 제한, GitHub App, OAuth, Actions, 배포 서비스 권한 안내 |
| [Repository 사용 규칙](Repository-사용-규칙) | 팀 repository 사용 방식, naming rule, README 작성 기준 |
| [프로젝트 유형별 제출 가이드](프로젝트-유형별-제출-가이드) | Web, Mobile, Game, AI/LLM 등 프로젝트 유형별 repository 정리 방법 |
| [환경변수와 보안](환경변수와-보안) | public repository 사용 시 `.env`, API key, secret 관리 주의사항 |
| [대용량 파일과 Git LFS](대용량-파일과-Git-LFS) | Git LFS 미지원 안내, 대용량 파일과 빌드 파일 제출 방식 |
| [배포와 시연 링크](배포와-시연-링크) | 배포 링크, API 문서, 앱 패키지, 게임 빌드, 시연 영상 정리 방법 |
| [최종 제출 체크리스트](최종-제출-체크리스트) | 마감 전 확인해야 할 최종 점검 항목 |

---

## Organization 사용 안내

몰입캠프 Organization은 기수별 산출물을 안정적으로 관리하기 위해 일부 기능이 제한되어 있을 수 있습니다.

예를 들어 다음과 같은 제약이 있을 수 있습니다.

- 참가자가 Organization 안에서 임의로 repository를 생성할 수 없습니다.
- 팀당 하나의 repository가 제공됩니다.
- 본인 팀 repository에는 관리 권한이 부여됩니다.
- 다른 참가자 팀 repository는 읽을 수 있지만 수정할 수 없습니다.
- GitHub App 연동이나 외부 배포 서비스 연결 시 승인이 필요할 수 있습니다.
- GitHub Actions, repository secrets, GitHub Pages 등 일부 기능은 권한이나 설정에 따라 제한될 수 있습니다.
- Git LFS는 지원하지 않습니다.
- repository visibility 변경, 삭제, 이전은 참가자가 직접 수행할 수 없습니다.

이러한 제약은 프로젝트를 막기 위한 것이 아니라, 기수별 산출물을 일관된 방식으로 관리하고 아카이빙하기 위한 설정입니다. 가능한 한 주어진 GitHub 환경 안에서 프로젝트를 관리하는 방법을 먼저 찾아보는 것을 권장합니다.

Unity, Unreal Engine, Mobile App, 대용량 파일, 배포 파일처럼 GitHub에 직접 올리기 어려운 산출물은 [대용량 파일과 Git LFS](대용량-파일과-Git-LFS), [프로젝트 유형별 제출 가이드](프로젝트-유형별-제출-가이드), [배포와 시연 링크](배포와-시연-링크)를 참고하여 외부 링크나 Release 형태로 제출해 주세요.

---

## GitHub 권한 문제가 발생한 경우

GitHub repository 조작, GitHub App / OAuth App 연결, 배포 서비스 연동, GitHub Actions, GitHub Pages, repository secrets, Release, fork, collaborator 초대 등에서 문제가 발생했다면 먼저 [권한 안내](권한-안내)를 확인해 주세요.

문제가 다음과 같이 **Organization 권한 또는 설정 문제로 보이는 경우**에는 [권한 안내](권한-안내)에 적힌 절차를 따라 문제 상황 제출 Form을 작성한 뒤, 분반 운영진에게 알려주세요.

- 본인 팀 repository에 접근할 수 없음
- 본인 팀 repository에 push할 수 없음
- GitHub App / OAuth App access request가 발생함
- Vercel, Netlify 등 배포 서비스 연결 중 Organization 승인이 필요하다고 표시됨
- repository 생성, 삭제, visibility 변경, transfer가 막힘
- GitHub Pages, Actions, repository secrets 등에서 권한 문제가 발생함
- 팀원 권한이 잘못 부여된 것으로 보임

다만 모든 문제가 운영진 승인으로 해결되는 것은 아닙니다.

문서에 명시된 제한 사항에 해당하거나, Organization 정책상 허용되지 않는 방식이라면 해당 방법을 계속 시도하기보다 다른 방법을 찾아 주세요. 예를 들어 GitHub App 연동이 어렵다면 CLI 기반 배포, 수동 배포, GitHub Release, Google Drive 링크, 시연 영상, README에 자세한 실행 방법 작성 등 다른 제출 방식을 고려할 수 있습니다.

---

## 빠른 확인

마감 전에는 최소한 아래 문서를 확인해 주세요.

- [권한 안내](권한-안내)
- [Repository 사용 규칙](Repository-사용-규칙)
- [환경변수와 보안](환경변수와-보안)
- [대용량 파일과 Git LFS](대용량-파일과-Git-LFS)
- [배포와 시연 링크](배포와-시연-링크)
- [최종 제출 체크리스트](최종-제출-체크리스트)