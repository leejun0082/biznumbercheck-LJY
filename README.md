# BizCheck — 사업자 폐업 일괄조회

국세청 사업자등록정보 API를 활용한 폐업 여부 일괄 조회 서비스입니다.

## 프로젝트 구조

```
bizcheck-vercel/
├── public/
│   └── index.html       # 프론트엔드
├── api/
│   └── status.js        # Vercel Serverless Function (NTS API 프록시)
├── vercel.json          # Vercel 설정
└── README.md
```

## Vercel 배포 방법

### 1단계 — GitHub에 올리기
1. [github.com](https://github.com) 에서 새 저장소 생성 (예: `bizcheck`)
2. 이 폴더 전체를 업로드

### 2단계 — Vercel 연동
1. [vercel.com](https://vercel.com) 가입 (GitHub 계정으로 로그인)
2. "New Project" → GitHub 저장소 선택
3. Framework Preset: **Other** 선택
4. Deploy 클릭

### 3단계 — 환경변수 설정 (중요!)
Vercel 대시보드 → 해당 프로젝트 → Settings → Environment Variables

| Name | Value |
|------|-------|
| `NTS_API_KEY` | 공공데이터포털에서 발급받은 일반 인증키 |

환경변수 추가 후 **Redeploy** 필수

### 완료
`https://[프로젝트명].vercel.app` 으로 접속하여 확인

## 기술 스택

- **Frontend**: Vanilla HTML/CSS/JS + SheetJS
- **Backend**: Vercel Serverless Function (Node.js)
- **외부 API**: 국세청 사업자등록정보 진위확인 및 상태조회 ([data.go.kr](https://www.data.go.kr))
