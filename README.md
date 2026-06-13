# Profile Links

정적 프로필 링크 모음 웹사이트입니다.

## 프로젝트 구조

```
profile/
├── index.html       # 메인 페이지
├── style.css        # 스타일시트
├── images/          # 로고 이미지 폴더
│   ├── youtube.png
│   ├── instagram.png
│   └── naver.png
└── README.md
```

## Vercel 배포 방법

### 1. GitHub 연동 배포 (추천)

1. 이 폴더를 GitHub 리포지토리에 Push합니다.
2. [Vercel](https://vercel.com)에 로그인합니다.
3. **"Add New Project"** → GitHub 리포지토리를 선택합니다.
4. **Framework Preset**: `Other`를 선택합니다.
5. 별도의 빌드 설정 없이 **"Deploy"**를 클릭합니다.

> 루트에 `index.html`이 있으면 Vercel이 자동으로 정적 사이트로 인식합니다.

### 2. Vercel CLI 배포

```bash
npm i -g vercel
cd profile
vercel
```

프롬프트에서 기본값을 그대로 사용하면 됩니다.

## 커스텀 도메인 연결

Vercel 대시보드 → 프로젝트 → **Settings** → **Domains**에서 원하는 도메인을 추가할 수 있습니다.

## 로고 이미지 교체

`images/` 폴더의 PNG 파일을 원하는 로고로 교체하면 됩니다.  
권장 크기: **96×96px** 이상 (정사각형)
