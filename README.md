# 김재성의 웹 포트폴리오

순수 HTML, CSS, JavaScript만으로 만든 반응형 개인 포트폴리오입니다.
프레임워크나 라이브러리 없이 **"사용자 이벤트 → 상태 변경 → 화면 업데이트"** 흐름을 직접 구현하는 것을 목표로 했습니다.

### 👉 [포트폴리오 사이트 바로가기](https://jjaessung.github.io/web_front1/)

| 구분 | 링크 |
| --- | --- |
| 배포 사이트 | [https://jjaessung.github.io/web_front1/](https://jjaessung.github.io/web_front1/) |
| 저장소 | [https://github.com/jjaessung/web_front1](https://github.com/jjaessung/web_front1) |

## 목차

1. [프로젝트 소개](#1-프로젝트-소개)
2. [스크린샷](#2-스크린샷)
3. [사용 기술](#3-사용-기술)
4. [주요 기능](#4-주요-기능)
5. [실행 및 배포](#5-실행-및-배포)
6. [폴더 구조와 파일 역할](#6-폴더-구조와-파일-역할)
7. [구현 설명](#7-구현-설명)
8. [동작 기준값](#8-동작-기준값)
9. [테스트 방법](#9-테스트-방법)
10. [요구사항 체크리스트](#10-요구사항-체크리스트)
11. [작업 내역과 개선 예정](#11-작업-내역과-개선-예정)

---

## 1. 프로젝트 소개

| 항목 | 내용 |
| --- | --- |
| 목적 | React 학습 전에 DOM 조작, 이벤트, 비동기 처리를 직접 구현하며 웹의 동작 원리 이해 |
| 결과물 | Hero · About · Skills · Projects · Contact · Footer로 구성된 한 페이지 포트폴리오 |
| 핵심 | 다크 모드, 모바일 메뉴, GitHub API 연동(로딩/성공/에러/빈 상태), 문의 폼 검증 |
| 제약 | 외부 라이브러리 금지, `var`·`onclick`·인라인 `style` 사용 금지 |

## 2. 스크린샷

> 스크린샷은 `images/screenshots/`에 추가할 예정입니다.

| 화면 | 파일 |
| --- | --- |
| 데스크톱 (라이트) | `images/screenshots/desktop.png` |
| 모바일 | `images/screenshots/mobile.png` |
| 다크 모드 | `images/screenshots/dark.png` |
| 프로젝트 상태 (로딩 / 에러 / 빈 상태) | `images/screenshots/states.png` |

<!-- 스크린샷 추가 후 아래 주석을 해제하세요.
![데스크톱](images/screenshots/desktop.png)
![모바일](images/screenshots/mobile.png)
![다크 모드](images/screenshots/dark.png)
-->

## 3. 사용 기술

| 기술 | 사용 목적 |
| --- | --- |
| HTML5 | 시맨틱 마크업, 접근성 속성(ARIA) |
| CSS3 | CSS 변수, Flexbox, Grid, 미디어 쿼리, transition |
| JavaScript (ES6+) | DOM 조작, 이벤트 처리, 상태 관리, `fetch` + `async/await` |
| GitHub REST API | 공개 저장소 목록 조회 |
| 브라우저 API | `localStorage`, `IntersectionObserver`, `matchMedia`, `AbortController` |
| GitHub Actions + Pages | `main` 브랜치에 push하면 자동 배포 |

## 4. 주요 기능

| 기능 | 설명 |
| --- | --- |
| 다크 모드 | 토글 버튼으로 전환하고 `localStorage`에 저장. 저장값이 없으면 시스템 설정을 따름 |
| 모바일 메뉴 | 햄버거 버튼으로 열고 닫음. 바깥 클릭, Esc 키, 화면 확대 시 자동으로 닫힘 |
| 부드러운 스크롤 | 메뉴 링크를 누르면 해당 섹션으로 이동하고 포커스도 옮김 |
| 스크롤 UI | 60px 이상이면 헤더 배경 변경, 300px 이상이면 맨 위로 버튼 표시 |
| 스크롤 애니메이션 | 섹션이 20% 보이면 `IntersectionObserver`로 서서히 나타남 |
| GitHub 프로젝트 | 공개 저장소를 페이지 단위로 모두 받아 카드로 표시 |
| 언어 필터 | 저장소 언어로 필터 버튼을 자동 생성하고 `filter()`로 목록을 거름 |
| 요청 상태 표시 | 로딩(스피너), 에러(원인별 문구 + 재시도), 빈 상태 메시지 |
| 문의 폼 검증 | 필수값, 이메일 형식을 실시간 및 제출 시 검사하고 오류를 필드 아래 표시 |
| 접근성 | 본문 바로 가기, 키보드 포커스, ARIA 상태, 움직임 줄이기 설정 대응 |

> 문의 폼은 입력 검증 데모입니다. 메시지를 실제로 전송하지 않으며, 문의는 페이지의 이메일 링크를 이용합니다.

## 5. 실행 및 배포

### 로컬 실행

별도의 설치나 빌드 과정이 없습니다.

| 방법 | 설명 |
| --- | --- |
| 파일 열기 | `index.html`을 브라우저로 엽니다. |
| Live Server (권장) | VS Code에서 Live Server 확장을 설치하고 **Go Live**를 누르면 `http://127.0.0.1:5500`에서 열리며, 저장할 때마다 자동으로 새로고침됩니다. |

프로젝트 목록을 불러오려면 인터넷 연결이 필요합니다.

### 배포

[`.github/workflows/pages.yml`](.github/workflows/pages.yml)에 배포 워크플로가 있습니다. `main` 브랜치에 push하면 `index.html`, `css/`, `js/`, `images/`만 `public/`으로 복사해 GitHub Pages에 배포합니다.

## 6. 폴더 구조와 파일 역할

```text
web_front1/
├── .github/workflows/
│   └── pages.yml      # GitHub Pages 자동 배포
├── css/
│   └── style.css      # 표현: 색상, 레이아웃, 반응형, 다크 모드
├── images/
│   └── profile.svg    # 프로필 일러스트, 파비콘
├── js/
│   └── main.js        # 동작: 이벤트, 상태 관리, API, 폼 검증
├── index.html         # 구조: 페이지 뼈대와 내용
├── prompt.md          # 과제 요구사항
└── README.md
```

### 왜 세 파일로 나눴나

| 파일 | 담당 | 예시 |
| --- | --- | --- |
| `index.html` | **무엇이 있는가** (구조·내용) | `<button class="theme-toggle">` 버튼이 있다 |
| `css/style.css` | **어떻게 보이는가** (표현) | `[data-theme="dark"]`이면 이런 색이다 |
| `js/main.js` | **어떻게 반응하는가** (동작) | 클릭되면 `data-theme`을 바꾼다 |

- **수정할 곳이 명확합니다.** 색상은 CSS, 문구는 HTML, 계정 설정은 JS만 고치면 됩니다.
- **서로 덜 깨집니다.** class 이름만 유지하면 디자인을 바꿔도 JS는 그대로입니다.
- **캐싱과 재사용이 됩니다.** CSS/JS 파일은 브라우저가 캐시해서 다음 방문 때 더 빨리 뜹니다.
- 세 파일은 **class, id, data 속성 이름**으로만 연결됩니다. 서로의 내부 구현은 몰라도 됩니다.

```html
<link rel="stylesheet" href="css/style.css">
<script src="js/main.js" defer></script>  <!-- defer: HTML을 다 읽은 뒤 실행 -->
```

## 7. 구현 설명

### 7.1 시맨틱 태그를 고른 기준

> **"이 영역은 어떤 역할인가?"** 역할이 있으면 의미 있는 태그를, 배치용이면 `div`를 썼습니다.

```text
<header>        사이트 상단 (로고, 테마 버튼, 메뉴)
 └ <nav>        섹션 이동 링크 (<ul><li><a>)
<main>          페이지 핵심 내용 (1개)
 ├ <section>    메뉴 항목 1개 = section 1개, 각각 <h2> 제목으로 시작
 │  └ <article> 떼어내도 의미가 통하는 카드 (기술 카드, 프로젝트 카드)
 └ <form>       <label for>와 <input id>를 짝지음
<footer>        저작권, 연락처
```

| 기준 | 적용 |
| --- | --- |
| 제목이 있는 주제 묶음 → `section` | About, Skills, Projects, Contact |
| 혼자서도 완결된 콘텐츠 → `article` | 기술 카드, 프로젝트 카드 |
| 이동은 `<a>`, 동작은 `<button>` | 메뉴 링크 / 테마, 필터, 재시도, 제출 |
| 제목은 문서 목차 순서 | `h1` 1개 → 섹션마다 `h2` → 카드마다 `h3` |
| 태그만으로 부족한 의미는 ARIA로 보충 | `aria-label`, `aria-expanded`, `role="status"`, `aria-live` |

### 7.2 CSS 변수와 다크 모드

색상, 글꼴, 간격을 `:root`에 변수로 정의하고, 다크 모드에서는 변수 값만 바꿉니다.

```css
:root               { --bg: #f8f7f2; --text: #242b25; --accent: #254e3c; ... }
[data-theme="dark"] { --bg: #151d18; --text: #edf0e8; --accent: #b8d2a8; ... }

.primary { background: var(--accent); color: var(--on-accent); }
```

| 이점 | 이 프로젝트에서 |
| --- | --- |
| 한 번에 테마 전환 | JS가 `data-theme`만 바꾸면 `var(--...)`를 쓰는 **77곳**의 색이 함께 바뀜 |
| 한 곳만 수정 | `--accent` 한 줄을 바꾸면 버튼, 링크, 필터 등 21곳에 반영 |
| 이름이 역할을 설명 | `--green`이 아니라 `--accent`, `--muted`, `--surface` |
| 디자인 일관성 | 보조 글자색 14곳이 정확히 같은 `--muted` |

변수가 없었다면 다크 모드용 규칙을 컴포넌트마다 따로 써야 하고, 하나라도 빠뜨리면 그 부분만 밝게 남는 버그가 생깁니다.

### 7.3 Flexbox와 Grid

> **Flexbox**: 내용물이 크기를 정하는 한 줄 나열 · **Grid**: 틀을 먼저 정하고 채우는 배치

| 방식 | 적용 위치 | 선택한 이유 |
| --- | --- | --- |
| Flexbox | 내비게이션 | 로고는 왼쪽, 메뉴는 오른쪽 (`space-between`) |
| Flexbox + `wrap` | 태그, 필터 버튼 | 글자 길이만큼의 너비로 나열하고, 넘치면 다음 줄로 |
| Flexbox (세로) | 프로젝트 카드 내부 | `margin-top: auto`로 언어와 별 정보를 카드 맨 아래에 고정 |
| Grid `auto-fit` | 프로젝트 카드 목록 | 미디어 쿼리 없이 열 개수 자동 조절, 마지막 줄 카드도 같은 너비 |
| Grid | About, Contact, Hero 2단 | `grid-template-columns` 한 줄로 1단 ↔ 2단 전환, Hero 하단은 `1/-1`로 전체 폭 |
| Grid | 아이콘 버튼 | `place-items: center` 한 줄로 가운데 정렬 |

```css
.project-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 280px), 1fr));
}
```

**바깥 배치는 Grid, 안쪽 정렬은 Flexbox**로 함께 썼습니다.

### 7.4 `onclick` 대신 `addEventListener`

HTML에는 인라인 이벤트 속성이 없고, 이벤트는 모두 `main.js`에서 12곳에 연결합니다.

| 비교 | `onclick="..."` | `addEventListener` |
| --- | --- | --- |
| 코드 위치 | HTML에 JS가 섞임 | JS 파일에만 있음 |
| 같은 요소에 여러 개 | 마지막 하나만 남음 | 여러 개가 쌓임 |
| 옵션 | 불가 | `{ passive: true }` 등 지정 가능 |
| `window`, `matchMedia` 등 | 일부 불가 | 모든 대상에 사용 가능 |
| 나중에 생기는 요소 | 문자열로 매번 삽입 | 부모에 한 번만 연결 (이벤트 위임) |

| 이벤트 | 사용처 |
| --- | --- |
| `click` | 테마, 햄버거, 바깥 클릭, 섹션 링크, 맨 위로, 재시도, 필터(위임) |
| `keydown` | Esc로 메뉴 닫기 |
| `scroll` | 헤더 스타일, 맨 위로 버튼 (`passive: true`) |
| `change` | `matchMedia`로 화면 폭 변화 감지 |
| `input` / `submit` | 폼 실시간 검증 / 제출 시 전체 검증 |

### 7.5 상태 관리: 이벤트 → 상태 변경 → 화면 업데이트

현재 상태를 `state` 객체 하나에 모으고, 화면은 항상 `render` 함수가 상태를 읽어 그립니다.

```js
const state = {
  theme: 'light',
  menuOpen: false,
  projects: { status: 'loading', repos: [], filter: '전체', error: '' },
  form: { errors: {}, submitted: false },
};
```

**예시: 다크 모드**

```text
① 이벤트           ② 상태 변경             ③ 화면 업데이트
◐ 버튼 클릭   →   state.theme = 'dark'  →  renderTheme()
                                           → <html data-theme="dark">
                                           → CSS 변수가 바뀌어 전체 색 변경
```

```js
themeButton.addEventListener('click', () => {
  state.theme = state.theme === 'dark' ? 'light' : 'dark';  // 상태 변경
  renderTheme();                                              // 화면 갱신
  localStorage.setItem('portfolio-theme', state.theme);       // 새로고침 후 유지
});
```

| 흐름 | 이벤트 | 상태 | 렌더 함수 |
| --- | --- | --- | --- |
| 다크 모드 | 테마 버튼 클릭 | `state.theme` | `renderTheme()` |
| 메뉴 | 햄버거, Esc, 바깥 클릭 등 | `state.menuOpen` | `renderMenu()` |
| API 호출 | 페이지 로드, 재시도 | `state.projects.status` | `renderProjects()` |
| 필터 | 필터 버튼 클릭 | `state.projects.filter` | `renderProjects()` |
| 폼 검증 | 입력, 제출 | `state.form.errors` | `renderForm()` |

**왜 state를 따로 두었나**

- 화면(DOM)을 보고 현재 상태를 판단하지 않고, **진짜 상태를 JS에 하나만** 둡니다. 메뉴를 닫는 경로가 다섯 가지여도 `state.menuOpen = false; renderMenu();`로 똑같이 처리됩니다.
- 원본 저장소 목록처럼 **화면에 남지 않는 데이터**도 보관합니다. 그래서 필터를 바꿔도 API를 다시 부르지 않습니다.
- 객체로 묶으면 전체 상태가 한눈에 보이고, `state.projects.error`와 `state.form.errors`처럼 이름이 겹치지 않습니다.
- `state`는 메모리에만 있어서 새로고침하면 초기화됩니다. 새로고침 후 유지가 필요한 테마만 `localStorage`에 따로 저장합니다.

### 7.6 GitHub API: `async/await`와 `try/catch`

```text
loadProjects()
├─ status = 'loading' → render (스피너)
├─ 15초 타이머 (AbortController)
├─ try   { await fetch → 응답 검사 → 다음 페이지 반복 → status = 'success' }
├─ catch { status = 'error', 원인별 문구 저장 }
└─ finally { 타이머 해제, render }   ← 성공이든 실패든 한 번
```

```js
const response = await fetch(`https://api.github.com/users/${user}/repos?sort=updated&per_page=100&page=${page}`, { signal });
if (!response.ok) throw Object.assign(new Error(`GitHub HTTP ${response.status}`), { status: response.status });
```

- **`fetch`는 HTTP 403, 404가 와도 reject하지 않습니다.** 그래서 `response.ok`를 직접 검사해 `throw`합니다.
- 받은 데이터는 지역 배열에 모았다가 **모든 페이지가 성공했을 때만** `state`에 넣습니다. 중간에 실패해도 일부만 보이는 상태가 생기지 않습니다.
- 모든 실패가 `catch` 하나로 모이고, `getErrorMessage()`가 원인에 맞는 문구를 고릅니다.

| 실패 원인 | 화면 문구 |
| --- | --- |
| 403 / 429 (요청 한도 초과) | GitHub 요청 한도를 초과했습니다. 잠시 후 다시 시도해 주세요. |
| 15초 시간 초과 | 응답 시간이 초과되었습니다. 다시 시도해 주세요. |
| 그 밖의 HTTP 오류 | GitHub 응답 오류(HTTP 404)가 발생했습니다. |
| 인터넷 끊김 등 | 네트워크 연결을 확인해 주세요. |

화면은 `renderProjects()`가 상태를 보고 하나를 고릅니다.

| 상태 | 화면 |
| --- | --- |
| `loading` | 스피너 + "프로젝트를 불러오는 중입니다." |
| `error` | 원인별 문구 + **다시 시도** 버튼 |
| `success` + 0개 | "표시할 프로젝트가 없습니다." |
| `success` | 필터 버튼 + 프로젝트 카드 |

### 7.7 배열 메서드로 카드 만들기

```text
repos ─┬─ map + Set ─→ 언어 목록 ─→ map + join ─→ 필터 버튼
       └─ filter ────→ visible ──→ map + join ─→ 프로젝트 카드
```

```js
const languages = ['전체', ...new Set(repos.map(({ language }) => language || '기타'))];
const visible = repos.filter(({ language }) => filter === '전체' || (language || '기타') === filter);
grid.innerHTML = visible.map(({ name, description, language, stargazers_count }, index) => `
  <article class="project-card"> ... ${escapeHTML(name)} ... </article>`).join('');
```

| 메서드 | 입력 → 출력 | 용도 |
| --- | --- | --- |
| `map` | N개 → N개 (모양 변환) | 저장소 → 언어, 언어 → 버튼, 저장소 → 카드 HTML |
| `filter` | N개 → 0~N개 | 선택한 언어의 저장소만 남김 |
| `join('')` | 배열 → 문자열 | `innerHTML`에 넣기 위해 (생략하면 쉼표가 보임) |
| `forEach` | 순회 | 링크마다 리스너 연결, 폼 필드 순회 |
| 구조 분해 | 객체 → 변수 | `({ name, language }) => ...`로 필요한 필드만 꺼냄 |

### 7.8 문의 폼 검증

```text
input 이벤트 ──┐
               ├─→ validate() → state.form.errors → renderForm() → 오류 문구 + aria-invalid
submit 이벤트 ─┘                                                    → CSS가 빨간 테두리 표시
```

- `validate()`는 **판정만** 하고, DOM은 `renderForm()`만 바꿉니다.
- `input`: 입력 중인 칸만 검사 · `submit`: `preventDefault()` 후 세 칸 모두 검사하고 첫 번째 오류 칸으로 포커스
- 이메일은 `type="email"` 검사와 정규식 `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`로 확인합니다.

### 7.9 접근성과 보안

| 구분 | 내용 |
| --- | --- |
| 키보드 | 본문 바로 가기, `:focus-visible` 표시, Esc로 메뉴 닫기, 이동 후 포커스 이동 |
| 스크린 리더 | `aria-pressed`, `aria-expanded`, `aria-invalid`, `aria-live`로 상태 변화 안내 |
| 움직임 줄이기 | `prefers-reduced-motion` 설정 시 애니메이션과 부드러운 스크롤 해제 |
| XSS 방지 | API 문자열은 `escapeHTML()`, URL은 `encodeURIComponent()` 처리 후 삽입 |
| 외부 링크 | `target="_blank"`에 `rel="noopener noreferrer"` |

## 8. 동작 기준값

| 항목 | 기준 | 위치 |
| --- | --- | --- |
| 헤더 스타일 변경 | 스크롤 60px 이상 | `main.js` → `renderScroll` |
| 맨 위로 버튼 표시 | 스크롤 300px 이상 | `main.js` → `renderScroll` |
| 섹션 등장 애니메이션 | 요소의 20%가 보일 때 (`threshold: 0.2`) | `main.js` → `IntersectionObserver` |
| GitHub 요청 제한 시간 | 전체 조회 15초 | `main.js` → `loadProjects` |
| 태블릿 레이아웃 | 768px 이상 | `style.css` → 미디어 쿼리 |
| 데스크톱 레이아웃 | 1024px 이상 | `style.css` → 미디어 쿼리 |

GitHub 계정은 `main.js`의 `CONFIG.github`에서 바꿀 수 있습니다.

```js
const CONFIG = { github: 'jjaessung' };
```

## 9. 테스트 방법

개발자 도구(F12)를 열고 다음 순서로 확인합니다.

| 상태 | 확인 방법 | 기대 화면 |
| --- | --- | --- |
| 성공 | **Network** 탭에서 `repos?...` 요청이 `200`인지, Preview의 저장소 수와 카드 수가 같은지 확인 | 필터 버튼 + 카드 |
| 로딩 | Network 탭 **No throttling** → **Slow 3G** 후 새로고침 | 스피너 |
| 에러 | **Offline**으로 바꾸고 새로고침, 또는 Wi-Fi를 끄고 새로고침 | 원인별 문구 + 재시도 버튼 |
| 재시도 | 온라인으로 되돌리고 **다시 시도** 클릭 | 스피너 → 카드 |
| 404 오류 | Console: `CONFIG.github = 'no-such-user-zz9x'; loadProjects();` | "GitHub 응답 오류(HTTP 404)…" |
| 빈 상태 | Console: `state.projects.status = 'success'; state.projects.repos = []; renderProjects();` | "표시할 프로젝트가 없습니다." |

> GitHub API는 로그인 없이 **시간당 60회**까지만 호출할 수 있습니다. 새로고침을 반복하면 403 오류 화면이 나올 수 있습니다.

## 10. 요구사항 체크리스트

### 필수

| 구분 | 요구사항 | 상태 |
| --- | --- | --- |
| 구성 | `index.html` · `css/` · `js/` · `images/` 분리 | ✅ |
| HTML | 시맨틱 태그, 섹션 6개, 앵커 내비게이션, `alt`, `label for` | ✅ |
| CSS | `:root` 변수, `[data-theme="dark"]` 변수 | ✅ |
| CSS | 내비게이션 Flexbox, 프로젝트 Grid `auto-fit` + `minmax` | ✅ |
| CSS | 모바일 퍼스트, 768px / 1024px, 모바일 햄버거 메뉴 | ✅ |
| CSS | hover + transition, 카드 box-shadow | ✅ |
| JS | `defer`, `const`/`let`만 사용, `addEventListener`만 사용 | ✅ |
| JS | `click` · `submit` · `scroll` · `input` 이벤트, `preventDefault()` | ✅ |
| 인터랙션 | 햄버거 메뉴, 부드러운 스크롤, 맨 위로 버튼, 헤더 스타일, 다크 모드 저장, 스크롤 애니메이션 | ✅ |
| 폼 | 필수값, 이메일 형식, 필드 옆 오류, 성공 메시지 | ✅ |
| ES6+ | 화살표 함수, 템플릿 리터럴, 구조 분해, `map` / `filter` / `forEach` | ✅ |
| API | `fetch` + `async/await`, `try/catch`, 로딩 · 성공 · 에러 · 빈 상태 | ✅ |
| 상태 관리 | "상태 → 렌더링" 흐름 3개 이상 (5개 구현) | ✅ |
| 제약 | 인라인 `style`, `onclick`, 외부 라이브러리 미사용 | ✅ |
| 배포 | GitHub Pages | ✅ |
| README | 프로젝트 설명, 사용 기술, 배포 URL | ✅ |
| README | 스크린샷 | ⬜ 추가 예정 |

### 보너스

| 요구사항 | 상태 |
| --- | --- |
| 언어별 프로젝트 필터링 | ✅ |
| 시스템 다크 모드 감지 (`prefers-color-scheme`) | ✅ |
| Hero 타이핑 효과 | ⬜ |
| 폼 실제 전송 (Formspree, EmailJS) | ⬜ |

## 11. 작업 내역과 개선 예정

### 작업 내역

| 작업 | 내용 |
| --- | --- |
| 포트폴리오 구현 | 6개 섹션, 반응형 레이아웃, 다크 모드, 메뉴, 스크롤 UI, 폼 검증 |
| GitHub API 연동 | 페이지 단위 전체 조회, 언어 필터, 요청 상태별 화면, 15초 제한 |
| 자동 배포 | GitHub Actions로 `main` push 시 GitHub Pages 배포 |
| CSS 가독성 개선 | 한 줄로 압축된 `style.css`를 섹션별 주석과 들여쓰기로 정리 (스타일 결과는 동일) |
| API 오류 안내 개선 | 실패 원인(요청 한도, 시간 초과, HTTP 오류, 네트워크)에 따라 다른 문구 표시 |
| README 재작성 | 구현 이유와 흐름을 설명할 수 있도록 구조 정리 |

### 개선 예정

- [ ] 데스크톱 / 모바일 / 다크 모드 스크린샷 추가
- [ ] 프로필 영역 `<figure>` + `<figcaption>`, 연락처 `<address>` 등 시맨틱 보완
- [ ] 간격, serif 글꼴도 CSS 변수로 정리
- [ ] `?demo=loading` 같은 상태 확인용 테스트 모드
- [ ] 보너스: Hero 타이핑 효과, 폼 실제 전송
