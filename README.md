# NO열정페이 — Netlify × GitHub 스타터

이 저장소는 **정적 HTML** 기반 베타를 가장 빠르게 배포하기 위한 최소 골격입니다.

## 바로 시작 (15분)

1) GitHub에 새 저장소 생성 → 이 파일들 업로드(또는 `git`으로 푸시)  
2) Netlify 접속 → **Add new site → Import from Git** → GitHub 연결 → 방금 만든 저장소 선택 → **Deploy**  
   - 빌드 커맨드: (비워둠)  
   - 퍼블리시 디렉터리: `./`  
3) https://your-site.netlify.app 로 접속해 확인

## 로컬 개발

```bash
# (선택) 로컬에서 파일 수정 후 커밋/푸시
git init
git add .
git commit -m "init"
git branch -M main
git remote add origin https://github.com/<YOUR>/no-yeoljeongpay-starter.git
git push -u origin main
```

## 파일 분리 규칙

- `index.html`: 메인 + 공통 내비
- `board.html`: 게시판 리스트(정적 샘플)
- `about.html`: 소개
- `login.html`: 추후 소셜 로그인 붙일 자리
- `assets/logo.svg`: 파비콘/로고

각 HTML에는 **[번호] 주석**으로 수정 지점을 명확히 표기했습니다.

## 소셜 로그인(로드맵)

- 빠른 시작: **Netlify Identity(GoTrue)** + Google  
- 대안: Firebase Auth 또는 Supabase Auth (로그인만 사용 가능)

## 애드센스

- 승인 후 `index.html`의 [7] 섹션 주석 해제, `data-ad-client/slot` 교체

## GitHub Actions (선택)

`.github/workflows/ci.yml`는 푸시 시 **Prettier 포맷체크**만 수행합니다. (배포는 Netlify가 담당)
