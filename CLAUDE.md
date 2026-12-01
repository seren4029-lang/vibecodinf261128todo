# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 개요

할일 관리 앱. 결과물은 `index.html` 하나이고 HTML, CSS, JS가 모두 그 안에 있다. 프레임워크, 외부 라이브러리, 빌드 과정은 없다 (바닐라 JS).

- `PRD.md`: 요구사항 (기능 F1~F8, 데이터 구조, 디자인, 완료 기준). 기능을 바꾸려면 코드보다 PRD를 먼저 고친다.
- `STEPS.md`: 만든 순서 (뼈대 → 기능 → 디자인 → 점검). 4단계까지 모두 끝났다. 새 작업을 하면 PRD와 CLAUDE.md도 같이 맞춘다.

## 명령어

빌드, 린트, 테스트가 없다. 파일을 브라우저로 직접 열어 확인한다.

```bash
open index.html
```

Claude 데스크톱 앱의 브라우저 창에서 확인할 때는 `data:` 주소로 열려 localStorage가 막힌다. 저장/불러오기를 확인하려면 `.claude/launch.json`의 `todo` 설정(`python3 -m http.server 8765`)으로 서버를 띄우고 `http://localhost:8765/index.html`로 연다.

## 구조

JS는 `index.html` 아래쪽 `<script>` 하나에 있고, 전역 상태 `todos`(배열), `currentFilter`, `editingId` 세 개를 기준으로 **변경 → `save()` → `render()`** 순서로 흐른다.

- `render()`는 `renderList()`, `renderProgress()`, `renderFilters()`를 부른다. `renderList()`는 매번 목록을 통째로 지우고 다시 그린다. 그래서 이전에 찾아 둔 카드/체크박스 DOM 참조는 render 뒤에 쓸모없어지니, 이벤트 핸들러는 `createCard()` 안에서 클로저로 `todo` 객체를 잡고 있다.
- 수정 모드는 `editingId`로 정하고, 해당 카드를 그릴 때만 글자 대신 입력창과 [저장] 버튼이 나온다. 모듈 변수 `commitEdit`가 "지금 열린 입력창을 저장하는 함수"를 들고 있어서, 수정 중에 다른 항목의 [수정]을 눌러도(`startEdit`) 앞 항목이 먼저 저장된다. 입력창의 blur, Enter, [저장] 버튼이 같은 `finish()`를 쓰고, `finished` 플래그로 중복 실행을 막는다. [수정]/[저장] 버튼은 `mousedown`에서 `preventDefault()`를 걸어 입력창 blur가 먼저 일어나지 않게 한다. 한글 입력 중 Enter(`e.isComposing`)는 무시한다.
- 추가는 `<form>`의 submit 하나로 처리한다 (Enter와 [추가] 버튼 공통).
- `load()`는 저장값을 한 항목씩 검증해서(텍스트가 문자열이고 비어 있지 않을 것, 카테고리가 3개 중 하나일 것, id 중복 제거, `importance` 없으면 `보통`) 걸러 낸다. 저장값이 없거나 배열이 아니거나 JSON이 깨졌으면 빈 목록으로 시작한다. 저장 실패는 조용히 무시하고 화면은 계속 동작한다.

## 지켜야 할 규칙

- 데이터는 localStorage 키 `todos` 하나에 `{ id, text, category, importance, done }` 배열로 저장한다. `category`는 `업무` / `개인` / `공부`, `importance`는 `높음` / `보통` / `낮음` 중 하나다. 카테고리는 3개로 고정이다.
- 선택된 필터는 저장하지 않는다. 열면 [전체]로 시작한다.
- 진행률(`2/5 완료 (40%)`과 카테고리별 완료 수)은 필터와 상관없이 항상 전체 데이터 기준이다. 필터는 보이는 항목만 바꾼다.
- [업무]/[개인]/[공부] 필터를 고르면 추가 폼의 카테고리 선택도 그 값으로 맞춘다 (추가한 항목이 바로 보이도록).
- 중요도는 표시만 한다. 배지를 누르면 높음 → 보통 → 낮음 순환이고, 정렬/필터에는 쓰지 않는다.
- 사용자 입력은 `innerHTML`이 아니라 `textContent` 등으로 넣는다.
- 디자인은 토스(TDS) 스타일이다. 카테고리 색은 `data-category`/`data-filter`에 걸린 CSS 변수 `--c`, `--c-text`, `--c-bg`로 정하고, 라벨, 체크 표시, 진행률 칩, 필터 칩에 같은 색을 쓴다. 카드 왼쪽 띠는 쓰지 않는다. 중요도 배지는 색이 아니라 모양(▲ ● ▼)으로 구분한다.
