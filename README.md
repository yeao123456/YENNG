# AI예능국 - Netlify 전용 MVP

Firebase 없이 Netlify만으로 돌아가는 버전입니다.
저장은 브라우저 localStorage에 합니다.
GPT API 키는 Netlify Functions 내부에서만 사용합니다.

## 1. 설치

```bash
npm install
```

## 2. 환경변수

`.env` 파일 생성:

```env
OPENAI_API_KEY=sk-...
```

## 3. 로컬 실행

```bash
npm run dev
```

브라우저에서 `http://localhost:8888` 접속.

## 4. Netlify 배포

권장: GitHub에 올리고 Netlify에서 Import.

Build settings:

```txt
Build command: npm run build
Publish directory: dist
Functions directory: netlify/functions
```

Netlify 환경변수에 추가:

```txt
OPENAI_API_KEY
```

## Netlify Drop만 쓸 때 주의

정적 파일만 드래그 업로드하면 Functions가 제대로 연결되지 않을 수 있습니다.
GPT API를 안전하게 숨기려면 Netlify Functions가 필요하므로 Git 연결 배포 또는 Netlify CLI 배포를 추천합니다.
