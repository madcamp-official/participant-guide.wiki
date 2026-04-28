# 대용량 파일과 Git LFS

몰입캠프 GitHub Organization에서는 관리 편의성, 운영 안정성, 저장 용량, 비용, 요금제 등의 이유로 **Git LFS를 지원하지 않습니다.**

따라서 참가자 팀 repository에는 소스 코드, 설정 파일, 문서, 작은 예제 파일 중심으로 업로드해 주세요.

대용량 파일, 빌드 결과물, 실행 파일, 영상, 데이터셋, 모델 파일 등은 repository에 직접 commit하지 않고, 외부 링크나 GitHub Release 등을 통해 제출하는 것을 권장합니다.

---

## 1. GitHub에 직접 올리지 않는 것을 권장하는 파일

다음과 같은 파일은 repository에 직접 commit하지 않는 것을 권장합니다.

- `.apk`
- `.ipa`
- `.aab`
- `.exe`
- `.dmg`
- `.zip`
- `.mp4`
- `.mov`
- `.wav`
- `.mp3`
- 대용량 이미지 원본
- 대형 데이터셋
- AI 모델 weight
- embedding index
- Unity / Unreal Engine 빌드 결과물
- Unity / Unreal Engine 자동 생성 파일
- 기타 용량이 큰 asset 파일

작은 이미지, 작은 예제 파일, 프로젝트 실행에 꼭 필요한 가벼운 asset은 repository에 포함해도 괜찮습니다.

다만 용량이 큰 파일을 반복해서 commit하면 repository가 무거워지고, clone과 pull이 느려질 수 있습니다.

---

## 2. Git LFS는 사용하지 않습니다

Git LFS는 대용량 파일을 Git에서 관리하기 위한 기능입니다.

하지만 몰입캠프 Organization에서는 다음 이유로 Git LFS를 지원하지 않습니다.

- 기수별 repository 수가 많아질 수 있음
- 참가자 수가 많아질수록 저장 용량과 bandwidth 관리가 어려움
- LFS 사용량이 요금제나 비용 문제와 연결될 수 있음
- 운영진이 각 팀의 LFS 사용량을 일일이 관리하기 어려움
- 캠프 이후에도 archive를 안정적으로 유지해야 함

따라서 다음과 같은 방식은 사용하지 않는 것을 원칙으로 합니다.

```bash
git lfs install
git lfs track "*.psd"
git lfs track "*.fbx"
git lfs track "*.mp4"
```

대용량 파일이 필요한 경우에는 Git LFS 대신 외부 링크나 GitHub Release를 사용해 주세요.

---

## 3. 대용량 파일 제출 방법

대용량 파일은 다음 방식 중 하나로 제출하는 것을 권장합니다.

| 파일 종류 | 권장 제출 방식 |
|---|---|
| 앱 설치 파일 `.apk`, `.ipa`, `.aab` | GitHub Release 또는 Google Drive 링크 |
| 데스크톱 실행 파일 `.exe`, `.dmg`, `.app`, `.zip` | GitHub Release 또는 Google Drive 링크 |
| Unity / Unreal 빌드 파일 | GitHub Release 또는 Google Drive 링크 |
| 시연 영상 | YouTube unlisted 또는 Google Drive 링크 |
| 발표 자료 | Google Drive, Notion, PDF 링크 |
| 대형 데이터셋 | Google Drive, Hugging Face Dataset, Kaggle, S3 등 |
| AI 모델 weight | Hugging Face, Google Drive 등 |
| 대용량 asset | Google Drive 또는 원본 출처 링크 |

외부 링크를 사용하는 경우, README에 링크와 사용 방법을 반드시 정리해 주세요.

---

## 4. README에 링크 정리하기

대용량 파일을 외부 링크로 제출하는 경우, README에 다음처럼 정리해 주세요.

```md
## 배포 / 시연 자료

| 항목 | 링크 | 설명 |
|---|---|---|
| 서비스 URL |  | 웹 배포 링크 |
| Android APK |  | Android 설치 파일 |
| Unity Build |  | Windows/Mac 실행 파일 |
| 시연 영상 |  | 프로젝트 동작 영상 |
| 발표 자료 |  | 발표 PDF 또는 슬라이드 |
| 데이터셋 |  | 프로젝트 실행에 필요한 데이터 |
```

링크만 던져두기보다, 어떤 파일이고 어떻게 사용해야 하는지 설명을 함께 적어 주세요.

예시:

```md
## Unity Build 실행 방법

1. 아래 Google Drive 링크에서 `MadCampGame-Windows.zip`을 다운로드합니다.
2. 압축을 해제합니다.
3. `MadCampGame.exe`를 실행합니다.

Build link: 링크 작성
```

---

## 5. Unity / Unreal 프로젝트 주의사항

