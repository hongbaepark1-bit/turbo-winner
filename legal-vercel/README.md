# 농어촌·공유수면·간척지 법령분석시스템
## Vercel 배포 가이드 (무료 · 링크 공유)

배포하면 `https://your-project.vercel.app` 같은 링크가 생성됩니다.
링크만 공유하면 누구나 별도 설치 없이 바로 사용할 수 있습니다.

---

## 배포 순서 (약 5분)

### 1단계 — GitHub 계정 만들기
https://github.com 에서 무료 가입

### 2단계 — 새 저장소(Repository) 만들기
1. GitHub 로그인 후 우상단 `+` → `New repository`
2. Repository name: `legal-analysis` (원하는 이름)
3. Public 또는 Private 선택 → `Create repository`

### 3단계 — 파일 업로드
1. 방금 만든 저장소 페이지에서 `uploading an existing file` 클릭
2. 이 ZIP을 압축 해제한 폴더 안의 파일들을 **폴더 구조 그대로** 올리기:
   ```
   api/chat.js
   public/index.html
   vercel.json
   ```
3. `Commit changes` 클릭

### 4단계 — Vercel 가입 및 배포
1. https://vercel.com 에서 `Continue with GitHub`으로 가입
2. `New Project` → GitHub 저장소 선택 → `Import`
3. 설정은 기본값 그대로 → `Deploy` 클릭
4. 1~2분 후 배포 완료!

### 5단계 — API 키 등록 (핵심!)
1. Vercel 대시보드 → 배포된 프로젝트 클릭
2. 상단 메뉴 `Settings` → 좌측 `Environment Variables`
3. 아래 내용 입력:
   - **Name**: `ANTHROPIC_API_KEY`
   - **Value**: `sk-ant-실제키입력`
   - **Environment**: Production, Preview, Development 모두 체크
4. `Save` 클릭
5. `Deployments` 탭 → 최신 배포 오른쪽 `···` → `Redeploy` 클릭

### 완료!
Vercel이 제공하는 URL(`https://프로젝트명.vercel.app`)을
동료들에게 공유하면 바로 사용 가능합니다.

---

## 비용
- Vercel 무료 플랜: 월 100GB 대역폭, 서버리스 함수 100,000회
- 일반적인 사내 사용량이라면 무료 플랜으로 충분합니다.
- API 비용: Anthropic에서 사용량만큼 청구 (토큰 단위)

## 보안
- API 키는 Vercel 서버 환경변수에만 저장됩니다.
- 사용자 브라우저에는 절대 노출되지 않습니다.
- 접근 제한이 필요하면 Vercel `Password Protection` 기능 사용 가능 (Pro 플랜)

## URL 커스텀
Vercel 무료 플랜에서도 `legal.내도메인.com` 같은 커스텀 도메인을 연결할 수 있습니다.
(Settings → Domains)
