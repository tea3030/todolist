# Personal Todo List - Web App Architecture

본 문서는 `Docs/PRD.md`를 바탕으로 바닐라 HTML/CSS/JavaScript 기반 MVP의 아키텍처를 정의합니다. 현재 코드베이스(`index.html`, `styles/style.css`, `scripts/app.js`)를 즉시 실행 가능한 형태로 유지하면서, 모듈 분리 및 확장 계획을 명확히 합니다.

---

## 1. 목표와 제약
- 단순하고 가벼운 구조, 즉시 로딩 가능
- LocalStorage 기반 영속화, 네트워크 의존성 없음
- 모바일 우선 반응형, 접근성 고려(키보드/스크린리더)
- 성능: 주요 인터랙션 100ms 내 반응
- 점진적 확장(편집/검색/필터/우선순위 등) 용이성

## 2. 전체 구조 개요
- 아키텍처 스타일: 단일 페이지, 이벤트 드리븐 MVC-lite
  - Model(State) — 애플리케이션 상태와 데이터 모델(메모리 상의 배열)
  - Storage — LocalStorage 읽기/쓰기, 변환 및 오류 처리 래퍼
  - View(DOM) — DOM 렌더링, 접근성 속성 관리, 반응형 스타일 연계
  - Controller — 사용자 이벤트(추가/토글/삭제) 바인딩 및 상태 변경 트리거

초기 MVP는 `scripts/app.js` 단일 파일에 위 책임을 소규모로 담고 있으며, v1.1+에서 모듈로 분리합니다.

## 3. 디렉터리 구조
```
/ (프로젝트 루트)
  index.html
  /styles/
    style.css
  /scripts/
    app.js            # MVP 엔트리(통합)
    storage.js        # (확장) LocalStorage 래퍼
    state.js          # (확장) 상태/비즈니스 로직
    view.js           # (확장) DOM 렌더링/파트별 컴포넌트
    controller.js     # (확장) 이벤트 바인딩/유스케이스
    utils.js          # (확장) uuid, sanitize 등 공통 유틸
  /Docs/
    PRD.md
    Arch.md
```

## 4. 모듈 역할과 책임 (확장 설계)
- App(엔트리)
  - 초기 로드 순서: Storage.load → State.init → View.render → Controller.bind
  - DI(간단 주입): app에서 각 모듈을 불러 서로 참조 연결
- Storage
  - `load()`, `save(state)` 제공, 버전 키(`personal-todo-list:v1`), JSON 파싱/직렬화
  - 오류 처리: try/catch, 실패 시 기본값, 경고 로깅/배너
- State
  - In-memory todos 배열 및 작업: `add`, `toggle`, `remove`, `sortNewestFirst`
  - 불변 업데이트 원칙(차기), 현재는 단순 변이 후 저장
- View
  - 전체 렌더: 빈 상태/리스트/접근성 속성 관리
  - 부분 렌더(차기): 변경된 항목만 업데이트로 성능 최적화
- Controller
  - 입력창/버튼/체크박스/삭제 버튼 이벤트 처리
  - 유효성 검사(길이 제한 등) 및 State 호출, 이후 Storage.save + View.render
- Utils
  - `uuid()`, 형 변환/정렬 함수, DOM 헬퍼

## 5. 데이터 모델
초기(MVP):
```json
{
  "id": "string-uuid",
  "title": "string",
  "completed": false,
  "createdAt": 1736899200000
}
```
확장(차기): priority, tags, notes, updatedAt 등 필드 추가 예정. LocalStorage 키 버전 증가로 마이그레이션 관리.

## 6. 상태/이벤트 흐름
- 초기화:
  1) Storage.load() → 배열 복구 실패 시 빈 배열
  2) 정렬: `createdAt` 내림차순 유지
  3) View.render()
- 추가(Add):
  1) Controller.onAdd() → 입력 검증(<=200자)
  2) State.add(newTodo) → 배열 선두에 삽입
  3) Storage.save(state)
  4) View.render()
- 토글(Toggle):
  1) Controller.onToggle(id)
  2) State.toggle(id)
  3) Storage.save(state)
  4) View.render()
- 삭제(Delete):
  1) Controller.onDelete(id)
  2) State.remove(id)
  3) Storage.save(state)
  4) View.render()

## 7. 오류 처리/복원 전략
- LocalStorage 접근 실패/용량 초과: 저장 시 경고 로깅, 사용자에게 비파괴적 안내(배너/토스트, 차기)
- JSON 파싱 실패: 안전 초기화(빈 배열) + 복구 안내(차기: 백업 키에 원본 저장)
- 입력 검증: 제목 공백/200자 초과 방지

## 8. 성능/접근성/반응형
- 성능: 단일 렌더 루프, 필요 시 부분 렌더로 확장. 대량 데이터(>500)에서 배치 업데이트 고려
- 접근성: 
  - `aria-label` 부여, 포커스 outline, 키보드 조작(Enter 추가)
  - 라이브 영역(`aria-live=polite`)으로 변경 감지 가능
- 반응형: 320px 이상 레이아웃 대응, 터치 목표 크기 확보, 폰트 크기 조정

## 9. 보안/프라이버시
- 완전 로컬 저장, 네트워크 전송 없음
- 민감 정보 저장 지양 안내(차기: 빈 상태 메시지/도움말에 포함 가능)

## 10. 테스트 전략(실행/수동 중심)
- 수동: PRD의 체크리스트 준수(추가/토글/삭제/영속/모바일)
- 단위(선택): uuid/정렬/스토리지 래퍼 → 브라우저 환경에서 간단 테스트 또는 Vitest(후속)

## 11. 배포/실행
- 개발 실행: `index.html`을 브라우저로 직접 열기 또는 간이 서버(Live Server 등)
- 빌드: 없음(MVP). 추후 번들러 도입 시 Vite로 전환 고려

## 12. 확장 로드맵 및 모듈 분리 가이드
- v1.1 편집 기능: View에 인라인 편집 UI, Controller에 onEdit, State.update 구현
- v1.2 완료 숨김/보기: UI 토글, State.selectors, View 필터 렌더
- v1.3 검색: State에 filter 함수, 입력 디바운스, 부분 렌더
- v1.4 우선순위/태그: 데이터 모델 확장, 필터/정렬 규칙 명시
- 성능 개선: 가상 리스트(대량 데이터), requestAnimationFrame 배치 렌더
- 리팩토링 경로: `app.js` → storage/state/view/controller/utils 모듈 분리 후 ES 모듈(`type="module"`) 적용

## 13. 오픈 이슈 연계
- 정렬 기준 고정/선택 옵션: 현재 최신 우선 고정, 차기에 옵션화 가능
- 편집 인터랙션 방식: 인라인 더블클릭 우선 제안

---

이 아키텍처는 현재 구현된 `scripts/app.js`를 바로 활용하면서, 기능 확장 시 리스크 없이 모듈화할 수 있도록 설계되었습니다. 차기 작업으로 모듈 단위 파일 분리와 컨트롤 바(검색/숨김) 도입을 권장합니다.