Unity나 Unreal Engine 프로젝트는 자동 생성 파일과 빌드 결과물이 많기 때문에 특히 주의해야 합니다.

### Unity에서 올리지 않는 것을 권장하는 폴더

```text
Library/
Temp/
Obj/
Build/
Builds/
Logs/
UserSettings/
```

### Unity에서 보통 올리는 폴더

```text
Assets/
Packages/
ProjectSettings/
```

Unity의 `.meta` 파일은 asset 식별에 필요하므로 보통 함께 commit합니다.

```text
*.meta 파일은 일반적으로 commit합니다.
```

### Unreal Engine에서 올리지 않는 것을 권장하는 폴더

```text
Binaries/
DerivedDataCache/
Intermediate/
Saved/
```

### Unreal Engine에서 보통 올리는 폴더와 파일

```text
Config/
Content/
Source/
ProjectName.uproject
```

최종 게임 빌드는 repository에 직접 올리지 말고, GitHub Release나 Google Drive 링크로 제출해 주세요.

---

## 6. Mobile App 패키지 파일 주의사항

Mobile App 프로젝트에서 생성되는 설치 파일은 repository에 직접 commit하지 않는 것을 권장합니다.

예시:

```text
.apk
.aab
.ipa
```

이런 파일은 GitHub Release나 Google Drive 링크로 제출해 주세요.

README에는 다음 내용을 적어 주세요.

- 앱 패키지 링크
- 설치 방법
- 테스트 방법
- 필요한 계정이나 주의사항
- 서버가 필요한 경우 서버 실행 또는 배포 링크

---

## 7. AI / ML 프로젝트 주의사항

AI / ML 프로젝트에서는 데이터셋, 모델 weight, embedding index가 커질 수 있습니다.

다음 파일은 repository에 직접 올리지 않는 것을 권장합니다.

```text
large_dataset.csv
model.pt
model.pth
model.ckpt
model.safetensors
embeddings.index
vector_store/
```

대신 다음 방식으로 제출해 주세요.

- 작은 sample data만 repository에 포함
- 전체 dataset은 외부 링크로 제공
- 모델 weight는 Hugging Face 또는 Google Drive 링크로 제공
- README에 다운로드 방법과 사용 방법 작성

예시:

```md
## 데이터셋

전체 데이터셋은 용량 문제로 repository에 포함하지 않았습니다.

- Sample data: `data_sample/`
- Full dataset: 링크 작성

## 모델 파일

- Model weight: 링크 작성
- 다운로드 후 `models/` 폴더에 넣어 주세요.
```

---

## 8. `.gitignore` 설정하기

대용량 파일이나 자동 생성 파일이 실수로 올라가지 않도록 `.gitignore`를 설정해 주세요.

기본 예시:

```gitignore
# Environment variables
.env
.env.*
!.env.example

# Dependencies
node_modules/

# Build outputs
dist/
build/
out/

# Logs
*.log
logs/

# OS
.DS_Store
Thumbs.db

# Archives / packages
*.zip
*.tar
*.gz
*.7z

# Mobile build files
*.apk
*.aab
*.ipa

# Desktop build files
*.exe
*.dmg
*.app

# Media
*.mp4
*.mov
*.wav
*.mp3
```

Unity 프로젝트라면 추가로 다음을 넣는 것을 권장합니다.

```gitignore
[Ll]ibrary/
[Tt]emp/
[Oo]bj/
[Bb]uild/
[Bb]uilds/
[Ll]ogs/
[Uu]ser[Ss]ettings/
```

Unreal Engine 프로젝트라면 추가로 다음을 넣는 것을 권장합니다.

```gitignore
Binaries/
DerivedDataCache/
Intermediate/
Saved/
```

---

## 9. 최종 확인

마감 전에는 아래 항목을 확인해 주세요.

- [ ] 대용량 빌드 파일을 repository에 직접 commit하지 않았다.
- [ ] 앱 패키지 파일은 GitHub Release 또는 외부 링크로 제출했다.
- [ ] 게임 빌드 파일은 GitHub Release 또는 외부 링크로 제출했다.
- [ ] 시연 영상은 외부 링크로 제출했다.
- [ ] 대형 데이터셋과 모델 weight는 외부 링크로 제출했다.
- [ ] 외부 링크와 사용 방법을 README에 적었다.
- [ ] `.gitignore`에 build output과 대용량 파일이 포함되어 있다.
- [ ] Git LFS를 사용하지 않았다.

---

## 요약

```text
몰입캠프 Organization에서는 Git LFS를 지원하지 않습니다.
GitHub에는 주요 소스 코드와 문서 중심으로 올려 주세요.
대용량 파일, 빌드 파일, 영상, 데이터셋, 모델 파일은 외부 링크나 GitHub Release로 제출해 주세요.
외부 링크를 사용한 경우 README에 파일 설명과 사용 방법을 적어 주세요.
```