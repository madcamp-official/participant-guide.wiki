# 대용량 파일과 Git LFS

몰입캠프 GitHub Organization에서는 **Git LFS를 지원하지 않습니다.**

팀 repository에는 소스 코드와 문서를 중심으로 정리하고, 용량이 큰 파일은 GitHub Release 또는 외부 링크를 활용해 주세요.

---

## 1. Git LFS를 사용하지 않는 이유

Git LFS는 대용량 파일을 Git으로 관리하기 위한 기능입니다.

하지만 몰입캠프에서는 기수별 저장소를 장기간 관리하고 운영하기 위해 Git LFS를 사용하지 않습니다.

프로젝트에 필요한 대용량 파일은 GitHub Release 또는 외부 저장소를 이용해 제출해 주세요.

---

## 2. Repository에 올리기 적합한 파일

다음과 같은 파일은 repository에 포함하는 것을 권장합니다.

- 소스 코드
- 설정 파일
- `README.md`
- 문서 (`docs/`)
- 작은 예제 데이터
- 프로젝트 실행에 필요한 소규모 asset

---

## 3. Repository에 직접 올리지 않는 것을 권장하는 파일

다음과 같은 파일은 GitHub Release 또는 외부 링크를 사용하는 것을 권장합니다.

- 앱 설치 파일 (`.apk`, `.ipa`, `.aab`)
- 실행 파일 (`.exe`, `.app`, `.dmg`)
- 게임 빌드 결과물
- 대용량 영상 및 음원
- 대형 데이터셋
- AI 모델(weight) 및 embedding index
- 압축 파일 (`.zip`, `.7z`, `.tar.gz`)

---

## 4. 권장 제출 방법

| 자료 | 권장 방법 |
|---|---|
| 앱 설치 파일 | GitHub Release 또는 Google Drive |
| 게임 빌드 | GitHub Release 또는 Google Drive |
| 시연 영상 | YouTube(비공개) 또는 Google Drive |
| 발표 자료 | PDF 또는 Google Drive |
| 데이터셋 | Hugging Face, Kaggle, Google Drive |
| AI 모델 | Hugging Face 또는 Google Drive |

외부 링크를 사용하는 경우 README에 링크와 간단한 설명을 함께 적어 주세요.

예시:

```md
## 배포 / 시연 자료

| 항목 | 링크 |
|---|---|
| 서비스 URL | |
| APK | |
| 게임 빌드 | |
| 시연 영상 | |
| 발표 자료 | |
```

---

## 5. Unity / Unreal 프로젝트

Unity와 Unreal Engine은 자동 생성 파일이 많으므로, 필요한 프로젝트 파일만 repository에 포함하는 것을 권장합니다.

일반적으로 다음과 같은 폴더는 commit하지 않습니다.

### Unity

```text
Library/
Temp/
Obj/
Build/
Builds/
Logs/
UserSettings/
```

### Unreal Engine

```text
Binaries/
DerivedDataCache/
Intermediate/
Saved/
```

최종 빌드 결과물은 GitHub Release 또는 외부 링크를 이용해 공유해 주세요.

---

## 6. `.gitignore`

빌드 결과물과 자동 생성 파일이 repository에 올라가지 않도록 `.gitignore`를 적절히 설정해 주세요.

프로젝트 생성 도구(Next.js, Flutter, Unity, Unreal Engine 등)가 기본으로 제공하는 `.gitignore`를 사용하는 것을 권장합니다.

---

## 7. 최종 확인

- [ ] 대용량 파일은 GitHub Release 또는 외부 링크로 정리했다.
- [ ] README에 필요한 다운로드 또는 시연 링크를 작성했다.
- [ ] 빌드 결과물과 자동 생성 파일이 repository에 포함되지 않았다.
- [ ] `.gitignore`가 올바르게 설정되어 있다.
- [ ] Git LFS를 사용하지 않았다.