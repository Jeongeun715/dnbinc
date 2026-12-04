# DNBINC 홈페이지

주식회사 디앤비아이앤씨의 Google Sites 홈을 독립형 HTML·CSS·JavaScript로 옮긴 프로젝트입니다. 배너, 그래프, 브랜드 카드 7개, 사업부 이미지, 약도, 웹폰트가 포함되어 있습니다.

## GitHub에서 Vercel로 배포하기

1. ZIP을 풀고 `vercel.json`이 보이는 폴더를 엽니다. 이 폴더가 저장소의 최상위입니다.
2. GitHub에서 새 저장소를 만듭니다. 빈 저장소 화면의 **uploading an existing file**, 또는 **Add file → Upload files**를 선택합니다. `public` 폴더 전체와 `vercel.json`, `README.md`를 한 번에 끌어 놓고 **Commit changes**를 누릅니다.
3. [Vercel 새 프로젝트](https://vercel.com/new)에서 GitHub 계정을 연결한 뒤 해당 저장소의 **Import**를 누릅니다. 비공개 저장소가 목록에 없으면 GitHub 앱 접근 설정에서 해당 저장소를 허용합니다.
4. 아래 설정을 확인하고 **Deploy**를 누릅니다. 배포가 끝나면 프로젝트에 표시되는 `.vercel.app` 주소로 접속합니다.

| Vercel 항목 | 설정값 |
| --- | --- |
| Framework Preset | `Other` |
| Root Directory | `./` (저장소 최상위) |
| Build Command | 빈칸 |
| Output Directory | `public` |
| 환경 변수 | 입력할 값 없음 |

`vercel.json`에 빌드와 출력 설정을 넣었습니다. 이후 기본 브랜치에 수정 사항을 커밋하면 연결된 Vercel 프로젝트가 다시 배포됩니다.

### VS Code 터미널로 올리는 경우

GitHub에 빈 저장소를 만든 뒤, 압축을 푼 폴더를 VS Code에서 열고 실행합니다. 네 번째 줄의 URL은 본인이 만든 저장소의 HTTPS 주소로 바꿉니다.

```bash
git init -b main
git add .
git commit -m "Add DNBINC website"
git remote add origin https://github.com/YOUR-ACCOUNT/YOUR-REPOSITORY.git
git push -u origin main
```

## 파일 수정과 미리보기

| 파일 | 수정할 내용 |
| --- | --- |
| `public/index.html` | 문구, 섹션 순서, 브랜드 링크, 연락처, 이미지 대체 텍스트 |
| `public/assets/site.css` | 배너, 글꼴, 간격, 모바일 배치 |
| `public/assets/site.js` | 스크롤 시 상단 Home 바의 배경색 |
| `public/assets/images/` | 배너, 브랜드 카드, 매출 그래프, 사업부 도표, 약도 |
| `public/assets/fonts/` | Lato·Roboto 웹폰트와 배포 라이선스 |

`public/index.html`을 브라우저로 열면 내용을 확인할 수 있습니다. 로컬에서 배포 환경과 같은 HTTP 방식으로 보려면 프로젝트 폴더에서 `python -m http.server 8000 --directory public`을 실행하고 `http://localhost:8000`을 엽니다.

그래프·사업부·약도 속 문구는 이미지에 들어 있습니다. 이를 바꿀 때는 해당 이미지와 `index.html`의 `alt` 설명을 함께 수정하세요. 브랜드 카드 중 스튜디오시리즈는 원본처럼 이미지로 표시하고, 나머지 6개는 원본의 브랜드 사이트 또는 인스타그램으로 연결합니다.

메인 배너는 게시된 이미지를 원본 해상도인 1080 × 790으로 캡처해 저장했습니다. Google Sites 전용 정보·신고 버튼은 이 독립 배포본에서 제외했습니다. GitHub/Vercel에서 새 주소로 배포하는 절차이며 기존 Google Sites 주소의 도메인·공개 설정은 별도입니다.

[GitHub 파일 업로드 안내](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository) · [Vercel Git 연결 안내](https://vercel.com/docs/git) · [Vercel 정적 사이트 빌드 설정](https://vercel.com/docs/builds/configure-a-build)
