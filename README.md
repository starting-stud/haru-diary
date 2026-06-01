# 하루 그림일기 🌼

시니어를 위한 모바일 우선 AI 그림일기 PWA

---

## 📁 파일 구조

```
haru-diary/
├── index.html          ← 앱 전체 (단일 파일)
├── manifest.json       ← PWA 설정
├── service-worker.js   ← 오프라인 캐시
├── supabase.js         ← Supabase 연결
├── .nojekyll           ← GitHub Pages Jekyll 비활성화
└── icons/
    ├── icon.svg        ← 벡터 아이콘
    ├── icon-180.png    ← iOS 홈화면 아이콘
    ├── icon-192.png    ← Android 아이콘
    └── icon-512.png    ← 스플래시/스토어용
```

---

## 🚀 GitHub Pages 배포 방법

### 1단계 — 저장소 만들기
1. GitHub 접속 → **New repository**
2. 저장소 이름 입력 (예: `haru-diary`)
3. **Public** 선택 → **Create repository**

### 2단계 — 파일 올리기
```bash
git init
git add .
git commit -m "하루 그림일기 첫 배포"
git remote add origin https://github.com/[내아이디]/haru-diary.git
git push -u origin main
```

### 3단계 — GitHub Pages 활성화
1. 저장소 → **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: **main** / **/ (root)**
4. **Save** 클릭

### 4단계 — 접속 확인
약 1~2분 후 아래 주소로 접속:
```
https://[내아이디].github.io/haru-diary/
```

---

## 📱 휴대폰 홈화면에 설치 (PWA)

### Android (크롬)
1. 위 주소를 크롬으로 접속
2. 주소창 오른쪽 **⋮** 메뉴
3. **"홈 화면에 추가"** 또는 **"앱 설치"** 탭

### iPhone (사파리)
1. 위 주소를 사파리로 접속
2. 하단 공유 버튼 **□↑** 탭
3. **"홈 화면에 추가"** 탭
4. 이름 확인 후 **추가**

> 설치 후에는 앱처럼 전체화면으로 실행됩니다.

---

## ⚙️ Supabase 연결 설정

`index.html` 파일 안에서 아래 값을 본인 Supabase 프로젝트 값으로 교체하세요:

```javascript
const SUPABASE_URL = 'https://[프로젝트ID].supabase.co'
const SUPABASE_ANON_KEY = '[anon key]'
```

---

## 🛠 로컬 실행

```bash
# Python 3
python -m http.server 8080

# Node.js
npx serve .
```

브라우저에서 `http://localhost:8080` 접속
