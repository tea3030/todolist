# Personal Todo List

로컬 환경에서 동작하는 심플한 투두리스트 웹 앱입니다. `Docs/PRD.md`와 `Docs/Arch.md`를 기반으로 바닐라 HTML/CSS/JS로 구현되었습니다.

## 실행 방법

가장 간단한 방법은 `index.html`을 브라우저로 직접 여는 것입니다. 권장 방법은 간이 서버를 띄우는 것입니다.

### 방법 A) Python 간이 서버 (권장)
1. Python이 설치되어 있다면, 프로젝트 루트에서 다음 명령을 실행하세요.
   ```bash
   python -m http.server 5500
   ```
2. 브라우저에서 http://localhost:5500 를 엽니다.

### 방법 B) VS Code Live Server 확장
1. VS Code에서 폴더를 열고, `index.html`에서 "Open with Live Server"를 클릭합니다.

## 폴더 구조
```
/                # 프로젝트 루트
  index.html
  /styles/
    style.css
  /scripts/
    app.js
  /Docs/
    PRD.md
    Arch.md
    Checklist.md
```

## 주요 기능 (MVP)
- 할 일 추가/삭제
- 완료 상태 토글
- 목록 표시 (최신 항목 상단)
- LocalStorage 저장/로드

## 수동 테스트 체크리스트
`Docs/Checklist.md` 참고. 핵심 확인 사항:
- Enter/버튼으로 추가, 체크박스로 완료 토글, 삭제 버튼 동작
- 새로고침 후 데이터 유지
- 모바일 뷰(320~375px)에서 UI 안정
- 포커스 이동 및 `aria-label` 정상

## 제한 사항
- 브라우저 LocalStorage 용량 제한이 있습니다.
- 시크릿 모드 등 일부 환경에서는 저장이 제한될 수 있습니다.

## 라이선스
개인 학습/개발용 샘플.
