# Figma 디자인을 Jetpack Compose로 옮기는 실무 가이드

## 0. 문서 정보

| 항목 | 내용 |
|------|------|
| 기준 시점 | **2026-08-20.** 본문의 모든 사실은 이 날짜에 확인한 것이다. 플랜·시트 요건, 가격, 버전 번호에는 항목마다 확인일을 따로 붙였다 |
| 대상 독자 | 안드로이드 개발자. Jetpack Compose로 화면을 만들어 본 적이 있고, Figma 연동은 처음인 사람 |
| 읽고 나면 할 수 있는 것 | 우리 조직의 Figma 플랜·시트로 무엇이 가능한지 판정하고, 코딩 에이전트에 Figma MCP를 붙여 화면 하나를 만들고, 나온 코드를 머지 기준으로 검토할 수 있다 |
| 다루는 범위 | Jetpack Compose. Figma에서 디자인 데이터를 꺼내는 경로, 변환 도구 선택, Figma 속성과 Compose API의 대응, 생성 코드 리뷰 기준, 팀 도입 절차 |
| **다루지 않는 범위** | **XML 레이아웃, iOS·SwiftUI, 웹 프런트엔드, Compose Multiplatform.** Compose 문법 자체도 설명하지 않는다 |
| 근거 | Figma·Google·Anthropic 공식 문서와 배포 저장소를 1차 출처로 삼았다. Compose API 시그니처는 Google Maven에 배포된 AAR을 내려받아 `javap`로 확인했다 |
| 검증 상태 | 조사 결과를 별도 검증자가 재확인했다. 확인하지 못한 항목은 본문에 미확인으로 표시하고 **부록 C**에 모았다. **Figma 유료 계정 없이 작성했으므로 실제 도구 출력물을 한 건도 보지 못했다.** 이 한계가 문서 전체에 걸린다 |

**이 문서는 공개판이다.** 원본에 있던 특정 조직의 사례·수치·내부 자료 인용은 뺐고, 그 자리에 어느 조직에나 적용되는 판단 기준을 남겼다. 다만 **1차 출처로 재확인되지 않은 실측 보고**를 근거로 한 대목이 몇 군데 있고(6.2.4, 5.5.4), 그런 곳에는 근거 등급을 함께 적었다.

---

> **이 문서는 사람이 혼자 쓴 것이 아니다.** 조사·검증·집필·검수를 나눠 맡은 에이전트 구성으로 만들었고, 그 구성은 [`.claude/`](.claude/)에 함께 두었다. 리서처 넷이 축을 나눠 조사하고, 조사팀과 격리된 검증자가 1차 출처로 사실을 다시 확인하고, 집필자와 검수자가 문서를 완성하는 흐름이다. 어떤 판단으로 이렇게 짰고 실행하면서 무엇을 고쳤는지는 [`CLAUDE.md`](CLAUDE.md)의 변경 이력에 적어 두었다.

이 분야는 반년이면 사실이 바뀐다. 이 문서를 쓰는 동안에도 Code Connect가 메이저 버전을 올렸다(2026-08-18). 여섯 달 뒤에 읽는다면 4장 이하의 도구 관련 서술을 배포처에서 다시 확인하라.

---

## 목차

**처음 읽는다면 1 → 2 → 3장 순으로 읽고, 3.2에서 지정하는 절로 넘어가라. 8장과 10장은 처음부터 읽는 절이 아니라 필요할 때 찾는 절이다.**

**1. 결론부터** — 무엇을 쓰면 되고 어디까지 기대할 수 있는가

**2. 무엇이 되고 무엇이 안 되는가**
2.1 자동 변환의 구조 — 두 단계를 거친다 · 2.2 자동 생성이 채우는 것과 사람이 채우는 것 · 2.3 어떤 정보는 어떤 도구를 써도 나오지 않는다 · 2.4 효과가 큰 단위와 작은 단위

**3. 경로 선택 — 우리 조직에서 무엇이 가능한가**
3.1 먼저 할 일 — 플랜과 시트를 직접 확인한다 · 3.2 확인 결과별 경로 판정 · 3.3 레이트 리밋 · 3.4 도구 비교 · 3.5 상황별로 무엇을 고를 것인가 · 3.6 보안 검토를 먼저 통과해야 한다

**4. 준비 1 — Figma 파일을 어떻게 만들어 두어야 하는가**
4.1 Auto Layout · 4.2 색은 Variables로, 두 계층으로 · 4.3 `codeSyntax.ANDROID` · 4.4 텍스트는 Text Style로 · 4.5 레이어·컴포넌트 이름 · 4.6 컴포넌트와 Variant · 4.7 아이콘 평탄화 · 4.8 캔버스 배율 고정 · **4.9 디자이너에게 전달할 체크리스트** · 4.10 정돈을 전부 손으로 할 필요는 없다 — 플러그인을 만드는 선택지

**5. 준비 2 — Android 프로젝트를 어떤 상태로 만들어 둘 것인가**
5.1 기준 버전 · 5.2 테마 구조 · 5.3 재사용 컴포넌트 위치 · 5.4 프로젝트 규칙 파일 · **5.5 Code Connect**(5.5.1 필수가 아니라 품질 지렛대 / 5.5.2 UI 매핑부터 / 5.5.3 CLI 템플릿 파일 / 5.5.4 이미 v1로 붙여 놓았다면) · 5.6 프리뷰 애노테이션

**6. 실행 — 권장 경로**
6.1 사전 요건 · 6.2 설치(6.2.1 원격 서버 / 6.2.2 데스크톱 서버 / 6.2.3 공식 스킬 / **6.2.4 `clientLanguages`·`clientFrameworks` 값**) · 6.3 규칙 파일 전문 · **6.4 프롬프트 예제 일곱 개** · 6.5 나온 코드를 어떤 상태로 받게 되는가 · 6.6 흔한 오류와 대응

**7. 실행 — 대안 경로**
7.1 Code Connect를 쓸 수 없을 때 · 7.2 토큰만 자동화 — Plugin API · 7.3 이미지로 시작 — Android Studio Gemini · 7.4 에셋·토큰 파이프라인 — REST API + 웹훅 · 7.5 Dev Mode codegen 플러그인 · 7.6 검토 대상에서 빼는 것들 · 7.7 공식 경로도 2년쯤 지나면 끊긴다

**8. Figma → Compose 대응 레퍼런스** (찾아보는 절)
8.1 레이아웃 · 8.2 크기와 제약 · 8.3 스타일 · 8.4 타이포그래피 · 8.5 이미지와 벡터 · 8.6 컴포넌트와 Variant · 8.7 테마와 다크 모드 · 8.8 대응이 깨지는 지점 · **8.9 React/Tailwind 중간 표현에서 새어 들어오는 오역** · 8.10 Tailwind 수치를 dp로 · 8.11 힌트 신뢰 순서 · 8.12 노드 필드 레퍼런스

**9. 생성 코드 리뷰 기준**
**9.1 PR 템플릿에 붙여 쓰는 체크리스트** · 9.2 실제로 잡힌 결함 · 9.3 접근성 세부 기준 · 9.4 스크린샷 테스트 · 9.5 재생성이 수동 수정을 지우는 문제 · 9.6 코드베이스 전체에 미치는 영향

**10. 함정 사전** (증상으로 찾는 절)

- "MCP를 붙였는데 React와 Tailwind 코드가 나온다"
- "Figma에서 코드를 뽑았는데 갖다 쓸 Compose 컴포넌트가 없다"
- "Code Connect 문서를 따라 했는데 publish가 마이그레이션 안내를 내고 끝난다"
- "검색해서 나온 자료를 그대로 따라 했는데 동작하지 않는다"
- "안드로이드 저장소에 TypeScript 파일이 들어온다"
- "Code Connect 매핑을 붙였는데 프롭이 반영되지 않는다 — 에러는 안 난다"
- "생성 코드에 `Color(0xFF...)`가 그대로 들어간다"
- "다크 모드에서 글자가 보이지 않는다"
- "접근성 정보가 비어 있다"
- "화면 하나를 통째로 시켰더니 유지보수할 수 없는 코드가 나왔다"
- "재생성했더니 손으로 고친 것이 사라졌다"
- "같은 버튼이 화면마다 다른 Composable로 생긴다"
- "문자열이 코드에 박혀 다국어가 막힌다"
- "도구를 붙였는데 스크린샷 붙여넣기와 차이가 없다"
- "워크플로를 얹어 둔 도구가 사라진다"
- 근거를 찾지 못해 함정으로 쓰지 않은 것

(도구 사용 중 나는 오류 — 토큰 상한, 401, 빈 노드, 레이트 리밋 — 는 **6.6**에 있다.)

**11. 팀 도입 로드맵**
1단계 하루 · 2단계 첫 주 · 3단계 첫 달 · 4단계 3개월 · **Code Connect는 이번 스프린트에 되는 일이 아니다** · 효과를 측정할 때 함께 셀 것

**부록 A: 도구별 상세** — A-1 코딩 에이전트 + Figma MCP · A-2 Gemini in Android Studio · A-3 Dev Mode 코드 스니펫 · A-4 Code Connect(v1/v2 판별 신호표) · A-5 직접 만든 Plugin API 토큰 동기화 · A-6 상용 변환 서비스 · A-7 플러그인·오픈소스 · A-8 단종·방향 전환

**부록 B: 참고 자료** — 주제별 출처 URL과 확인일

**부록 C: 미확인·검토 필요 항목** — C-1 문서 전체에 걸린 한계 · C-2 계정·플랜이 있어야 확인할 수 있는 것 · C-3 코드를 돌려 봐야 확인할 수 있는 것 · C-4 시각·수치 대조가 필요한 것 · C-5 8.9 오역 대응표의 한계 · C-6 도구·사례 조사의 공백 · C-7 도입 실무 조사의 공백 · **C-8 다시 조사할 때 우선 볼 것**

---

## 1. 결론부터

**지금 시작한다면 Figma 원격 MCP 서버 + 코딩 에이전트 + 프로젝트 규칙 파일 조합으로 시작하라.** 설치에 몇 분이 걸리고, Figma 플랜 등급을 가리지 않으며, 도구가 사라져도 잃을 것이 규칙 파일 하나뿐이다.

다만 세 가지를 먼저 알고 시작해야 한다.

**첫째, Figma MCP 서버는 Compose 코드를 만들어 주지 않는다.** MCP 서버가 내주는 것은 React + Tailwind 꼴의 컨텍스트로 고정되어 있고, 그것을 Kotlin으로 옮기는 일은 서버가 아니라 코딩 에이전트가 한다. 그래서 이 문서에서 가장 값어치 있는 부분은 도구 소개가 아니라 **8장 후반의 오역 대응표**다. 버그는 대부분 그 2차 번역에서 난다.

**둘째, 플랜과 시트가 첫 관문이다.** Code Connect는 Organization 또는 Enterprise 플랜의 Dev 또는 Full 시트에서만 쓸 수 있다(확인일 2026-08-20). MCP 서버는 모든 플랜에서 열리지만 View·Collab 시트는 월 6~20회라 실무가 안 된다. **3장에서 자기 상황부터 판정하라.** 여기서 갈리는 것이 문서 나머지의 절반이다.

**셋째, 생성 코드를 그대로 믿으면 안 된다.** 색·문자열·상태·접근성은 자동 생성이 채우지 못한다. 못 채우는 것이 아니라 입력 데이터에 그 정보가 없다. 9장의 리뷰 체크리스트를 PR 템플릿에 붙여 쓰면 된다.

기대치를 숫자로 말하면 이렇다. **효과가 확인된 단위는 설정 행, 프로필 카드, 배지 같은 작고 정적인 컴포넌트다.** 화면 하나를 통째로 시키면 유지보수하기 어려운 코드가 나온다는 보고가 여럿이다. 상태 로직과 데이터 연결은 변환 범위 밖으로 빼고 사람이 붙인다.

**무엇부터 하면 되는가**: 3장의 플랜·시트 확인(10분) → 5장의 규칙 파일 작성(반나절) → 6장의 MCP 설치와 첫 화면 시도(1시간). 이 순서로 하루 안에 첫 결과를 볼 수 있다.

---

## 2. 무엇이 되고 무엇이 안 되는가

### 2.1 자동 변환의 구조 — 두 단계를 거친다

Figma에서 Compose까지 한 번에 가는 경로는 없다. 실제 경로는 이렇다.

```
Figma 노드 구조
   ↓  (Figma MCP 서버 — get_design_context)
React + Tailwind 꼴 컨텍스트 + 스크린샷 + 힌트
   ↓  (코딩 에이전트 — 프롬프트와 규칙 파일을 보고 번역)
Kotlin + Jetpack Compose 코드
```

Figma 공식 문서가 이 구조를 직접 밝힌다.

> The MCP server is designed to provide Figma context and is **language and framework agnostic**. (…) Leaves the task of generating code in your preferred language and framework to the AI agent. (…) This format resembles react-like code because AI agents are commonly trained on large amounts of web-based data.
>
> — <https://developers.figma.com/docs/figma-mcp-server/server-returning-web-code/> (확인일: 2026-08-20)

같은 문서 계열의 다른 페이지는 더 짧게 못 박는다. "**What the MCP doesn't do — Generate final code.** That's your AI assistant's role." (<https://developers.figma.com/docs/figma-mcp-server/mcp-vs-agent/>, 확인일 2026-08-20)

**여기서 오해하기 쉬운 대목이 하나 있다.** Figma의 도구 안내 문서는 "By default, the output is React + Tailwind, but you can customize it through your prompt"라고 적고, 프롬프트 예시로 `generate my Figma selection in Vue`를 든다. 이 문장만 읽으면 서버 출력 자체를 바꿀 수 있는 것처럼 읽힌다. 두 문서를 합쳐 읽으면 이렇게 정리된다. **프롬프트로 바뀌는 것은 에이전트가 최종 산출하는 코드이고, MCP 서버가 내주는 컨텍스트는 React 계열 인코딩으로 고정이다.**

`clientFrameworks`·`clientLanguages` 파라미터도 출력 언어 스위치가 아니다. 공식 문서는 이 파라미터를 "control which Code Connect mappings are returned"로 설명한다. **어떤 Code Connect 매핑을 돌려줄지 거르는 필터**이므로, Code Connect가 게시되어 있지 않으면 아무 효과가 없다.

Figma 직원(Figmate)이 공개 포럼에서 같은 내용을 답한 기록도 있다. "The `get_design_context` tool always returns React + Tailwind code, and the `clientFrameworks` / `clientLanguages` parameters do not drive the output framework." (포럼 스레드 53081, 2026-05-26, 확인일 2026-08-20 — 벤더 직원의 공개 발언이며 공식 문서는 아니다)

**한 가지 조건을 붙여야 한다.** 위 서술은 **레퍼런스 코드의 골격**에 대한 것이다. Code Connect를 붙여 둔 컴포넌트가 응답에 들어오면 그 자리에는 연결된 플랫폼의 스니펫이 담기고, **어느 플랫폼 스니펫을 받을지는 `clientLanguages`·`clientFrameworks` 값이 정한다.** 값을 틀리게 넣으면 Compose 스니펫을 못 받는다. **값과 함정은 6.2.4에 있다.** Code Connect를 붙이지 않은 상태에서는 이 절의 서술이 그대로 맞고, 대부분의 팀이 그 상태다.

**실무에 주는 함의는 하나다. Compose 출력 품질을 결정하는 것은 Figma가 아니라 프롬프트와 규칙 파일이다.** 그래서 5장(규칙 파일)과 6장(프롬프트)이 이 문서에서 가장 중요하다.

### 2.2 자동 생성이 채우는 것과 사람이 채우는 것

Compose 코드가 팀 코드베이스에 머지되려면 아래를 충족해야 한다. 각 항목을 자동 생성이 채우는지 판정했다.

| 항목 | 자동 생성이 채우는가 | 누가 채우는가 |
|------|---------------------|--------------|
| 레이아웃 골격(`Row`/`Column`/`Box`) | 대체로 채운다. 방향과 정렬을 자주 틀린다 | 에이전트, 사람이 검수 |
| 간격·패딩 수치 | 값은 채운다. 토큰으로 바꾸지는 않는다 | 에이전트 + 사람 |
| 색이 `MaterialTheme.colorScheme`을 거치는가 | **아니다.** hex를 그대로 내놓는다 | 사람 |
| 타이포가 `MaterialTheme.typography`를 거치는가 | **아니다.** `fontSize`를 직접 지정한다 | 사람 |
| 문자열이 `stringResource`로 빠졌는가 | **아니다.** 리터럴을 박는다 | 사람 |
| 상태가 호이스팅되어 있는가 | **아니다.** Composable 안에 `remember`를 가둔다 | 사람 |
| `@Preview` | 도구에 따라 만든다 | 에이전트 + 사람 |
| 다크 모드 프리뷰 | **아니다** | 사람 |
| `contentDescription` 내용 | 인자는 채우지만 내용이 무의미하다 | 사람 |
| 터치 타깃 48dp | **아니다** | 사람 |
| 폰트 확대·화면 크기 대응 | **아니다** | 사람 |
| 절대 좌표를 쓰지 않는가 | **아니다. 오히려 만들어 낸다** | 사람 |
| 긴 목록의 Lazy 처리 | **아니다** | 사람 |
| RTL 대응 | **아니다** | 사람 |
| 아이콘·이미지 에셋 연결 | 자리표시자나 만료되는 URL을 넣는다 | 사람 |

이 표가 9장 리뷰 체크리스트의 뼈대다.

### 2.3 어떤 정보는 어떤 도구를 써도 나오지 않는다

Figma REST API·Plugin API·MCP 어느 쪽으로도 나오지 않는 정보가 있다. 도구를 바꿔서 해결할 수 있는 문제가 아니다.

| 없는 정보 | 왜 없는가 | 대응 |
|---|---|---|
| 컴포넌트 설계 의도 | 어떤 프로퍼티가 필수인지, 어떤 Variant 조합이 유효한지가 데이터에 없다 | 디자이너에게 물어 문서로 남긴다. Composable 파라미터의 기본값과 nullable 여부를 정하는 근거다 |
| 상태 전이 규칙 | 눌림·비활성·로딩이 별도 Variant 노드로 그려져 있을 뿐, 어떤 조건에서 어느 상태로 가는지는 없다 | 개발자가 정의한다 |
| 목록이 고정 개수인지 데이터에 따라 늘어나는지 | Figma는 항목 20개를 그냥 다 그려 놓는다 | 개발자가 판단한다. `Column`이냐 `LazyColumn`이냐가 여기서 갈린다 |
| 외부 라이브러리 컴포넌트의 정의 본체 | 인스턴스만 보이고 원본 정의는 다른 파일에 있다 | 라이브러리 파일 접근 권한을 따로 받는다 |
| 웹 폰트 파일 | 폰트 이름만 나오고 파일은 나오지 않는다 | 폰트 파일과 라이선스를 따로 확보한다 |

### 2.4 효과가 큰 단위와 작은 단위

확인된 사례 두 건이 같은 방향을 가리킨다.

- **효과가 크다**: 설정 행(settings row), 프로필 카드, 배지, 칩처럼 **작고 상태가 없는 컴포넌트**
- **효과가 작거나 마이너스다**: 화면 전체, 조건부 렌더링과 데이터 로딩이 얽힌 곳

수치를 제시한 사례가 두 건 있으나 **둘 다 측정 방법을 공개하지 않았다.**

- Grindr 안드로이드 팀은 단순 화면 기준으로 90분(디자인 확인 15분 + 코딩 45분 + 반복 수정 30분)에서 10~15분(프롬프트 1분 + 리뷰 5~10분 + 제출 2분)으로 줄었다고 적었다. 몇 개 화면을 어떻게 측정했는지는 밝히지 않았다. (<https://www.grindr.com/blog/why-i-stopped-writing-simple-view-components>, 확인일 2026-08-20)
- SK플래닛 프런트엔드 팀은 단위 컴포넌트에서는 큰 효과를, 화면 전체 변환에서는 유지보수하기 어려운 코드를 얻었다고 적었다. 웹(Vue) 사례이고 2025-06 기준이다.

**절약분과 새로 생기는 일을 함께 계산한 사례는 한 건도 찾지 못했다.** 파일 정돈, 검수, 규약 관리, 재생성 대응에 드는 시간을 계산에 넣은 자료가 없다. Grindr의 내역에서도 리뷰가 전체의 절반 이상을 차지한다는 사실만 확인된다.

도입 판단을 할 때는 "몇 배 빨라진다"가 아니라 **"기계적으로 옮겨 적는 작업이 줄어들고, 그만큼 리뷰 시간이 늘어난다"**로 잡는 편이 실제에 가깝다.

---

## 3. 경로 선택 — 우리 조직에서 무엇이 가능한가

### 3.1 먼저 할 일 — 플랜과 시트를 직접 확인한다

**이 확인을 건너뛰고 4장 이하를 읽으면 안 된다.** Code Connect를 다루는 절 전체가 플랜에 따라 해당 사항이 없어진다.

1. 브라우저에서 Figma 파일 브라우저를 연다.
2. 좌측 사이드바에서 `Admin`을 찾는다.
   - **`Admin` 메뉴가 보이지 않으면 관리자 권한이 없다는 뜻이다.** 워크스페이스 관리자에게 아래 두 값을 물어본다.
3. `People` 탭으로 들어가 `Seat type` 열에서 본인 시트 등급을 확인한다. 값은 `View`, `Collab`, `Dev`, `Full` 중 하나다.
4. 플랜 등급(Starter / Professional / Organization / Enterprise)은 같은 Admin 화면의 결제·설정 영역에서 확인한다.

출처: <https://help.figma.com/hc/en-us/articles/360039960434> (확인일: 2026-08-20)

**전해 들은 값으로 판단하지 말 것.** 조직의 기본 할당이 무엇이든 팀마다 다를 수 있고 시간이 지나면 바뀐다. 위 절차로 직접 확인하라.

### 3.2 확인 결과별 경로 판정

| 플랜 | 시트 | 쓸 수 있는 것 | 못 쓰는 것 | 읽을 절 |
|------|------|--------------|-----------|--------|
| Starter(무료) | View·Collab | 원격 MCP 서버 **월 20회** | Dev Mode 코드 스니펫(**플랜 요건 미달**), Code Connect, Variables REST | 7.3 이미지 기반 경로 |
| Starter(무료) | Dev·Full | **공식 문서에 이 조합의 값이 없다.** 3.3 참고 | 판단 불가. 문서는 상위 플랜으로 올린 뒤 시트를 확보하라고 안내한다 | 3.3을 먼저 읽는다 |
| Professional | View·Collab | 원격 MCP 서버 **월 6회** — 실무 불가 | Dev Mode 코드 스니펫(**시트 요건 미달**), Code Connect, Variables REST | 시트 상향부터 요청. 그전까지는 7.3 |
| Professional | Dev·Full | 원격 MCP **일 200회**, Dev Mode 코드 스니펫, Plugin API | **Code Connect(UI·CLI 모두), Variables REST API** | 6장 전체 + 7.2 |
| Organization | Dev·Full | 위에 더해 **Code Connect UI·CLI** | Variables REST API | 6장 + 5.5 |
| Enterprise | Dev·Full | 위에 더해 **Variables REST API** | — | 6장 + 5.5 + 7.4 |

**Code Connect의 요건은 플랜 하나가 아니라 두 조건이 함께 걸린다.** 공식 문서 첫머리 안내 상자의 원문이 이렇다.

> Available on a **Dev or Full seat** on the **Organization, and Enterprise plans**
>
> — <https://developers.figma.com/docs/code-connect/> (확인일: 2026-08-20)

"우리는 Organization이니까 된다"고 판단했다가 View 시트라서 막히는 경우가 생긴다. 플랜과 시트를 함께 확인하라.

### 3.3 레이트 리밋 — 시트가 실무 가능 여부를 가른다

원격 MCP 서버는 모든 플랜·모든 시트에서 접속된다. 접속과 실무는 다르다.

| 시트 | Starter | Professional | Organization | Enterprise |
|---|---|---|---|---|
| View, Collab | 월 20회 | 월 6회 | 월 6회 | 월 6회 |
| Dev, Full | (해당 없음) | **일 200회** | **일 200회** | **일 600회** |

출처: <https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/> (확인일: 2026-08-20)

- **분당 상한도 따로 있다.** 공식 문서 표에 분당 값이 적혀 있으나 표의 열 수가 맞지 않아 플랜별 값을 확정할 수 없다. **분당 10~20회 범위이고 상위 플랜일수록 크다**까지가 확인된 범위다. 일 단위 값은 같은 페이지의 산문으로 확정되므로 그대로 써도 된다.
- Dev·Full 시트의 일 200회는 **Professional 이상**에서 성립한다. 무료 Starter 플랜에 Full 시트를 붙이는 조합은 문서 어디에도 없다. 문서는 Starter 이용자에게 "상위 플랜으로 올린 뒤 그 플랜에서 Full 또는 Dev 시트를 확보하라"고 안내한다.
- **일부 도구는 레이트 리밋에서 면제된다**: `add_code_connect_map`, `generate_figma_design`, `whoami`. 원문 설명은 "Some tools, such as those that write to Figma files, are exempt from the rate limits."
- Figma가 같은 페이지에 "Figma reserves the right to change rate limits."라고 적어 두었다. 위 수치는 2026-08-20 확인값이다.

**분당 상한과 컨텍스트 크기가 서로 반대 방향으로 압력을 준다.** 화면을 잘게 쪼개면 호출이 늘어 분당 상한에 걸리고, 크게 잡으면 응답이 커져 클라이언트 토큰 상한에 걸린다(6.6 참고). 컴포넌트 단위가 대체로 적당한 크기다.

### 3.4 도구 비교 — 무엇을 고를 것인가

**출력 샘플을 하나도 확보하지 못했으므로 코드 품질 열은 전부 `확인불가`다.** 이 상태에서 어떤 도구도 무조건 권장으로 올릴 수 없다. 아래 판정은 플랜 요건·보안·유지보수 상태·Compose 지원 여부만으로 내린 것이다.

| 도구 | Compose 출력 | 디자인 시스템 연동 | Professional에서 가능 | 데이터 외부 전송 | 유지보수 | 판정 |
|------|-------------|------------------|---------------------|----------------|---------|------|
| 코딩 에이전트 + Figma MCP | 간접(에이전트가 번역) | 규칙 파일과 Code Connect에 좌우 | **가능** | Figma 서버 + 모델 제공자 | 활발(2026-08-14) | **조건부 — 권장 경로** |
| Gemini in Android Studio(이미지 입력) | 지원 | 없음(이미지에 토큰 이름이 없다) | 가능(Figma 플랜 무관) | Google(정책 미확인) | 활발(2026-01) | 조건부 |
| Figma Dev Mode 코드 스니펫 | 지원(스니펫 한정) | 없음 | 가능(Dev·Full 시트 필요) | 없음 | 활발 | 조건부 — 값 확인용 |
| Code Connect **v2 템플릿** | 지원(Kotlin 헬퍼 1종) | 강함 — 이 도구의 목적 | **불가** | 없음 | 활발(2026-08-18 v2.0.0) | 조건부 |
| Code Connect **v1 파서**(Kotlin 어노테이션) | 지원하되 유지보수 중단 | 강함 | **불가** | 없음 | **2026-08-17 자로 유지보수 중단** | 신규 도입 비권장 |
| 직접 만든 Plugin API 토큰 동기화 | 토큰 한정 | 강함 | **가능**(배포는 수동) | 없음 | 팀 책임 | 조건부 |
| Builder.io Visual Copilot | **주장만 확인** | Enterprise에서만 언급 | 가능 | 있음 | 활발 | 비권장 |
| Codia AI | 표방 | 확인불가 | 가능 | 있음 | 활발 | 비권장 |
| Anima / Locofy.ai | **미지원** | — | — | 있음 | 활발 | 비권장(Compose 미지원) |
| FigmaForge | 표방(KMP Compose) | 확인불가 | 가능 | 있음 | 신생(2026-03) | 비권장 |
| Figma to Compose 플러그인 | 지원(제작자가 베타 명시) | 없음 | 가능 | 있음 | 저장소 2022-08 정지 | 비권장 |
| FigmaToCompose(GitHub) | 지원 | 없음 | 가능 | 자체 호스팅 가능 | **정지 + 라이선스 없음** | 비권장 |
| Relay for Figma | — | — | — | — | 사실상 중단 | 쓰지 말 것 |

도구별 상세는 **부록 A**에 있다.

### 3.5 상황별로 무엇을 고를 것인가

- **디자인 시스템이 Figma Variables와 Component로 정돈되어 있고 Organization 이상 플랜이라면** → 코딩 에이전트 + Figma MCP를 기본으로 하고, **Code Connect UI 매핑**을 얹는다. CLI 템플릿 파일은 UI 매핑으로 효과를 확인한 뒤에 검토한다(5.5 참고).
- **Professional 플랜이라면** → 코딩 에이전트 + Figma MCP + **규칙 파일**. Code Connect가 UI·CLI 모두 막히므로 규칙 파일이 유일한 품질 지렛대다. 토큰 동기화가 필요하면 Plugin API로 만든다(7.2 참고).
- **화면 몇 개를 빠르게 만들어 보려는 것이라면** → Android Studio의 **Generate Code From Screenshot**으로 시작한다. Figma 플랜 요건이 없다. 대신 색과 치수를 프로젝트 토큰으로 바꾸는 작업이 반드시 따라온다(7.3 참고).
- **디자인 데이터를 외부로 보낼 수 없다면** → Dev Mode 코드 스니펫으로 값만 확인하고 손으로 쓰거나, 직접 만든 Plugin API 도구를 만든다. **상용 변환 서비스는 전부 디자인 파일을 외부 서버로 보내므로 검토 대상이 아니다.** Figma MCP도 Figma 서버를 거치고 에이전트가 다시 모델 제공자로 보낸다.
- **에셋과 토큰만 자동화하고 화면 코드는 손으로 쓰겠다면** → REST API + 웹훅. 가장 안전하고 예측 가능하다(7.4 참고).
- **검색으로 Relay 튜토리얼을 만났다면** → **따라 하지 않는다.** Google이 만들던 Relay for Figma는 2025년 상반기에 사실상 중단된 것으로 알려져 있다(3자 자료 기준, Google 공식 공지는 확인하지 못했다). droidcon 강의와 Google Codelab이 아직 검색에 잡히므로 특히 조심해야 한다.
- **라이선스 없는 오픈소스는 팀 포크 대상이 아니다.** `CaelumF/FigmaToCompose` 저장소에는 라이선스 파일이 없다(`gh api` 조회 결과 `null`, 확인일 2026-08-20). 라이선스 표시가 없는 공개 저장소는 저작권자의 모든 권리가 유보된 상태다. 읽고 구조를 참고하는 것과 가져다 쓰는 것은 다르다.

### 3.6 보안 검토를 먼저 통과해야 한다

기술 준비보다 앞에 놓아야 할 관문이 하나 있다.

**Figma AI 기능 활성화는 조직의 보안·법무 검토 대상이 될 수 있다. 도입 전에 검토 상태를 담당 부서에 확인하라.** 확인할 때 함께 볼 항목 둘이다.

- **이용자 데이터의 AI 학습 기본값이 플랜마다 다르다.** 관리자 설정에서 끌 수 있는지, 기본값이 무엇인지 확인한다
- **AI 기능을 한 번 켜면 되돌릴 수 없는 플랜이 있다.** 시험 삼아 켜 볼 수 있는 성격이 아니므로, 켜기 전에 결정을 끝내야 한다

**"Figma AI 기능"과 Dev Mode MCP가 같은 것인지도 확인하라.** 둘은 다른 기능이고, 검토 대상에 MCP가 포함되는지는 이 문서에서 확인하지 못했다. 같은 것으로 취급하면 안 된다.

외부 도구를 쓸 때 확인할 것도 함께 적어 둔다.

- **Gemini in Android Studio**: 이미지와 코드가 어디로 가고 학습에 쓰이는지는 별도의 Data and Privacy 문서에 있다고만 안내된다. 이 조사에서 확인하지 못했다. 조직의 보안 검토 항목이다.
- **상용 변환 서비스**: 디자인 파일이 벤더 서버로 전송된다. 보관 기간과 학습 사용 여부에 대한 공개 진술을 찾지 못했다.

---

## 4. 준비 1 — Figma 파일을 어떻게 만들어 두어야 하는가

디자인 파일이 정돈되어 있지 않으면 어떤 도구를 써도 결과가 같다. 정돈되지 않은 파일에서 나오는 것은 좌표와 hex 값뿐이고, 에이전트는 그것으로 코드를 지어낸다.

**근거의 세기를 밝혀 둔다.** "정돈된 파일이 좋은 결과를 낸다"는 방향은 여러 출처가 일치하지만, **정돈된 파일과 안 된 파일을 같은 조건으로 변환해 비교한 실험 자료는 찾지 못했다.** 아래 규약은 실무자들의 반복된 진술과 두 시스템의 구조 차이에서 끌어낸 것이다.

### 4.1 Auto Layout을 모든 계층에 적용한다

| 파일 상태 | 코드에 생기는 결과 |
|---|---|
| Auto Layout 적용 | `Row`/`Column` + `Arrangement`/`Alignment`로 옮겨진다. 폭이 달라져도 대응된다 |
| Auto Layout 미사용 | 좌표만 남아 `Box` + `Modifier.offset` 나열이 된다. **글꼴이 커지면 겹치고, 화면 폭이 달라지면 대응할 방법이 없다** |

Figma REST 스펙에서 Auto Layout 관련 필드는 전부 선택 필드다. Auto Layout이 아닌 프레임에는 `itemSpacing`, `primaryAxisAlignItems` 같은 키가 **아예 없다**. 즉 도구가 간격을 못 읽는 것이 아니라 읽을 값 자체가 없다.

컨테이너, 섹션, 카드, 버튼, 입력 필드까지 모든 계층에 적용하도록 요청한다.

### 4.2 색은 Variables로, 두 계층으로 나눈다

| 파일 상태 | 코드에 생기는 결과 |
|---|---|
| 색이 hex 직접 지정 | `Color(0xFF1A73E8)`가 그대로 박힌다. 다크 모드가 무너진다 |
| 색 변수 이름이 `blue/500` 같은 원시 색 이름 | 어떤 색이 `surfaceContainer`이고 어떤 색이 `outlineVariant`인지 판정할 근거가 없다 |
| 원시 계층 + 의미 계층 2단 구조 | 의미 이름이 곧 `ColorScheme` 속성 이름 후보가 된다 |

권장 구조는 이렇다.

- **아래층(원시)**: `palette/blue/500` = `#2563EB`
- **위층(의미)**: `color/surface/primary` → 아래층을 참조(alias)

**위층 이름을 Material 3 색 역할 이름과 맞추면 매핑 작업 자체가 사라진다.** material3 1.4.0의 `ColorScheme`에는 역할이 48개 있다(8.7에 전체 목록이 있다).

**중요 — 별칭을 평탄화하면 안 된다.** Figma 변수의 `valuesByMode` 값에는 다른 변수를 가리키는 `VariableAlias`가 들어갈 수 있다. 추출 단계에서 별칭을 풀어 최종 색으로 평탄화하면 계층 정보가 사라지고, **다크 모드에서 시맨틱 토큰이 다른 원시 토큰을 가리키던 관계가 통째로 없어진다.** 그렇게 만든 `darkColorScheme`은 라이트와 같은 색을 갖게 된다.

### 4.3 `codeSyntax.ANDROID`를 채우게 한다 — 이름 변환 문제를 없애는 방법

Figma 변수 이름은 보통 `color/surface/primary`처럼 슬래시 계층으로 짓는다. 이대로는 Kotlin 식별자가 될 수 없다. 슬래시, 공백, 하이픈, 숫자로 시작하는 마디, 한글, Kotlin 예약어가 전부 예외가 된다. 변환 규칙을 코드 쪽에서 짜면 예외가 끝없이 늘어난다.

Figma 변수에는 플랫폼별 코드 이름을 따로 지정하는 `codeSyntax` 필드가 있고, `ANDROID`가 정식 플랫폼이다.

```javascript
// Figma Plugin API — 디자인 시스템 팀이 실행하는 쪽 코드
variable.setVariableCodeSyntax('WEB', 'var(--color-bg-primary)');
variable.setVariableCodeSyntax('ANDROID', 'Theme.colorBgPrimary');
variable.setVariableCodeSyntax('iOS', 'Color.bgPrimary');
```

Figma 공식 자료가 `ANDROID`를 "used for Jetpack Compose theme references and Android resource names"로 규정한다(<https://raw.githubusercontent.com/figma/mcp-server-guide/main/skills/figma-generate-library/references/code-connect-setup.md>, 확인일 2026-08-20). **Figma가 Android를 1급 대상으로 이름 붙여 부르는 몇 안 되는 지점이다.**

Dev Mode와 `get_design_context`가 원시 hex 대신 이 이름을 보여 주므로, 에이전트가 `Color(0xFF...)`를 찍는 대신 프로젝트 토큰을 쓰게 만드는 지렛대가 된다.

| `codeSyntax.ANDROID` 상태 | 대응 방법 |
|---|---|
| 채워져 있다 | 그 값을 `ColorScheme` 속성 이름으로 그대로 쓴다. 이름 변환 로직이 필요 없다 |
| 비어 있다 | 변수 이름을 Kotlin 식별자로 바꾸는 규칙을 사람이 정하고, 예외 목록을 따로 관리한다 |

**선택 필드라 대개 비어 있다.** 채우는 것은 디자이너의 일이므로 개발자가 강제할 수 없다. 4.9의 요청 목록에 넣어 협의하라. 수백 개를 손으로 적을 필요는 없고, 코드 신택스를 일괄 생성·개명하는 커뮤니티 플러그인이 여럿 있다.

> **플랜 요건 미확정.** `setVariableCodeSyntax`를 **쓰는** 동작에 플랜 게이트가 있는지 확정하지 못했다. Variables 자체는 유료 플랜에서 쓸 수 있고 Dev Mode 코드 스니펫은 "모든 유료 플랜 + Full/Dev 시트"인데, 3자 자료 중 Organization 이상을 요구한다고 쓴 것이 있어 엇갈린다. **도입 전에 관리자 계정에서 직접 확인하라.**

### 4.4 텍스트는 Text Style로 묶는다 — 그리고 색과 다르게 다뤄야 한다

Figma Variables의 자료형은 `BOOLEAN | FLOAT | STRING | COLOR` 네 가지뿐이다. **`TextStyle`처럼 폰트·굵기·크기·행간·자간이 묶인 개념에 대응하는 변수 타입이 없다.**

| Compose | Figma에서 대응하는 곳 | 결과 |
|---|---|---|
| `ColorScheme`(색 하나 = 값 하나) | Variables(`COLOR`) | 모드까지 그대로 대응된다 |
| `TextStyle`(여러 속성 묶음) | **Text Style**(Variables가 아니다) | 모드 개념이 없다 |

**이 비대칭이 만드는 실무 문제는 하나다. 색은 다크 모드가 변수 모드로 자동 전환되는데 타이포그래피는 그런 장치가 없다.** 라이트와 다크에서 굵기나 크기를 다르게 쓰는 디자인이면 Figma 쪽에 표현할 자리가 없다. 코드에서 분기하거나 디자인을 통일해야 한다.

요청할 것: 모든 텍스트에 Text Style을 적용하고, 스타일 이름을 Material 역할 이름(`titleLarge`, `bodyMedium` 등)과 맞추거나 팀 커스텀 `Typography` 역할 이름과 맞춘다.

### 4.5 레이어와 컴포넌트 이름을 코드 식별자로 쓸 수 있게 짓는다

`Group 45`가 아니라 `CardContainer`처럼 의미가 드러나는 이름을 쓴다. Figma 공식 권고는 `Component/State`, `Icon/Name` 같은 슬래시 구분 방식이다.

Variant 이름이 `Property 1=Value 1` 같은 기본값 그대로 남아 있으면 **enum 이름을 지을 근거가 없다.** 축 이름(`Size`, `Style`, `State`)과 값 이름(`Large`, `Primary`, `Disabled`)을 모두 의미 있게 짓도록 요청한다.

네이밍 규칙을 검사하는 커뮤니티 플러그인이 있다(`Name Lint`, `Layer Linter`). 일괄 변환 도구도 있다(`Layer Naming Convention Converter` — camelCase, PascalCase, snake_case 등으로 변환).

> **한글 레이어 이름은 미확인 항목이다.** 디자인 파일이 한글 이름을 쓸 가능성이 높은데, 한글 이름이 Kotlin 식별자로 어떻게 변환되는지 다룬 자료를 찾지 못했다. **도입 시 직접 실험해야 한다.** 컴포넌트 한두 개로 먼저 확인하고 규칙을 정하라.

### 4.6 컴포넌트와 Variant를 실제로 만든다

컴포넌트화되지 않은 UI는 코드에서도 복사·붙여넣기가 된다. 같은 버튼이 화면마다 다른 Composable로 생긴다.

상태(default, disabled, loading, selected)를 Variant로 만들어 두면 생성 코드가 그 구분을 파라미터로 받는다. Variant 축을 어떻게 Composable 파라미터로 옮기는지는 8.6에 있다.

**게시(publish)되지 않은 컴포넌트는 Code Connect로 연결할 수 없다.** Figma 공식 스킬이 전제 조건으로 못 박는다 — "Components must be published — Code Connect only works with components published to a Figma team library."

### 4.7 아이콘은 평탄화해서 넘긴다

SVG로 내보내는 과정에서 조용히 사라지는 것이 있다. Vector Asset Studio가 지원하는 범위가 Tiny SVG 1.2에서 텍스트를 뺀 정도이기 때문이다.

**변환 과정에서 사라지거나 깨지는 것**

- **마스크로 가려진 벡터 도형** — 내보내기 시점에 **아예 빠진다.** 마스크 자체도 제거된다
- **`fill-rule="evenodd"`** — Figma가 기본으로 붙이는데, 복합 도형에서 VectorDrawable이 채움을 반전시킨다. 아이콘 안쪽 구멍이 검게 차거나 반대로 뚫린다
- **각도(angular/conic) 그라디언트** — SVG 규격에 없어 방사형으로 근사된다
- **필터 효과(드롭 섀도, 블러), 블렌드 모드, 대시 패스, 패턴 채우기** — 미지원
- **가운데가 아닌 stroke 정렬** — 미지원. Vector Asset Studio는 가운데 정렬 stroke만 지원한다
- **그룹의 opacity** — 미지원
- **텍스트 요소** — 미리 도형으로 변환해야 한다

**요청할 규약**

- 아이콘은 마스크와 불리언 연산을 **평탄화(flatten)한 상태**로 넘긴다. 개발자가 변환 후 육안으로 검수하는 것보다 훨씬 싸다
- 아이콘은 **검은색(`#FF000000`) 단색**으로 그린다. 런타임에 `Icon`의 `tint`로 색을 입히는 방식이 표준이다. 여러 색이 든 아이콘에는 이 패턴을 쓸 수 없다
- 그림자나 블러가 들어간 벡터는 벡터로 옮기지 않는다. 일러스트는 PNG/WebP로 내보낸다
- 벡터 크기는 200×200dp 이하를 권고한다. 그보다 크면 그리기 시간이 문제가 된다

### 4.8 캔버스 배율을 하나로 고정한다

Figma의 숫자를 그대로 dp로 쓰는 것은 **디자인 파일이 1배율로 그려졌을 때만** 맞다.

| Figma 배율 | Android 밀도 버킷 | dp 환산 |
|---|---|---|
| 1x | mdpi(160dpi) | 그대로 |
| 1.5x | hdpi | ÷1.5 |
| 2x | xhdpi | ÷2 |
| 3x | xxhdpi | ÷3 |
| 4x | xxxhdpi | ÷4 |

**Figma 파일 자체에는 "이 파일이 몇 배율로 그려졌는지"를 나타내는 필드가 없다.** 팀 규약으로만 정할 수 있다. 1배율로 고정하면 변환 규칙이 사라지고 자동 변환 출력도 그대로 쓸 수 있다.

### 4.9 디자이너에게 전달할 체크리스트

절 전체를 읽히는 대신 이 목록을 전달하면 된다. 각 항목에 **왜 필요한지**를 붙였다. 이유를 모르면 지켜지지 않는다.

| 항목 | 지키지 않으면 코드에 생기는 일 |
|------|------------------------------|
| 모든 계층에 Auto Layout을 적용한다 | 좌표 나열이 되어 글꼴이 커지면 겹치고 화면 폭에 대응하지 못한다 |
| 색을 Variables로 정의하고 원시·의미 두 계층으로 나눈다 | `Color(0xFF1A73E8)`가 코드에 박히고 다크 모드가 무너진다 |
| 의미 계층 이름을 Material 색 역할 이름과 맞춘다 | 어떤 색이 어떤 역할인지 개발자가 하나씩 판정해야 한다 |
| 변수의 `codeSyntax.ANDROID`를 채운다 | 변수 이름을 Kotlin 식별자로 바꾸는 규칙과 예외 목록을 개발자가 계속 관리해야 한다 |
| 모든 텍스트에 Text Style을 적용한다 | `fontSize = 14.sp`가 코드에 박힌다 |
| 레이어·컴포넌트 이름을 의미 있게 짓는다 | Composable 이름을 지을 근거가 없다 |
| Variant의 축 이름과 값 이름을 의미 있게 짓는다 | enum 이름을 지을 수 없다 |
| 반복되는 UI를 컴포넌트로 만들고 팀 라이브러리에 게시한다 | 같은 버튼이 화면마다 다른 Composable로 생긴다. 게시하지 않으면 Code Connect로 연결할 수 없다 |
| 아이콘의 마스크와 불리언 연산을 평탄화한다 | 마스크에 가려진 도형이 내보내기에서 통째로 빠진다 |
| 아이콘을 검은색 단색으로 그린다 | 런타임에 테마 색을 입힐 수 없다 |
| 다크 모드 변수 모드를 만든다 | 다크 색을 개발자가 새로 정해야 한다 |
| 캔버스 배율을 팀 전체가 1배율로 통일한다 | 모든 수치를 나눠야 하고 도구 출력을 그대로 못 쓴다 |

**전체 파일을 한 번에 정돈하려 하지 않는다.** 변환 대상으로 정한 화면의 파일부터 정돈한다.

> **규약 도입 비용은 확인하지 못했다.** 기존 Figma 파일을 정돈하는 데 드는 작업량을 측정한 자료가 없다. 일정을 잡을 때 이 항목을 추정치로 다뤄야 한다.

### 4.10 정돈을 전부 손으로 할 필요는 없다 — 플러그인을 만드는 선택지

앞의 규약을 읽으면 정돈이 전부 디자이너의 수작업처럼 보인다. **일부는 도구로 줄일 수 있다.**

**디자인 시스템 파운데이션을 프레임에 일괄 적용하는 Figma 플러그인을 자체 제작하는 선택지가 있다.** Plugin API로 만들 수 있고(7.2 참고), 규칙이 분명한 항목은 사람이 하나씩 누르는 것보다 훨씬 빠르다.

**규칙으로 적용할 수 있는 것**은 색 style, 모서리 반경, 간격 세 가지다. 값의 후보가 유한하고 판정 기준이 기계적이기 때문이다. 4.9 체크리스트의 나머지 항목(Auto Layout 적용, 의미 계층 변수 설계, `codeSyntax.ANDROID`, Variant 이름 짓기, 아이콘 평탄화)은 **여전히 사람이 판단해야 한다.** 만들기 전에 이 경계를 먼저 그어야 범위가 부풀지 않는다.

**규칙 기반이라는 점이 한계이자 장점이다.** 규칙에 맞는 프레임은 빠르게 정리되지만, **규칙에서 벗어난 예외 화면은 잘못 적용될 수 있다.** 적용 결과를 검토 없이 그대로 두지 말 것. 만든다면 **무엇을 어떻게 바꿨는지 보여 주는 검토 화면과 다크 모드 확인 단계를 함께 넣으라.** 그것이 없으면 잘못 적용된 것을 아무도 발견하지 못한다.

이런 도구가 있으면 디자이너와의 협의도 쉬워진다. "전부 손으로 해 달라"가 아니라 "도구로 되는 것과 안 되는 것을 나누자"로 이야기를 시작할 수 있다.

---

## 5. 준비 2 — Android 프로젝트를 어떤 상태로 만들어 둘 것인가

생성 도구가 팀 컴포넌트를 쓰게 만드는 준비가 여기서 끝난다.

### 5.1 기준 버전 — 8장 대응표를 쓰려면 이 버전이 필요하다

이 문서의 8장은 아래 버전을 기준으로 쓰였다. 검증자가 Google Maven의 BOM POM을 직접 파싱해 확인한 값이다(확인일 2026-08-20).

| 아티팩트 | 버전 | 비고 |
|---|---|---|
| `androidx.compose:compose-bom` | **2026.08.00** | |
| `androidx.compose.ui:ui` | 1.12.0 | BOM이 관리 |
| `androidx.compose.foundation:foundation` | 1.12.0 | BOM이 관리 |
| `androidx.compose.runtime:runtime` | 1.12.0 | BOM이 관리 |
| `androidx.compose.material3:material3` | **1.4.0**(안정판) | BOM이 관리. 1.5.0은 alpha26 단계 |
| `androidx.compose.material3.adaptive:adaptive` | 1.3.0 | **BOM 안에 있다.** 버전을 따로 적을 필요가 없다 |
| `androidx.constraintlayout:constraintlayout-compose` | 1.1.2 | **BOM 밖.** 버전을 직접 적어야 한다 |

**빌드 도구부터 올려야 한다.** 2026년 8월 Compose 릴리스 글의 원문이다.

> **AGP & Compile SDK:** Compose 1.12 updates `compileSdk` to **API 37**, requiring a minimum **AGP 9.1.1**. As a reminder, Compose will always target the latest `compileSdk`.
>
> — <https://android-developers.googleblog.com/2026/08/jetpack-compose-august-2026-release.html> (확인일: 2026-08-20)

프로젝트가 그보다 낮은 AGP를 쓰고 있으면 BOM을 올리기 전에 빌드 도구를 먼저 올려야 한다.

**낮은 BOM을 쓰는 프로젝트라면** 8장 대응표의 일부 항목을 쓸 수 없다. `dropShadow`/`innerShadow`, `TextAutoSize`, `LineHeightStyle.Mode`가 그렇다. 이 API들이 **어느 버전부터 들어왔는지는 확인하지 못했다.** 확인된 것은 "Compose UI 1.12.0에 안정 API로 있다"까지다. 낮은 BOM에서 쓸 수 있는지는 해당 버전 아티팩트로 직접 확인하라.

### 5.2 테마 구조를 먼저 만든다

에이전트가 `MaterialTheme.colorScheme.primary`를 쓰게 하려면 그것이 프로젝트에 있어야 한다. 없으면 hex를 박는 수밖에 없다.

**파일 배치 예 — `ui/theme/` 아래에 넷을 둔다.**

```
app/src/main/java/com/example/app/ui/theme/
├── Color.kt        // LightColorScheme, DarkColorScheme 정의
├── Type.kt         // AppTypography 정의
├── Shape.kt        // AppShapes 정의
└── Theme.kt        // AppTheme composable
```

`Theme.kt`의 뼈대다.

```kotlin
package com.example.app.ui.theme

import android.os.Build
import androidx.compose.foundation.isSystemInDarkTheme
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.dynamicDarkColorScheme
import androidx.compose.material3.dynamicLightColorScheme
import androidx.compose.runtime.Composable
import androidx.compose.ui.platform.LocalContext

@Composable
fun AppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = false,      // 브랜드 색을 고정해야 하면 false
    content: @Composable () -> Unit
) {
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            if (darkTheme) dynamicDarkColorScheme(LocalContext.current)
            else dynamicLightColorScheme(LocalContext.current)
        }
        darkTheme -> DarkColorScheme
        else -> LightColorScheme
    }
    MaterialTheme(
        colorScheme = colorScheme,
        typography = AppTypography,
        shapes = AppShapes,
        content = content
    )
}
```

**Dynamic color를 켤지 말지 먼저 정한다.** 판단 기준은 간단하다. 디자이너가 지정한 색이 브랜드 정체성이면 끄고, 시스템에 녹아드는 것이 목표면 켠다. 켜면 Figma에서 본 화면과 실기기 화면이 다르게 나오는 것이 **정상**이다. 이 사실을 디자이너와 미리 합의하지 않으면 리뷰 때마다 버그로 신고된다.

**Material 역할로 표현되지 않는 토큰은 `CompositionLocal`로 얹는다.** 간격 스케일이 대표적이다.

```kotlin
package com.example.app.ui.theme

import androidx.compose.runtime.Immutable
import androidx.compose.runtime.staticCompositionLocalOf
import androidx.compose.ui.unit.Dp
import androidx.compose.ui.unit.dp

@Immutable
data class Spacing(
    val xs: Dp = 4.dp,
    val sm: Dp = 8.dp,
    val md: Dp = 16.dp,
    val lg: Dp = 24.dp,
    val xl: Dp = 32.dp
)

val LocalSpacing = staticCompositionLocalOf { Spacing() }
```

`AppTheme` 안에서 `CompositionLocalProvider(LocalSpacing provides Spacing()) { ... }`로 감싸 제공한다. 값이 런타임에 바뀌지 않으므로 `compositionLocalOf`가 아니라 `staticCompositionLocalOf`를 쓴다.

### 5.3 재사용 컴포넌트가 어디에 있는지 정하고 문서화한다

에이전트가 팀 컴포넌트를 찾을 수 있어야 한다. 세 가지를 정한다.

1. **디자인 시스템 Composable의 위치** — 예: `core/designsystem/src/main/java/.../component/`
2. **네이밍 규칙** — Figma 컴포넌트 이름과 Composable 이름의 대응 규칙
3. **어떤 컴포넌트가 이미 Compose로 있는지 목록**

세 번째가 특히 중요하다. **대상 화면을 고를 때 그 화면이 쓰는 컴포넌트가 Compose로 존재하는지부터 확인한다.** 없으면 변환 대상에서 뺀다. 없는데 시키면 에이전트가 일회용 Composable을 새로 만들고, 그것이 그대로 남는다.

**시작하기 전에 기존 앱의 디자인 시스템이 Compose로 얼마나 구현되어 있는지 세어 보라.** 두 가지를 따로 센다 — **컴포넌트 종류 기준**과 **실제 사용처 기준**이다. 뒤쪽이 대개 훨씬 낮게 나오고, 변환 대상 화면을 고를 때 실제로 걸리는 것은 뒤쪽 숫자다.

**Fragment에 묶인 바텀시트·다이얼로그·팝업이 View로 남아 있는 경우가 많다.** 이식이 늦어지기 쉬운 자리이고, 공교롭게도 손이 가장 많이 가는 컴포넌트다. **이런 컴포넌트가 들어간 화면은 변환 대상이 아니라 Compose 이식 과제로 분리한다.**

### 5.4 프로젝트 규칙 파일을 쓴다 — 비용이 가장 싼 품질 지렛대

Code Connect를 쓸 수 없는 조직에서는 **이것이 유일한 품질 지렛대다.** 쓸 수 있는 조직에서도 먼저 해야 할 일이다. 반나절이면 끝나고 플랜 요건이 없다.

Figma가 공식 README에 클라이언트별 예시를 실어 두었다. Claude Code용 예시 원문이다.

```markdown
# MCP Servers

## Figma MCP server rules

- The Figma MCP server provides an assets endpoint which can serve image and SVG assets
- IMPORTANT: If the Figma MCP server returns a localhost source for an image or an SVG, use that image or SVG source directly
- IMPORTANT: DO NOT import/add new icon packages, all the assets should be in the Figma payload
- IMPORTANT: do NOT use or create placeholders if a localhost source is provided
```

여기에 Compose 규칙을 얹은 것이 6.3의 규칙 파일 전문이다. 그 파일을 프로젝트 루트의 `CLAUDE.md`(또는 쓰는 에이전트의 지시문 파일)에 넣는다.

Figma가 권하는 규칙 항목은 네 가지다 — 선호하는 레이아웃 프리미티브, 파일 조직, 네이밍 패턴, 하드코딩하면 안 되는 것. Compose로 옮기면 각각 `Row`/`Column`/`Box` 사용 기준, 파일 배치 규약, Composable 네이밍, `MaterialTheme` 토큰 강제가 된다.

### 5.5 Code Connect — 쓸 수 있는 조직만 해당한다

**요건**: Organization 또는 Enterprise 플랜의 **Dev 또는 Full 시트**(확인일 2026-08-20). 그리고 컴포넌트가 팀 라이브러리에 게시되어 있어야 한다. 3.1에서 확인한 결과가 이에 못 미치면 이 절을 건너뛰고 6장으로 간다.

#### 5.5.1 Code Connect는 필수가 아니라 품질 지렛대다

MCP 서버는 Code Connect 없이도 정상 동작한다. 차이는 에이전트가 받는 힌트의 질이다. Figma 공식 스킬이 정한 **힌트 신뢰 순서 다섯 단계는 8.11에 있다.** Code Connect 스니펫이 1순위이고, 원시 hex와 절대 좌표가 5순위다.

**Code Connect가 없으면 곧바로 5순위로 떨어지는 것이 아니다.** 4.2~4.4의 디자인 파일 정돈이 되어 있으면 4순위(디자인 토큰)까지는 올라온다. 정돈도 안 되어 있고 Code Connect도 없으면 5순위만 남는다.

투입과 효과를 단계로 나누면 이렇다.

| 단계 | 투입 | 얻는 것 | 플랜·시트 요건 |
|------|------|---------|--------------|
| 0. 아무것도 안 함 | 없음 | React+Tailwind 컨텍스트 + 스크린샷. 에이전트가 Compose를 지어낸다 | 없음 |
| **1. 규칙 파일** | 반나절 | Compose 컨벤션과 금지 사항을 주입한다. 출력 일관성이 크게 오른다 | **없음** |
| 2. Code Connect UI 매핑 | 컴포넌트당 몇 분. CLI·Node 불필요 | 에이전트가 팀 Composable의 이름과 경로를 지목한다 | Org/Ent + Dev/Full 시트 |
| 3. Code Connect CLI(템플릿 파일) | 컴포넌트당 수십 분 + 상시 유지보수 | 실제 호출 스니펫. Inspect 패널에도 표시된다 | Org/Ent + Dev/Full 시트 + Node 18+ |

**단계 1은 무조건 한다.** 단계 2와 3은 **디자인 시스템 컴포넌트가 안정화된 팀에서만 본전을 뽑는다.** 컴포넌트가 자주 바뀌는 팀에서는 매핑 유지보수가 이득을 잡아먹는다.

#### 5.5.2 UI 매핑부터 시작하라

Organization 이상이라면 **Code Connect UI 매핑을 먼저 하라.** 저장소를 건드리지 않고 효과를 먼저 확인할 수 있고, 뒤에 설명할 v2 마이그레이션 소동과도 무관하다.

**절차**

1. 디자인 컴포넌트가 있는 라이브러리 파일을 Figma에서 연다
2. Dev Mode로 전환한다
3. 드롭다운에서 **Library → Connect components to code**를 고른다
4. 코드 컴포넌트의 파일 경로와 이름을 입력한다 (GitHub 연결은 선택 — 연결하면 경로 자동완성이 된다)
5. 필요하면 **Add instructions for MCP**로 사용법·프로퍼티 패턴·접근성·코딩 관례를 자연어로 적는다
6. 자동 생성된 스니펫을 미리 본다

**지원 언어 목록에 Jetpack Compose가 명시되어 있다.** 컴포넌트 하나를 여러 프레임워크에 동시 매핑하는 one-to-many 연결도 지원한다.

**CLI 대비 차이 두 가지를 알고 시작하라.**

1. **Inspect 패널에 코드 스니펫이 표시되지 않는다.** 공식 문구: "Components connected using Code Connect UI do not display code snippets in the Inspect panel" — 파일명과 컴포넌트명만 뜬다. **다만 MCP 응답에는 매핑이 반영된다.** 사람이 Figma에서 코드를 보는 용도로는 약하고, 에이전트에게 컨텍스트를 주는 용도로는 작동한다.
2. **스니펫이 자동 생성이라 Compose 관용구를 반영하지 못한다.** `Add instructions for MCP`로 자연어 보완이 가능하지만 실제 호출 코드는 아니다.

또 하나 알아 둘 것이 있다. **UI 매핑은 Figma 쪽에 저장되므로 코드 리뷰를 거치지 않는다.** 코드 컴포넌트를 옮기거나 이름을 바꿔도 Git 히스토리에 흔적이 남지 않고 매핑만 조용히 틀어진다. CLI 방식의 `.figma.ts`가 저장소에 있는 것과 정반대 성질이다.

출처: <https://developers.figma.com/docs/code-connect/code-connect-ui-setup/> (확인일: 2026-08-20)

#### 5.5.3 CLI 템플릿 파일 — 2026-08-18에 방식이 바뀌었다

**먼저 알아야 할 사실.** Code Connect v2.0.0이 2026-08-18에 배포되면서 **모든 프레임워크별 파서가 2026-08-17 자로 유지보수 중단됐다.** React·SwiftUI·Android를 포함한 전부이며 Compose만 잘려 나간 것이 아니다.

정확한 상태는 이렇다.

- **제거된 것이 아니다.** 파서는 `figma connect migrate`와 `figma connect unpublish` 두 명령에서 계속 동작한다. 그 외 명령(`publish`, `parse`, `create`)은 마이그레이션 안내를 내고 종료한다
- **v1은 계속 설치할 수 있다.** `npm install --save-dev @figma/code-connect@1`이 릴리스 노트에 공식 탈출구로 적혀 있다. 다만 "no longer receive updates or support"이므로 신규 도입에 권할 수는 없다
- **두 날짜는 서로 다른 사실을 가리킨다.** 2026-08-17은 Figma가 공표한 파서 유지보수 중단 시점이고, 2026-08-18은 그것을 강제하는 v2.0.0 CLI가 배포된 날이다
- **v1 지원 종료 예정일은 공개되지 않았다.** CHANGELOG, 릴리스 노트, 마이그레이션 가이드 세 곳을 모두 확인했으나 언급이 없다. 마이그레이션 가이드는 "Parsers remain available via older versions of Code Connect CLI, so you're free to migrate at a later date."라고만 적는다. **기한이 있는 것처럼도, 무기한인 것처럼도 쓰면 안 된다**

릴리스 노트 원문이다.

> **WARNING** — Framework-specific parsers will no longer receive updates or support. Template files are now the only actively maintained way of using Code Connect.
>
> **Breaking changes** — Framework-specific parsers can now only be used by `figma connect migrate` and `figma connect unpublish`. Other commands exit with guidance to migrate parser-based Code Connect to template files. If you wish to continue using framework-specific parsers, install Code Connect v1 with `npm install --save-dev @figma/code-connect@1`.
>
> — `gh api repos/figma/code-connect/releases/tags/v2.0.0` (확인일: 2026-08-20)

**Compose가 버려진 것이 아니라 진입 방식이 바뀌었다.** 근거가 셋이다.

1. 템플릿은 언어를 가리지 않는다. 공식 문서 원문: "Framework-agnostic connections: Connect any codebase, regardless of framework or language." 파일은 TypeScript이고 그 안의 `figma.code` 태그드 템플릿이 임의 문자열을 찍는다. **파일은 TS, 출력은 Kotlin이다**
2. `Compose`는 Figma가 인정하는 정식 레이블이다(아래 표)
3. Kotlin 전용 헬퍼 `figma.helpers.kotlin.renderChildren(children, prefix)`가 있고 "Renders Kotlin Compose children with proper indentation"으로 설명되어 있다

**레이블은 셋을 구분해서 써야 한다.** 틀리면 매핑이 엉뚱한 레이블로 게시된다.

| 레이블 | 대상 |
|---|---|
| `Compose` | Jetpack Compose (Android) |
| `Kotlin` | Kotlin Android (non-Compose) |
| `Android XML Layout` | Android XML layout files |

출처: <https://raw.githubusercontent.com/figma/mcp-server-guide/main/skills/figma-generate-library/references/code-connect-setup.md> (확인일: 2026-08-20)

**사전 요건**

| 항목 | 값 |
|------|-----|
| Node.js | **18 이상** |
| CLI 설치 | `npm install --global @figma/code-connect@latest` |
| 인증 | Personal Access Token. 환경변수 `FIGMA_ACCESS_TOKEN` 또는 `--token` 플래그 |
| 토큰 스코프 | **Code Connect: Write**, **File content: Read** |
| 플랜·시트 | Organization 또는 Enterprise + Dev 또는 Full 시트 |
| 컴포넌트 상태 | 팀 라이브러리에 **게시**되어 있어야 한다 |
| TypeScript 타입 보정(선택) | `tsconfig.json`의 `compilerOptions.types`에 `@figma/code-connect/figma-types` 추가 |
| Gradle 플러그인 | **불필요.** 템플릿 방식은 Kotlin 소스를 파싱하지 않는다 |

**설정 파일 — 래퍼 키를 빠뜨리면 설정이 먹지 않는다.**

저장소 루트에 `figma.config.json`을 만든다. 세 필드는 최상위가 아니라 **`codeConnect` 객체 안**에 들어간다.

```json
{
  "codeConnect": {
    "include": ["**/*.figma.ts"],
    "label": "Compose",
    "language": "kotlin"
  }
}
```

`label`이 특히 중요하다. **이 문자열이 원격 MCP의 `clientFrameworks` 파라미터와 정확히 일치해야** 해당 매핑이 반환된다. 팀에서 한 번 정하고 문서에 박아 둬야 하는 값이다.

`parser` 필드는 **넣지 않는다.** React의 `importPaths`·`paths`·`imports`, SwiftUI의 `xcodeprojPath` 같은 파서 전용 필드도 마찬가지다.

> **Figma 문서 안에 형태가 두 가지 돌아다닌다.** 템플릿 문서의 "Testing in Figma" 절 예제는 `codeConnect` 래퍼 **없이** 세 필드를 최상위에 적는다. Setup 절 형태(래퍼 있음)를 정본으로 쓰는 편이 안전하다.

**템플릿 파일 작성 규칙** (Figma 공식 `figma-code-connect` 스킬 원문 기준)

- **`.figma.tsx`가 아니라 `.figma.ts`다.** 스킬이 이례적으로 강한 문구로 경고한다 — `.figma.tsx` + `figma.connect()`는 파서 기반 구형 포맷이고 "output written as `.figma.tsx` is rejected outright"
- **`executeTemplate().example`은 문자열이 아니라 `ResultSection[]`이다.** `+`나 `.join()`으로 이으면 `[object Object]`가 나온다. 반드시 태그드 템플릿 안에서 보간한다
- **`hasCodeConnect()` 가드를 쓰지 않는다.** `type === 'INSTANCE'` 확인 후 `executeTemplate()`을 바로 호출한다
- **`findInstance()`·`findText()`는 실패 시 `null`이 아니라 `ErrorHandle`(truthy)을 반환한다.** 타입 확인이 필수다
- 프로퍼티에 슬롯이 있으면 `findInstance()`보다 `getInstanceSwap()`을 쓴다. 이름으로 찾으면 아이콘이 교체될 때 깨진다
- **프로퍼티 이름은 대소문자를 구분한다**

**게시**

```bash
export FIGMA_ACCESS_TOKEN=figd_...
npx figma connect publish
```

검증에는 미리보기 명령을 쓴다. `npx figma connect preview <file> --inspect`로 컴포넌트의 프로퍼티·변형을 렌더 없이 출력하고, `--props Name=Value`로 특정 조합만, `--all`로 모든 조합을 렌더한다. `--max-combinations <n>`으로 개수를 제한한다.

> **Compose용 완성 템플릿 예제는 어느 1차 출처에도 없다.** 공식 문서에 있는 Kotlin 코드는 아래 두 줄이 전부다.
>
> ```typescript
> figma.kotlin`Column { ${figma.helpers.kotlin.renderChildren(children, '  ')} }`
> const example = figma.code`Button(variant = ButtonVariant.Primary)`
> ```
>
> 메타데이터 주석부터 `export default`까지 이어지는 Compose 완본 예제가 없다.
>
> 게다가 문서끼리 어긋난다. "Writing template files" 페이지는 `figma.code`만 쓴다고 하고, "Template API" 페이지는 `figma.kotlin` 예제를 보여 준다. **어느 쪽이 맞는지 확정하지 못했으므로 이 문서에 Compose 완본 예제를 지어 싣지 않았다.** 도입한다면 React 예제를 근거로 직접 작성하고 팀 안에서 검증하라.

**Kotlin 헬퍼는 하나뿐이다 — 파서 방식과 기능이 동등하지 않다.**

| 언어 | `figma.helpers` 아래 헬퍼 |
|------|--------------------------|
| React | `renderProp`, `renderChildren`, `renderPropValue`, `stringifyObject`, `isReactComponentArray` + 값 래퍼 7종 |
| Swift | `renderChildren(children, prefix)` — 한 개 |
| Kotlin | `renderChildren(children, prefix)` — 한 개 |

Kotlin 쪽 헬퍼가 해 주는 일은 자식 요소의 들여쓰기뿐이다. trailing lambda, named argument, `Modifier` 체인 같은 Compose 문법은 전부 태그드 템플릿 안에 문자열로 직접 써야 한다. **비교표에 "동등"이라고 쓰면 안 된다.**

**이 방식이 저장소에 남기는 부담**

- **없어지는 것**: Gradle 플러그인 `com.figma.code.connect`, `code-connect-lib` 의존성, Kotlin 소스의 `@FigmaConnect`·`@FigmaProperty`·`@FigmaVariant`·`@FigmaChildren` 어노테이션
- **새로 생기는 것**: `.figma.ts` 템플릿 파일, `figma.config.json`, TypeScript 타입 설정
- **원래부터 있었던 것**: Node 툴체인. `figma connect publish`는 v1에서도 Node CLI였고 Gradle 플러그인은 그 CLI가 호출하는 파서였다

**정확한 서술은 "Node가 새로 들어온다"가 아니라 "저작 언어가 하나에서 둘로 늘어난다"다.** Kotlin 개발자가 TypeScript 파일을 쓰고 고친다. 그리고 이것은 일회성 설정 비용이 아니라 **상시 유지보수 비용**이다. 컴포넌트가 바뀔 때마다 템플릿을 따라 고쳐야 한다.

**그래서 도입 전에 정할 것 세 가지**

1. **`.figma.ts` 파일의 담당자를 지정하고 리뷰 책임을 명문화한다.** Kotlin 어노테이션 시절에는 컴포넌트를 만든 개발자가 자연스러운 소유자였지만 TypeScript 파일은 그렇지 않다. 정하지 않으면 아무도 갱신하지 않는 파일이 된다
2. CI에서 Node 설치와 `npx figma connect publish` 단계를 어디에 둘지 정한다
3. **붙일 컴포넌트 수를 미리 정한다.** 상시 비용이므로 개수에 비례해 계속 든다

**Kotlin 코드가 TypeScript 문자열 안에 들어가므로 컴파일러의 타입 검사를 받지 못한다.** Composable의 파라미터 이름을 바꿔도 `.figma.ts` 안의 문자열은 조용히 그대로 남는다. 어노테이션 방식이 가졌던 "코드와 함께 리팩터링된다"는 이점이 사라진다. 스니펫이 실제로 컴파일되는 코드인지 CI에서 따로 검증할 방법을 마련해야 한다.

#### 5.5.4 이미 v1 어노테이션으로 붙여 놓았다면

급하지 않다. 두 선택지가 있다.

- **`npm install --save-dev @figma/code-connect@1`로 v1을 고정한다.** 기존 연결이 계속 동작한다. 다만 갱신과 지원이 끊긴 상태로 남고, 지원 종료 기한이 공개되지 않았다
- **`npx figma connect migrate`로 템플릿 파일로 옮긴다**

**v1 파서를 계속 쓴다면 아래를 확인하라.** 아래는 전부 **v1 파서(Gradle 플러그인 방식) 이야기이며, 5.5.3의 v2 템플릿 경로에는 해당하지 않는다.**

> **근거 등급 — 1차 출처로 재확인되지 않은 실측 보고다.** 공개되지 않은 실측 자료에서 왔고(기록 시점 **2026-04-02**), 이 문서의 조사에서 공식 문서로 재확인하지 못했다. **파서 유지보수 중단(2026-08-17)보다 넉 달 앞선 시점의 기록이므로 그 뒤 상황이 바뀌었을 수 있다.**

- **Kotlin 버전이 좁게 걸린다.** **2.0.21 또는 2.2.10 이상이 필요하고 2.1.x는 전체가 비호환이다.** 프로젝트가 2.1.x 대역이면 v1 고정 자체가 성립하지 않는다. 이것부터 확인하라
- **설정 난이도가 세 플랫폼 중 가장 높다.** React는 npm 패키지 하나, SwiftUI는 SPM 패키지 하나로 끝나는데 **Compose는 Gradle 플러그인 + 라이브러리 + JDK 17 이상 + Kotlin 버전 맞춤이 모두 필요하다.** 도입 공수를 웹·iOS 팀의 경험치로 잡으면 어긋난다
- **미해결 이슈 셋을 미리 알고 시작하라.** 세 가지 모두 우회 방법이 아니라 감수할 항목이다
  - **#110** — Gradle 출력이 JSON 파싱에 간섭한다
  - **#181** — Dev Mode에서 import 문이 표시되지 않는다
  - **#182** — **`@Composable` 프로퍼티를 매핑할 수 없다.** Material3 테마 값처럼 `@Composable` 컨텍스트에서만 읽히는 값이 여기 걸린다. Compose 팀에 실질적으로 가장 아픈 항목이다

**이 셋이 v2 템플릿에서 해소되는지는 확인하지 못했다**(부록 C-3). 템플릿 방식은 Kotlin 소스를 파싱하지 않으므로 #110은 구조상 사라질 것으로 보이나 확인된 사실이 아니다.

마이그레이션을 한다면 이 순서로 하라.

1. **먼저 dry run 한다.** `--delete` 없이 `--outDir`로 별도 디렉터리를 지정해 돌린 뒤 산출물을 눈으로 본다. 원본은 그대로 남는다
2. `figma connect preview --inspect`와 `--all`로 마이그레이션 전후 렌더 결과를 대조한다
3. 변환이 안 되면 수동 재작성이다. 컴포넌트 수가 적으면 손으로 옮기는 편이 빠를 수 있다. 어노테이션 클래스 하나가 템플릿 파일 하나에 대응한다
4. 마이그레이션 후 `figma.config.json`에서 파서 전용 필드를 지운다

주요 플래그다.

| 플래그 | 동작 |
|--------|------|
| `--outDir <dir>` | 출력 디렉터리 지정 |
| `--javascript` | `.figma.ts` 대신 `.figma.js` 생성 |
| `--delete` | 마이그레이션에 성공한 원본 파일 삭제 |
| `--include-props` | `__props` 메타데이터 블록 보존 |
| `--batch all` / `--batch none` | Code Connect 문서 10개 이상인 큰 파일의 배치 변환 강제/해제 |

**Figma 자신이 마이그레이션 결과물을 "a starting point rather than production-ready"라고 표현한다.** 자동 변환 뒤 정리 작업을 일정에 넣어야 한다.

> **`migrate`가 Compose를 실제로 변환하는지는 확인하지 못했다.** 정황 근거는 강하다 — 파서가 `migrate` 전용으로 존치됐고, Kotlin 렌더링 헬퍼가 템플릿 API에 있고 계속 수정되고 있다. 그러나 **공식 마이그레이션 가이드 본문에 Compose·Kotlin·Android라는 단어가 한 번도 나오지 않는다.** 정리해야 할 설정 필드 목록도 React와 SwiftUI만 열거한다. 실행 결과와 생성되는 Kotlin 템플릿 파일의 모양은 미확인이다.

> **v2 전환의 실사용 증언은 존재할 수 없는 시점이다.** v2.0.0이 2026-08-18에 나왔고 이 문서의 기준일이 2026-08-20이다. `migrate`가 실제 안드로이드 프로젝트에서 얼마나 잘 도는지에 대한 보고는 아직 없다.

### 5.6 프리뷰 애노테이션을 미리 정한다

`ui-tooling-preview` 1.12.0에 아래가 들어 있다(확인일 2026-08-20).

```
@Preview  @PreviewLightDark  @PreviewFontScale  @PreviewScreenSizes  @PreviewDynamicColors
@PreviewParameter  @PreviewWrapper
```

**생성 코드에 최소한 `@PreviewLightDark`를 붙이는 것을 팀 규칙으로 삼으라.** 라이트 모드에서만 확인하고 머지되는 것을 막는 가장 싼 방법이다.

```kotlin
import androidx.compose.ui.tooling.preview.PreviewFontScale
import androidx.compose.ui.tooling.preview.PreviewLightDark

@PreviewLightDark
@PreviewFontScale
@Composable
private fun StatusBadgePreview() {
    AppTheme {
        StatusBadge(label = "배송 완료", tone = BadgeTone.Positive)
    }
}
```

---

## 6. 실행 — 권장 경로

이 절은 설치부터 화면 하나를 만들어 내기까지를 끊김 없이 다룬다. **문서에서 가장 두꺼운 절이고, 6.4의 프롬프트 예제가 실제로 쓰는 부분이다.**

> **이 절의 절차를 실행해 확인하지 못했다.** Figma 유료 계정이 없어 설치·인증·호출을 한 번도 수행하지 못했다. 명령어와 설정은 전부 공식 문서에서 확인한 값이지만, **첫 도입자는 각 단계의 성공 확인 방법을 실제로 통과하는지 보면서 진행하라.** 문서와 다른 점을 발견하면 이 가이드를 고쳐야 한다.

### 6.1 사전 요건

| 항목 | 값 | 확인 방법 |
|------|-----|----------|
| Figma 플랜 | 어느 플랜이든 원격 서버는 열린다 | 3.1 절차 |
| Figma 시트 | **Dev 또는 Full.** View·Collab은 월 6~20회라 실무가 안 된다 | 3.1 절차 |
| 대상 Figma 파일 접근 권한 | 최소 보기 권한 | 파일을 브라우저에서 열어 본다 |
| 코딩 에이전트 | Claude Code CLI 설치 | `claude --version` |
| Android 프로젝트 | 5장의 테마 구조와 규칙 파일이 준비된 상태 | 5.2, 5.4 |
| 대상 화면 | 그 화면이 쓰는 컴포넌트가 **Compose로 존재**해야 한다 | 5.3 |

Figma 데스크톱 앱은 원격 서버를 쓸 때 필요 없다. 데스크톱 서버를 쓸 때만 필요하다(6.2.2).

### 6.2 설치

#### 6.2.1 원격 서버 — 기본 경로

Figma가 직접 호스팅하는 서버를 쓴다. 엔드포인트는 `https://mcp.figma.com/mcp` 하나다. 인증은 OAuth이므로 Personal Access Token을 따로 발급할 필요가 없다.

**1단계 — 플러그인 설치**

```bash
claude plugin install figma@claude-plugins-official
```

**2단계 — 재시작하고 인증**

Claude Code를 재시작한 뒤 이렇게 한다.

1. `/plugin` 입력
2. **Installed** 탭에서 `figma` 선택
3. 열리는 외부 인증 페이지에서 **Allow access**
4. 터미널로 돌아온다

**성공 확인**: `/plugin`을 다시 실행해 `figma`가 `connected`로 표시되는지 본다. `connected`가 아니면 인증이 끝나지 않은 것이다.

**3단계 — 도구가 붙었는지 확인**

`/mcp`를 실행해 Figma 도구 목록이 나오는지 본다. Android 작업에서 실제로 쓰는 것은 여섯 개다.

| 도구 | 반환 |
|------|------|
| `get_design_context` | 선택 노드의 구조화된 코드 표현. **기본이 React + Tailwind** |
| `get_metadata` | 레이어 ID·이름·타입·위치·크기의 희소 XML. 큰 화면의 지도 |
| `get_screenshot` | 노드 PNG 이미지 |
| `get_variable_defs` | 선택 범위에서 쓰인 변수와 스타일 |
| `get_code_connect_map` | 노드 ID → 코드 컴포넌트 매핑 |
| `download_assets` | 노드 최대 20개를 PNG/JPG/SVG/PDF로 내려받는다(원격 전용) |

> **`get_variable_defs`의 원격 지원 여부는 주장이 갈린다.** Figma 공식 도구 문서는 이 도구를 원격·데스크톱 공통 표에 넣고 원격 제외 표기를 하지 않는다. 반면 저장소를 AI가 요약한 3차 가공물(DeepWiki)은 데스크톱 전용이라고 단정한다. **1차 출처를 따라 원격에서도 동작한다고 보되, 실호출로 확인하지는 못했다.** 첫 시도에서 이 도구가 없으면 데스크톱 서버로 붙어야 한다.

**4단계 — 노드 링크 얻는 법을 익힌다**

원격 서버는 **링크 기반**으로 동작한다. 데스크톱 서버와 달리 "지금 선택한 프레임"을 쓸 수 없다. Figma 공식 문구다 — "Selection-based prompting only works with the desktop MCP server. The remote server requires a link to a frame or layer to extract context."

Figma에서 프레임이나 레이어를 우클릭해 **Copy link to selection**으로 링크를 복사한다. 형태는 이렇다.

```
https://www.figma.com/design/<fileKey>/<fileName>?node-id=123-456
```

**성공 확인**: 링크에 `node-id=` 파라미터가 붙어 있어야 한다. 없으면 파일 전체 링크라 노드를 지정하지 못한다.

#### 6.2.2 데스크톱 서버 — 언제 쓰는가

**요건**: 유료 플랜의 Dev 또는 Full 시트 + Figma 데스크톱 앱.

**원격 서버 대신 데스크톱 서버를 고를 이유는 둘이다.**

1. **선택 기반 프롬프트를 쓰고 싶을 때** — 링크를 복사하지 않고 "지금 선택한 프레임"이라고 말할 수 있다
2. **조직 정책상 링크 공유가 불편할 때**

절차는 이렇다.

1. Figma 데스크톱 앱에서 디자인 파일을 연다
2. **아무것도 선택하지 않은 상태**에서 Dev Mode로 전환한다
3. 우측 사이드바에서 MCP 서버를 켠다. 주소가 표시된다
4. 등록한다

```bash
claude mcp add --transport http figma-desktop http://127.0.0.1:3845/mcp
```

5. Claude Code를 재시작하고 `/mcp`로 연결을 확인한다

**성공 확인**: `/mcp` 목록에 `figma-desktop`이 뜨고 도구가 나열된다.

**제약**: 개발자 각자의 로컬에서 데스크톱 앱이 떠 있어야 한다. **CI 파이프라인에 넣을 수 없다.**

#### 6.2.3 Figma 공식 스킬을 설치할지 정한다

Figma가 에이전트용 공식 스킬 열두 개를 `figma/mcp-server-guide` 저장소에 배포한다(확인일 2026-08-20). 목록은 이렇다.

`figma-code-connect`, `figma-create-new-file`, `figma-design-to-code`, `figma-generate-design`, `figma-generate-diagram`, `figma-generate-library`, `figma-implement-motion`, `figma-swiftui`, `figma-use-figjam`, `figma-use-motion`, `figma-use-slides`, `figma-use`

**Android·Compose·Kotlin 이름이 붙은 스킬은 없다. SwiftUI 전용 스킬은 있다.** Android 팀은 범용 `figma-design-to-code` 스킬을 쓰고, iOS 팀이 벤더에게서 공짜로 받는 수준의 안내를 직접 만들어야 한다. 그것이 6.3의 규칙 파일이 하는 일이다.

`figma-design-to-code` 스킬은 설치할 값어치가 있다. 에이전트가 `get_design_context`를 부르기 전에 걸려서 "프로젝트에 이미 있는 컴포넌트와 토큰을 먼저 찾아 재사용하라"고 지시한다. 스킬 자체는 무료다.

**설치 방법 — 6.2.1을 이미 했다면 아무것도 하지 않아도 된다.**

Figma 공식 문서가 두 갈래를 안내한다.

**방법 1 — Figma 플러그인과 함께 자동 설치된다(권장).** 공식 문구다.

> The easiest way to get the Figma skills is through an agentic tool that supports the Figma plugin, such as Claude Code or Cursor. When you install the Figma plugin in one of these tools, **the skills are included automatically.**
>
> — <https://help.figma.com/hc/en-us/articles/39166810751895-Figma-skills-for-MCP> (확인일: 2026-08-20)

**즉 6.2.1에서 `claude plugin install figma@claude-plugins-official`을 실행했다면 스킬도 함께 들어와 있다.** 별도 설치 단계가 없다.

**방법 2 — 플러그인을 지원하지 않는 도구를 쓴다면 직접 내려받는다.**

1. 위 도움말 페이지의 다운로드 링크에서 스킬 묶음 `.zip`을 내려받는다. 같은 내용을 `figma/mcp-server-guide` 저장소에서도 볼 수 있다
2. 에이전트에게 압축을 풀어 해당 도구의 스킬 폴더에 넣어 달라고 요청한다. 공식 문서가 안내하는 방식이 그대로 이것이다 — "ask your AI agent to unzip the file and place the contents in the right folder for your tool"

**성공 확인 방법**

> **공식 문서에 확인 절차가 적혀 있지 않다.** 아래는 이 가이드가 제안하는 방법이며 실행해 확인하지 못했다(부록 C-2).

- Claude Code라면 `/plugin`에서 `figma`가 `connected`로 뜨는지 본다(6.2.1의 2단계와 같은 확인이다). 플러그인이 붙어 있으면 스킬도 함께 있다
- 에이전트에게 "지금 쓸 수 있는 Figma 관련 스킬 이름을 알려 줘"라고 물어 `figma-design-to-code`가 나오는지 본다
- 확실히 하려면 6.4 예제 1을 돌려 보고, 에이전트가 `get_design_context`를 부르기 전에 프로젝트의 기존 컴포넌트를 먼저 검색하는지 관찰한다. 그 동작이 스킬이 시키는 일이다

주의: 스킬은 베타로 표기되어 있고 저장소 구성이 자주 바뀐다. 사용 시 Figma Developer Terms에 동의한 것으로 간주된다는 문구가 README에 있다.

#### 6.2.4 `clientLanguages`·`clientFrameworks` 값 — Code Connect를 붙였다면 반드시 지정한다

**Code Connect를 붙이지 않았다면 이 소절은 건너뛰어도 된다.** 연결된 컴포넌트가 없으면 이 파라미터는 아무 효과가 없다(2.1 참고).

**붙였다면 값이 중요하다.** 연결된 컴포넌트 자리에 어느 플랫폼 스니펫이 들어올지를 이 두 값이 정한다. 값이 틀리면 Compose 스니펫을 못 받고, 그 결과를 "Compose를 지원하지 않는다"로 오해하기 쉽다.

| 플랫폼 | `clientLanguages` | `clientFrameworks` |
|--------|-------------------|--------------------|
| **Jetpack Compose** | **`kotlin`** | **`jetpack compose`** |
| SwiftUI | `swift` | `swiftui` |
| React | `typescript` | `react` |

> **근거 등급 — 1차 출처로 재확인되지 않은 실측 보고다.** 위 표는 공개되지 않은 실측 자료에서 왔다(기록 시점 2026-04-02). 실제로 도구를 호출해 확인한 값이지만 **공식 문서로 뒷받침되지 않는다.** 이 가이드의 조사는 Figma 유료 계정 없이 이뤄져 실호출을 한 건도 하지 못했으므로, 그 공백을 메우는 자료로 싣는다. **도입할 때 컴포넌트 하나로 직접 확인하라.** MCP 서버의 이 동작은 Code Connect v1/v2와 무관하므로 파서 유지보수 중단(2026-08-17) 뒤에도 그대로 유효하다.

**반드시 하나만 지정한다.** 콤마로 여러 값을 나열하면 그중 하나만 선택되고 나머지 플랫폼 스니펫은 오지 않는다. `clientFrameworks: "android,compose"`처럼 쓰면 실패한다. **조사 과정에서 "Compose 미지원"이라는 잘못된 결론이 나온 원인이 정확히 이것이었다.**

**공식 문서 설명을 믿고 아무 값이나 넣지 말 것.** 공식 문서는 이 파라미터를 "used for logging purposes"로 설명하는데 **그 설명이 부정확하다.** 실제로는 반환되는 스니펫의 언어를 결정한다.

**게시 레이블과 호출 값은 같은 문자열이어야 한다.** 5.5.3에 적은 대로 `figma.config.json`의 `label`과 `clientFrameworks`가 정확히 일치해야 매핑이 반환된다.

**그런데 두 출처가 서로 다른 값을 가리킨다.**

| 출처 | Compose에 쓰는 값 | 등급 |
|---|---|---|
| Figma 공식 자료의 정식 레이블 표 | **`Compose`** | 1차 출처(검증 완료) |
| 위 표(실측 보고, 2026-04-02) | **`jetpack compose`** | 공개되지 않은 실측 보고 |

위 표의 SwiftUI·React가 `swiftui`·`react`로 소문자인 것을 보면 단순한 대소문자 차이가 아니다. **어느 쪽이 맞는지 이 문서에서 확정하지 못했다**(부록 C-2).

**그래서 지킬 규칙은 값이 아니라 일치다. 둘 중 하나로 통일하되 게시 레이블과 호출 값을 다르게 두지 말 것.** 다르게 두면 어느 쪽이 맞든 매핑이 오지 않는다. **도입 초기에 컴포넌트 하나를 게시해 실제 반환값을 확인하고, 통한 값을 팀 문서에 확정해 적어 두라.**

**`get_code_connect_map`은 Compose에서 데이터가 비어서 온다.** 같은 실측 보고에서 확인됐다. **실무 영향은 낮다** — 메인 도구인 `get_design_context`는 정상이고, 잃는 것은 소스 GitHub 링크(source URL)뿐이다. 에이전트가 로컬 코드베이스에서 컴포넌트를 직접 찾을 수 있으므로 작업이 막히지는 않는다. 6.4 예제 7이 비어서 오더라도 그 자체를 실패로 보지 말 것.

### 6.3 규칙 파일 — 프로젝트 루트에 그대로 넣는다

**아래 파일이 Compose 출력 품질을 결정한다.** MCP 서버는 프레임워크를 가리지 않는 컨텍스트를 줄 뿐이고, Kotlin으로 옮기는 규칙은 전부 여기서 나온다.

파일 위치: 프로젝트 루트의 `CLAUDE.md`. 다른 에이전트를 쓴다면 그 에이전트의 지시문 파일에 같은 내용을 넣는다(Cursor는 `.cursor/rules`, VS Code + Copilot은 `.github/copilot-instructions.md`).

> **이 규칙 파일은 이 문서의 8장·9장 내용을 프롬프트용으로 정리한 것이다. 실제 프로젝트에서 효과를 측정하지 않았다.** 팀 상황에 맞춰 고쳐 쓰라. 특히 경로와 컴포넌트 이름은 반드시 바꿔야 한다.

````markdown
# Figma → Jetpack Compose 변환 규칙

## 호출 순서 (건너뛰지 말 것)

1. 노드를 정확히 지정해 `get_design_context`를 호출한다.
2. 응답이 잘리거나 너무 크면 `get_metadata`로 상위 노드 맵을 받고, 필요한 노드만 다시 `get_design_context`로 요청한다.
3. 구현할 변형의 시각 기준으로 `get_screenshot`을 호출한다.
4. 위 둘을 모두 확보한 뒤에 에셋을 내려받고 구현을 시작한다.
5. 완료를 보고하기 전에 스크린샷과 대조해 1:1로 맞는지 확인한다.

## 이 프로젝트의 전제

- 언어는 Kotlin, UI는 Jetpack Compose다. React·Tailwind 코드를 그대로 옮기지 않는다.
- `get_design_context`가 돌려주는 React + Tailwind는 **참고 자료**다. 최종 코드가 아니다.
- 테마는 `com.example.app.ui.theme.AppTheme`이다.        <!-- 프로젝트에 맞게 바꿀 것 -->
- 디자인 시스템 컴포넌트는 `core/designsystem/.../component/`에 있다.  <!-- 바꿀 것 -->
- 화면 코드는 `feature/<기능명>/.../ui/`에 둔다.            <!-- 바꿀 것 -->

## 반드시 지킬 것

### 색·치수·글꼴
- 색은 `MaterialTheme.colorScheme.*`을 쓴다. `Color(0xFF...)` 리터럴을 쓰지 않는다.
  어떤 역할인지 판단할 수 없으면 코드를 지어내지 말고 후보를 제시하고 물어본다.
- 글꼴은 `MaterialTheme.typography.*`을 쓴다. `fontSize`를 직접 지정하지 않는다.
- 모서리는 `MaterialTheme.shapes.*`을 쓴다. `RoundedCornerShape(8.dp)`를 직접 쓰지 않는다.
- 간격은 `LocalSpacing.current.*`를 쓴다.                 <!-- 없으면 이 줄을 지울 것 -->
- 글꼴 크기와 행간은 `sp`, 나머지 치수는 `dp`다.

### 레이아웃
- Auto Layout은 `Row`/`Column` + `Arrangement`/`Alignment`로 옮긴다.
- **`Modifier.offset`으로 좌표를 그대로 옮기지 않는다.** 배지처럼 작고 고정된 장식
  요소에만 `Box` + `align` + 소량 `offset`을 쓴다.
- `flex-1`은 `Modifier.weight(1f)`, `w-full`은 `Modifier.fillMaxWidth()`다. 둘을 바꿔 쓰지 않는다.
- `gap-*`은 `Arrangement.spacedBy()`다. 자식마다 `padding`을 붙이지 않는다.
- `justify-between`을 옮길 때는 컨테이너에 `fillMaxWidth()`를 함께 붙인다.
- 픽셀 고정 폭(`w-[375px]`)을 `Modifier.width(375.dp)`로 옮기지 않는다.
- Modifier 체인 순서는 크기 → `clip` → `background` → 상호작용 → `padding`이다.

### 컴포넌트
- **디자인 시스템에 이미 있는 Composable을 먼저 찾아 쓴다.** 찾지 못하면 새로 만들지 말고
  "해당 컴포넌트를 찾지 못했다"고 보고한다.
- Material 3 컴포넌트에 해당하면 직접 만들지 않는다(`Button`, `Card`, `ListItem`,
  `AssistChip`, `Switch`, `TextField` 등).
- 재사용 Composable은 `modifier: Modifier = Modifier`를 첫 선택 파라미터로 받는다.
- 상태는 파라미터로 받고 변경은 콜백으로 올린다. Composable 안에
  `remember { mutableStateOf(...) }`를 두지 않는다.

### 문자열·에셋·접근성
- 표시 문자열은 전부 `stringResource(R.string.*)`로 빼고 `strings.xml` 항목을 함께 만든다.
- **아이콘을 직접 그리지 않는다.** `ImageVector`에 path 데이터를 손으로 써 넣지 않는다.
  벡터 원본이 없으므로 그려 낸 것은 반드시 틀린다. Figma에서 SVG를 내보내라고 보고한다.
- 새 아이콘 패키지를 추가하지 않는다. `Icons.Default.*`에서 이름이 비슷한 것을 골라 쓰지 않는다.
- **MCP가 돌려주는 에셋 URL을 코드에 그대로 넣지 않는다.** 약 7일 뒤 만료된다.
  커밋할 코드라면 에셋 바이트를 내려받아 저장소에 넣는다.
- `Icon`·`Image`의 `contentDescription`을 채운다. 장식이면 `null`을 명시한다.
- 클릭 가능한 요소의 터치 타깃을 48dp 이상으로 만든다.

### 프리뷰
- 만든 Composable마다 `@PreviewLightDark`를 붙인 private 프리뷰 함수를 만든다.
- 프리뷰는 `AppTheme { ... }`으로 감싼다.

## 하지 말 것
- 화면 전체를 한 번에 만들지 않는다. 컴포넌트 단위로 끊는다.
- 데이터 로딩·ViewModel 연결을 임의로 만들지 않는다. 연결 지점만 비워 두고 보고한다.
- 자리표시자를 만들지 않는다. 정보가 없으면 없다고 보고한다.
````

**성공 확인 방법**: 규칙 파일을 넣기 전후로 **같은 노드를 같은 프롬프트로 두 번** 돌리고 결과에서 `Color(0x` 개수를 센다. 줄지 않으면 에이전트가 파일을 읽지 않는 것이다. 그때는 **프로젝트 루트에서 에이전트를 실행하고 있는지, 파일 이름이 그 에이전트가 읽는 이름인지**부터 확인한다. 전후 비교를 남겨 두면 11장 2단계의 성공 신호로 그대로 쓸 수 있다.

### 6.4 프롬프트 예제 — 그대로 복사해 쓴다

아래 예제에서 `<...>` 부분만 바꾸면 된다.

#### 예제 1. 컴포넌트 하나를 변환한다 (가장 많이 쓰는 형태)

```
<Figma 노드 링크>

이 컴포넌트를 Jetpack Compose로 구현해 줘.

- 파일 위치: core/designsystem/src/main/java/com/example/designsystem/component/<파일명>.kt
- Composable 이름: <이름>
- CLAUDE.md의 변환 규칙을 지킬 것

구현 전에 아래를 먼저 하고 결과를 보여 줘.
1) get_design_context로 노드 구조를 가져온다
2) get_screenshot으로 시각 기준을 가져온다
3) get_variable_defs로 이 노드에 쓰인 색·간격 변수 이름을 가져온다
4) 위 변수 이름을 MaterialTheme의 어떤 역할에 대응시킬지 표로 제시한다

내가 그 표를 확인한 뒤에 코드를 써 줘.
```

**왜 이렇게 쓰는가**: 색 역할 판정은 자동으로 되지 않는다(8.7 참고). 먼저 대응표를 받아 확인하면 hex가 코드에 박히는 것을 첫 단계에서 막을 수 있다. **표를 확인하고 넘어가는 이 한 단계가 리뷰 시간을 가장 크게 줄인다.**

#### 예제 2. 큰 화면을 쪼갠다

화면 하나를 통째로 시키면 결과가 무너진다. 먼저 지도를 받는다.

```
<Figma 화면 노드 링크>

이 화면을 바로 구현하지 마. 먼저 get_metadata로 레이어 구조만 가져와서
아래 표로 정리해 줘.

| 하위 노드 이름 | node-id | 우리 디자인 시스템에 대응하는 Composable | 없으면 '없음' |

대응 컴포넌트를 찾을 때 core/designsystem 아래를 실제로 검색해서 확인해.
추측하지 마.
```

표를 받은 뒤 **대응 컴포넌트가 있는 노드부터** 예제 1로 하나씩 처리한다. `없음`으로 나온 노드는 변환 대상이 아니라 컴포넌트 신규 개발 과제로 분리한다.

#### 예제 3. 기존 컴포넌트를 쓰게 강제한다

에이전트가 새 Composable을 만드는 것을 막는 가장 확실한 방법은 **사람이 이름을 지정하는 것**이다.

```
<Figma 노드 링크>

이 화면을 구현해 줘. 아래를 반드시 써.

- 목록 행: DsListItem (core/designsystem/component/DsListItem.kt)
- 버튼: DsPrimaryButton
- 상태는 <화면명>ViewModel의 uiState에서 받는다. ViewModel은 이미 있으니 새로 만들지 마.

위 목록에 없는 UI 요소가 나오면 새로 만들지 말고 목록으로 보고해 줘.
```

#### 예제 4. 하드코딩을 걷어내는 2차 패스

1차 결과를 받은 뒤 별도로 돌린다. 한 번에 다 시키는 것보다 결과가 낫다.

```
방금 만든 <파일 경로>를 다시 보고 아래를 고쳐 줘.

1) Color(0x 로 시작하는 리터럴을 전부 찾아 MaterialTheme.colorScheme의 역할로 바꾼다.
   어떤 역할인지 확실하지 않으면 바꾸지 말고 목록으로 보고한다.
2) fontSize / lineHeight 직접 지정을 MaterialTheme.typography 역할로 바꾼다.
3) Text("...") 안의 한글 리터럴을 stringResource로 빼고 strings.xml 항목을 만든다.
4) Composable 안의 remember { mutableStateOf(...) }를 파라미터와 콜백으로 끌어올린다.
5) Modifier.offset이 쓰였으면 왜 필요한지 한 줄로 설명하고, 없앨 수 있으면 없앤다.

고친 것과 못 고친 것을 각각 목록으로 보여 줘.
```

#### 예제 5. 에셋 처리

```
<Figma 노드 링크>

이 노드에 들어간 아이콘과 이미지를 처리해 줘.

1) download_assets로 SVG를 내려받는다
2) 내려받은 파일 경로를 알려 준다 (내가 Android Studio에서 Vector Asset으로 변환한다)
3) 코드에는 painterResource(R.drawable.<이름>)로 참조만 써 둔다

주의:
- MCP가 돌려준 https URL을 코드에 넣지 마. 약 7일 뒤 만료된다.
- ImageVector에 path 데이터를 직접 쓰지 마.
- Icons.Default.* 에서 비슷한 이름을 골라 쓰지 마.
```

**내려받은 SVG는 반드시 눈으로 확인한다.** 4.7에 적은 것들이 조용히 사라진다.

#### 예제 6. 자가 점검을 시킨다

머지 전에 한 번 돌리면 리뷰어가 볼 것이 줄어든다. **점검 항목은 9.1의 PR 체크리스트와 같다. 항목을 고칠 일이 생기면 9.1을 정본으로 고치고 이 프롬프트를 맞춘다.**

```
<파일 경로>를 9장 리뷰 기준으로 자가 점검해 줘.
각 항목을 통과/실패로 판정하고, 실패한 항목은 몇 번째 줄인지 알려 줘.
고치지는 말고 판정만 해.

- Color(0x 리터럴이 없는가
- fontSize / lineHeight 직접 지정이 없는가
- Text 안에 문자열 리터럴이 없는가
- Composable 안에 remember { mutableStateOf 가 없는가
- @PreviewLightDark 가 있는가
- contentDescription 이 채워져 있거나 null 로 명시되어 있는가
- 클릭 가능한 요소의 크기가 48dp 이상인가
- Modifier.offset 이 없는가
- 목록이 Column + forEach 가 아니라 LazyColumn 인가
- modifier 파라미터를 첫 선택 파라미터로 받는가
```

#### 예제 7. Code Connect 매핑이 반영되는지 확인한다 (Organization 이상)

```
<Figma 노드 링크>

이 노드에 Code Connect 매핑이 붙어 있는지 확인해 줘.
get_design_context를 아래 파라미터로 호출하고, 응답에 Compose 스니펫이
들어오는지 보여 줘.

  clientLanguages: kotlin
  clientFrameworks: jetpack compose

두 값 모두 하나씩만 넣어. 콤마로 여러 값을 나열하지 마.
같은 노드로 get_code_connect_map도 한 번 호출해 결과를 함께 보여 줘.

Compose 스니펫이 안 들어오면 그렇다고 알려 줘. 코드는 아직 쓰지 마.
```

**`get_design_context` 응답에 Compose 스니펫이 없으면** 네 가지 중 하나다. 컴포넌트가 게시되지 않았거나, 매핑을 안 붙였거나, **게시한 `label`과 호출한 `clientFrameworks` 값이 서로 다르거나**, **파라미터 값을 콤마로 나열했다.** 뒤의 둘이 특히 조용히 틀리는 경우다(6.2.4 참고).

**`get_code_connect_map`이 비어서 오는 것은 정상일 수 있다.** Compose에서 이 도구의 데이터가 비어서 온다는 실측 보고가 있다(6.2.4). **판정은 `get_design_context` 응답으로 하라.**

### 6.5 나온 코드를 어떤 상태로 받게 되는가

**받는 것은 완성물이 아니라 다듬어야 할 뼈대다.** 확인된 안드로이드 사례도 생성 결과를 "스캐폴드"로 취급하고 엔지니어 리뷰를 거친 뒤 제출한다.

#### 1차 결과의 모양 — 프로필 행 하나를 예로 든다

> **아래 두 예제는 실제 도구 출력이 아니다.** Figma 유료 계정이 없어 출력 샘플을 확보하지 못했으므로, **8.9의 오역 목록에서 자주 나올 항목을 골라 구성한 예시**다. 실물이 이 모양이라고 읽지 말고 **어떤 종류의 손질이 남는지**를 보는 데 쓰라.

**받게 되는 코드**

```kotlin
@Composable
fun ProfileRow() {
    var expanded by remember { mutableStateOf(false) }          // ① 상태가 안에 갇혔다
    Row(
        modifier = Modifier
            .width(375.dp)                                      // ② 픽셀 고정 프레임
            .shadow(4.dp)                                       // ③ Material elevation 모델
            .background(Color(0xFFFFFFFF), RoundedCornerShape(8.dp))  // ④ hex + 반경 하드코딩
            .padding(16.dp)
            .clickable { expanded = !expanded },                // ⑤ padding 뒤라 여백이 안 눌린다
        horizontalArrangement = Arrangement.SpaceBetween        // ⑥ fillMaxWidth 없이는 무효
    ) {
        Image(
            painter = painterResource(R.drawable.placeholder),  // ⑦ 자리표시자
            contentDescription = "",                            // ⑧ 빈 문자열
            modifier = Modifier.size(40.dp)
        )
        Column(modifier = Modifier.fillMaxWidth()) {            // ⑨ weight(1f)여야 한다
            Text("김지현", fontSize = 16.sp, color = Color(0xFF191919))  // ⑩ 리터럴 + hex
            Text("배송 완료", fontSize = 12.sp, color = Color(0xFF767676))
        }
        Icon(Icons.Default.ChevronRight, contentDescription = null)     // ⑪ Material 기본 아이콘
    }
}
```

**손본 뒤**

```kotlin
// 위치: feature/profile/.../ui/ProfileRow.kt
@Composable
fun ProfileRow(
    name: String,                                   // ① 상태와 데이터를 파라미터로 올렸다
    statusLabel: String,
    avatar: Painter,
    onClick: () -> Unit,
    modifier: Modifier = Modifier                   // modifier를 첫 선택 파라미터로
) {
    Row(
        modifier = modifier
            .fillMaxWidth()                                             // ②⑥ 폭 고정을 없앴다
            .heightIn(min = 48.dp)                                      // 터치 타깃
            .dropShadow(MaterialTheme.shapes.small, Shadow(radius = 8.dp, offset = DpOffset(0.dp, 2.dp), alpha = 0.12f))  // ③
            .clip(MaterialTheme.shapes.small)
            .background(MaterialTheme.colorScheme.surface)              // ④
            .clickable(onClick = onClick)                               // ⑤ padding 앞으로 옮겼다
            .padding(16.dp),
        horizontalArrangement = Arrangement.spacedBy(12.dp),
        verticalAlignment = Alignment.CenterVertically
    ) {
        Image(
            painter = avatar,                                           // ⑦ 실제 에셋을 주입
            contentDescription = stringResource(R.string.profile_avatar_of, name),  // ⑧
            modifier = Modifier.size(40.dp).clip(CircleShape)
        )
        Column(modifier = Modifier.weight(1f)) {                        // ⑨
            Text(name, style = MaterialTheme.typography.bodyLarge)      // ⑩
            Text(statusLabel, style = MaterialTheme.typography.bodySmall,
                 color = MaterialTheme.colorScheme.onSurfaceVariant)
        }
        Icon(
            painter = painterResource(R.drawable.ic_chevron_right),     // ⑪ 디자인 시스템 아이콘
            contentDescription = null,
            tint = MaterialTheme.colorScheme.onSurfaceVariant
        )
    }
}

@PreviewLightDark
@Composable
private fun ProfileRowPreview() {
    AppTheme {
        ProfileRow(
            name = "김지현",
            statusLabel = "배송 완료",
            avatar = painterResource(R.drawable.avatar_sample),
            onClick = {}
        )
    }
}
```

**두 코드의 차이가 곧 리뷰에서 잡아야 할 것이다.** 손질 항목 열한 개 중 자동 생성이 채워 준 것은 하나도 없다. 이것이 2.2 표의 판정과 같은 이야기다.

#### 손보는 순서

1차 결과에서 손봐야 할 것을 순서대로 적으면 이렇다. **아래 항목은 9.1의 PR 체크리스트와 같은 것을 작업 순서로 늘어놓은 것이다.**

| 순서 | 할 일 | 어디를 보나 |
|---|------|-----------|
| 1 | 색·글꼴·모서리 리터럴을 테마 토큰으로 바꾼다 | `Color(0x`, `fontSize =`, `RoundedCornerShape(` 검색 |
| 2 | 문자열을 `stringResource`로 뺀다 | `Text("` 검색 |
| 3 | 상태를 파라미터와 콜백으로 끌어올린다 | `remember { mutableStateOf` 검색 |
| 4 | 절대 좌표를 없앤다 | `offset(` 검색 |
| 5 | 목록이 길면 `LazyColumn`으로 바꾸고 `key`·`contentType`을 붙인다 | `Column` 안의 `forEach` 검색 |
| 6 | 에셋을 실제 리소스로 연결한다 | `https://` 문자열, `ImageVector` 직접 작성 검색 |
| 7 | `contentDescription`과 터치 타깃을 채운다 | `Icon(`, `Image(`, `clickable` 검색 |
| 8 | `@PreviewLightDark`를 붙이고 두 모드를 눈으로 확인한다 | 파일마다 |
| 9 | 스크린샷과 겹쳐 시각 대조한다 | Figma 화면과 프리뷰 |

**9번이 마지막이자 가장 확실한 검증이다.** 확인된 사례에서도 구현 화면과 Figma 화면을 겹쳐서 확인하는 단계를 절차에 넣고 있다.

### 6.6 흔한 오류와 대응

#### 응답이 너무 커서 실패한다

**증상**: 큰 프레임을 요청했을 때 도구 호출이 실패하거나 응답이 잘린다.

**원인**: 클라이언트의 MCP 응답 토큰 상한을 넘겼다. Anthropic 공식 문서의 원문이다.

> Claude Code displays a warning when MCP tool output exceeds **10,000 tokens** and limits output to **25,000 tokens** by default. To raise the limit, set the `MAX_MCP_OUTPUT_TOKENS` environment variable (for example, `MAX_MCP_OUTPUT_TOKENS=50000`); the warning threshold is fixed.
>
> — <https://docs.claude.com/en/docs/claude-code/mcp> (확인일: 2026-08-20)

**실무에서는 25,000이 아니라 10,000이 먼저 체감된다.** 경고 임계값은 고정이라 조정할 수 없다.

**대응 순서**

1. **먼저 노드를 쪼갠다.** `get_metadata`로 지도를 받고 필요한 하위 노드만 다시 요청한다(예제 2). 이것이 근본 대응이다
2. 그래도 부족하면 상한을 올린다: `MAX_MCP_OUTPUT_TOKENS=50000`
3. **상한을 올려도 큰 프레임 하나를 통째로 넣으면 모델이 세부를 놓친다.** 분할이 정답이다

#### 인증이 만료됐다 (401)

**증상**: 도구 호출이 401로 실패한다.

**대응**: `/plugin`에서 `figma`를 다시 인증한다. 원격 서버는 OAuth 베어러 토큰을 쓰므로 만료되면 재인증이 필요하다.

#### 빈 레이어 트리가 돌아온다

**증상**: 응답에 아무 노드도 없다.

**원인**: 노드 ID가 잘못됐다. Figma URL의 `node-id`는 `123-456`처럼 하이픈으로 오는데, API가 받는 형태는 `123:456`이다. 에이전트가 이 변환을 놓치면 존재하지 않는 노드를 조회한다.

**대응**: 링크를 다시 복사한다. 그래도 안 되면 프롬프트에 `node-id의 하이픈을 콜론으로 바꿔서 호출해`를 명시한다. 브랜치 URL(`figma.com/design/:fileKey/branch/:branchKey/:fileName`)이면 `branchKey`를 `fileKey` 자리에 넣어야 한다.

#### 레이트 리밋에 걸린다

**증상**: 연속 호출 중 갑자기 실패한다.

**원인**: 분당 상한(10~20회 범위)에 걸렸을 가능성이 높다. 에이전트가 큰 화면을 노드 단위로 쪼개 연속 호출하면 잘 걸린다.

**대응**: 한 번에 처리하는 노드 수를 줄인다. 일 단위 상한(Professional·Organization 200회, Enterprise 600회)에 걸렸다면 다음 날까지 기다리거나 시트·플랜을 올려야 한다.

#### 에이전트가 엉뚱한 도구를 고른다

**증상**: 스크린샷만 보고 코드를 쓰거나, 구조를 가져오지 않고 시작한다.

**원인**: 도구가 계속 늘어나고 있어 에이전트가 적절한 것을 고르지 못하는 경우가 있다. Figma 공식 문서도 "try being explicit in your prompt"라고 안내한다.

**대응**: 6.3 규칙 파일의 "호출 순서"를 프롬프트에 다시 적는다. 예제 1처럼 도구 이름을 직접 지정하면 확실하다.

#### 설정 파일을 못 찾는다

**증상**: MCP 도구가 목록에 아예 나오지 않는다.

**원인**: 에이전트 설정 파일이 워크스페이스 루트에 없다.

**대응**: 프로젝트 루트에서 에이전트를 실행하고 있는지 확인한다.

#### 일주일 뒤 이미지가 깨진다

**증상**: 잘 돌아가던 화면의 이미지가 나오지 않는다.

**원인**: MCP가 돌려준 에셋 URL을 코드에 그대로 커밋했다. **약 7일 뒤 만료된다.** REST API 경로도 만료 기간이 있다 — `GET /v1/images` 응답 URL은 30일, image fills는 14일이다.

**대응**: 에셋 바이트를 내려받아 저장소에 넣는다. 규칙 파일에 넣어 두면 애초에 생기지 않는다.

---

## 7. 실행 — 대안 경로

권장 경로가 막히는 조건별로 무엇을 하는지 적는다. 각 경로에 구축 비용을 함께 밝힌다.

### 7.1 Code Connect를 쓸 수 없을 때 — 규칙 파일로 대신한다

**조건**: 플랜이 Professional 이하다.

**구축 비용**: 반나절 + 상시 갱신

Code Connect가 자동으로 해 주던 일을 사람이 글로 대신하는 것이다. 6.3의 규칙 파일에 아래를 더 자세히 적는다.

- **재사용해야 하는 Composable의 전체 목록과 경로.** "core/designsystem에서 찾아라"가 아니라 이름을 나열한다
- **Figma 컴포넌트 이름 → Composable 이름 대응표.** 이것이 사실상 손으로 쓴 Code Connect다
- **색 변수 이름 → `ColorScheme` 역할 대응표**(8.7의 매핑 작업 결과)
- **금지 패턴 목록**

Dev Mode 코드 스니펫도 함께 쓴다. Dev Mode의 Code 영역은 Compose 스니펫을 기본 제공한다(오른쪽 위 드롭다운에서 언어 선택). **다만 선택한 레이어 하나의 스타일 값 수준**이다. 계층 구조, 상태 설계, 컴포넌트 분리, 프로젝트 테마 연결은 없다. **화면 구현에 쓰는 물건이 아니라 값을 확인하는 창구로 보는 편이 맞다.** 요건은 모든 유료 플랜 + Full 또는 Dev 시트다.

### 7.2 토큰만 자동화한다 — Plugin API로 만든다

**조건**: Professional·Organization 플랜인데 색 토큰을 코드와 맞추고 싶다.

**구축 비용**: 플러그인 개발 며칠 + 상시 유지보수. 배포가 수동이다.

Variables REST API는 Enterprise 전용이라 막힌다(7.4 참고). **Plugin API의 변수 읽기 메서드에는 플랜 제한 서술이 없다.**

| 경로 | 플랜 요건 | 배포 방식 |
|------|----------|----------|
| Variables REST API (`GET /v1/files/:key/variables/local`) | **Enterprise 전용.** Organization도 안 된다 | 서버·CI에서 호출 |
| Plugin API (`figma.variables.getLocalVariablesAsync()`) | 문서에 플랜 제한 없음 | 커뮤니티 게시, 조직 전용 게시(Organization 이상), 또는 **개발 모드 로컬 실행** |

**Professional 플랜에서는 "만들 수는 있으나 배포가 수동"이다.** 조직 전용 게시가 Organization 이상이므로, 개발자마다 매니페스트 소스를 받아 Figma 데스크톱 앱의 Development 모드로 불러와야 한다. 못 쓴다는 뜻이 아니라 사람이 실행해야 한다는 뜻이다.

**Tokens Studio 같은 기존 플러그인으로 토큰을 JSON으로 내보내고 GitHub에 커밋하는 방식이 플랜 장벽을 우회하는 표준 경로다.** 내보낸 JSON을 Style Dictionary로 Kotlin 파일로 만든다. Style Dictionary의 `compose/object` 포맷이 토큰마다 `val`을 가진 Kotlin `object`를 생성한다.

Android 관련 포맷 목록이다.

| 포맷 | 출력 |
|------|------|
| `compose/object` | Kotlin 파일. 토큰마다 `val`을 가진 `object`. import·패키지명·접근 제어자 지정 가능 |
| `android/resources` | 리소스 XML |
| `android/fontDimens` | 폰트 크기 전용 치수 XML. **`sp` 단위로 출력한다** |

**Compose 프로젝트라면 `compose/object`가 답이다.** `android/*` XML 포맷들은 View 시스템 시절 산물이라 Compose에서는 `R.color.*`를 거쳐야 해서 어색하다.

**한계 하나를 미리 알아 둘 것**: `compose/object`는 단일 값 목록을 뱉을 뿐, Figma의 라이트/다크 모드를 `lightColorScheme()`/`darkColorScheme()` 쌍으로 조립해 주지 않는다. **모드별로 파일을 나눠 빌드하고 테마 레이어는 손으로 짜야 한다.** 실제 출력물의 모양은 확인하지 못했다.

### 7.3 이미지로 시작한다 — Android Studio의 Gemini

**조건**: Figma 플랜이 낮거나, 링크 공유가 안 되거나, 화면 몇 개를 빨리 만들어 보려 한다.

**구축 비용**: 없다. Android Studio Otter 3 이상이면 된다.

Android Studio Otter 3 Feature Drop(2026년 1월)에 들어간 기능 셋이다.

- **Generate Code From Screenshot** — Preview 패널에서 디자인 목업 이미지를 받아 Compose 코드를 만든다
- **AI Actions > Match UI to Target Image** — Preview 우클릭. 참조 디자인에 맞도록 코드를 반복 수정한다
- **Transform UI** — 자연어 지시("버튼 색을 파랑으로")를 코드 변경으로 옮긴다
- **AI Actions > Fix all UI check issues** — 접근성 문제를 찾아 수정안을 낸다

이미지 첨부는 Gemini 무료 등급에서도 쓸 수 있다고 공식 문서가 명시한다.

**한계가 분명하다. 입력이 이미지뿐이다.** Auto Layout 규칙, Variant 구조, 변수로 정의된 토큰 이름은 픽셀에 남지 않으므로 전달되지 않는다. 간격과 색은 눈으로 맞추지만 **디자인 시스템 이름은 복원할 수 없다.** 절대 좌표로 찍은 레이아웃이 나올 위험이 구조 기반 경로보다 크다.

**그래서 이 경로를 쓸 때는 토큰 치환 작업(6.4 예제 4)이 반드시 따라온다.**

Android Studio에서 Figma MCP를 붙일 수도 있다. 다만 Figma 공식 MCP 카탈로그에서 **Android Studio는 읽기 전용(Read-only)으로 표기되어 있다.** Claude Code는 읽기·쓰기다. 설정 경로는 `File > Settings > Tools > AI > MCP Servers`에서 **Enable MCP Servers**를 켜고 채팅에서 `/mcp`로 확인한다.

| 클라이언트 | 지원 파일 종류 | 서버 | 접근 |
|-----------|---------------|------|------|
| Claude Code | Design, Make, FigJam, Weave | 원격/로컬 | **읽기·쓰기** |
| Android Studio | Design, FigJam | 원격/로컬 | **읽기 전용** |
| Xcode(베타) | Design, Make, FigJam | 원격만 | 읽기·쓰기 |

**JetBrains IntelliJ IDEA는 카탈로그에 없다.** Android Studio만 있다.

> **데이터 처리 정책을 확인하지 못했다.** Gemini in Android Studio에서 이미지와 코드가 Google 서버로 전송되는지, 학습에 쓰이는지는 별도의 Data and Privacy 문서를 봐야 한다고만 안내된다. 조직의 보안 검토 항목이다.

### 7.4 에셋과 토큰 파이프라인 — REST API + 웹훅

**조건**: 화면 코드 생성은 포기하고 반복 노동만 걷어내려 한다. 보안 요건이 엄격하다.

**구축 비용**: 파이프라인 개발 1~2주 + 유지보수. 가장 안전하고 예측 가능하다.

**인증과 스코프**

베이스 URL은 `https://api.figma.com`이고 인증은 Personal Access Token 또는 OAuth2다. 정부 고객용으로 `https://api.figma-gov.com`이 별도로 있다.

Android 파이프라인에 쓸 만한 스코프다.

| 스코프 | 설명 | 비고 |
|--------|------|------|
| `file_content:read` | 파일 내용(노드, 에디터 타입) 읽기 | 파일·노드·이미지 렌더 엔드포인트의 기본 스코프 |
| `file_variables:read` / `:write` | 파일의 변수 읽기·쓰기 | **Enterprise 전용** |
| `library_content:read` | 게시된 컴포넌트·스타일 읽기 | |
| `file_dev_resources:read` / `:write` | Dev 리소스 | |
| `webhooks:read` / `:write` | 웹훅 | 자동 동기화용 |

**`files:read`를 새 토큰에 쓰지 말 것.** 공식 문서에 "Overly permissive legacy scope"로 표기된 폐기 스코프다. 인터넷의 Figma API 예제 대부분이 이것을 쓴다. `projects:read`·`project_metadata:read`도 폐기됐고 `folders:read`·`folder_metadata:read`로 대체됐다.

**PAT로 자체 파이프라인을 돌리면 발급자 개인 계정에 묶인다.** 퇴사나 권한 변경 시 파이프라인이 죽는다. OAuth 앱이나 플랜 액세스 토큰을 검토하라.

**주요 엔드포인트**

- `GET /v1/files/:key` — 파일 전체 트리. 파라미터는 `version`, `ids`, `depth`, `geometry`, `plugin_data`, `branch_data`
- `GET /v1/files/:key/nodes` — 특정 노드만. `ids`가 필수
- `GET /v1/images/:key` — 서버 사이드 렌더. `ids`(필수), `scale`(0.01~4), `format`(`jpg`/`png`/`svg`/`pdf`)

**큰 화면을 다룰 때는 `/nodes`에 `depth`를 얹어 필요한 만큼만 받는다.** 파일 전체를 받으면 수십 MB가 나오는 경우가 흔하다.

렌더 배율과 Android 밀도 버킷의 대응은 1:1이다.

| Figma `scale` | 밀도 버킷 | 리소스 디렉터리 |
|---|---|---|
| 1x | mdpi(160dpi) | `drawable-mdpi` |
| 1.5x | hdpi | `drawable-hdpi` |
| 2x | xhdpi | `drawable-xhdpi` |
| 3x | xxhdpi | `drawable-xxhdpi` |
| 4x | xxxhdpi | `drawable-xxxhdpi` |

실무에서는 xhdpi·xxhdpi·xxxhdpi 세 개만 넣고 나머지는 시스템 축소에 맡기는 경우가 많다. PNG 대신 WebP를 쓰면 용량이 줄어든다. **Compose 프로젝트에서 래스터가 실제로 필요한 경우는 제한적이다.** 아이콘은 벡터로, 일러스트도 가능하면 벡터로, 사진성 이미지만 래스터로 가는 것이 정석이다.

**레이트 리밋 — Tier 1이 가장 빡빡하다** (Dev/Full 시트 기준 분당 요청 수)

| 티어 | 포함 엔드포인트 | Starter | Professional | Organization |
|------|----------------|---------|--------------|--------------|
| Tier 1 | GET file, GET file nodes, GET image | 10/분 | 15/분 | 20/분 |
| Tier 2 | 댓글, Dev 리소스, image fills, 폴더, **변수 조회**, 버전 이력, 웹훅 | 25/분 | 50/분 | 100/분 |
| Tier 3 | 활동 로그, 컴포넌트·스타일, 파일 메타데이터, 사용자, **POST 변수** | 50/분 | 100/분 | 150/분 |

View·Collab 시트는 Tier 1이 월 6회라 사실상 봉쇄되어 있다. Enterprise 수치는 이 조사에서 확인하지 못했다.

**Tier 1이 분당 20회면 화면 수백 개짜리 파일을 노드 단위로 순회하는 파이프라인은 백오프 설계가 필수다.**

**Variables REST API는 Enterprise 전용이다**

현재 문서 원문이다.

> To use this API, you must have a **Full seat in an Enterprise org**; guests cannot use the API.
>
> — <https://developers.figma.com/docs/rest-api/variables/> (확인일: 2026-08-20)

같은 페이지의 표는 조금 다르게 적는다.

| | GET | POST |
|---|---|---|
| Plan | Enterprise | Enterprise |
| Account type | Any organization member | Full seats, admins |
| File permissions | View access | Edit access |
| Token scopes | `file_variables:read` | `file_variables:write` |

**읽기 요건이 본문과 표에서 어긋난다.** 본문은 Full 시트를 요구하는데 표는 GET에 한해 "Any organization member"로 적는다. Figma 문서 내부의 불일치이므로 단정하지 말 것. 안전한 판단은 이렇다 — **Enterprise 플랜이 필수인 것은 확정이고, 읽기가 조직 구성원이면 되는지는 도입 전에 우리 계정으로 직접 확인하라.**

**Enterprise가 아니면 "완전 자동 + 전체 덤프"는 성립하지 않는다.** MCP `get_variable_defs`는 "선택한 노드에 실제로 쓰인 변수"만 주므로 디자인 시스템 전체를 한 번에 받는 용도가 아니다. 7.2의 플러그인 경로가 남는다.

**타이포그래피는 사정이 다르다.** Text Style은 Variables가 아니라 Styles다. `GET /v1/files/:key` 응답의 `styles` 맵에 담기고 `library_content:read` 계열 스코프를 쓴다. **Enterprise 제약이 없다.** 즉 Enterprise가 아닌 팀도 타이포그래피 스타일은 REST로 꺼낼 수 있고 색상 변수만 막힌다.

**웹훅 파이프라인**

재료는 갖춰져 있다. `webhooks:read`/`webhooks:write` 스코프가 있고, `GET /v1/images`로 서버 사이드 렌더가 되고, Tier 2 레이트 리밋이 에셋 동기화에 충분하다. 파일 변경 → 웹훅 → CI가 노드 목록 조회 → SVG 렌더 → Vector Drawable 변환 → PR 생성 흐름을 짤 수 있다.

**다만 "어떤 노드를 에셋으로 볼 것인가"를 기계가 알 수 없다.** Figma의 export settings가 붙은 노드만 대상으로 삼는 규약을 팀이 먼저 정해야 한다.

> **웹훅 이벤트 종류와 페이로드 스키마를 확인하지 못했다.** 파이프라인을 설계하기 전에 공식 문서에서 이 부분을 따로 확인해야 한다.

### 7.5 Dev Mode codegen 플러그인을 직접 만든다

**조건**: Dev Mode Inspect 패널에서 팀 규약에 맞는 Compose 스니펫을 보고 싶다.

**구축 비용**: 플러그인 개발 며칠. 조직 전용 게시는 Organization 이상 플랜이 필요하다.

`figma.codegen.on('generate')`로 콜백을 등록하면 사용자가 레이어를 고를 때마다 호출되고, Inspect 패널의 섹션을 나타내는 JSON 배열을 돌려주면 된다. 매니페스트에 `editorType: ["dev"]`, `capabilities`에 `codegen`과 `vscode`, `codegenLanguages`에 지원 언어를 적는다.

```json
"codegenLanguages": [
  {"label": "Compose", "value": "compose"}
]
```

`codegenLanguages`는 임의의 `{label, value}` 쌍이므로 Compose를 선언할 수 있다.

**콜백에 타임아웃이 걸린다.** Plugin API 문서는 3초, codegen 플러그인 문서는 15초로 적는다. 어느 쪽이든 **무거운 변환 로직이나 원격 호출을 그 안에 넣을 수 없다.** 이 경로는 화면 전체 구현이 아니라 스니펫 제공에 맞는 크기다.

> **codegen 플러그인의 출력이 MCP 응답에 반영되는지 확인하지 못했다.** 반영되지 않는 것으로 보이나 공식 확인에 실패했다. 반영되지 않는다면 이 경로는 사람이 Figma에서 보는 용도에 한정된다.

### 7.6 검토 대상에서 빼는 것들

**상용 변환 서비스 네 곳(Builder.io, Codia AI, Anima, Locofy.ai)과 FigmaForge는 신규 도입 대상이 아니다.** Anima와 Locofy.ai는 Compose를 아예 지원하지 않고, 나머지 셋은 Compose 출력이 벤더 주장뿐이며 출력 샘플을 확인하지 못했다. **다섯 곳 모두 디자인 파일을 외부 서버로 보낸다.**

**Figma 커뮤니티 플러그인과 오픈소스 셋(Figma to Compose, FigmaToCompose, Figma2Android)도 마찬가지다.** 저장소가 2022년에 멈췄거나, 라이선스가 없거나, 유지보수 상태를 확인할 수 없다.

**검색으로 만나기 쉬운 단종 도구 둘**: Google의 Relay for Figma는 2025년 상반기에 사실상 중단된 것으로 알려져 있고(3자 자료 기준, 공식 공지 미확인), DhiWise는 Rocket.new로 방향을 바꿨으며 애초에 Compose를 출력하지 않았다.

**항목별 판정 근거·가격·유지보수 상태는 부록 A-6~A-8에 있다.** 3.4의 비교표에서도 열세 개 도구의 판정을 한눈에 볼 수 있다.

### 7.7 공식 경로도 2년쯤 지나면 끊긴다 — 도입 판단에 넣을 사실

| 경로 | 시작 | 끝 | 수명 |
|------|------|-----|------|
| Google Relay for Figma | 2022년 공개(알파) | 2025년 상반기 중단(공식 공지 미확인) | 약 2년 반 |
| Code Connect Compose 파서 | 2024-06-19 (v1.0.0) | 2026-08-17 유지보수 중단 | 약 26개월 |

**약 16개월 사이에 Figma→Compose 공식 경로 두 개가 연달아 끊겼다.**

Code Connect Compose 파서는 살아 있는 동안에도 흔들렸다. CHANGELOG에서 Compose 관련 항목만 뽑으면 이렇다.

- 2025-12-10(v1.3.12): Windows에서 Compose 파싱 실패 수정
- 2026-05-28(v1.4.7): **Kotlin 2.3 이상에서 Gradle 플러그인이 크래시하던 문제**, **멀티모듈 프로젝트에서 두 개 이상 서브프로젝트에 적용하면 실패하던 문제**, configuration cache 직렬화 오류 수정
- 2026-07-06(v1.4.9): 경로에 공백이 들어가면 Compose 파서 호출이 실패하던 문제 수정

**멀티모듈 Gradle과 configuration cache는 규모 있는 안드로이드 앱의 기본 구성이다.** 규모 있는 멀티모듈 프로젝트 기준으로 보면, 이 조합이 제대로 돌기 시작한 것이 2026년 5월 말이고 파서 유지보수 중단이 그로부터 두 달 반 뒤다. (단일 모듈이나 Kotlin 2.2 이하 프로젝트는 이 문제의 영향을 받지 않았다.)

버전을 올리지 않아도 깨지는 일이 있었다. 2026-02-07에 Code Connect의 variant 매칭이 서버 쪽에서 회귀해 멀쩡히 돌던 설정이 멈췄고 2026-02-13에 복구됐다. 약 6일이다.

**여기서 끌어낼 실무 판단 네 가지**

1. **도구를 절차의 중심에 두지 않는다.** 도구가 사라져도 남는 것에 먼저 투자한다 — 정돈된 Figma 파일, 의미 기반 Variables, Compose로 이식된 디자인 시스템 컴포넌트, 리뷰 기준. 이것들은 어느 도구를 쓰든 값이 유지된다
2. **도구에 종속되는 산출물의 양을 의식한다.** 컴포넌트 200개에 Code Connect 정의를 붙였다면 그 정의는 Figma의 결정에 묶인 자산이다. 붙이기 전에 "이 도구가 2년 뒤 없어져도 감당할 수 있는 양인가"를 따진다
3. **버전을 고정하고 CHANGELOG를 주기적으로 본다.** 이번 건도 약 3주 전에 예고가 있었다
4. **팀 문서에 도구 확인일을 적는다.** 이 분야에서 "현재 이렇다"는 서술은 반년이면 틀린다

**반복되는 실패 원인도 정리해 둔다.**

- **디자이너에게 추가 작업을 요구하는 구조는 오래가지 못한다.** Relay는 주석 작업이 전제였다. Code Connect도 매핑을 사람이 계속 관리해야 한다
- **프레임워크별 전용 경로는 유지 비용에 밀린다.** Figma MCP가 React+Tailwind 한 가지만 내주는 것도, Code Connect가 TypeScript 템플릿으로 수렴하는 것도 같은 방향이다
- **웹이 아닌 것은 전부 뒤로 밀린다.** Figma 공식 스킬에 SwiftUI는 있고 Compose는 없다. 다만 템플릿 API의 헬퍼 수를 보면 Swift도 Kotlin과 똑같이 `renderChildren` 하나뿐이다. Android만 밀리는 것이 아니다
- **"곧 지원되겠지"를 도입 계획의 전제로 두면 안 된다.** 현재 상태를 전제로 절차를 짜야 한다

---

## 8. Figma → Compose 대응 레퍼런스

**이 절은 처음부터 읽는 절이 아니라 필요할 때 찾는 절이다.** 표를 앞에 두고 설명을 뒤에 붙였다.

**기준 버전은 5.1에 있다.** Compose UI·foundation 1.12.0, material3 1.4.0이다. API 시그니처는 Google Maven에 배포된 AAR을 `javap`로 확인했다(확인일 2026-08-20).

> **코드 예제를 컴파일하지 않았다.** Android SDK와 Gradle이 없는 환경에서 작성했다. 함수·파라미터 이름과 타입은 배포 아티팩트에서 확인한 것이므로 시그니처 오류는 없다고 보아도 되지만, **import 누락이나 스코프 오류가 남아 있을 수 있다.**

### 8.1 레이아웃

| Figma | Compose | 주의할 점 |
|---|---|---|
| Auto layout flow: Vertical | `Column` | |
| Auto layout flow: Horizontal | `Row` | |
| Auto layout flow: Grid | `Grid`(실험) 또는 `LazyVerticalGrid` | 8.1.4 |
| Auto layout 아님 | `Box` | 8.1.6 |
| Wrap 켜짐 | `FlowRow` | 8.1.3 |
| Gap: 숫자 | `Arrangement.spacedBy(n.dp)` | |
| Gap: Auto | `Arrangement.SpaceBetween` | **컨테이너에 `fillMaxWidth()`가 함께 있어야 동작한다** |
| Gap + 정렬 동시 지정 | `Arrangement.spacedBy(n.dp, Alignment.CenterHorizontally)` | |
| Padding | `Modifier.padding(...)` | 체인 순서가 중요하다. 8.1.7 |
| Clip content | `Modifier.clip(shape)` | **Compose는 기본이 클립하지 않는다.** 8.1.9 |
| 스크롤 프레임 | `verticalScroll` 또는 `LazyColumn` | 판단은 사람이 한다. 8.1.8 |

#### 8.1.1 Auto Layout 정렬 — 하나가 둘로 쪼개진다

**Figma의 정렬은 3×3 격자 버튼 하나로 주축과 교차축을 동시에 지정한다. Compose는 둘을 나눠서 받는다.** 하나만 옮기면 화면이 어긋난다.

```kotlin
// androidx.compose.foundation.layout
@Composable
fun Column(
    modifier: Modifier = Modifier,
    verticalArrangement: Arrangement.Vertical = Arrangement.Top,      // 주축
    horizontalAlignment: Alignment.Horizontal = Alignment.Start,      // 교차축
    content: @Composable ColumnScope.() -> Unit
)

@Composable
fun Row(
    modifier: Modifier = Modifier,
    horizontalArrangement: Arrangement.Horizontal = Arrangement.Start, // 주축
    verticalAlignment: Alignment.Vertical = Alignment.Top,             // 교차축
    content: @Composable RowScope.() -> Unit
)
```

`Row`에서 "가운데 정렬"을 옮길 때는 주축(가로) `horizontalArrangement = Arrangement.Center`와 교차축(세로) `verticalAlignment = Alignment.CenterVertically`를 **둘 다** 지정한다.

```kotlin
// 위치: core/designsystem/.../component/TagRow.kt
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

// Figma: Horizontal auto layout, gap 8, padding 16, 정렬 = 왼쪽 가운데
@Composable
fun TagRow(label: String, modifier: Modifier = Modifier) {
    Row(
        modifier = modifier.padding(16.dp),
        horizontalArrangement = Arrangement.spacedBy(8.dp),
        verticalAlignment = Alignment.CenterVertically
    ) {
        Text(text = label, style = MaterialTheme.typography.labelLarge)
    }
}
```

`Arrangement`에 있는 값은 `Start`, `End`, `Top`, `Bottom`, `Center`, `SpaceBetween`, `SpaceAround`, `SpaceEvenly`, `spacedBy(Dp)`, `spacedBy(Dp, Alignment)`, `aligned(Alignment)`다. `Arrangement.Absolute` 아래에는 `Left`, `Right`, `Center`, `SpaceBetween`, `SpaceAround`, `SpaceEvenly`가 따로 있고 **이쪽은 RTL에서도 뒤집히지 않는다.**

Figma의 "Text baseline alignment" 토글은 `verticalAlignment`로 대응되지 않는다. `Modifier.alignByBaseline()`(RowScope)이나 `Modifier.paddingFrom(FirstBaseline, ...)`을 쓴다.

#### 8.1.2 Gap Auto → SpaceBetween이 동작하지 않는 조건

Figma에서 gap을 Auto로 두면 컨테이너가 자식들을 양 끝으로 밀어낸다. **Compose의 `Arrangement.SpaceBetween`은 부모가 준 제약 안에서 남는 공간을 나눌 뿐이다.** `Row`가 자식 크기만큼만 차지하면(Compose 기본값) 남는 공간이 0이라 `Start`와 같아진다.

```kotlin
// Figma: Horizontal auto layout, gap = Auto, width = Fill container
Row(
    modifier = Modifier.fillMaxWidth(),          // 이 줄이 없으면 SpaceBetween이 동작하지 않는다
    horizontalArrangement = Arrangement.SpaceBetween,
    verticalAlignment = Alignment.CenterVertically
) {
    Text("제목")
    Text("더 보기")
}
```

> Figma는 음수 gap을 허용해 자식을 겹치게 만들 수 있다. `Arrangement.spacedBy()`도 음수 `Dp`를 받는다. **겹쳤을 때 어느 쪽이 위로 그려지는지는 확인하지 못했다.** Figma canvas stacking 설정과 Compose 자식 순서의 관계를 실제로 렌더링해 대조하지 않았다.

#### 8.1.3 Wrap → FlowRow

`FlowRow`와 `FlowColumn`은 1.12.0에서 안정 API다. **`overflow` 파라미터가 붙은 오버로드는 실험이면서 동시에 사용 중단(deprecated)이다.** `ContextualFlowRow`를 소개하는 자료를 따라가면 사용 중단된 API를 쓰게 된다.

```kotlin
// 안정 — 이쪽을 쓴다
@Composable
fun FlowRow(
    modifier: Modifier = Modifier,
    horizontalArrangement: Arrangement.Horizontal = Arrangement.Start,
    verticalArrangement: Arrangement.Vertical = Arrangement.Top,
    itemVerticalAlignment: Alignment.Vertical = Alignment.Top,
    maxItemsInEachRow: Int = Int.MAX_VALUE,
    maxLines: Int = Int.MAX_VALUE,
    content: @Composable FlowRowScope.() -> Unit
)
```

`FlowColumn`은 파라미터 이름만 `itemHorizontalAlignment`, `maxItemsInEachColumn`으로 바뀐다.

**주의할 차이**: `FlowRow`의 `Modifier.weight`는 **그 줄에 들어간 항목들 사이에서만** 계산된다. `Row`처럼 컨테이너 전체 기준이 아니다. 반면 `Modifier.fillMaxWidth(fraction)`은 컨테이너 전체 너비 기준이다. 둘을 섞어 쓰면 줄마다 폭이 달라진다.

**Figma에서 wrap 프레임의 줄 간격(vertical gap)이 `verticalArrangement`에 해당한다.** 자동 변환이 이것을 놓치는 경우가 있다.

```kotlin
// 위치: feature/search/.../ui/FilterChips.kt
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.FlowRow
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.material3.AssistChip
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

// Figma: Horizontal auto layout + Wrap, gap 8 / 줄 간격 8
@Composable
fun FilterChips(labels: List<String>, onSelect: (String) -> Unit, modifier: Modifier = Modifier) {
    FlowRow(
        modifier = modifier.fillMaxWidth(),
        horizontalArrangement = Arrangement.spacedBy(8.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp),
        itemVerticalAlignment = Alignment.CenterVertically
    ) {
        labels.forEach { label ->
            AssistChip(onClick = { onSelect(label) }, label = { Text(label) })
        }
    }
}
```

**항목이 아주 많으면 `FlowRow`는 전부 컴포즈한다.** Lazy 처리가 필요하면 `LazyVerticalGrid`나 목록 재설계로 넘어간다.

#### 8.1.4 Grid auto layout

Figma가 grid flow를 지원하면서 Compose에도 `Grid`가 생겼다. **1.12.0에서는 `@ExperimentalGridApi`다.**

```kotlin
@ExperimentalGridApi
@Composable
inline fun Grid(
    config: GridConfigurationScope.() -> Unit,
    modifier: Modifier = Modifier,
    content: GridScope.() -> Unit
)
```

트랙 크기는 `GridTrackSize`의 `Fixed(Dp)`, `Percentage(Float)`, `Flex(Fr)`, `MinMax(Dp, Fr)`, `Auto`, `MinContent`, `MaxContent`로 지정한다. 항목 배치는 `Modifier.gridItem(row, column, rowSpan, columnSpan, alignment)`이며, 영역 이름을 쓰는 오버로드도 있다(2026년 8월 릴리스에서 추가).

**판단 기준**: 칸 수가 고정이고 화면에 다 들어오면 `Grid`, 데이터 개수만큼 늘어나고 스크롤이 필요하면 `LazyVerticalGrid`. **실험 API를 쓰지 않겠다면** `Column` + `Row` 조합이나 `FlowRow(maxItemsInEachRow = n)`로 대신한다.

Figma REST 응답에서 `gridColumnsSizing`은 CSS `grid-template-columns` 문자열(`"1fr 1fr auto"` 같은)로 온다. Compose에 대응 개념이 없어 `GridCells`로 옮기려면 문자열 파싱이 필요하다.

> Figma grid auto layout이 노출하는 트랙 크기 옵션의 정확한 목록과 `GridTrackSize`의 대응 관계는 확정하지 못했다.

#### 8.1.5 FlexBox — 아직 쓰지 않는다

`FlexBox`는 `Row`·`Column`·`FlowRow`·`FlowColumn`을 아우르는 새 레이아웃이고, Figma auto layout이 CSS Flexbox 모델을 따르므로 대응이 깔끔하다. **다만 안정판인 1.12.0에서는 `@ExperimentalFlexBoxApi`다.**

foundation 1.13.0-alpha01(2026-08-12) 릴리스 노트에는 "promoted to stable"로 적혀 있는데 1.12.0 아티팩트에는 실험 표시가 남아 있다. **두 사실 모두 맞다** — 승격은 alpha 브랜치에서 일어났고 안정 BOM에는 아직 반영되지 않았다. 릴리스 노트만 읽고 "안정 API"라고 쓰면 틀린다.

**권고**: 안정판만 쓰는 팀이라면 `Row`/`Column`/`FlowRow`를 쓰고, 1.13.0 안정판이 나온 뒤 다시 본다.

#### 8.1.6 절대 배치 — 옮길 수는 있으나 권장하지 않는다

| Figma | 옮기는 방법 | 권장 여부 |
|---|---|---|
| Ignore auto layout, 부모 모서리에 붙임 | `Box` + `Modifier.align(Alignment.TopEnd)` | 권장 |
| Ignore auto layout, 임의 좌표 | `Box` + `Modifier.align(...)` + `Modifier.offset(x, y)` | 조건부 |
| auto layout 미사용 프레임 전체 | 좌표를 그대로 `offset`으로 옮김 | **권장하지 않음** |

권장하지 않는 이유가 셋이다. 글꼴 크기가 커지거나 번역 문자열이 길어지면 좌표가 그대로여서 겹친다. 화면 폭이 달라지면 대응할 방법이 없다. `offset`은 레이아웃 크기를 바꾸지 않으므로 **부모가 자식의 실제 위치를 모른다** — 부모의 크기 계산과 클릭 영역이 어긋난다.

좌표를 유지해야 하는 진짜 사례는 배지나 아바타 위 상태 점처럼 **작고 고정된 장식 요소**다.

```kotlin
// Figma: 아바타 오른쪽 위에 붙은 배지 (Ignore auto layout)
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.offset
import androidx.compose.foundation.layout.size
import androidx.compose.material3.Badge
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

@Composable
fun AvatarWithBadge(modifier: Modifier = Modifier) {
    Box(modifier = modifier.size(40.dp)) {
        Avatar(modifier = Modifier.size(40.dp))
        Badge(
            modifier = Modifier
                .align(Alignment.TopEnd)
                .offset(x = 4.dp, y = (-4).dp)
        )
    }
}
```

`Modifier.offset`은 RTL에서 x가 뒤집힌다. 뒤집히면 안 되면 `Modifier.absoluteOffset`을 쓴다.

Figma의 canvas stacking 설정("First on top" / "Last on top")은 `Box` 자식의 나열 순서로만 표현된다. Figma 기본값인 "Last on top"이 Compose 기본과 같으므로 대부분 문제가 없지만, "First on top"으로 바꾼 프레임은 순서를 뒤집어 옮겨야 한다.

#### 8.1.7 패딩과 Modifier 체인 순서

Figma의 padding은 컨테이너 안쪽 여백 하나뿐이다. Compose에서는 **체인에서 `padding`을 어디에 두느냐에 따라 배경색 범위와 클릭 영역이 달라진다.**

```kotlin
// 패딩까지 클릭된다 — Figma에서 프레임 전체가 버튼인 경우와 같다
Column(Modifier.clickable(onClick = onClick).padding(16.dp)) { /* ... */ }

// 패딩은 클릭되지 않는다
Column(Modifier.padding(16.dp).clickable(onClick = onClick)) { /* ... */ }
```

배경도 같다. `background(...).padding(16.dp)`는 배경이 패딩 바깥까지 칠해지고, `padding(16.dp).background(...)`는 패딩 안쪽만 칠해진다. **Figma의 프레임은 fill이 프레임 전체에 칠해지므로 `background`를 먼저, `padding`을 나중에 놓는 쪽이 Figma와 같다.**

권장 순서다.

```kotlin
Modifier
    .fillMaxWidth()          // 1. 크기
    .clip(shape)             // 2. 클립
    .background(color)       // 3. 배경
    .clickable { }           // 4. 상호작용 (클립·배경 뒤여야 리플이 모서리를 따른다)
    .padding(16.dp)          // 5. 안쪽 여백
```

**스크롤 컨테이너에서는 `Modifier.padding`이 아니라 `contentPadding`을 쓴다.** `LazyColumn`에 `Modifier.padding`을 주면 스크롤할 때 콘텐츠가 여백 경계에서 잘린다.

```kotlin
LazyColumn(
    contentPadding = PaddingValues(horizontal = 16.dp, vertical = 8.dp),
    verticalArrangement = Arrangement.spacedBy(8.dp)
) { /* ... */ }
```

`Modifier.padding(start =, end =)`은 RTL에서 좌우가 뒤집힌다. 뒤집히면 안 되면 `Modifier.absolutePadding(left =, right =)`을 쓴다. **Figma에는 이 구분이 없다.**

#### 8.1.8 스크롤 — Figma는 둘을 구분하지 않는다

| 상황 | 선택 |
|---|---|
| 설정 화면, 상세 화면처럼 항목이 코드에 고정 | `Column(Modifier.verticalScroll(rememberScrollState()))` |
| 목록이 서버 데이터에서 오고 개수를 모름 | `LazyColumn` |
| 헤더 + 목록 + 푸터 | `LazyColumn` 하나에 `item {}`과 `items()`를 섞음 |

**Figma 파일만 봐서는 목록이 고정 개수인지 데이터에 따라 늘어나는지 알 수 없다. 이 판단은 사람이 해야 하며 자동 변환이 채워 줄 수 없다.**

같은 방향의 스크롤을 중첩하면 `IllegalStateException`이 난다. Figma에서 스크롤 프레임 안에 스크롤 프레임이 들어 있으면 그 구조는 그대로 옮길 수 없다.

`LazyColumn`에는 `key`와 `contentType`을 붙인다. `key`의 타입은 `Bundle`이 담을 수 있는 것(원시 타입, enum, Parcelable)이어야 한다.

```kotlin
LazyColumn(
    contentPadding = PaddingValues(16.dp),
    verticalArrangement = Arrangement.spacedBy(12.dp)
) {
    items(items = messages, key = { it.id }, contentType = { it.type }) { message ->
        MessageRow(message)
    }
}
```

#### 8.1.9 Clip content

**Compose의 `Row`, `Column`, `Box`는 자식을 클립하지 않는다.** Figma 프레임에 corner radius를 주면 자식도 잘리므로 이 차이가 그대로 화면 차이로 나타난다.

```kotlin
Box(
    Modifier
        .clip(RoundedCornerShape(12.dp))   // 자식까지 잘린다
        .background(MaterialTheme.colorScheme.surfaceContainer)
) {
    Image(/* 모서리를 넘어가는 이미지 */)
}
```

`Modifier.background(color, shape)`처럼 `shape`만 주면 **배경만 둥글어지고 자식 이미지는 네모 그대로 삐져나온다.**

### 8.2 크기와 제약

| Figma | Compose | 조건 |
|---|---|---|
| Fixed width 200 | `Modifier.width(200.dp)` | |
| Fixed 200×48 | `Modifier.size(width = 200.dp, height = 48.dp)` | |
| Hug contents | 아무것도 쓰지 않음 | Compose 기본이 wrap이다 |
| **Fill container (주축)** | **`Modifier.weight(1f)`** | `RowScope`/`ColumnScope` 안에서만 |
| **Fill container (교차축)** | **`Modifier.fillMaxWidth()` / `fillMaxHeight()`** | |
| Min width 120 | `Modifier.widthIn(min = 120.dp)` | |
| Max width 320 | `Modifier.widthIn(max = 320.dp)` | |
| Min·Max 동시 | `Modifier.sizeIn(minWidth = , maxWidth = , ...)` | |
| 비율 잠금 | `Modifier.aspectRatio(16f / 9f)` | |

**`weight(1f)`와 `fillMaxWidth()`를 구분하지 못하는 것이 자동 변환에서 가장 흔한 오류다.** 네 경우를 다 적으면 이렇다.

| 부모 | Figma에서 Fill인 방향 | Compose |
|---|---|---|
| `Row` | 가로(주축) | `Modifier.weight(1f)` |
| `Row` | 세로(교차축) | `Modifier.fillMaxHeight()` |
| `Column` | 세로(주축) | `Modifier.weight(1f)` |
| `Column` | 가로(교차축) | `Modifier.fillMaxWidth()` |

**주축이면 `weight`, 교차축이면 `fillMax*`라고 외우면 된다.**

```kotlin
Row(modifier = Modifier.fillMaxWidth()) {
    Text(
        text = title,
        modifier = Modifier.weight(1f)      // Figma: width = Fill container (주축)
    )
    Icon(
        imageVector = Icons.Filled.ChevronRight,
        contentDescription = null,
        modifier = Modifier.fillMaxHeight() // Figma: height = Fill container (교차축)
    )
}
```

`weight`를 `Row`/`Column`의 직접 자식이 아닌 곳에 넘기면 아무 일도 일어나지 않는다. 스코프 한정 modifier를 변수로 빼서 재사용할 때 이 실수가 난다.

`Modifier.wrapContentSize()`는 Figma의 Hug와 이름이 비슷하지만 하는 일이 다르다. **부모가 준 제약이 자식보다 클 때 자식을 그 안에서 정렬하는 용도다.** Hug를 옮기려고 붙일 필요가 없다.

`Modifier.aspectRatio`의 두 번째 파라미터 `matchHeightConstraintsFirst`는 기본 `false`다. 이때는 너비 제약을 먼저 만족시킨 뒤 높이를 계산한다. 높이가 정해진 컨테이너 안에서 폭을 맞추려면 `true`로 준다.

**Figma Constraints — ConstraintLayout을 쓰지 않는다.**

Google 공식 문서의 문장이다. "In the View system, `ConstraintLayout` was the recommended way to create large and complex layouts… However, this is not a concern in Compose, which is able to efficiently handle deep layout hierarchies, so ConstraintLayout is not as beneficial." 이어서 "It is recommended to use other layouts to achieve the same concepts"라고 적는다.

**Figma 쪽 사실도 함께 봐야 한다.** Figma 문서는 "It's not possible to apply constraints to layers outside of a frame, or layers in an auto layout frame"이라고 밝힌다. **즉 auto layout을 제대로 쓴 파일이면 constraints는 존재하지 않는다.**

auto layout이 아닌 프레임에서 constraints를 만났을 때의 대응이다.

| Figma constraint | Compose 대응 |
|---|---|
| Left / Top | `Box` + `Modifier.align(Alignment.TopStart)` |
| Right / Bottom | `Box` + `Modifier.align(Alignment.BottomEnd)` |
| Left and right | `Modifier.fillMaxWidth()` + 좌우 `padding` |
| Top and bottom | `Modifier.fillMaxHeight()` + 상하 `padding` |
| Center | `Box` + `Modifier.align(Alignment.Center)` |
| **Scale** | **직접 대응 없음.** `BoxWithConstraints` 안에서 `maxWidth * 0.3f` 같은 계산을 직접 한다 |

`ConstraintLayout`이 필요한 나머지 경우에도 대안이 있다. guideline은 `Spacer`, barrier는 intrinsic measurement, chain은 `Row`/`Column` + `Arrangement`다. 정말 써야 한다면 아티팩트는 `androidx.constraintlayout:constraintlayout-compose:1.1.2`이고 **BOM 밖이라 버전을 직접 적어야 한다.**

### 8.3 스타일

#### 8.3.1 Fill 단색

```kotlin
// 자동 생성이 내놓는 형태 — 그대로 머지하면 안 된다
Box(Modifier.background(Color(0xFF1A73E8)))

// 바꿔야 하는 형태
Box(Modifier.background(MaterialTheme.colorScheme.primary))
```

`Surface`를 쓰면 색과 함께 elevation, shape, `contentColor`가 묶여 따라온다. **`contentColor`는 자식 `Text`·`Icon`의 기본 색을 결정한다.** Figma에서 "파란 배경 위 흰 글씨"를 옮길 때 `Surface(color = primary)`만 쓰면 글자색이 자동으로 `onPrimary`가 된다. hex 두 개를 각각 박는 것보다 이 자동 연결을 살리는 편이 낫다.

**Figma REST 응답의 색 값은 0~1 실수다.** `RGBA = { r, g, b, a }`이고 네 값 모두 0~255가 아니라 0~1이다. Compose `Color()`로 옮길 때 가장 흔한 실수 지점이다.

**`fills`는 배열이다.** Figma는 한 노드에 채움을 여러 겹 쌓을 수 있고 Compose `background`는 하나다. 배열 길이가 2 이상이면 `Box`로 겹치거나 첫 항목만 쓰는 결정이 필요하다.

#### 8.3.2 Fill 그라디언트

```kotlin
// androidx.compose.ui.graphics.Brush
fun linearGradient(colors: List<Color>, start: Offset = Offset.Zero,
                   end: Offset = Offset.Infinite, tileMode: TileMode = TileMode.Clamp): Brush
fun linearGradient(vararg colorStops: Pair<Float, Color>, start: Offset = Offset.Zero,
                   end: Offset = Offset.Infinite, tileMode: TileMode = TileMode.Clamp): Brush
fun radialGradient(colors: List<Color>, center: Offset, radius: Float, tileMode: TileMode): Brush
fun sweepGradient(colors: List<Color>, center: Offset): Brush
```

**`Brush.linearGradient`는 시작·끝을 픽셀 좌표(`Offset`)로 받는데 Figma는 0~1 정규화 좌표를 쓴다.** 이 변환을 자동 변환 도구가 자주 틀린다.

위에서 아래로 흐르는 세로 그라디언트는 `Brush.verticalGradient`, 가로는 `Brush.horizontalGradient`가 따로 있다. Figma의 임의 각도를 그대로 옮기려면 컨테이너 크기를 알아야 하므로 `Modifier.drawBehind`나 `BoxWithConstraints` 안에서 계산한다.

```kotlin
import androidx.compose.foundation.background
import androidx.compose.ui.graphics.Brush

// Figma: 위에서 아래로 흐르는 2스톱 그라디언트
Box(
    Modifier
        .fillMaxWidth()
        .height(120.dp)
        .background(
            Brush.verticalGradient(
                colorStops = arrayOf(
                    0f to MaterialTheme.colorScheme.surface,
                    1f to MaterialTheme.colorScheme.surfaceContainerHighest
                )
            )
        )
)
```

Figma의 그라디언트 종류는 `GRADIENT_LINEAR`, `GRADIENT_RADIAL`, `GRADIENT_ANGULAR`, `GRADIENT_DIAMOND` 넷이다. **`GRADIENT_ANGULAR`는 `Brush.sweepGradient`에 대응하지만 시작 각도 지정이 없고, `GRADIENT_DIAMOND`는 Compose에 대응이 없다.**

#### 8.3.3 Stroke — 정렬 방식이 어긋난다

| Figma stroke align | Compose | 결과 |
|---|---|---|
| **Inside** | `Modifier.border(w, color, shape)` | **일치** |
| Center | 직접 대응 없음 | 선이 안쪽으로 w/2만큼 밀린다 |
| Outside | 직접 대응 없음 | 선이 안쪽으로 w만큼 밀린다 |

**Figma 기본값이 `INSIDE`이고 Compose `Modifier.border`도 안쪽에 그리므로, 세 값 중 `INSIDE`만 무보정으로 일치한다.**

`strokeAlign: 'OUTSIDE'`면 Figma 쪽 노드의 시각적 크기가 `strokeWeight`만큼 사방으로 커진다. 같은 그림을 얻으려면 바깥 여백을 따로 준다.

```kotlin
// Figma: Outside stroke 2 — 바깥으로 2dp 키운 뒤 그린다
Box(
    Modifier
        .padding(2.dp)
        .border(2.dp, MaterialTheme.colorScheme.outline, RoundedCornerShape(12.dp))
)
```

**`strokeAlign`이 `INSIDE`가 아니면 픽셀 대조가 반드시 어긋난다.** 변환 도구의 버그가 아니라 두 시스템의 표현력 차이다. 크기 대조 검증을 할 때 어느 값을 봤는지도 결과를 바꾼다 — `absoluteBoundingBox`는 테두리를 포함하지 않고 `absoluteRenderBounds`는 포함한다.

Figma의 "Inside stroke: included / excluded from layout" 설정도 봐야 한다. included면 stroke 두께가 프레임 크기에 포함되고, **Compose의 `border`는 레이아웃 크기를 바꾸지 않으므로 excluded 쪽에 해당한다.** included로 그린 디자인을 옮기면 전체가 stroke 두께만큼 작아진다.

**대시 stroke는 `Modifier.border`로 표현할 수 없다.** `drawBehind` + `PathEffect.dashPathEffect`로 직접 그려야 한다.

#### 8.3.4 모서리 반경

```kotlin
import androidx.compose.foundation.shape.AbsoluteRoundedCornerShape
import androidx.compose.foundation.shape.RoundedCornerShape

// Figma: 왼쪽 위 16, 오른쪽 위 16, 아래 0
RoundedCornerShape(topStart = 16.dp, topEnd = 16.dp, bottomEnd = 0.dp, bottomStart = 0.dp)

// RTL에서도 좌우가 뒤집히면 안 되는 경우
AbsoluteRoundedCornerShape(topLeft = 16.dp, topRight = 16.dp)
```

Figma REST 응답에서 모서리가 제각각이면 `cornerRadius`가 아니라 `rectangleCornerRadii`(길이 4 배열, **좌상단부터 시계 방향**)를 봐야 한다. 순서가 `RoundedCornerShape(topStart, topEnd, bottomEnd, bottomStart)`와 같으므로 그대로 대응된다.

`shape`를 적용하는 자리가 셋이라 헷갈린다.

| 쓰는 곳 | 효과 |
|---|---|
| `Modifier.clip(shape)` | 자식까지 잘린다 |
| `Modifier.background(color, shape)` | 배경만 둥글다. 자식은 안 잘린다 |
| `Surface(shape = ...)` / `Card(shape = ...)` | 배경·그림자·클립이 함께 적용된다 |

값을 직접 쓰는 대신 `MaterialTheme.shapes`를 거친다. material3 1.4.0의 `Shapes`에는 역할이 여덟 개다 — `extraSmall`, `small`, `medium`, `large`, `largeIncreased`, `extraLarge`, `extraLargeIncreased`, `extraExtraLarge`. 뒤의 세 개는 Material 3 Expressive에서 늘어난 것이며 **1.4.0 안정판에 실험 표시 없이 들어 있다.**

**Figma의 corner smoothing(iOS 스퀘어클, `cornerSmoothing` 0~1)에 대응하는 Compose 표준 API가 없다.** 디자이너가 0.6을 썼다면 커스텀 `Shape`를 직접 구현하지 않는 한 시각 차이가 남는다.

#### 8.3.5 그림자 — `Modifier.shadow`가 아니라 `Modifier.dropShadow`다

**`Modifier.shadow(elevation)`은 Material의 조명 모델이라 Figma 값과 맞지 않는다.** 오래된 자료가 전부 이것을 쓰고 있으므로 특히 조심해야 한다.

`ui-android-1.12.0.aar`에서 확인한 시그니처다.

```kotlin
// androidx.compose.ui.draw
@Stable fun Modifier.dropShadow(shape: Shape, shadow: Shadow): Modifier
@Stable fun Modifier.dropShadow(shape: Shape, block: DropShadowScope.() -> Unit): Modifier
@Stable fun Modifier.innerShadow(shape: Shape, shadow: Shadow): Modifier
@Stable fun Modifier.innerShadow(shape: Shape, block: InnerShadowScope.() -> Unit): Modifier

// androidx.compose.ui.graphics.shadow
@Immutable class Shadow(
    radius: Dp,
    color: Color = Color.Black,
    spread: Dp = 0.dp,
    offset: DpOffset = DpOffset.Zero,
    alpha: Float = 1f,
    blendMode: BlendMode = BlendMode.SrcOver
)
// brush를 받는 오버로드도 있다: Shadow(radius, brush, spread, offset, alpha, blendMode)
```

**네 함수 모두 `@Stable`이고 실험 표시가 없다. Compose UI 1.12.0에 안정 API로 들어 있다.** (도입 버전은 확인하지 않았다. 낮은 BOM을 쓰는 프로젝트는 해당 버전 아티팩트로 직접 확인하라.)

**클래스 이름이 겹친다.** `androidx.compose.ui.graphics.shadow.Shadow`(그림자용, `radius`/`color`/`spread`/`offset`/`alpha`/`blendMode`)와 `androidx.compose.ui.graphics.Shadow`(텍스트용, `color`/`offset`/`blurRadius`)는 **완전히 다른 클래스다.** import를 잘못하면 컴파일 오류가 나고 메시지만 봐서는 원인이 잘 보이지 않는다.

Figma 속성과의 대응이다.

| Figma | Compose `Shadow` |
|---|---|
| X, Y | `offset = DpOffset(x.dp, y.dp)` |
| Blur | `radius` |
| Spread | `spread` |
| Fill(색 + 불투명도) | `color`, 또는 `color` + `alpha` |
| 효과의 blend mode | `blendMode` |

**순서가 중요하다. drop shadow는 `background`보다 앞에, inner shadow는 `background`보다 뒤에 놓는다.**

```kotlin
import androidx.compose.ui.draw.dropShadow
import androidx.compose.ui.graphics.shadow.Shadow
import androidx.compose.ui.unit.DpOffset

// Figma: Drop shadow X 0, Y 4, Blur 12, Spread 0, #000000 20%
Box(
    Modifier
        .dropShadow(
            shape = MaterialTheme.shapes.medium,
            shadow = Shadow(
                radius = 12.dp,
                spread = 0.dp,
                color = Color.Black,
                offset = DpOffset(x = 0.dp, y = 4.dp),
                alpha = 0.2f
            )
        )
        .background(MaterialTheme.colorScheme.surface, MaterialTheme.shapes.medium)
)
```

```kotlin
import androidx.compose.ui.draw.innerShadow

// Figma: Inner shadow X 0, Y 2, Blur 8, Spread 0, #000000 25%
Box(
    Modifier
        .background(MaterialTheme.colorScheme.surfaceContainerLow, MaterialTheme.shapes.small)
        .innerShadow(
            shape = MaterialTheme.shapes.small,
            shadow = Shadow(
                radius = 8.dp, spread = 0.dp, color = Color.Black,
                offset = DpOffset(x = 0.dp, y = 2.dp), alpha = 0.25f
            )
        )
)
```

Figma는 레이어 하나에 drop shadow를 여덟 개까지 얹을 수 있다. `dropShadow`를 여러 번 체이닝하면 같은 결과를 얻는다.

Material 컴포넌트의 elevation을 쓸 자리에는 `Modifier.shadow`를 그대로 두고, **디자이너가 지정한 그림자에만 `dropShadow`를 쓴다.**

> **Figma의 blur 값과 Compose `Shadow.radius`가 같은 가우시안 정의를 쓰는지 수치로 확인하지 못했다.** 값이 크면 눈에 띄는 차이가 날 수 있다. 시각 대조가 필요하다.

#### 8.3.6 블러·불투명도·블렌드

| Figma 효과 | Compose | 판정 |
|---|---|---|
| Layer blur | `Modifier.blur(radius)` | **API 31 이상에서만.** 미만에서는 무시된다 |
| Background blur | 표준 API 없음 | 대응 없음 |
| Opacity | `Modifier.alpha(0f..1f)` | 대응됨 |
| Noise(레이어당 2개) | 없음 | 대응 없음 |
| Texture(레이어당 1개) | 없음 | 대응 없음 |
| Glass(레이어당 1개) | 없음 | 대응 없음 |
| Blend mode | `Modifier.graphicsLayer { blendMode = ... }` | 부분 대응 |

`Modifier.blur`의 소스 주석 원문이다. "Note this effect is only supported on Android 12 and above. Attempts to use this Modifier on older Android versions will be ignored." **컴파일은 되지만 런타임에 아무 일도 일어나지 않는다.**

블러는 콘텐츠 경계보다 넓게 그려지므로 결과 레이어가 경계에서 잘린다. 블러 반지름만큼 여유 공간을 미리 두어야 한다.

background blur가 필요하면 뒤 콘텐츠를 캡처해 `RenderEffect`를 적용하는 외부 라이브러리를 쓰거나, **디자이너와 협의해 반투명 색으로 바꾼다.** noise·texture·glass는 래스터 이미지로 내보내는 것 말고 방법이 없다.

블렌드 모드는 이름 있는 파라미터 오버로드에 없으므로 람다 형태를 쓴다.

```kotlin
import androidx.compose.ui.graphics.BlendMode
import androidx.compose.ui.graphics.CompositingStrategy
import androidx.compose.ui.graphics.graphicsLayer

Box(
    Modifier.graphicsLayer {
        blendMode = BlendMode.Multiply
        compositingStrategy = CompositingStrategy.Offscreen
    }
)
```

> **Figma 블렌드 모드 목록과 Compose `BlendMode` 목록을 항목별로 대조하지 못했다.** 완전히 겹치지 않는다는 것까지만 확인했다.

### 8.4 타이포그래피

#### 8.4.1 Text Style → MaterialTheme.typography

material3 1.4.0의 `Typography`에는 텍스트 스타일이 **30개** 있다. 기본 15개와 Emphasized 15개다.

```
displayLarge  displayMedium  displaySmall
headlineLarge headlineMedium headlineSmall
titleLarge    titleMedium    titleSmall
bodyLarge     bodyMedium     bodySmall
labelLarge    labelMedium    labelSmall
```

각각에 `...Emphasized` 형태가 붙어 30개가 된다(`displayLargeEmphasized`, `bodyMediumEmphasized` 등). Emphasized 계열은 Material 3 Expressive에서 추가된 것이며 **1.4.0 안정판에 실험 표시 없이 들어 있다.**

`Typography` 생성자는 30개 인자를 받는 형태, 15개만 받는 형태, 인자 없는 형태가 모두 있다. 기본 `FontFamily`를 한 번에 지정하는 생성자도 있다.

```kotlin
// 위치: ui/theme/Type.kt
import androidx.compose.material3.Typography
import androidx.compose.ui.text.PlatformTextStyle
import androidx.compose.ui.text.TextStyle
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.LineHeightStyle
import androidx.compose.ui.unit.sp

val AppTypography = Typography(
    titleLarge = TextStyle(
        fontFamily = Pretendard,
        fontWeight = FontWeight.SemiBold,
        fontSize = 22.sp,
        lineHeight = 28.sp,
        letterSpacing = 0.sp,
        platformStyle = PlatformTextStyle(includeFontPadding = false),
        lineHeightStyle = LineHeightStyle(
            alignment = LineHeightStyle.Alignment.Center,
            trim = LineHeightStyle.Trim.None
        )
    )
    // 나머지 역할도 같은 방식으로
)
```

**팀 규약으로 정할 것**: Figma 텍스트 스타일 이름을 Material 역할 이름과 맞출지, 아니면 커스텀 `Typography`를 쓸지. 후자면 `MaterialTheme.typography`를 그대로 재정의한다.

#### 8.4.2 line height — Figma와 맞추려면 세 가지가 필요하다

아무 설정 없이 옮기면 텍스트 상자의 위아래 여백이 어긋난다. **`includeFontPadding = false` + `LineHeightStyle(alignment = Center, trim = None)` + `lineHeight` 명시**, 이 셋이 갖춰져야 Figma와 같아진다.

Figma는 글꼴의 ascent와 descent 사이에 글자를 놓고 line height에서 남는 공간을 위아래로 똑같이 나눈다. Android의 `includeFontPadding`은 ascent/descent가 아니라 top/bottom 지표를 기준으로 상자를 늘리므로 그만큼 어긋난다. **`includeFontPadding`은 Compose BOM 2024.01.01부터 기본값이 `false`다.** 그보다 낮은 BOM을 쓰면 명시해야 한다.

`LineHeightStyle`은 `ui-text` 1.12.0에서 안정 API이고 축이 셋이다.

| 축 | 값 | 뜻 |
|---|---|---|
| `Alignment` | `Top`, `Center`, `Proportional`, `Bottom`, 임의 `topRatio` | 줄 상자 안에서 글자를 어디에 놓을지 |
| `Trim` | `None`, `FirstLineTop`, `LastLineBottom`, `Both` | 첫 줄 위·마지막 줄 아래의 남는 여백을 지울지 |
| `Mode` | `Fixed`, `Minimum`, `Tight` | 지정한 line height를 얼마나 강하게 지킬지 |

`LineHeightStyle.Default`는 `(Proportional, Both, Fixed)`다.

**목적에 따라 `Trim`을 다르게 고른다.**

- **Figma의 텍스트 상자 높이를 그대로 재현하려면 `Trim.None`.** Figma에서 3줄짜리 텍스트의 높이는 line height × 3이고 첫 줄 위와 마지막 줄 아래의 leading이 포함되어 있다
- **글자만 시각적으로 맞추고 상자는 콘텐츠에 붙이려면 `Trim.Both`.** 카드 안 여백을 디자이너가 지정한 padding으로만 통제하고 싶을 때 이쪽이다

`Trim`은 `includeFontPadding = false`일 때만 동작한다.

`Mode`의 뜻은 이렇다.

- `Fixed` — 모든 줄에 지정한 line height를 적용하되, 시스템 선호값이 더 크면 위아래에 여유를 덧붙여 큰 글리프가 잘리지 않게 한다
- `Minimum` — 지정한 값이 시스템 선호값보다 작으면 시스템 값을 쓴다
- `Tight` — 첫 줄과 마지막 줄을 포함해 모든 줄에 지정한 값을 그대로 쓴다. 안전장치가 없어 큰 글리프가 잘릴 수 있다

**Figma REST 응답에서 line height 필드가 네 개다. 어느 것을 읽느냐가 결과를 바꾼다.**

| 필드 | 쓸 것인가 |
|---|---|
| `lineHeightPx` | **이것을 쓴다.** 사용자가 어떤 단위로 입력했든 Figma가 px로 환산해 넣어 준다 → `lineHeight = <값>.sp` |
| `lineHeightPercent` | **쓰지 않는다.** 공식 폐기 예정이고, 이름과 달리 "폰트 크기 대비"가 아니라 "정상 행간 대비" 비율이다 |
| `lineHeightPercentFontSize` | `.em` 환산이 필요할 때만 |
| `lineHeightUnit` | `'PIXELS'` \| `'FONT_SIZE_%'` \| `'INTRINSIC_%'`. **Auto 여부 판별에만 쓴다** |

**`INTRINSIC_%`(Figma의 Auto)가 함정이다.** 디자이너가 행간을 지정하지 않아 폰트 고유 행간을 따르는 상태다. 이때 `lineHeightPx`에 들어오는 값은 Figma가 렌더링에 쓴 폰트 메트릭 기반 계산값인데, Compose에서 `lineHeight`를 지정하지 않으면 Android가 자기 폰트 메트릭으로 다시 계산하므로 **두 값이 어긋난다.** 대응은 둘 중 하나다 — `lineHeightPx`를 명시적으로 박아 Figma에 맞추거나, 비워 두고 플랫폼 기본에 맡기고 차이를 수용한다. **`lineHeightUnit === 'INTRINSIC_%'`인 노드는 픽셀 대조 검증에서 제외하는 편이 낫다.**

#### 8.4.3 자간·대소문자·장식·문단

| Figma | Compose | 판정 |
|---|---|---|
| Letter spacing (px) | `letterSpacing = n.sp` | 대응됨 |
| Letter spacing (%) | `letterSpacing = 0.0n.em` | 대응됨. %는 글꼴 크기 대비이고 `em`도 그렇다 |
| Text case: Uppercase | **대응 없음** | 문자열 리소스를 대문자로 쓴다 |
| Text case: Small caps | **대응 없음** | `FontFeatureSetting("smcp")` 또는 글꼴 지원 필요 |
| Decoration: Underline | `textDecoration = TextDecoration.Underline` | 대응됨 |
| Decoration: Strikethrough | `textDecoration = TextDecoration.LineThrough` | 대응됨 |
| Paragraph spacing | **대응 없음** | 문단마다 `Text`로 나누고 `Arrangement.spacedBy` |
| Paragraph indent | **대응 없음** | `AnnotatedString`으로 처리 |
| 가로 정렬 | `textAlign = TextAlign.Start/Center/End/Justify` | 대응됨 |
| 세로 정렬(Fixed size일 때) | **대응 없음** | `Box(contentAlignment = ...)`로 감싼다 |

**Figma REST의 `letterSpacing`은 `number` 하나뿐이고 px 절대값이다.** Compose `letterSpacing`은 `TextUnit`이라 `.sp`와 `.em` 둘 다 받는데, Figma 값은 px이므로 `.sp`로 옮긴다. 디자인 도구에서 흔히 쓰는 % 단위(em 상당)로 착각해 옮기면 폰트 크기에 비례해 틀어진다.

**text case를 코드에서 바꾸는 것은 조심해야 한다.** 터키어처럼 대문자 변환 규칙이 다른 로케일이 있고, 화면에 보이는 문자열과 `stringResource`에 든 문자열이 달라져 접근성 서비스가 읽는 내용이 바뀐다. **문자열 리소스 자체를 대문자로 쓰는 편이 낫다.**

#### 8.4.4 sp와 dp — Figma에 없는 개념

글꼴 크기와 line height는 **sp**를 쓴다. line height를 dp나 px로 두면 글자만 커지고 줄 간격은 그대로여서 답답해진다.

**Android 14부터 폰트 확대가 200%까지 올라가고 비선형 곡선이 적용된다.** 12sp와 24sp가 같은 비율로 커지지 않는다. **Figma에는 이 개념이 없으므로 폰트 확대 200% 상태의 화면은 디자인 파일에 존재하지 않는다.** 이 상태를 확인하는 것은 개발자 몫이다.

`@PreviewFontScale`을 붙이면 여러 폰트 배율의 프리뷰가 한 번에 나온다.

#### 8.4.5 텍스트 크기 모드와 넘침

| Figma | Compose |
|---|---|
| Auto width | `Text(text)` — 아무 크기 modifier도 주지 않는다 |
| Auto height | `Text(text, modifier = Modifier.fillMaxWidth())` 또는 폭 고정 |
| Fixed size | `Modifier.size(w, h)` + `maxLines` + `overflow` |
| Truncate text | `overflow = TextOverflow.Ellipsis` |

```kotlin
Text(
    text = title,
    style = MaterialTheme.typography.titleMedium,
    maxLines = 2,
    overflow = TextOverflow.Ellipsis,
    modifier = Modifier.fillMaxWidth()
)
```

**반대 방향의 불일치도 있다. Compose에는 자동 글꼴 크기 조절이 있는데 Figma에는 없다.** material3 1.4.0의 `Text`와 foundation 1.12.0의 `BasicText`는 `autoSize: TextAutoSize?` 파라미터를 받고 `TextAutoSize.StepBased(minFontSize, maxFontSize, stepSize)`로 범위를 준다. 긴 번역 문자열이 들어가는 자리에서 쓸모 있다. **Figma 디자인에 없는 동작이므로 디자이너와 합의가 필요하다.**

#### 8.4.6 폰트 연결과 문자열 리소스

```kotlin
// 위치: ui/theme/Type.kt
import androidx.compose.ui.text.font.Font
import androidx.compose.ui.text.font.FontFamily
import androidx.compose.ui.text.font.FontWeight

val Pretendard = FontFamily(
    Font(R.font.pretendard_regular, FontWeight.Normal),
    Font(R.font.pretendard_medium, FontWeight.Medium),
    Font(R.font.pretendard_semibold, FontWeight.SemiBold),
    Font(R.font.pretendard_bold, FontWeight.Bold)
)
```

가변 폰트는 `FontVariation.Settings`로 축을 지정한다. `ui-text` 1.12.0의 내장 축은 `weight(Int)`, `width(Float)`, `slant(Float)`, `italic(Float)`, `grade(Int)`, `opticalSizing(TextUnit)`이고, 임의 축은 `FontVariation.Setting(name, value)`로 만든다.

**Figma의 폰트 이름(`Pretendard SemiBold`)과 Android `FontWeight`의 대응을 자동으로 판정할 수 없다.** `SemiBold`가 600인지 500인지는 글꼴마다 다르다. Figma에서 쓰는 폰트를 앱에 포함할 수 있는지도 라이선스로 따로 확인해야 한다.

문자열은 예외 없이 리소스로 뺀다.

```kotlin
// 자동 생성 결과
Text("장바구니에 담기")

// 바꿔야 하는 형태
Text(stringResource(R.string.cart_add))
```

`contentDescription`도 문자열 리소스여야 한다. 접근성 서비스가 읽는 문장이므로 번역 대상이다. **Figma 텍스트에는 리소스 키가 없으므로 키 이름 규칙을 팀에서 정해야 한다.**

### 8.5 이미지와 벡터

**SVG → Vector Drawable에서 깨지는 것 목록은 4.7에 있다.** 여기서는 코드 쪽만 다룬다.

색을 입히는 아이콘은 `Icon`, 원본을 그대로 보여 주는 그림은 `Image`다. **`contentDescription`은 둘 다 필수 인자이고 장식이면 `null`을 명시한다.**

```kotlin
import androidx.compose.foundation.Image
import androidx.compose.material3.Icon
import androidx.compose.ui.res.painterResource
import androidx.compose.ui.res.stringResource

// 테마 색을 입히는 아이콘
Icon(
    painter = painterResource(R.drawable.ic_share),
    contentDescription = stringResource(R.string.action_share),
    tint = MaterialTheme.colorScheme.onSurfaceVariant
)

// 원본 색을 유지하는 그림 (장식이므로 null)
Image(
    painter = painterResource(R.drawable.illustration_empty),
    contentDescription = null,
    modifier = Modifier.size(160.dp)
)
```

**`Icon`의 `tint` 기본값은 `LocalContentColor.current`다.** 여러 색이 든 아이콘에 `Icon`을 쓰면 전부 한 색으로 덮인다. 공식 문서도 검은색(`#FF000000`)으로 디자인하고 런타임에 tint를 입히는 방식을 권한다.

원격 이미지는 Coil의 `AsyncImage`를 쓴다(별도 의존성).

```kotlin
AsyncImage(
    model = imageUrl,
    contentDescription = stringResource(R.string.product_photo),
    contentScale = ContentScale.Crop,
    modifier = Modifier.size(80.dp).clip(MaterialTheme.shapes.small)
)
```

`painterResource`가 지원하는 drawable 종류는 `AnimatedVectorDrawable`, `BitmapDrawable`(PNG·JPG·WEBP), `ColorDrawable`, `VectorDrawable`이다.

**`ImageVector` Kotlin 코드로 가는 공식 경로는 없다.** SVG → Vector Drawable → (Android Studio 또는 서드파티 도구) → `ImageVector` 순으로 두 단계를 거친다. 실무 선택지는 둘이다 — XML Vector Drawable을 `res/drawable`에 두고 `painterResource()`로 쓰거나, `ImageVector` Kotlin 코드로 변환해 리소스 조회를 없앤다. 후자는 멀티플랫폼 모듈이나 라이브러리에서 선호된다.

> SVG/VectorDrawable을 `ImageVector`로 바꾸는 도구의 실재 여부와 유지보수 상태는 확인하지 못했다.

**에이전트가 만든 `ImageVector`를 믿으면 안 된다.** Figma 공식 스킬은 벡터 원본 데이터가 없으니 손으로 `<svg>`나 path를 쓰지 말라고 못 박는다. **그린 것은 반드시 틀린다.** 또 프로젝트의 기존 아이콘 컴포넌트는 글리프가 명백히 일치할 때만 재사용한다. **이름이 같다고 같은 아이콘이 아니다.** 에이전트가 `Icons.Default.*`에서 이름이 비슷한 것을 골라 쓰는 것을 막아야 한다. 디자인 시스템 아이콘과 Material 기본 아이콘은 다른 물건이다.

`download_assets` 도구는 노드 최대 20개까지 받는다. 아이콘 세트를 통째로 받으려면 여러 번 나눠 호출해야 한다.

### 8.6 컴포넌트와 Variant

| Figma property 타입 | Compose | 예 |
|---|---|---|
| Boolean | `Boolean` 파라미터 | `showIcon: Boolean = false` |
| Text | `String` 파라미터 (호출부에서 `stringResource`) | `label: String` |
| Instance swap | slot 파라미터 | `leadingIcon: @Composable (() -> Unit)? = null` |
| Variant | `enum class` 또는 `sealed interface` | `style: ButtonStyle` |

**판단 기준**

- **한 축의 값들이 서로 배타적이면** enum. `Primary / Secondary / Tertiary`는 동시에 성립할 수 없다
- **축이 여러 개이고 서로 독립이면** 축마다 별도 파라미터. `size`와 `style`이 각각 3개씩이면 **enum 두 개이지 9개짜리 enum 하나가 아니다**
- **켜고 끄는 것이면** boolean. `enabled`, `selected`처럼 Compose 관례가 이미 있는 이름을 쓴다
- **자식을 통째로 갈아 끼우면** slot

```kotlin
// 위치: core/designsystem/.../component/StatusBadge.kt
enum class BadgeTone { Neutral, Positive, Warning, Critical }

@Composable
fun StatusBadge(
    label: String,
    tone: BadgeTone,                                    // Variant 축
    modifier: Modifier = Modifier,
    leadingIcon: @Composable (() -> Unit)? = null       // Instance swap
) {
    val container = when (tone) {
        BadgeTone.Neutral -> MaterialTheme.colorScheme.surfaceContainerHigh
        BadgeTone.Positive -> MaterialTheme.colorScheme.tertiaryContainer
        BadgeTone.Warning -> MaterialTheme.colorScheme.secondaryContainer
        BadgeTone.Critical -> MaterialTheme.colorScheme.errorContainer
    }
    Row(
        modifier = modifier
            .clip(MaterialTheme.shapes.small)
            .background(container)
            .padding(horizontal = 8.dp, vertical = 4.dp),
        horizontalArrangement = Arrangement.spacedBy(4.dp),
        verticalAlignment = Alignment.CenterVertically
    ) {
        leadingIcon?.invoke()
        Text(text = label, style = MaterialTheme.typography.labelMedium)
    }
}
```

**Component Set의 조합이 수십 개로 불어났다고 그 수만큼 Composable을 만들면 안 된다.** 축을 분리해 파라미터로 받고 조합별 값은 `when` 하나에 모은다. 축이 세 개 이상이면 값 묶음을 데이터 클래스로 빼고 `object Defaults`에 조합별 팩토리를 둔다. Material 3의 `ButtonDefaults.buttonColors()`가 이 패턴이다.

**상태 호이스팅 — Figma에 정보가 없는 자리다.**

Figma의 Variant는 "선택된 상태"를 그림으로만 표현한다. 그 상태를 누가 들고 있는지는 Figma에 없고 개발자가 정한다. 자동 변환은 이 자리에서 반드시 `remember { mutableStateOf(...) }`를 컴포넌트 안에 박거나 상태를 아예 없애고 정적 화면을 만든다. **둘 다 재사용할 수 없는 코드다.**

```kotlin
// 자동 생성이 내놓기 쉬운 형태 — 호출부가 상태를 알 수 없다
@Composable
fun FilterChipRow() {
    var selected by remember { mutableStateOf(false) }
    FilterChip(selected = selected, onClick = { selected = !selected }, label = { Text("무료 배송") })
}

// 바꿔야 하는 형태
@Composable
fun FilterChipRow(selected: Boolean, onSelectedChange: (Boolean) -> Unit) {
    FilterChip(
        selected = selected,
        onClick = { onSelectedChange(!selected) },
        label = { Text(stringResource(R.string.filter_free_shipping)) }
    )
}
```

**Material 3 컴포넌트 대조표 — 있는 것을 새로 만들지 않는다.**

`material3-android-1.4.0.aar`를 풀어 클래스 존재 여부와 실험 표시를 확인한 결과다(확인일 2026-08-20).

| Figma에서 흔한 이름 | Material 3 Composable | 1.4.0 상태 |
|---|---|---|
| Button (Primary/Secondary/…) | `Button`, `FilledTonalButton`, `OutlinedButton`, `ElevatedButton`, `TextButton` | 안정 |
| Chip / Tag | `AssistChip`, `FilterChip`, `InputChip`, `SuggestionChip` | 안정 |
| Card | `Card`, `ElevatedCard`, `OutlinedCard` | 안정 |
| Text field / Input | `TextField`, `OutlinedTextField` | 안정 |
| List row | `ListItem` | 안정 |
| Toggle | `Switch`, `Checkbox`, `RadioButton` | 안정 |
| Segmented control | `SingleChoiceSegmentedButtonRow`, `MultiChoiceSegmentedButtonRow` | 안정 |
| FAB | `FloatingActionButton`, `ExtendedFloatingActionButton` | 안정 |
| Bottom navigation | `NavigationBar`, `NavigationBarItem` | 안정 |
| Tab | `TabRow`, `Tab` | 안정 |
| Badge | `Badge`, `BadgedBox` | 안정 |
| Snackbar / Toast | `Snackbar`, `SnackbarHost` | 안정 |
| Slider | `Slider` | 일부 `@ExperimentalMaterial3Api` |
| Top app bar | `TopAppBar`, `CenterAlignedTopAppBar`, `LargeTopAppBar` 등 | `@ExperimentalMaterial3Api` |
| Bottom sheet | `ModalBottomSheet` | `@ExperimentalMaterial3Api` |
| Dialog | `AlertDialog`, `BasicAlertDialog` | 일부 `@ExperimentalMaterial3Api` |
| Toolbar (Expressive) | `FloatingToolbar` | **1.4.0에 없다** (1.5.0-alpha) |
| Button group (Expressive) | `ButtonGroup` | **1.4.0에 없다** |
| Loading indicator (Expressive) | `LoadingIndicator` | **1.4.0에 없다** |
| Split button (Expressive) | `SplitButton` | **1.4.0에 없다** |

**Material 컴포넌트를 쓰면 접근성 기본값(터치 타깃 48dp, semantics 병합)이 따라온다.** 직접 만든 `Box` + `clickable` 조합에는 그것이 없다. 이 차이 하나만으로도 M3 컴포넌트에 매핑하는 편이 낫다.

> 실험 표시는 파일(`*Kt`) 단위로만 확인했다. 같은 파일 안에서 함수별로 갈리는 경우가 있으므로, 특정 컴포넌트를 쓰기 전에 IDE에서 직접 확인하라.

### 8.7 테마와 다크 모드

#### 8.7.1 Figma 변수 모드 → 라이트·다크 ColorScheme

Figma에서 모드는 변수 컬렉션 단위로 만든다. 레이어는 기본이 Auto라서 부모 컨테이너의 모드를 따라가고, 위로 올라가며 모드가 지정된 컨테이너를 찾는다. **이 구조는 Compose의 `CompositionLocal` 상속과 개념이 같다.**

모드 구조가 Compose 테마와 잘 맞는 이유가 둘이다. 컬렉션의 모드가 라이트/다크 두 개면 `lightColorScheme`/`darkColorScheme` 두 개와 그대로 대응한다. 변수 하나의 `valuesByMode`에 모드별 값이 들어 있으므로 **같은 변수 이름 하나가 두 스킴에서 같은 자리를 차지한다.** 즉 변수 이름이 곧 `ColorScheme` 속성 이름 후보다.

**모드가 세 개 이상이면**(브랜드별 테마 등) `CompositionLocal` 기반 커스텀 테마가 필요하다.

> Figma에서 변수를 팀 라이브러리로 게시하는 것은 유료 플랜과 교육 플랜에서만 가능하다. **컬렉션당 만들 수 있는 모드 개수 상한은 플랜에 따라 다른데 공식 문서가 숫자를 밝히지 않는다.**

#### 8.7.2 ColorScheme 역할 48개

material3 1.4.0의 `ColorScheme` 전체 목록이다(확인일 2026-08-20).

```
primary            onPrimary            primaryContainer      onPrimaryContainer
secondary          onSecondary          secondaryContainer    onSecondaryContainer
tertiary           onTertiary           tertiaryContainer     onTertiaryContainer
error              onError              errorContainer        onErrorContainer
background         onBackground
surface            onSurface            surfaceVariant        onSurfaceVariant
surfaceDim         surfaceBright
surfaceContainerLowest  surfaceContainerLow  surfaceContainer
surfaceContainerHigh    surfaceContainerHighest
surfaceTint
inverseSurface     inverseOnSurface     inversePrimary
outline            outlineVariant       scrim
primaryFixed       primaryFixedDim      onPrimaryFixed        onPrimaryFixedVariant
secondaryFixed     secondaryFixedDim    onSecondaryFixed      onSecondaryFixedVariant
tertiaryFixed      tertiaryFixedDim     onTertiaryFixed       onTertiaryFixedVariant
```

**Figma 파일이 `blue/500`, `gray/100` 같은 원시 색 이름만 쓰고 있으면 어떤 색이 `surfaceContainer`이고 어떤 색이 `outlineVariant`인지 판정할 근거가 없다. 이 매핑표를 만드는 일이 디자인 시스템 도입의 실제 작업량이고, 자동 변환이 절대 채워 주지 못하는 부분이다.**

**이름 변환은 코드가 아니라 `codeSyntax`로 해결하는 편이 낫다**(4.3 참고).

| `codeSyntax.ANDROID` 상태 | 대응 방법 |
|---|---|
| 채워져 있다 | 그 값을 `ColorScheme` 속성 이름으로 그대로 쓴다 |
| 비어 있다(대부분의 팀) | 변수 이름 → Kotlin 식별자 변환 규칙을 사람이 정하고 예외 목록을 따로 관리한다 |

#### 8.7.3 Material 3 Expressive — 어디까지 쓸 수 있나

`material3-android-1.4.0.aar`의 `MaterialThemeKt`에 들어 있는 함수다.

```kotlin
@Composable fun MaterialTheme(colorScheme, shapes, typography, content)
@Composable fun MaterialTheme(colorScheme, motionScheme, shapes, typography, content)
@Composable fun MaterialExpressiveTheme(colorScheme, motionScheme, shapes, typography, content)
```

**`MaterialExpressiveTheme`은 1.4.0 안정판에 실험 표시 없이 들어 있다.** 붙은 애노테이션은 `@Composable`과 `@ComposableInferredTarget`뿐이다.

`ColorSchemeKt`의 스킴 빌더는 `lightColorScheme`, `darkColorScheme`, **`expressiveLightColorScheme`** 셋이다. **`expressiveDarkColorScheme`은 존재하지 않는다.** 클래스 전체를 private 포함으로 덤프해 검색한 결과 0건이다. **Expressive 팔레트로 다크 테마를 만들려면 `darkColorScheme(...)`에 값을 직접 넣어야 한다.**

"Material 3 Expressive를 쓸 수 있는가"에 대한 답은 이렇다. **테마 함수·Emphasized 타이포그래피 15종·Increased 셰이프 3종·`MotionScheme`은 되고, 컴포넌트(FloatingToolbar, ButtonGroup, LoadingIndicator, SplitButton)는 1.4.0에 아직 없다.**

> `MaterialExpressiveTheme`을 썼을 때 기존 컴포넌트의 시각적 기본값이 어떻게 달라지는지는 확인하지 못했다.

### 8.8 대응이 깨지는 지점

#### 8.8.1 Figma에 있고 Compose에 없는 것

| Figma | Compose | 우회 방법 |
|---|---|---|
| Background blur | 표준 API 없음 | 외부 라이브러리, 또는 반투명 색으로 대체 |
| Noise / Texture / Glass 효과 | 없음 | 래스터 이미지로 내보내기 |
| Corner smoothing(squircle) | 없음 | `androidx.graphics:graphics-shapes`로 근사(실험) |
| Stroke align: Center / Outside | `border`는 Inside만 | 바깥 `padding` + `border`, 또는 `drawBehind` 직접 그리기 |
| Stroke: dash pattern | `border`로 불가 | `drawBehind` + `PathEffect.dashPathEffect` |
| Paragraph spacing | 없음 | 문단마다 `Text` + `Arrangement.spacedBy` |
| Paragraph indent | 없음 | `AnnotatedString`으로 처리 |
| Text case(Uppercase/Small caps) | 없음 | 문자열 리소스를 대문자로 쓰기, 또는 폰트 feature |
| Text vertical align | `Text`에 없음 | `Box(contentAlignment = ...)`로 감싸기 |
| Constraint: Scale | 없음 | `BoxWithConstraints`에서 비율 계산 |
| 임의 각도 그라디언트 | `Offset` 기반 | 컨테이너 크기를 알아야 계산 가능 |
| Diamond 그라디언트 | 없음 | 대응 없음 |
| Layer blur (API 31 미만) | 무시됨 | 대체 시각 처리를 따로 준비 |

#### 8.8.2 Compose에 필요한데 Figma에 정보가 없는 것

**자동 변환이 반드시 비워 두는 자리다.** 9장 체크리스트의 뼈대이기도 하다.

| 항목 | 왜 Figma에 없는가 | 누가 채우는가 |
|---|---|---|
| 상태 호이스팅 | Figma는 상태를 그림으로만 표현한다 | 개발자 |
| 재구성 경계(`remember`, `key`, 안정 타입) | 성능 개념이 디자인에 없다 | 개발자 |
| 접근성 semantics | 시각 디자인 밖의 정보다 | 개발자 + 디자이너 협의 |
| 48dp 터치 타깃 | Figma 히트 영역은 시각 크기와 같다 | 개발자 |
| 문자열 리소스 | Figma 텍스트에 키가 없다 | 개발자 |
| sp / 폰트 확대 대응 | Figma에 폰트 확대 개념이 없다 | 개발자 |
| RTL 레이아웃 | Figma는 좌우 반전 미리보기가 없다 | 개발자 |
| 화면 크기 대응(WindowSizeClass) | 프레임마다 별도로 그린다 | 개발자 + 디자이너 |
| 목록의 `key`·`contentType` | 데이터 개념이 없다 | 개발자 |
| `@Preview`와 다크 모드 프리뷰 | 산출물이 아니다 | 개발자 |
| 애니메이션 상태 전이 | 정적 프레임만 있다 | 개발자 + 디자이너 |

#### 8.8.3 같아 보이지만 구현이 달라야 하는 것

- **긴 목록** — Figma에서는 항목 20개를 다 그려 놓지만 코드에서는 `LazyColumn`이어야 한다
- **텍스트 넘침** — 한 줄에 맞춰 그린 텍스트가 번역되면 두 줄이 된다. `maxLines`와 `overflow`를 정하지 않으면 레이아웃이 밀린다
- **RTL** — 왼쪽 정렬을 `Alignment.Start`로 옮기면 아랍어에서 오른쪽으로 간다. 대개 맞는 동작이지만, 로고나 진행 표시줄처럼 뒤집히면 안 되는 것은 절대 좌표 계열 API를 쓴다 — `androidx.compose.ui.AbsoluteAlignment`의 `Left`·`Right`·`TopLeft` 등, `Arrangement.Absolute.Left`, `Modifier.absolutePadding`, `Modifier.absoluteOffset`, `AbsoluteRoundedCornerShape`. **`Alignment` 오브젝트 안에는 절대 좌표 값이 없고 `AbsoluteAlignment`라는 별도 오브젝트에 있다.** Figma 파일에는 이 구분이 없다
- **`Arrangement.SpaceBetween`** — 컨테이너가 주축으로 남는 공간을 가질 때만 동작한다(8.1.2)
- **Fill container** — 주축이면 `weight`, 교차축이면 `fillMax*`다(8.2)
- **그림자** — `Modifier.shadow(elevation)`은 Material 조명 모델이고 Figma 그림자는 `Modifier.dropShadow`다(8.3.5)
- **클립** — Figma 프레임은 자식을 자르지만 Compose는 자르지 않는다(8.1.9)
- **모서리 반경과 자식** — `background(color, shape)`만으로는 자식이 잘리지 않는다(8.3.4)

#### 8.8.4 파일이 정돈되지 않으면 대응 자체가 성립하지 않는다

| 파일 상태 | 결과 |
|---|---|
| Auto Layout 미사용 | 좌표만 남아 `offset` 나열이 된다. 반응형이 불가능하다 |
| 컴포넌트화 안 됨 | 같은 UI가 코드에서도 복사·붙여넣기가 된다 |
| 색이 변수가 아니라 hex | `colorScheme` 매핑 근거가 없다 |
| 색 변수 이름이 원시 색 이름 | 의미 역할로 옮길 판단 근거가 없다 |
| 텍스트 스타일 미사용 | `Typography` 역할로 묶을 수 없다 |
| Variant 이름이 기본값(`Property 1`) | enum 이름을 지을 수 없다 |
| 다크 모드 프레임 없음 | 다크 색을 사람이 새로 정해야 한다 |

**4장의 요청 목록이 이 표에서 나왔다.**

### 8.9 React/Tailwind 중간 표현에서 새어 들어오는 오역 — 리뷰에서 실제로 찾을 것

**앞의 8.1~8.8은 Figma와 Compose 두 축만 놓고 본 것이다. 실제로 손에 쥐는 코드는 그 사이를 한 번 더 거친다**(2.1 참고). 버그는 대부분 이 2차 번역에서 난다.

> **이 표의 "흔한 오역" 열은 실측 빈도가 아니다.** Tailwind 유틸리티의 CSS 의미와 Compose API 동작은 1차 출처로 확인했지만, "에이전트가 실제로 이렇게 틀린다"는 부분은 관찰하지 않았다. **두 모델의 차이에서 논리적으로 예측되는 실패 목록**이다. 실제 출력 샘플을 확보하면 관찰 기반으로 교체해야 한다.

#### 레이아웃 골격

| Tailwind / CSS | 맞는 대응 | 흔한 오역 |
|---|---|---|
| `flex` (기본 `flex-row`) | `Row` | `Column`으로 옮김. CSS 기본 방향이 row인데 방향 클래스가 없으면 놓친다 |
| `flex flex-col` | `Column` | — |
| `flex-wrap` | `FlowRow` | `Row`로 옮기고 wrap을 버림. 화면이 좁아지면 잘린다 |
| `grid grid-cols-3` | `Grid`(실험) 또는 `LazyVerticalGrid` | `Row` 세 개를 손으로 나열 |
| `gap-4` | `Arrangement.spacedBy(16.dp)` | 각 자식에 `Modifier.padding(8.dp)`을 붙임. 바깥쪽에도 여백이 생기고 첫·마지막 항목이 어긋난다 |
| `space-y-4` | `Column(verticalArrangement = Arrangement.spacedBy(16.dp))` | 자식마다 `padding(bottom = 16.dp)`. **마지막 자식 아래에 여백이 남는다.** `space-y-*`는 `& > :not(:last-child)`에만 margin을 넣는데 그 조건이 번역에서 사라진다 |
| `divide-y` | 항목 **사이에만** `HorizontalDivider()` | 자식마다 아래 테두리처럼 옮겨 **마지막 항목 아래에도 선이 그어진다.** 게다가 Compose `Modifier.border`는 한 변만 그릴 수 없어 그대로 옮기면 사방에 선이 생긴다 |
| `justify-between` | `horizontalArrangement = Arrangement.SpaceBetween` | 컨테이너에 `fillMaxWidth()`를 안 붙여 무효가 됨 |
| `justify-center` | `horizontalArrangement = Arrangement.Center` | `Alignment.CenterHorizontally`(교차축)와 혼동 |
| `items-center` | `verticalAlignment = Alignment.CenterVertically` | `Arrangement.Center`(주축)와 혼동 |
| **`flex-1`** | **`Modifier.weight(1f)`** | **`Modifier.fillMaxWidth()`. 가장 흔하고 가장 크게 깨진다.** 형제 요소가 밀려나거나 화면 밖으로 나간다 |
| `w-full` | `Modifier.fillMaxWidth()` | `Row` 안에서 `weight(1f)`로 옮김. 의도한 100%가 아니라 남은 공간 배분이 된다 |
| `shrink-0` | 아무것도 안 붙임(Compose 기본이 축소 안 함) | `Modifier.wrapContentWidth()` 같은 불필요한 추가 |
| `min-w-0` | 대응 없음(Compose에 flex 최소 크기 문제가 없다) | `widthIn(min = 0.dp)`로 옮겨 무의미한 코드가 남음 |
| `absolute` / `relative` | `Box` + `Modifier.align` | `Modifier.offset`으로 좌표를 그대로 옮김. **공식 스킬이 대표 실패로 지목한다** |
| `overflow-hidden` | `Modifier.clip(shape)` | 누락. Compose는 기본이 클립하지 않는다 |
| `overflow-y-auto` | `Modifier.verticalScroll()` 또는 `LazyColumn` | 목록 길이를 보지 않고 무조건 `verticalScroll` |

#### 크기·간격·모양

| Tailwind / CSS | 맞는 대응 | 흔한 오역 |
|---|---|---|
| `p-4` | `Modifier.padding(16.dp)` | 체인 순서를 배경보다 앞에 둠(8.1.7) |
| `px-4 py-2` | `Modifier.padding(horizontal = 16.dp, vertical = 8.dp)` | 네 방향을 따로 나열해 장황해짐 |
| `pl-4`(물리 좌측) | `Modifier.absolutePadding(left = 16.dp)` | `padding(start = ...)`. RTL 동작이 달라진다. **다만 대부분은 `start`가 맞으므로 디자인 의도를 확인해야 한다** |
| `rounded-lg` | `MaterialTheme.shapes.*` 토큰 | `RoundedCornerShape(8.dp)` 하드코딩 |
| `border border-gray-200` | `Modifier.border(1.dp, MaterialTheme.colorScheme.outlineVariant, shape)` | 색을 hex로 박음. `border-*` 기본 두께가 1px이라는 점도 놓치기 쉽다 |
| `shadow-md` | `Modifier.dropShadow(shape, Shadow(...))` | `Modifier.shadow(4.dp)`. Material elevation 모델이라 값이 맞지 않는다 |
| `opacity-50` | `Modifier.alpha(0.5f)` | — |
| **`bg-[#1A73E8]`** | `MaterialTheme.colorScheme.primary` | `Color(0xFF1A73E8)` 그대로. **아래 설명 참고** |
| `bg-[var(--color-surface)]` | `MaterialTheme.colorScheme.surface` | 변수 이름을 무시하고 계산된 hex로 옮김. 토큰 정보가 있는데 버리는 셈이다 |
| `aspect-video` | `Modifier.aspectRatio(16f / 9f)` | 고정 높이로 옮김 |

#### 텍스트

| Tailwind / CSS | 맞는 대응 | 흔한 오역 |
|---|---|---|
| `text-sm` | `MaterialTheme.typography.bodyMedium` 등 역할 | `fontSize = 14.sp` 하드코딩 |
| `leading-5` | `lineHeight = 20.sp` | 누락. 행간이 빠지면 Figma와 높이가 달라진다 |
| `tracking-wide` | `letterSpacing = 0.025.em` | `sp`로 옮김. Tailwind의 tracking은 `em` 단위라 글꼴 크기 비례다 |
| `font-semibold` | `fontWeight = FontWeight.SemiBold` | — |
| `uppercase` | 문자열 리소스를 대문자로 작성 | `text.uppercase()` 호출. 로케일 문제와 접근성 낭독 문제가 생긴다 |
| `truncate` | `maxLines = 1, overflow = TextOverflow.Ellipsis` | `maxLines`만 넣고 `overflow`를 빠뜨림 |
| `line-clamp-2` | `maxLines = 2, overflow = TextOverflow.Ellipsis` | 상동 |
| `text-center` | `textAlign = TextAlign.Center` | `Box(contentAlignment = Alignment.Center)`로 감쌈. 한 줄일 때는 같아 보이지만 여러 줄에서 달라진다 |

#### 그 밖

| Tailwind / CSS | 맞는 대응 | 흔한 오역 |
|---|---|---|
| `mix-blend-multiply` | `Modifier.graphicsLayer { blendMode = BlendMode.Multiply }` | 중첩된 블렌드를 그대로 옮기려다 계층이 무너진다. 공식 스킬이 지목한 대표 실패 |
| `backdrop-blur` | 대응 없음(8.3.6) | `Modifier.blur`로 옮김. blur는 자기 콘텐츠를 흐리게 하지 뒤 배경을 흐리게 하지 않는다 |
| `hover:` 계열 | 터치 기기에 해당 없음 | `Modifier.hoverable`로 옮겨 무의미한 코드가 남음 |
| `<img src="...">` | `painterResource` 또는 `AsyncImage` | 만료되는 MCP 에셋 URL을 코드에 그대로 박음 |
| `<svg><path d="..."/></svg>` | Vector Drawable로 내보내기 | path 데이터를 손으로 `ImageVector`에 옮겨 적음. **금지** |
| 픽셀 고정 프레임(`w-[375px]`) | `fillMaxWidth()` + 반응형 | 그대로 `width(375.dp)`. 공식 스킬이 지목한 대표 실패 |

**색 하드코딩은 사고가 아니라 기본 동작이다.** Code Connect 매핑이 없으면 MCP 출력에 "이 색이 `surface` 역할이다"라는 정보가 애초에 담기지 않는다. 남는 것은 계산된 hex뿐이고 에이전트는 그것을 그대로 `Color(0xFF...)`로 옮긴다. **즉 하드코딩은 에이전트의 실수가 아니라 입력에 정보가 없어서 생기는 필연적 결과다.** 도구를 바꿔서 고칠 수 없고, Code Connect를 붙이거나 디자인 파일에 의미 변수를 넣거나 사람이 8.7.2의 매핑표를 들고 바꾸는 수밖에 없다.

**좌표를 그대로 옮기지 않는다.** Figma 공식 스킬은 이 항목에 "Never transliterate"라는 표현을 쓴다. `position: absolute`와 픽셀 고정 프레임을 `Box` + `Modifier.offset`으로 직역하면 8.1.6에 적은 세 가지 문제가 그대로 재현된다.

> **확신이 서지 않아 표에서 뺀 항목이 셋 있다.** 없는 함정을 적으면 독자가 멀쩡한 코드를 고치게 되므로 넣지 않았다. `grid-cols-*`가 실제로 무엇으로 번역되는지, `sticky`/`z-*`의 처리, CSS `transition`·`animation` 계열의 처리다. 부록 C에 남긴다.

### 8.10 Tailwind 수치를 dp로 바꾸는 규칙

Tailwind 숫자 유틸리티는 `--spacing` 변수의 배수이고 기본값이 `0.25rem`(= 4px)이다. **즉 숫자 × 4 = px = dp**(1배율 기준)다.

- `p-4` → `calc(var(--spacing) * 4)` = `1rem` = 16px → `16.dp`
- `gap-2` → 8px → `8.dp`
- `px-6` → 24px → `24.dp`

글꼴 크기와 행간의 기본값이다(Tailwind v4.3 기준, 확인일 2026-08-20).

| 클래스 | font-size | line-height | Compose |
|---|---|---|---|
| `text-xs` | 0.75rem (12px) | 1rem (16px) | `fontSize = 12.sp, lineHeight = 16.sp` |
| `text-sm` | 0.875rem (14px) | 1.25rem (20px) | `fontSize = 14.sp, lineHeight = 20.sp` |
| `text-base` | 1rem (16px) | 1.5rem (24px) | `fontSize = 16.sp, lineHeight = 24.sp` |
| `text-lg` | 1.125rem (18px) | 1.75rem (28px) | `fontSize = 18.sp, lineHeight = 28.sp` |
| `text-xl` | 1.25rem (20px) | 1.75rem (28px) | `fontSize = 20.sp, lineHeight = 28.sp` |
| `text-2xl` | 1.5rem (24px) | 2rem (32px) | `fontSize = 24.sp, lineHeight = 32.sp` |

모서리 반경은 `rounded-sm` 4dp, `rounded-md` 6dp, `rounded-lg` 8dp, `rounded-xl` 12dp, `rounded-2xl` 16dp, `rounded-3xl` 24dp다.

> **위 폰트·행간·반경 값 열두 개는 개별 대조하지 않았다.** Tailwind 기본 스케일로 널리 알려진 값과 어긋나지 않지만, 하나씩 확인한 것은 아니다. `--spacing: 0.25rem`과 v4.3 버전 표기는 확인했다.

**두 가지 주의사항**

1. **프로젝트가 `@theme`로 `--spacing`을 바꿨다면 배수가 달라진다.** MCP 출력에 커스텀 테마가 반영되는지는 확인하지 못했다
2. **이 숫자를 그대로 코드에 박지 말 것.** 8.2의 배율 전제를 통과한 뒤, 최종적으로는 `MaterialTheme` 토큰이나 팀 간격 스케일로 바꿔야 한다. **Tailwind 값은 중간 계산일 뿐이다**

### 8.11 힌트 신뢰 순서

같은 화면에 대해 여러 근거가 동시에 나오면 아래 순서로 믿는다. Figma 공식 스킬이 정한 순서다.

1. **Code Connect 스니펫** — 팀이 직접 매핑한 것이므로 가장 정확하다
2. 컴포넌트 문서 링크
3. 디자이너 주석
4. **디자인 토큰(CSS 변수)** — `var(--color-surface)` 형태로 나오면 `MaterialTheme.colorScheme`에 대응시킬 근거가 된다
5. **원시 hex와 절대 좌표** — 공식 스킬 표현으로 "loosely structured"이며 스크린샷에 기대라고 안내한다

**4번까지 올라온 값만 토큰으로 바꿀 수 있고, 5번만 남은 화면은 사람이 색 역할을 판정해야 한다.**

### 8.12 노드 필드 레퍼런스

Figma REST 응답의 필드명을 직접 다뤄야 할 때(자체 파이프라인 구축, 프롬프트에 필드명 지정) 쓰는 표다. Figma 공식 스펙 저장소 `figma/rest-api-spec`의 `dist/api_types.ts` v0.42.0(커밋 `04fbbc719706`, 2026-08-11)에서 기계적으로 추출했다.

#### 레이아웃 — `HasLayoutTrait`

**모두 선택 필드다.** Auto Layout이 아닌 프레임에는 키가 아예 없으므로, `layoutMode === 'NONE'`인지 확인하기 전에 `itemSpacing`을 읽으면 `undefined`가 나온다.

| 필드 | 값 |
|------|-----|
| `layoutMode` | `'NONE' \| 'HORIZONTAL' \| 'VERTICAL' \| 'GRID'` |
| `primaryAxisAlignItems` | `'MIN' \| 'CENTER' \| 'MAX' \| 'SPACE_BETWEEN'` |
| `counterAxisAlignItems` | `'MIN' \| 'CENTER' \| 'MAX' \| 'BASELINE'` — **주축과 값 집합이 다르다** |
| `primaryAxisSizingMode` / `counterAxisSizingMode` | `'FIXED' \| 'AUTO'` (`AUTO`가 Hug) |
| `layoutSizingHorizontal` / `layoutSizingVertical` | `'FIXED' \| 'HUG' \| 'FILL'` — UI 표기와 1:1 |
| `layoutAlign` | `'INHERIT' \| 'STRETCH' \| 'MIN' \| 'CENTER' \| 'MAX'` |
| `layoutGrow` | `0 \| 1` — 주축 Fill 여부 |
| `layoutPositioning` | `'AUTO' \| 'ABSOLUTE'` |
| `layoutWrap` | `'NO_WRAP' \| 'WRAP'` |
| `counterAxisAlignContent` | `'AUTO' \| 'SPACE_BETWEEN'` — wrap일 때만 |
| `itemSpacing` / `counterAxisSpacing` | `number` — 주축 간격 / 줄 사이 간격 |
| `paddingLeft` / `paddingRight` / `paddingTop` / `paddingBottom` | `number` — **단일 `padding` 필드는 없다** |
| `minWidth` / `maxWidth` / `minHeight` / `maxHeight` | `number` |
| `clipsContent` | `boolean` |
| `absoluteBoundingBox` | `{x, y, width, height}` — 렌더 효과 제외 |
| `absoluteRenderBounds` | 그림자·블러 포함. **둘은 다르다** |

Grid 전용 필드(`layoutMode: 'GRID'`일 때): `gridRowCount`, `gridColumnCount`, `gridRowGap`, `gridColumnGap`, `gridColumnsSizing`·`gridRowsSizing`(CSS 문자열), 자식 쪽에 `gridChildHorizontalAlign`·`gridChildVerticalAlign`, `gridRowSpan`, `gridColumnSpan`.

#### 제약 — `LayoutConstraint`

Auto Layout이 **아닌** 프레임의 자식에만 의미가 있다.

- `constraints.horizontal`: `'LEFT' | 'RIGHT' | 'CENTER' | 'LEFT_RIGHT' | 'SCALE'`
- `constraints.vertical`: `'TOP' | 'BOTTOM' | 'CENTER' | 'TOP_BOTTOM' | 'SCALE'`

#### 채움·테두리·모서리

`fills: Paint[]`, `strokes: Paint[]`, `strokeWeight: number`, `strokeAlign: 'INSIDE' | 'OUTSIDE' | 'CENTER'`, `strokeJoin`, `strokeDashes: number[]`.

`Paint`는 `SolidPaint | GradientPaint | ImagePaint | PatternPaint` 유니온이고 공통 필드는 `visible`, `opacity`, `blendMode`다. `SolidPaint`의 `color`는 `RGBA`이고 **네 값 모두 0~1 실수다.**

모서리는 `cornerRadius: number`(네 모서리가 같을 때), `rectangleCornerRadii: number[]`(길이 4, 좌상단부터 시계 방향), `cornerSmoothing: number`(0~1).

#### 이펙트 — `HasEffectsTrait`

`effects: Effect[]`이고 `Effect = DropShadowEffect | InnerShadowEffect | BlurEffect | TextureEffect | NoiseEffect`다.

| 종류 | `type` | 필드 |
|------|--------|------|
| `DropShadowEffect` | `'DROP_SHADOW'` | `color`, `offset`, `radius`, `spread`, `blendMode`, `visible`, `showShadowBehindNode` |
| `InnerShadowEffect` | `'INNER_SHADOW'` | 위와 같되 `showShadowBehindNode` 없음 |
| `BlurEffect` | `'LAYER_BLUR' \| 'BACKGROUND_BLUR'` | `radius`, `visible`, `blurType: 'NORMAL' \| 'PROGRESSIVE'` |

**그림자 필드 네 개(`color`, `offset`, `radius`, `spread`)가 `Modifier.dropShadow`의 `Shadow` 파라미터와 그대로 대응한다.** `Modifier.shadow(elevation)`에는 `offset`과 `spread`를 받을 자리가 없다. `TextureEffect`와 `NoiseEffect`는 Compose에 대응물이 아예 없다.

#### 타이포그래피 — `TypeStyle`

TEXT 노드는 `characters: string`, `style: TypeStyle`, `characterStyleOverrides`, `styleOverrideTable`을 갖는다.

주요 필드: `fontFamily`, `fontPostScriptName`, `fontStyle`, `fontWeight`, `italic`, `fontSize`, `letterSpacing`(**px 절대값**), `textCase`, `textAlignHorizontal`, `textAlignVertical`, `fills`(글자 색), `semanticWeight`, `semanticItalic`, `textDecoration`, `paragraphSpacing`, `paragraphIndent`, `textAutoResize`, `textTruncation`, `maxLines`.

`textAutoResize`의 `'TRUNCATE'` 반환값은 폐기 예정이고 스펙이 `textTruncation`을 읽으라고 명시한다.

line height 네 필드는 8.4.2에 있다.

> `BlendMode` enum의 전체 값 목록, `PatternPaint`·`TextureEffect`·`NoiseEffect`의 상세 필드, `Transform`·`ImageFilters` 구조는 추출하지 않았다. Compose 대응이 없거나 희소한 항목이라 우선순위에서 뺐다.

---

## 9. 생성 코드 리뷰 기준

**생성 결과는 완성물이 아니라 다듬어야 할 뼈대다.** 확인된 안드로이드 사례도 1차 결과를 스캐폴드로 취급하고 엔지니어 리뷰를 거친 뒤 제출한다.

### 9.1 PR 템플릿에 붙여 쓰는 체크리스트

아래를 `.github/pull_request_template.md`에 그대로 넣을 수 있다. 검색어를 함께 적어 두었다.

```markdown
## Figma 변환 코드 체크리스트

원본: <Figma 노드 링크>
생성 도구: <Claude Code + Figma MCP / Gemini in Android Studio / …>

### 토큰
- [ ] `Color(0x` 리터럴이 없다 — `MaterialTheme.colorScheme` 또는 팀 토큰을 쓴다
- [ ] `fontSize =` / `lineHeight =` 직접 지정이 없다 — `MaterialTheme.typography` 역할을 쓴다
- [ ] `RoundedCornerShape(` 하드코딩이 없다 — `MaterialTheme.shapes`를 쓴다
- [ ] 4의 배수가 아닌 dp 값이 없다(있다면 근거가 있다)

### 구조
- [ ] Composable 안에 `remember { mutableStateOf` 가 없다 — 상태는 파라미터, 변경은 콜백
- [ ] 재사용 Composable이 `modifier: Modifier = Modifier`를 첫 선택 파라미터로 받는다
- [ ] `offset(` 이 없다(있다면 배지 같은 고정 장식이고 이유가 주석에 있다)
- [ ] `Column` 안의 `forEach`로 긴 목록을 그리지 않는다 — `LazyColumn` + `key` + `contentType`
- [ ] 중첩과 중복 Composable이 없다
- [ ] **새로 만든 Composable 정의 개수**: ___개 (0에 가까울수록 좋다. 늘어나면 재사용이 실패한 것이다)

### 문자열·에셋
- [ ] `Text("` 리터럴이 없다 — `stringResource`를 쓴다
- [ ] `contentDescription`이 채워져 있거나 장식이면 `null`이 명시되어 있다
- [ ] 코드에 `https://` 에셋 URL이 없다 — 바이트를 내려받아 저장소에 넣었다
- [ ] 손으로 쓴 `ImageVector` path 데이터가 없다
- [ ] `Icons.Default.*`를 디자인 시스템 아이콘 대신 쓰지 않았다

### 접근성·대응
- [ ] 클릭 가능한 요소의 터치 타깃이 48dp 이상이다
- [ ] `@PreviewLightDark`가 있고 **두 모드를 눈으로 확인했다**
- [ ] `@PreviewFontScale`로 폰트 확대 상태를 확인했다
- [ ] RTL에서 뒤집히면 안 되는 요소에 절대 좌표 계열 API를 썼다(해당 시)

### 시각 대조
- [ ] Figma 화면과 프리뷰를 겹쳐 확인했다
- [ ] 대조에서 어긋난 항목과 그 이유를 아래에 적었다

어긋난 항목:
-
```

### 9.2 실제로 잡힌 결함 — 리뷰 항목의 근거

한 개발자가 다운로드 140만 회 규모의 앱을 Material 3 기준으로 감사해 잡아낸 결함이다. **Figma 변환 코드에 한정한 것인지 일반적인 AI 생성 코드인지는 원문에서 구분되지 않는다.** 다만 항목이 구체적이라 리뷰 기준으로 쓸 값어치가 있다.

| 결함 | 왜 문제인가 | 고치는 법 |
|------|------------|----------|
| Composable 안에서 `Random.nextInt()` 직접 호출 | 리컴포지션마다 값이 바뀐다 | `remember()`로 감싼다 |
| `Color.Black`으로 하드코딩한 글자 | 다크 모드에서 배경에 묻힌다 | `colorScheme.onPrimary` 같은 역할 색을 쓴다 |
| 생명주기 관찰에 `DisposableEffect` 사용 | 낡은 API다 | `LifecycleStartEffect`로 바꾼다 |
| 재사용 Composable에 `modifier` 파라미터 누락 | 호출부가 크기·여백을 조절할 수 없다 | `modifier: Modifier = Modifier`를 첫 선택 파라미터로 넣는다 |

같은 감사가 지적한 생성 코드의 반복 경향도 옮겨 둔다 — `colorScheme.primary` 대신 직접 값, Material 2 시절 모서리 반경, `contentDescription`과 접근성 역할 누락, 단일 출처를 두지 않고 `CompositionLocalProvider`로 테마를 여기저기서 덮어쓰는 것.

(출처: <https://www.ivanmorgillo.com/2026/06/02/how-to-build-theme-audit-material-design-3-claude-code/>, 확인일 2026-08-20. 개인 개발자 한 명의 자기 앱 감사 결과다)

### 9.3 접근성 세부 기준

- **터치 타깃 최소 크기는 48dp다.** Material 컴포넌트(`Checkbox`, `RadioButton`, `Switch`, `Slider`, `Surface`)는 **상호작용이 가능할 때만** 내부에서 이 크기를 보장한다. `Checkbox`의 `onCheckedChange`가 `null`이면 패딩이 붙지 않는다
- `Icon`·`Image`의 `contentDescription`은 필수 인자다. **장식이면 `null`을 넣어 "의미 없음"을 명시한다.** 빠뜨린 것과 의도적으로 비운 것을 구분할 수 있어야 한다
- `Modifier.clickable(onClickLabel = ...)`을 주면 TalkBack이 "두 번 눌러 활성화" 대신 구체적 동작을 읽는다
- Android Studio가 `contentDescription` 누락을 경고한다. **이 경고를 무시하지 않는 것을 리뷰 기준으로 삼는다**

### 9.4 스크린샷 테스트를 머지 게이트로 둘 것인가

**제안이지 확인된 사례가 아니다.** 도구는 갖춰져 있지만, 생성 UI에 스크린샷 테스트를 머지 게이트로 붙인 팀 사례를 찾지 못했다.

| 도구 | 특징 |
|------|------|
| **Paparazzi**(Cash App) | JVM 전용이라 가장 빠르다. Compose 지원이 좋다. 앱과 상호작용(버튼 클릭 등)은 불가하고 Robolectric과 호환되지 않는다 |
| **Roborazzi** | Robolectric 기반이라 Android 프레임워크와 상호작용할 수 있다. Activity/Fragment를 지원하고 차이 시각화가 좋다 |
| **Compose Preview Screenshot Testing**(Google) | — |

기준 이미지(golden)를 버전 관리에 넣고 현재 코드의 렌더 결과와 비교하는 방식이다. 허용 오차는 0.05~0.5% 구간을 흔히 쓴다고 기록되어 있다.

**도입한다면 이렇게 시작하라**: 디자인 시스템 컴포넌트에 먼저 붙이고, 화면 단위로 넓히는 것은 나중에 판단한다. 화면은 데이터에 따라 바뀌므로 golden 관리 비용이 크다.

### 9.5 재생성이 수동 수정을 지우는 문제 — 미리 정해야 할 정책

**확인된 팀 사례가 없다. 아래는 다른 맥락에서 나온 제안이며 검증되지 않았다.**

문제 자체는 분명하다. 생성물은 어느 시점 디자인의 스냅숏이다. 디자인이 바뀌어 다시 생성하면 그동안 손으로 고친 것이 사라진다. 그래서 재생성을 꺼리게 되고, 결국 코드와 디자인 파일이 어긋난 채로 굳는다.

**Code Connect를 붙여도 해결되지 않는다.** 한 사용자가 Figma 포럼에 정확히 이 문제를 물었다. Button 컴포넌트를 연결해 둔 뒤 디자이너가 Variant를 추가했는데 이미 만들어진 연결 파일을 갱신할 방법을 찾지 못했다는 것이다. **이 질문은 답변 0건으로 닫혔다(2025-05-22).** 답이 없다는 사실 자체가 정보다 — **연결 정의의 갱신은 사람 몫이다.**

**MCP의 구조적 한계도 여기에 겹친다.** 에이전트는 Figma를 읽을 수만 있고 세션마다 기억이 초기화된다. **"디자인이 어디가 바뀌었으니 이 부분만 다시 생성하라"는 요청이 자동으로 성립하지 않는다.** 변경 범위는 사람이 짚어 줘야 한다.

선택지 네 가지를 두고 팀이 하나를 고르라.

| 정책 | 내용 | 맞는 상황 |
|------|------|----------|
| **재생성하지 않는다** | 첫 뼈대만 생성으로 얻고 이후는 사람이 유지한다 | 화면 수가 적고 디자인 변경이 잦지 않다 |
| 파일을 가른다 | 생성 결과를 별도 파일에 두고 수동 수정은 그것을 감싸는 쪽에 넣는다 | 생성 범위가 명확하다 |
| 범위를 좁힌다 | 재생성 전 반드시 커밋하고, 프롬프트에서 파일 단위로 범위를 좁힌다 | 부분 재생성이 잦다 |
| 정하지 않는다 | — | **권하지 않는다.** 두 번째 디자인 변경 때 각자 판단하게 된다 |

**도입 전에 이 정책부터 정하라.** 정하지 않고 시작하는 것이 가장 나쁜 선택이다.

### 9.6 생성 코드가 코드베이스 전체에 미치는 영향

2023년부터 2026년까지 코드 변경 6억 2,300만 건을 분석한 자료의 수치다(2026-07-07 보도).

- **코드 중복 81% 증가**(의미 있는 줄이 다섯 줄 이상 연속 반복되는 경우로 측정)
- **이동 커밋(리팩터링 지표) 70% 감소.** 레거시 리팩터링은 2023년 대비 74% 감소
- **오류 은폐 47% 증가**(rescue/catch 블록, 안전 호출 연산자, 빈 껍데기 메서드 밀도로 측정)
- 기능 간 연결성 35% 감소
- AI 보조 커밋이 전체 커밋의 4분의 1

**Figma 변환 코드가 아니라 AI 생성 코드 전반의 통계다.** 안드로이드나 Compose로 한정한 수치가 아니고 상관관계이지 인과관계가 아니다. 원 보고서를 직접 확인하지 못하고 2차 보도로만 봤다.

**그래도 리뷰 기준에 주는 함의는 있다.** 9.1 체크리스트의 "새로 만든 Composable 정의 개수"를 세는 항목이 여기서 나왔다. **중복이 늘어나는 것이 이 방식의 기본 방향이므로, 세지 않으면 알아채지 못한다.**

---

## 10. 함정 사전

증상을 소제목으로 썼다. 자기 문제를 찾아 읽으면 된다. 도구 사용 중 나는 오류(토큰 상한, 401, 빈 노드, 레이트 리밋)는 6.6에 있다.

### "MCP를 붙였는데 React와 Tailwind 코드가 나온다"

**원인은 둘 중 하나다. 먼저 어느 쪽인지 가려야 한다.**

**(가) Code Connect를 붙이지 않았다 — 대부분 이쪽이다.** 연결된 컴포넌트가 없으면 `get_design_context`가 돌려주는 것은 React + Tailwind 꼴의 레퍼런스 코드뿐이다. 이것은 의도된 동작이고 파라미터로 바꿀 수 없다.

→ **대응**: **에이전트가 결과를 Compose + Kotlin으로 번역하게 한다.** Compose 대응 규칙은 Figma가 아니라 프롬프트와 규칙 파일이 책임진다(5.4, 6.3). 도구를 고를 때 "Compose 지원"이라는 표기를 **직접 생성인지 에이전트 번역인지 구분해서** 읽으라.

**(나) Code Connect는 붙였는데 파라미터 값이 틀렸다.** 연결된 컴포넌트가 있으면 그 자리에는 해당 플랫폼 스니펫이 들어온다. 그런데 `clientLanguages`·`clientFrameworks` 값을 틀리게 넣거나 **콤마로 여러 값을 나열하면 Compose 스니펫을 받지 못한다.**

→ **대응**: **6.2.4의 값 표를 그대로 쓰고, 값을 하나만 지정한다.** Compose는 `clientLanguages: kotlin`, `clientFrameworks: jetpack compose`다.

**(나)를 (가)로 오진하기 쉽다.** Code Connect를 붙였는데도 React가 나온다면 파라미터부터 의심하라.

> **조사 과정에서 이 오진이 실제로 일어난 사례가 보고돼 있다.** 콤마로 여러 값을 나열해 스니펫을 못 받고 "Compose 미지원"이라는 잘못된 결론에 이르렀다가, 뒤에 단독 지정으로 성공한 사례를 재현해 원인을 밝힌 기록이다. **공개되지 않은 실측 보고이며 1차 출처로 재확인되지 않았다.**

### "Figma에서 코드를 뽑았는데 갖다 쓸 Compose 컴포넌트가 없다"

**증상**: 팀 디자인 시스템 컴포넌트로 치환할 대상이 없다. 결국 에이전트가 만든 일회용 Composable이 그대로 남는다. 바텀시트, 다이얼로그, 팝업처럼 손이 많이 가는 것일수록 대상이 없다.

**원인**: 디자인 시스템의 Compose 이식이 아직 초기다(5.3 참고). 효과를 본 외부 사례가 성립한 전제는 "팀 디자인 시스템 컴포넌트를 쓰라"고 지시할 대상이 **이미 Compose로 있었다는 것**이다.

**대응**

- 대상 화면을 고를 때 **그 화면이 쓰는 컴포넌트가 Compose로 존재하는지 먼저 확인한다.** 없으면 변환 대상에서 뺀다
- 프롬프트에 "기존 컴포넌트를 먼저 찾아 쓰고, 없으면 새로 만들지 말고 보고하라"를 넣는다
- View로만 있는 컴포넌트를 쓰는 화면은 **변환이 아니라 Compose 이식 과제로 분리한다**

### "Code Connect 문서를 따라 했는데 publish가 마이그레이션 안내를 내고 끝난다"

**원인**: **모든 프레임워크별 파서가 2026-08-17 자로 유지보수 중단됐고, 2026-08-18 배포된 v2.0.0 CLI가 이를 강제한다.** `publish`·`parse`·`create`는 마이그레이션 안내를 내고 종료한다.

**대응**: 5.5.3의 템플릿 파일 방식으로 시작한다. 이미 붙여 놓았다면 5.5.4를 본다.

**판단 문장을 "이제 못 쓴다"가 아니라 "쓰는 방식이 바뀌었다"로 잡아야 한다.** Compose는 계속 지원된다.

### "검색해서 나온 자료를 그대로 따라 했는데 동작하지 않는다"

**증상**: 블로그, 튜토리얼, 심지어 Figma 공식 문서 본문까지 같은 방식을 설명하고 있어 자기가 틀린 줄 안다.

**원인**: 파서 유지보수 중단이 이 문서의 기준일 사흘 전이다. **그 전에 쓰인 자료는 전부 v1 어노테이션 방식을 현재형으로 설명한다. 공식 문서도 마찬가지다.**

- Compose 공식 문서는 상단에만 경고 배너를 달고 본문은 `@FigmaConnect` 예제를 그대로 싣고 있다
- 좌측 내비게이션에서 React·Web Components·SwiftUI·Jetpack Compose 넷이 모두 **Legacy Integration Guides** 그룹으로 내려갔다

**대응**

- **자료를 볼 때 게시일을 먼저 본다.** 이 분야에서 2026년 8월 이전 자료는 Code Connect 부분이 틀렸다고 봐야 한다
- 공식 문서라도 상단 경고문을 읽고 좌측 내비게이션에서 "Legacy" 아래에 있는지 확인한다
- **버전은 문서가 아니라 배포처에서 확인한다.** Gradle Plugin Portal, npm 레지스트리, 저장소 릴리스 페이지가 1차 출처다
- **팀 문서에 확인일을 반드시 적는다.** 이 함정은 이 가이드에도 그대로 적용된다

**버전 예시 하나를 들어 둔다.** Compose Code Connect 문서의 Requirements는 Gradle 플러그인 1.2.9를 적는데, Gradle Plugin Portal의 실제 최신은 **1.4.0(2026-05-28)**이다(확인일 2026-08-20). 다만 **문서의 복사용 코드 블록은 `1.+`를 쓰므로 그대로 복사하면 오히려 최신이 받아진다.** 1.2.9는 "이 버전 이상이면 동작한다"는 최소 요건 표기로 읽는 것이 맞다. 재현 가능한 빌드를 원하면 버전을 고정한다. **다만 신규 도입에는 이 플러그인 자체를 권하지 않는다.**

### "안드로이드 저장소에 TypeScript 파일이 들어온다"

**증상**: Kotlin과 Gradle만 있던 저장소에 `.figma.ts` 파일과 `figma.config.json`이 생긴다. 안드로이드 리뷰어가 TypeScript를 리뷰하게 된다.

**원인**: Template files는 언어 중립을 표방하지만 **저작 언어는 TypeScript/JavaScript로 고정**되어 있다.

**정확히 무엇이 늘고 무엇이 주는지는 5.5.3에 있다.** 핵심은 도구 개수가 아니라 **다루는 언어가 하나에서 둘로 늘어난다는 것**이고, 이것이 일회성 설정 비용이 아니라 **상시 유지보수 비용**이라는 점이다.

**대응**: 담당자를 지정하고, CI 단계를 정하고, 붙일 컴포넌트 수를 미리 정한다(5.5.3).

**도입에서 실제로 걸리는 지점은 기술이 아니라 "이걸 누가 맡느냐"다.**

> 이 전환을 실제로 겪은 안드로이드 팀의 증언을 찾지 못했다. 위 내용은 공식 문서와 CHANGELOG에서 읽어 낸 요건 정리이지 실측 부담이 아니다.

### "Code Connect 매핑을 붙였는데 프롭이 반영되지 않는다 — 에러는 안 난다"

**증상**: 정밀 매핑이 적용되지 않는다. **에러는 나지 않는다.** 단순 경로 매핑으로 바뀐 채 정상 동작처럼 보인다.

**원인**: `add_code_connect_map`의 `template` 파라미터가 서버측 기능 플래그에 걸려 있다. 문서 표현이 "Gated behind a server-side feature flag — falls back to a simple mapping when disabled"다. **계정에서 열려 있지 않으면 실패가 아니라 조용한 하향 조정이 일어난다.**

**왜 위험한가**: 실패라면 알아채고 고친다. 이건 무언의 품질 저하라 도입 초기에 눈치채기 어렵다. "붙였는데 왜 생성 코드가 우리 컴포넌트를 안 쓰지"라는 증상으로만 나타나고, 원인을 프롬프트나 파일 정돈에서 찾다가 시간을 버린다.

**대응**

- **도입 체크리스트에 "우리 계정에서 `template` 파라미터가 열려 있는지 확인"을 넣는다.** 설정을 마친 뒤가 아니라 시작 전에 확인할 항목이다
- 매핑을 붙인 직후 **한 컴포넌트로** 프롭이 실제로 반영되는지 검증하고 넘어간다. 전부 붙이고 나서 확인하면 되돌릴 양이 커진다

> 이 플래그가 어떤 조건에서 열리는지 확인하지 못했다. 실제로 이 문제를 겪은 사례 보고도 없다. **문서에 적힌 동작에서 끌어낸 예측이다.**

### "생성 코드에 `Color(0xFF...)`가 그대로 들어간다"

**원인**: 두 가지가 겹친다. Figma 쪽에 의미 기반 변수가 없으면 에이전트는 그 파란색이 왜 `primary`인지 알 수 없다. 그리고 팀 디자인 시스템을 명시적으로 알려 주지 않으면 자동으로 감지되지 않는다.

**8.9에 적었듯 이것은 사고가 아니라 기본 동작이다.**

**대응**

- Figma Variables를 원시값과 의미 이름 두 계층으로 정리한다(4.2). 이것이 선행 조건이다
- 프롬프트에 우선순위를 명시한다 — "기존 컴포넌트를 먼저 찾고, 의미 기반 변수를 우선 쓰고, 새 레이어를 만들기 전에 시스템 자산 재사용을 우선하라"
- **1차 생성과 토큰 치환을 분리한다**(6.4 예제 4). 한 번에 다 시키는 것보다 결과가 낫다
- 리뷰에서 `Color(0x`를 검색한다

### "다크 모드에서 글자가 보이지 않는다"

**원인**: 색상이 `Color.Black` 같은 고정값으로 들어가 배경만 따라 바뀐다. 위 항목의 결과이지 별개 원인이 아니다. 디자이너가 다크 모드 시안을 그리지 않았다면 Figma 쪽에도 정보가 없다.

**대응**

- 색상을 `colorScheme.onPrimary`처럼 역할 기반으로 참조하게 만든다
- **`@PreviewLightDark`를 붙이고 두 모드를 눈으로 확인한다.** 라이트 기준으로만 확인되고 머지되는 것을 막는 가장 싼 방법이다
- **Figma 쪽에 다크 모드 Variables 모드가 있는지 먼저 확인한다.** 없으면 다크 대응은 변환 범위 밖이라고 못 박고 별도 작업으로 잡는다

### "접근성 정보가 비어 있다"

**증상**: 이미지와 아이콘에 `contentDescription`이 없다. TalkBack이 "버튼"이라고만 읽는다.

**원인**: **Figma에는 접근성 정보를 담을 자리가 없다.** 레이어 이름은 있지만 그것이 화면 낭독용 설명은 아니다. 생성기는 없는 정보를 만들 수 없다.

**대응**: **변환으로 채울 수 없는 항목이라고 처음부터 규정한다.** 생성 후 사람이 채우는 단계를 절차에 넣는다. 세부는 9.3에 있다.

### "화면 하나를 통째로 시켰더니 유지보수할 수 없는 코드가 나왔다"

**증상**: 단위 컴포넌트는 잘 나오는데 화면을 통째로 시키면 결과가 무너진다. 이미지와 배경색이 여럿 섞인 복잡한 디자인에서 두드러진다. 보고된 증상은 이렇다.

- 가운데 있어야 할 이미지가 위쪽에 붙었다. 고치려면 프롬프트를 한 번 더 넣어야 했다
- Figma에 분명히 있는 패딩이 빠지거나 배경색이 적용되지 않았다
- 조건부 렌더링이나 데이터 로딩 같은 로직이 단일 상태로 눌렸다

**대응**

- **작업 단위를 컴포넌트로 쪼갠다.** 화면 하나를 한 번에 시키지 않는다. 6.4 예제 2로 먼저 지도를 받는다
- **상태와 로직은 변환 범위에서 뺀다.** 생성물은 상태 없는 UI 껍데기까지로 한정하고 ViewModel 연결은 사람이 한다
- **결과를 원본과 겹쳐 보는 확인 단계를 넣는다**

### "재생성했더니 손으로 고친 것이 사라졌다"

9.5에 정책 선택지가 있다. **도입 전에 정하라.**

### "같은 버튼이 화면마다 다른 Composable로 생긴다"

**원인**: Code Connect가 없으면 모델은 코드베이스에 무엇이 있는지 모른다. **Code Connect가 있어도 완전히 막히지는 않는다** — 한 벤더 평가는 "Code Connect가 컴포넌트를 안내해도 AI가 여전히 일회성 스타일을 창의적으로 만들어 낼 수 있다"고 적었다(경쟁 제품을 파는 곳이라 비판 방향으로 치우쳤을 수 있다).

**대응**

- **프롬프트에서 쓸 컴포넌트를 사람이 지정한다**(6.4 예제 3). 가장 확실하다
- **리뷰에서 새로 생긴 Composable 정의를 세어 본다.** 늘어나면 재사용이 실패한 것이다

**참고할 만한 구조가 하나 있다.** 웹(React) 쪽에는 에이전트 플러그인이 **대화 시작 시점에 어떤 컴포넌트 세트를 쓸지 강제로 묻는** 방식을 택한 사례가 있다. 프롬프트에 매번 적는 것보다 빠뜨릴 여지가 적다. 안드로이드에 그대로 옮길 수는 없지만, **재사용 대상을 "요청"이 아니라 "선택 강제"로 만든다**는 발상은 옮길 수 있다.

### "문자열이 코드에 박혀 다국어가 막힌다"

**대응**: 프롬프트에 "표시 문자열은 전부 `stringResource`로 빼고 `strings.xml` 항목을 함께 만들라"를 넣는다. **리뷰에서 잡기보다 규칙 파일에 넣어 생성 단계에서 막는 편이 싸다.**

> **Compose 생성 코드에서 문자열 하드코딩이 실제로 보고된 사례를 찾지 못했다.** 위 대응은 Android의 일반적인 문자열 관리 기준에서 끌어온 것이다.

### "도구를 붙였는데 스크린샷 붙여넣기와 차이가 없다"

**원인**: 변환기가 읽을 구조가 파일에 없다. Auto Layout이 없으면 위치 정보만 남고, 변수가 없으면 색상값만 남고, 컴포넌트가 아니면 재사용 단서가 없다.

**대응**

- **도구 도입보다 파일 정돈을 먼저 잡는다.** 순서를 뒤집으면 도구 탓을 하게 된다
- 전체 파일을 한 번에 정돈하려 하지 않는다. **변환 대상으로 정한 화면의 파일부터** 정돈한다
- 정돈 상태를 측정하는 도구가 있다. `Figxed Design System Audit`은 디자인 시스템 토큰에 묶이지 않은 하드코딩 값을 찾아 적용률을 보여 준다

### "워크플로를 얹어 둔 도구가 사라진다"

7.7에 연표와 대응이 있다. 요지는 하나다 — **도구가 사라져도 남는 것에 먼저 투자한다.**

### 근거를 찾지 못해 함정으로 쓰지 않은 것

추측으로 채우면 독자가 없는 문제를 대비하게 되므로 아래는 함정 항목에 넣지 않았다.

- **절대 좌표와 고정 크기 때문에 다른 화면 크기에서 깨진다** — 이미지 위치가 틀어진 사례와 웹에서 반응형이 적용되지 않은 사례는 확인했다. 그러나 **Compose 생성 코드가 실제로 절대 좌표로 떨어져 화면 크기 대응이 깨졌다는 구체적 보고는 찾지 못했다.** 개연성은 있으나 사례가 없다
- **디자이너가 픽셀 단위로 맞춘 값이 실제 기기에서 어긋난다** — 사례를 찾지 못했다
- **초기 속도는 빨라졌지만 유지보수 비용이 늘어 전체 시간이 줄지 않는다** — 방향이 같은 통계는 있으나(9.6) **Figma 변환에 한정한 전후 비교는 없다**
- **디자이너와 개발자가 서로 상대가 정리해야 한다고 여긴다** — 실제로 보고된 사례를 찾지 못했다

---

## 11. 팀 도입 로드맵

각 단계에 **성공 신호**와 **중단 판단 기준**을 함께 적었다. 중단 기준에 걸리면 다음 단계로 가지 않는다.

### 1단계 — 하루 안에 끝낸다

| | |
|---|---|
| **할 일** | ① 3.1로 플랜과 시트를 확인한다 ② 6.2로 MCP를 설치한다 ③ 이미 Compose로 있는 디자인 시스템 컴포넌트 **하나**를 골라 6.4 예제 1로 변환해 본다 |
| **성공 신호** | 색 변수 이름이 담긴 대응표를 받았고, 나온 코드가 프로젝트에서 컴파일된다 |
| **중단 판단** | 시트가 View·Collab이면 여기서 멈추고 시트 상향을 요청한다. 월 6~20회로는 아무것도 못 한다 |

**이 단계에서 무엇이 안 되는지가 드러난다.** 대응표에 변수 이름이 하나도 없고 hex만 나온다면 4장의 파일 정돈이 선행 과제라는 뜻이다.

### 2단계 — 첫 주

| | |
|---|---|
| **할 일** | ① 5.4·6.3의 규칙 파일을 프로젝트에 넣는다 ② 9.1 체크리스트를 PR 템플릿에 붙인다 ③ 대상 화면 3~5개를 고른다 — **디자인 시스템 컴포넌트가 Compose로 있는 화면만** ④ 9.5의 재생성 정책을 정한다 |
| **성공 신호** | 규칙 파일을 넣기 전과 후의 출력을 비교해 하드코딩 항목이 눈에 띄게 줄었다 |
| **중단 판단** | 후보 화면을 고르려 했는데 **Compose 컴포넌트가 있는 화면이 없다면** 이 도입은 이르다. 디자인 시스템 Compose 이식이 먼저다 |

### 3단계 — 첫 달

| | |
|---|---|
| **할 일** | ① 4.9 체크리스트를 디자이너와 협의한다 ② 대상 화면의 Figma 파일부터 정돈한다 ③ 8.7.2의 색 변수 → `ColorScheme` 역할 매핑표를 만든다 ④ `codeSyntax.ANDROID`를 채울지 협의한다 |
| **성공 신호** | 매핑표가 완성되어 2차 패스(6.4 예제 4)에서 사람이 판단할 것이 거의 없어졌다 |
| **중단 판단** | 디자이너 쪽에서 파일 정돈에 착수할 여력이 없다면, **도구 도입 범위를 "값 확인용"으로 낮추고** 기대치를 다시 잡는다 |

**디자이너 조직과 파일 준비 규약을 협의할 자리를 만들고 4.9 체크리스트를 들고 가라.** 개별 요청을 반복하는 것보다 한 번에 합의하는 편이 빠르다. 디자인 도구 쪽에서 MCP나 디자인 시스템 관련 논의가 열린다면 그 자리를 쓰는 것이 가장 싸다.

### 4단계 — 3개월

| | |
|---|---|
| **할 일** | ① 효과를 측정한다 — 화면당 소요 시간, 리뷰에서 잡히는 항목 수, 새로 생긴 Composable 정의 개수 ② Organization 이상이면 Code Connect UI 매핑을 리프 컴포넌트(Button, Text, Icon, Input, Badge)부터 붙인다 ③ 9.4의 스크린샷 테스트 도입을 판단한다 |
| **성공 신호** | 리뷰에서 잡히는 항목이 줄고, 새로 생기는 Composable 정의가 늘지 않는다 |
| **중단 판단** | 리뷰 시간이 줄지 않고 중복 Composable이 계속 늘어난다면, **변환 범위를 더 작은 단위로 좁히거나 도입을 접는다** |

**리프 컴포넌트부터 매핑하는 이유**: Button, Text, Icon, Input, Badge 다섯 개가 화면 전체에 반복해서 나오므로 효과가 가장 크다.

### Code Connect는 이번 스프린트에 되는 일이 아니다

Organization 이상 플랜이 아니라면 **플랜 전환에 결재 리드타임이 붙는다.**

**전환 작업 자체는 짧다. 그 앞에 붙는 결재 기간이 일정을 지배한다.** 예산 승인 절차가 있는 조직이라면 그 기간을 먼저 확인하고 역산하라.

**전환을 정당화할 사유가 Code Connect 하나뿐인지도 따져 보라.** 조직 전용 플러그인 배포처럼 Organization 이상에서만 열리는 기능이 여럿이다(7.2, 7.5 참고). 함께 묶으면 승인 근거가 두꺼워진다.

**전환을 검토한다면 함께 대비할 것**: 플랜을 전환할 때 **시트 등급이 초기화될 수 있다. 전환 전에 현재 시트 배정을 기록해 두고, 전환 후 재할당 계획을 세워라.**

**그래서 로드맵의 순서가 이렇게 된다.** Code Connect를 기다리며 아무것도 하지 않는 것이 가장 나쁘다. 1~3단계는 플랜과 무관하게 지금 할 수 있고, 거기서 얻는 것(정돈된 Figma 파일, 의미 기반 Variables, Compose로 이식된 컴포넌트, 리뷰 기준)은 **어떤 도구를 쓰든 값이 유지된다.**

### 효과를 측정할 때 함께 셀 것

수치를 제시한 사례들이 절약분만 세고 새로 생기는 일을 세지 않았다(2.4). 같은 실수를 하지 않으려면 아래를 함께 센다.

| 세는 것 | 왜 |
|---|---|
| 화면·컴포넌트 하나당 소요 시간 | 절약분 |
| 그중 리뷰가 차지하는 비율 | 확인된 사례에서 리뷰가 절반 이상이었다 |
| Figma 파일 정돈에 든 시간 | 준비 비용. 측정된 자료가 없다 |
| 매핑표·규칙 파일 갱신에 든 시간 | 상시 비용 |
| 새로 생긴 Composable 정의 개수 | 중복이 쌓이는지 |
| 재생성으로 날아간 수정량 | 정책이 작동하는지 |

**홍보 문구와 실사용 증언을 구분하라.** 도구 마켓플레이스 소개에 "95%+ 규격 준수", "픽셀 퍼펙트", "75% 단축" 같은 표현이 여럿 나온다. **판매 페이지의 자기 주장이며 측정 근거가 없다.**

---

## 부록 A: 도구별 상세

각 항목의 판정 기준은 3.4에 있다. **출력 샘플을 확보하지 못했으므로 코드 품질은 전부 확인불가다.**

### A-1. 코딩 에이전트 + Figma MCP — 조건부(권장 경로)

- **동작 방식**: Figma 원격 MCP 서버를 등록하고 OAuth로 인증한 뒤, 노드 링크를 주고 구현을 요청한다. Figma 공식 스킬을 설치하면 `get_design_context` 호출 전에 `figma-design-to-code` 스킬이 먼저 걸린다
- **요건**: Figma 플랜 무관(원격), Dev·Full 시트 권장. 에이전트 구독 비용 별도
- **디자인 시스템 연동**: 도구가 아니라 프로젝트 준비 상태에 달려 있다. 규칙 파일과 Code Connect가 결정한다
- **한계**: 화면 하나가 커지면 `get_design_context`가 실패하거나 응답이 잘린다. **화면 단위가 아니라 컴포넌트 단위로 끊는 것이 전제다**
- **클라이언트별 차이**: Cursor는 채팅창에서 `/add-plugin figma`로 설치하고 OAuth로 연결한다. VS Code + Copilot, Windsurf, Zed도 설정 파일 형식만 다르고 절차는 같다
- **흔한 실패 네 가지**: 만료·범위 부족 토큰으로 인한 401, 잘못된 노드 ID로 빈 레이어 트리, Code Connect 매핑 미게시로 인한 일반적 코드, 설정 파일이 워크스페이스 루트에 없어 도구를 못 찾는 문제
- **판정**: **조건부.** 출력 샘플을 확인하지 못했으므로 첫 화면 하나로 직접 검증한 뒤 확대하라

### A-2. Gemini in Android Studio — 조건부

7.3에 상세가 있다. 요지만 적는다.

- **입력이 이미지뿐이라 Auto Layout 규칙·Variant 구조·토큰 이름이 전달되지 않는다**
- Android Studio Otter 3 Feature Drop(2026-01)에 들어갔다. 이미지 첨부는 Gemini 무료 등급에서도 쓸 수 있다
- 데이터 처리 정책을 확인하지 못했다

### A-3. Figma Dev Mode 코드 스니펫 — 조건부(값 확인용)

- Dev Mode의 Code 영역은 CSS(웹), SwiftUI 또는 UIKit(iOS), **Compose 또는 XML(Android)**을 기본 제공한다. 오른쪽 위 드롭다운에서 언어를 고른다
- **요건**: 모든 유료 플랜 + Full 또는 Dev 시트. Starter에서는 쓸 수 없다
- **한계**: 공식 문서도 이 코드가 실무에 바로 쓸 수 있다고 말하지 않는다. **선택 레이어의 값을 옮겨 적은 것이므로 계층 구조, 상태 끌어올리기, 컴포넌트 분리, 프로젝트 테마 연결이 없다.** 8장 대응표에서 채워지는 범위는 스타일과 타이포그래피의 **값 부분**뿐이다
- 서드파티 codegen 플러그인을 설치하면 같은 드롭다운에 항목이 추가된다(7.5)

### A-4. Code Connect — 조건부(Organization/Enterprise + Dev·Full 시트)

**요건: Organization 또는 Enterprise 플랜의 Dev 또는 Full 시트, 그리고 팀 라이브러리에 게시된 컴포넌트(확인일 2026-08-20).** 플랜만 맞고 시트가 View·Collab이면 쓸 수 없다. 전체 절차는 5.5에 있다.

부록에서는 판별법만 적는다.

**어떤 자료나 도구가 "Code Connect 지원"이라고만 적었다면 v1인지 v2인지 확인해야 판정이 선다.** 구분은 겉으로 드러난다.

| 신호 | 어느 쪽인가 |
|------|-----------|
| `.figma.tsx` 파일, `figma.connect()` 호출 | v1 파서 (유지보수 중단) |
| `@FigmaConnect`, `@FigmaProperty`, `@FigmaVariant`, `@FigmaChildren` 어노테이션 | v1 파서 (유지보수 중단) |
| `com.figma.code.connect` Gradle 플러그인 + `code-connect-lib` | v1 파서 (유지보수 중단) |
| `.figma.ts` 파일, `figma.code` 태그드 템플릿 | v2 템플릿 (유지보수 중) |
| `figma.config.json`의 `codeConnect` 객체 | v2 템플릿 (유지보수 중) |
| MCP `add_code_connect_map` / `send_code_connect_mappings`에 `label: "Compose"` | v2 경로 |

**2026-08-20 시점에 v2 템플릿을 실제로 만들어 내는 것으로 확인한 도구는 Figma 공식 `figma-code-connect` 스킬 한 가지뿐이다.** 이 스킬은 `.figma.tsx` 출력을 거부한다. v2 템플릿을 지원한다고 밝힌 서드파티 도구는 찾지 못했다.

**배포 상태**(확인일 2026-08-20)

| 아티팩트 | 최신 버전 | 최종 배포 |
|----------|-----------|-----------|
| CLI `@figma/code-connect` | **2.0.0** | 2026-08-18 |
| Gradle 플러그인 `com.figma.code.connect` | 1.4.0 | 2026-05-28 |
| 라이브러리 `code-connect-lib` | 1.1.3 | 2024-09-13 |

`code-connect-lib`가 2년 가까이 1.1.3에 머물러 있었다. Compose 어노테이션의 실제 정의가 들어 있는 아티팩트가 이것이다. **다만 문서가 요구하는 버전이 곧 최신이므로 라이브러리 쪽에는 버전 지체 문제가 없다.**

Compose 지원 이력이다. GitHub 이슈 #22 "Support for Jetpack Compose"가 2024-04-18에 등록되고 2024-08-20에 종료됐다. v1.0.0(2024-06-19) 릴리스 본문에 "Added support for Android Jetpack Compose"가 있다.

### A-5. 직접 만든 Plugin API 토큰 동기화 — 조건부

7.2에 상세가 있다. **Professional 플랜 조직에서 Code Connect를 대신할 수 있는 사실상 유일한 자체 경로다.**

**합리적인 조건 세 가지가 겹칠 때 검토한다**: 디자인 시스템이 이미 정돈되어 있고, 화면 수가 많아 반복 이득이 크고, 보안 정책상 디자인 데이터를 외부로 보낼 수 없을 때.

**유지보수 부담이 두 방향에서 온다** — Figma 쪽 API·데이터 모델 변경과 Compose 쪽 API 변경. **담당자가 빠지면 그대로 멈춘다.**

**최소 구현 범위를 어디에 두느냐가 성패를 가른다.** 화면 레이아웃 전체를 생성하려 들면 Auto Layout 조합, Constraints, Variant 상태를 전부 다뤄야 하고 이는 Relay가 실패한 지점이다. **Variables를 읽어 Kotlin 상수와 `MaterialTheme` 정의로 떨구는 범위는 입력이 정형이고 출력이 단순해서 유지된다.**

> Figma→Compose 자체 변환기를 만들어 공개한 안드로이드 팀 사례를 찾지 못했다. 웹 프런트엔드의 토큰 자동화 사례만 확인했다.

### A-6. 상용 변환 서비스 — 전부 비권장

| 서비스 | Compose | 가격(확인일 2026-08-20) | 판정 근거 |
|--------|---------|------------------------|----------|
| **Builder.io Visual Copilot** | **주장만 확인** | Free $0(1인, 최대 5인, Agent 크레딧 일 15·월 60) / Pro **$24**·인·월(월 500 크레딧, 초과 500당 $25) / Team **$40**·인·월(스페이스당 최대 20인) / Enterprise 별도 견적 | 블로그는 "production-ready Jetpack Compose code"를 표방하지만 제품 문서 지원 목록에 Compose가 없다. 변환 구조인 Mitosis 컴파일러의 공식 타깃 목록에도 없다 |
| **Codia AI** | 표방 | 무료 월 5 크레딧 / Starter 인당 월 $49 / Ultra 월 $120~200 (3자 리뷰 사이트 경유. **벤더 페이지로 재확인 필요**) | 확인 가능한 출처가 자사 문서와 자사 계정 기고문에 몰려 있다 |
| **Anima** | **미지원** | 조사하지 않음 | React, Vue, HTML 전용 |
| **Locofy.ai** | **미지원** | 조사하지 않음 | React Native는 지원하므로 "Android 지원"과 혼동하기 쉽다 |
| **FigmaForge** | 표방(KMP Compose) | 신규 200포인트 무료. 유료 티어 미공개 | 근거가 자사 랜딩 페이지뿐이다. 게시 2026-03-22, 창업자 1인 명의. 코드 샘플·스크린샷·사례가 없다 |

**가격은 가장 빨리 낡는 항목이다.** 위 값은 2026-08-20 확인값이고 Builder.io만 벤더 가격 페이지로 직접 확인했다.

**넷 모두 디자인 파일을 외부 서버로 보낸다.** 보관 기간과 학습 사용 여부에 대한 공개 진술을 찾지 못했다.

### A-7. Figma 플러그인·오픈소스 — 비권장

| 항목 | 상태 |
|------|------|
| **Figma to Compose**(커뮤니티 플러그인) | 제작자가 설명 첫 줄에 "(beta, code won't exactly match input)"이라고 적었다. 대응 저장소 `CaelumF/FigmaToCompose`의 마지막 커밋이 **2022-08-28**. 별 450개, 열린 이슈 9개, 아카이브 표시 없음 |
| **FigmaToCompose**(GitHub) | **라이선스 파일이 없다**(`gh api` 조회 결과 `null`). 팀 포크 대상이 아니다 |
| **Figma2Android** | 유료 개인 플러그인. 월 $5부터라는 표기가 검색 결과에 보이나 판매 페이지 본문을 확인하지 못했다. 최종 갱신일·설치 수·리뷰 미확인 |

**플러그인의 최종 갱신일과 설치 수를 커뮤니티 페이지에서 추출하지 못했다.** 유지보수 상태 판정이 그만큼 약하다.

### A-8. 단종·방향 전환

| 항목 | 상태 |
|------|------|
| **Relay for Figma** | Google이 만들던 Figma→Compose 공식 경로. **2025년 상반기에 사실상 중단된 것으로 알려져 있다(3자 자료 기준, Google 공식 공지 미확인).** 디자이너가 Figma 컴포넌트에 레이아웃·스타일·동적 콘텐츠·인터랙션 정보를 주석으로 달아 패키지로 내보내면 개발자가 Android Studio 플러그인으로 가져오는 구조였다 |
| **DhiWise** | 2025년 중반 Rocket.new로 사명과 제품을 바꿨다. 애초에 Compose를 출력하지 않았다 |

**Relay가 왜 실패했는가**: 공식 종료 사유 발표는 확인하지 못했다. 다만 구조적 원인은 남은 자료에서 읽힌다. **디자이너가 Figma 쪽에서 별도의 주석 작업을 해야 결과가 나오는 구조였고, 그 작업은 디자이너에게 직접적인 이득이 없다.** 도구가 요구하는 협업 규약을 조직이 계속 지켜야만 작동하는 방식이었다.

---

## 부록 B: 참고 자료

모두 2026-08-20 확인이다. 링크 107건을 전수 요청해 죽은 링크가 없음을 확인했다. Figma 커뮤니티 플러그인 페이지 2건은 기본 User-Agent에 403을 반환하지만 브라우저 UA로는 정상 응답한다.

### Figma MCP 서버

- Figma MCP server 안내 — <https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Figma-MCP-server>
- 개발자 문서 — <https://developers.figma.com/docs/figma-mcp-server/>
- 도구와 프롬프트 — <https://developers.figma.com/docs/figma-mcp-server/tools-and-prompts/>
- **웹 코드가 나오는 이유** — <https://developers.figma.com/docs/figma-mcp-server/server-returning-web-code/>
- **MCP가 하는 일과 에이전트가 하는 일** — <https://developers.figma.com/docs/figma-mcp-server/mcp-vs-agent/>
- **접근 요건과 레이트 리밋** — <https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/>
- Code Connect 연동 — <https://developers.figma.com/docs/figma-mcp-server/code-connect-integration/>
- Claude Code 설정 — <https://help.figma.com/hc/en-us/articles/39888612464151-Claude-Code-and-Figma-Set-up-the-MCP-server>
- MCP 클라이언트 카탈로그 — <https://www.figma.com/mcp-catalog/>
- 공식 스킬 저장소 — <https://github.com/figma/mcp-server-guide>
- **공식 스킬 설치 안내** — <https://help.figma.com/hc/en-us/articles/39166810751895-Figma-skills-for-MCP>
- MCP 응답 토큰 상한(Anthropic) — <https://docs.claude.com/en/docs/claude-code/mcp>

### Code Connect

- 개요와 플랜·시트 요건 — <https://developers.figma.com/docs/code-connect/>
- **템플릿 마이그레이션 가이드** — <https://developers.figma.com/docs/code-connect/templates-migration-guide/>
- 템플릿 파일 — <https://developers.figma.com/docs/code-connect/template-files/>
- Template API — <https://developers.figma.com/docs/code-connect/template-api/>
- 설정 파일 — <https://developers.figma.com/docs/code-connect/api/config-file>
- 빠른 시작 — <https://developers.figma.com/docs/code-connect/quickstart-guide/>
- **Code Connect UI 설정** — <https://developers.figma.com/docs/code-connect/code-connect-ui-setup/>
- Compose 연동(레거시 어노테이션 방식) — <https://developers.figma.com/docs/code-connect/compose/>
- 저장소·CHANGELOG — <https://github.com/figma/code-connect>
- Gradle 플러그인 — <https://plugins.gradle.org/plugin/com.figma.code.connect>

### Figma REST·Plugin API

- REST API 개요 — <https://developers.figma.com/docs/rest-api/>
- 스코프 — <https://developers.figma.com/docs/rest-api/scopes/>
- 파일 엔드포인트 — <https://developers.figma.com/docs/rest-api/file-endpoints/>
- 레이트 리밋 — <https://developers.figma.com/docs/rest-api/rate-limits/>
- **Variables(Enterprise 전용)** — <https://developers.figma.com/docs/rest-api/variables/>
- 스펙 원본 — <https://github.com/figma/rest-api-spec>
- Plugin 매니페스트 — <https://developers.figma.com/docs/plugins/manifest/>
- codegen 플러그인 — <https://developers.figma.com/docs/plugins/codegen-plugins>
- `CodeSyntaxPlatform` — <https://developers.figma.com/docs/plugins/api/CodeSyntaxPlatform/>

### Figma 사용법

- Auto layout 안내 — <https://help.figma.com/hc/en-us/articles/31289464393751-Guide-to-auto-layout>
- Auto layout 속성 — <https://help.figma.com/hc/en-us/articles/360040451373-Explore-auto-layout-properties>
- Constraints — <https://help.figma.com/hc/en-us/articles/360039957734-Apply-constraints-to-define-how-layers-resize>
- 텍스트 속성 — <https://help.figma.com/hc/en-us/articles/360039956634-Explore-text-properties>
- 레이어 효과 — <https://help.figma.com/hc/en-us/articles/360041488473-Apply-effects-to-layers>
- 변수 모드 — <https://help.figma.com/hc/en-us/articles/15343816063383-Modes-for-variables>
- 변수 안내 — <https://help.figma.com/hc/en-us/articles/15339657135383-Guide-to-variables-in-Figma>
- 컴포넌트 네이밍 — <https://help.figma.com/hc/en-us/articles/360038663994-Name-and-organize-components>
- **시트 관리(플랜·시트 확인)** — <https://help.figma.com/hc/en-us/articles/360039960434>
- Dev Mode 코드 스니펫 — <https://help.figma.com/hc/en-us/articles/15023202277399-Use-code-snippets-in-Dev-Mode>

### Jetpack Compose

- **2026년 8월 릴리스(compileSdk 37, AGP 9.1.1)** — <https://android-developers.googleblog.com/2026/08/jetpack-compose-august-2026-release.html>
- BOM 매핑 — <https://developer.android.com/develop/ui/compose/bom/bom-mapping>
- Modifier — <https://developer.android.com/develop/ui/compose/modifiers>
- 목록 — <https://developer.android.com/develop/ui/compose/lists>
- Flow layout — <https://developer.android.com/develop/ui/compose/layouts/flow>
- ConstraintLayout — <https://developer.android.com/develop/ui/compose/layouts/constraintlayout>
- Material 3 디자인 시스템 — <https://developer.android.com/develop/ui/compose/designsystems/material3>
- 그림자 — <https://developer.android.com/develop/ui/compose/graphics/draw/shadows>
- Brush — <https://developer.android.com/develop/ui/compose/graphics/draw/brush>
- 문단 스타일 — <https://developer.android.com/develop/ui/compose/text/style-paragraph>
- 폰트 — <https://developer.android.com/develop/ui/compose/text/fonts>
- 이미지 로딩 — <https://developer.android.com/develop/ui/compose/graphics/images/loading>
- 상태 호이스팅 — <https://developer.android.com/develop/ui/compose/state-hoisting>
- CompositionLocal — <https://developer.android.com/develop/ui/compose/compositionlocal>
- 확장 가능한 콘텐츠(접근성) — <https://developer.android.com/develop/ui/compose/accessibility/scalable-content>
- 리소스 — <https://developer.android.com/develop/ui/compose/resources>
- Vector Asset Studio — <https://developer.android.com/studio/write/vector-asset-studio>
- 그리드와 단위 — <https://developer.android.com/design/ui/mobile/guides/layout-and-content/grids-and-units>
- Android Studio Otter 3 Feature Drop — <https://developer.android.com/studio/releases/past-releases/as-otter-3-feature-drop-release-notes>
- 이미지로 UI 생성 — <https://developer.android.com/studio/gemini/generate-ui-with-images>
- Android Studio MCP 서버 추가 — <https://developer.android.com/studio/gemini/add-mcp-server>

### 그 밖

- Tailwind 테마(`--spacing`) — <https://tailwindcss.com/docs/theme>
- Style Dictionary 내장 포맷 — <https://styledictionary.com/reference/hooks/formats/predefined/>
- Android Vector Drawable 플러그인 — <https://github.com/Ashung/android-vector-drawable-figma>
- Builder.io 가격 — <https://www.builder.io/pricing>
- Grindr 안드로이드 사례 — <https://www.grindr.com/blog/why-i-stopped-writing-simple-view-components>
- SK플래닛 사례(웹) — <https://devocean.sk.com/blog/techBoardDetail.do?ID=167571>
- Material 3 테마 감사 — <https://www.ivanmorgillo.com/2026/06/02/how-to-build-theme-audit-material-design-3-claude-code/>
- AI 코드 유지보수성 통계 — <https://leaddev.com/ai/code-maintainability-plummets-in-the-ai-coding-era>
- Figma 포럼 — `get_design_context` 프레임워크 스레드 53081, 재생성 스레드 40975

---

## 부록 C: 미확인·검토 필요 항목

**이 문서가 무엇을 모르는지 적는다.** 아래 항목은 이 가이드가 근거로 쓰지 않았거나, 미확인 표시와 함께 실은 것들이다.

### C-1. 이 문서 전체에 걸린 두 가지 한계

1. **Figma 유료 계정 없이 작성했다.** MCP 도구를 한 번도 실제로 호출하지 못했고, 어떤 도구로도 Compose 출력 샘플을 뽑아 보지 못했다. **3.4 비교표의 코드 품질이 전부 확인불가인 이유이고, 어떤 도구도 무조건 권장으로 올리지 못한 이유다.** 6.5의 "받게 되는 코드" 예제도 실제 출력이 아니라 8.9의 오역 목록으로 구성한 것이다.
2. **코드 예제를 컴파일하지 않았다.** Android SDK와 Gradle이 없는 환경에서 작성했다. 함수·파라미터 이름과 타입은 배포 아티팩트에서 확인했으므로 시그니처 오류는 없다고 보아도 되지만, **import 누락이나 스코프 오류가 남아 있을 수 있다.**

### C-2. 계정·플랜이 있어야 확인할 수 있는 것

| # | 항목 | 왜 확인 못 했나 | 확인 방법 |
|---|------|----------------|----------|
| 1 | MCP 도구의 실제 응답 스키마 | Figma 유료 계정 없음 | 계정으로 직접 호출 |
| 2 | `get_design_context`의 `format`·`query` 파라미터 값과 동작 | 파라미터 상세가 도구 설명 안에만 있고 웹 문서에 없다 | MCP 서버에 연결해 `tools/list` 응답을 본다. **`format`이 출력 형태를 바꾸는 것이라면 2.1의 결론이 달라질 여지가 있다. 우선 확인 대상이다** |
| 3 | `get_variable_defs`의 원격 서버 지원 여부 | 실호출 불가. 1차 출처(Figma 공식 문서)는 원격 지원 쪽이고 3차 가공물만 데스크톱 전용이라 단정한다 | 원격 서버에서 직접 호출 |
| 4 | 데스크톱 서버의 도구 목록과 원격과의 실제 차이 | 로컬 포트 3845가 닫혀 있었다 | 데스크톱 앱 + Dev/Full 시트 |
| 5 | Code Connect UI가 Compose를 매핑했을 때 자동 생성하는 스니펫의 모양 | Organization/Enterprise 플랜 필요 | 해당 플랜 계정 |
| 6 | `add_code_connect_map`의 `template` 파라미터가 우리 계정에서 열려 있는지 | 서버측 기능 플래그 | **도입 체크리스트에 넣어 시작 전에 확인**(10장) |
| 7 | Variables 코드 표기(`setVariableCodeSyntax`)의 플랜 요건 | 관리자 화면 접근 불가. 3자 자료가 엇갈린다 | 관리자 계정 |
| 8 | Variables REST API 읽기 요건 | Figma 문서 본문(Full 시트)과 표(Any organization member)가 어긋난다 | Enterprise 계정으로 직접 호출 |
| 9 | Enterprise 플랜의 REST API 티어별 레이트 리밋 수치 | 문서에서 읽어 내지 못했다 | 문서 재확인 |
| 10 | 원격 MCP의 플랜별 분당 상한 | 공식 문서 표의 열 수가 맞지 않는다(헤더 4열, 데이터 3셀) | Figma에 문의하거나 실측 |
| 11 | Figma 플랜별 변수 모드 개수 상한 | 공식 문서가 "플랜에 따라 다르다"고만 적고 숫자를 밝히지 않는다 | Figma에 문의 |
| 12 | 조직 전용(private) 플러그인 배포의 플랜 요건과 절차 | 공식 문구를 확보하지 못했다 | 문서 재확인 |
| 12-1 | Figma 공식 스킬이 설치됐는지 확인하는 절차 | **공식 문서에 확인 절차가 없다.** 6.2.3에 적은 확인 방법 세 가지는 이 가이드의 제안이며 실행해 확인하지 못했다 | 계정으로 직접 설치해 본다 |
| 12-2 | 6.2.4의 `clientLanguages`·`clientFrameworks` 값과 Code Connect `label`의 관계 | 값 표는 **실측 보고(2026-04-02)**이고 외부 검증이 불가능하다. **정식 레이블 표기(`Compose`)와 파라미터 값(`jetpack compose`)이 다르게 확인된 항목**이라, 게시 레이블과 호출 값을 어떻게 맞춰야 하는지 1차 출처로 확정하지 못했다 | 컴포넌트 하나를 게시해 실제 반환값을 확인하고 팀 문서에 확정해 적는다 |
| 12-3 | `get_code_connect_map`이 Compose에서 비어 오는 원인 | 실측 보고로 현상은 확인됐으나 원인과 해소 시점은 미확인이다. **실무 영향은 낮다**(6.2.4) | 계정으로 직접 호출 |

### C-3. 코드를 돌려 봐야 확인할 수 있는 것

| # | 항목 | 상태 |
|---|------|------|
| 13 | Compose 프로젝트에서 `figma connect migrate`를 돌린 결과 | 파서가 `migrate` 전용으로 존치됐고 Kotlin 렌더링 헬퍼가 유지보수되고 있다는 강한 정황은 확보했다. **실행 결과와 생성되는 Kotlin 템플릿 파일의 모양은 미확인이다** |
| 14 | 마이그레이션 후 Gradle 플러그인·`code-connect-lib` 제거 가능 여부 | CHANGELOG 문장에서 끌어낸 추론이며 공식 안내가 아니다 |
| 15 | Compose용 완성 `.figma.ts` 템플릿 예제 | **어느 1차 출처에도 없다.** 게다가 `figma.code`와 `figma.kotlin` 중 어느 것을 써야 하는지 Figma 문서끼리 어긋난다 |
| 16 | Template files의 Kotlin 지원 깊이 | trailing lambda, named argument, `Modifier` 체인을 얼마나 매끄럽게 표현할 수 있는지, **파서 방식과 기능이 동등한지 확인되지 않았다** |
| 17 | Style Dictionary `compose/object`의 실제 출력 | 특히 Figma 다중 모드를 라이트/다크 `ColorScheme` 쌍으로 조립하는 방법 |
| 18 | `create_design_system_rules`가 Android/Compose 스택을 인지하는지 | 미확인 |
| 19 | codegen 플러그인 출력이 MCP 응답에 반영되는지 | 반영되지 않는 것으로 보이나 공식 확인에 실패했다 |
| 20 | 한글 레이어 이름·공백·특수문자가 Kotlin 식별자로 어떻게 변환되는지 | **디자인 파일이 한글 이름을 쓸 가능성이 높다. 직접 실험해야 한다** |
| 21 | v1.4.7의 Gradle 수정이 실제로 문제를 해결했는지 | CHANGELOG에 고쳤다고 적혀 있을 뿐 멀티모듈·Kotlin 2.3·configuration cache 조합에서 돌려 보지 않았다 |
| 21-1 | 5.5.4의 v1 파서 미해결 이슈 셋(#110·#181·#182)이 v2 템플릿에서 해소되는지 | **확인하지 못했다.** 템플릿 방식은 Kotlin 소스를 파싱하지 않으므로 #110은 구조상 사라질 것으로 보이나 확인된 사실이 아니다. **#182(`@Composable` 프로퍼티 매핑 불가)가 Compose 팀에 가장 아픈 항목이므로 우선 확인 대상이다** |
| 21-2 | 5.5.4의 Kotlin 버전 호환 범위(2.0.21 / 2.2.10+ 필요, 2.1.x 비호환) | **실측 보고(2026-04-02)이며 v1 파서 기준이다.** 그 뒤 배포된 v1.4.7·v1.4.9가 Kotlin 호환 문제를 다뤘으므로 범위가 달라졌을 수 있다 |

### C-4. 시각·수치 대조가 필요한 것

| # | 항목 | 상태 |
|---|------|------|
| 22 | Figma blur 반지름 ↔ Compose `Shadow.radius`의 수치 일치 | 시각 대조 필요 |
| 23 | Figma line height ↔ `lineHeight` + `LineHeightStyle` 조합의 실제 텍스트 상자 높이 | 시각 대조 필요 |
| 24 | Figma stroke align별 실제 어긋남 정도 | 시각 대조 필요 |
| 25 | Figma 블렌드 모드 ↔ Compose `BlendMode` 항목별 대조표 | 두 목록을 나란히 비교하지 못했다 |
| 26 | 음수 gap의 그리기 순서 | Figma canvas stacking과 Compose 자식 순서가 겹침 상황에서 어떻게 다른지 확인하지 못했다 |
| 27 | `MaterialExpressiveTheme` 적용 시 컴포넌트 기본값 변화 | 함수 존재는 확인했으나 렌더링 차이는 보지 못했다 |
| 28 | `dropShadow`/`innerShadow`의 도입 버전 | **"Compose UI 1.12.0에 안정 API로 있다"까지가 확인된 범위다.** 낮은 BOM에서 쓸 수 있는지는 해당 버전 아티팩트로 직접 확인해야 한다 |
| 29 | 실험 표시의 함수 단위 확인 | material3 1.4.0의 실험 표시를 파일(`*Kt`) 단위로만 확인했다. 같은 파일 안에서 함수별로 갈리는 경우가 있다 |
| 30 | Compose 1.9 미만 프로젝트를 위한 우회 경로 | 낮은 BOM을 쓰는 프로젝트용 대응표를 별도로 만들지 않았다 |
| 31 | Tailwind 폰트 크기·행간·모서리 반경 표의 개별 수치 | 12개 값을 하나씩 대조하지 않았다. 널리 알려진 값과 어긋나지 않지만 등급을 낮춰 읽어야 한다 |
| 32 | Figma grid auto layout의 트랙 크기 옵션 목록 | Compose `GridTrackSize`와 몇 개 항목이 대응하는지 확정하지 못했다 |

### C-5. 8.9 오역 대응표의 한계

| # | 항목 | 상태 |
|---|------|------|
| 33 | "흔한 오역" 열의 실측 근거 | Tailwind CSS 의미와 Compose API 동작은 1차 출처로 확인했으나 **"에이전트가 실제로 이렇게 틀린다"는 부분은 관찰하지 않았다.** 논리적으로 예측되는 실패 목록이다 |
| 34 | 확신이 서지 않아 뺀 항목 셋 | `grid-cols-*`가 무엇으로 번역되는지, `sticky`/`z-*`의 처리, CSS `transition`·`animation` 계열의 처리. **없는 함정을 적으면 독자가 멀쩡한 코드를 고치므로 넣지 않았다** |

### C-6. 도구·사례 조사의 공백

| # | 항목 | 상태 |
|---|------|------|
| 35 | Builder.io의 Jetpack Compose 출력 실물 | **벤더 블로그만 주장하고 제품 문서 지원 목록에는 없다.** 출력 샘플 미확인 |
| 36 | 상용 서비스(Codia AI, Anima, Locofy.ai, FigmaForge)의 지원 여부와 가격 재확인 | Builder.io만 벤더 가격 페이지로 확인했다 |
| 37 | Relay for Figma 종료일 | **2025-04-30이라는 표기가 3자 자료에서 일치하나 Google 공식 공지를 확인하지 못했다.** 본문에서는 "2025년 상반기 사실상 중단"으로만 썼다 |
| 38 | Gemini in Android Studio의 데이터 처리 정책 | 별도 Data and Privacy 문서에 있다고만 안내된다. **조직의 보안 검토 항목이다** |
| 39 | Figma 플러그인의 최종 갱신일과 설치 수 | 커뮤니티 페이지에서 추출하지 못했다 |
| 40 | Figma2Android의 가격 | 검색 결과에 월 $5 표기가 보이나 판매 페이지 본문을 확인하지 못했다 |
| 41 | v2 템플릿을 지원하는 서드파티 도구 | 찾지 못했다. **파서 유지보수 중단이 사흘 전이라 아직 아무도 따라오지 못한 것으로 보인다.** 재조사 대상 |
| 42 | v1 지원 종료 예정일 | **공개되지 않았다.** 기한이 있는 것처럼도, 무기한인 것처럼도 쓰면 안 된다 |
| 43 | Code Connect v2 전환의 실사용 사례 | **릴리스 후 이틀이라 존재할 수 없는 시점이다.** 한 달쯤 뒤 재조사 대상 |
| 44 | SVG/VectorDrawable → `ImageVector` 변환 도구의 실재와 유지보수 상태 | 확인하지 못했다 |
| 45 | 웹훅 이벤트 종류와 페이로드 스키마 | 자동 에셋 파이프라인 설계에 필요하다 |
| 46 | `GET /v1/files/:key/styles` 및 팀 스타일 엔드포인트의 정확한 경로와 응답 스키마 | 미확인 |
| 47 | 프로토타입 인터랙션이 REST 응답에 담기는 범위 | 미확인 |
| 48 | Figma 앱 언어 환경설정으로 MCP 응답 언어를 바꾸는 우회책 | 2025-12 포럼 정보이며 현재도 유효한지 확인하지 못했다 |

### C-7. 도입 실무 조사의 공백

| # | 항목 | 상태 |
|---|------|------|
| 49 | **철회·실패 사례** | Figma→Compose 변환을 도입했다 접었다고 밝힌 팀을 찾지 못했다. **이 문서의 함정 항목 대부분이 "개별 증상 보고"에서 나왔지 "실패한 도입 사례"에서 나오지 않았다.** **조직 내부 자료에서도 찾지 못했다.** 디자인 시스템 운영 자료는 여럿 있어도 Figma→Compose 변환 워크플로를 도입한 안드로이드 팀의 기록은 없었다 |
| 50 | 규약 도입 비용 | 기존 Figma 파일을 정돈하는 데 드는 작업량을 측정한 자료가 없다 |
| 51 | 생성 코드에 대한 명시적 리뷰·머지 정책 사례 | 생성 코드 표시 규칙(주석·라벨·파일 규칙), 사람 코드와 다른 리뷰 기준, 버그 책임 소재를 명문화한 팀을 찾지 못했다 |
| 52 | 스크린샷 테스트를 머지 게이트로 운영한 사례 | 도구는 확인했으나 이 용도로 쓴 사례가 없다. **9.4는 제안이지 사례가 아니다** |
| 53 | 정돈 수준과 변환 품질의 정량 비교 | 정돈된 파일과 안 된 파일을 같은 조건으로 변환해 비교한 실험 자료가 없다. **인과의 방향도 확인되지 않았다** — 파일이 정돈된 팀은 원래 엔지니어링 역량도 높을 수 있다 |
| 54 | 효과 측정 사례의 산출 근거 | 수치를 제시한 두 사례 모두 표본 크기와 측정 방법을 공개하지 않았다 |
| 55 | AI 코드 유지보수성 통계의 원 보고서 | 2차 보도로만 확인했다. 표본 구성(어떤 저장소, 어떤 언어)도 미확인 |
| 56 | 안드로이드 한정 실사용 자료 세 건 | ProAndroidDev, Medium, 국내 기술 블로그의 Figma MCP 실사용 글이 모두 HTTP 403에 걸려 본문을 읽지 못했다. **안드로이드 한정 자료가 원래 적은데 그중 셋을 놓쳤다.** 조직 내부 자료에서도 대체할 것을 찾지 못했다. **당신 팀이 첫 사례가 될 수 있다. 도입한다면 겪은 것을 기록으로 남겨 달라 — 이 문서의 다음 판이 그것을 재료로 쓴다** |
| 56-1 | 도구 단종으로 워크플로가 실제로 무너진 팀 사례 | Relay 중단 뒤 그 위에 절차를 세웠던 팀이 어떻게 됐는지에 대한 기록을 찾지 못했다. **7.7의 실무 판단 네 가지는 사례가 아니라 단종 사실에서 끌어낸 판단이다** |

### C-8. 이 문서를 다시 조사할 때 우선 볼 것

1. **`get_design_context`의 `format`·`query` 파라미터**(C-2의 2번) — 2장의 결론이 달라질 수 있다
2. **Compose용 완성 `.figma.ts` 예제**(C-3의 15번) — 5.5.3에 남은 가장 큰 빈칸이다
3. **Code Connect v2 전환의 실사용 사례**(C-6의 43번) — 릴리스 한 달 뒤부터 나올 수 있다
4. **실제 MCP 출력 샘플**(C-1) — 8.9 오역 대응표를 관찰 기반으로 교체할 수 있다
5. **한글 레이어 이름 처리**(C-3의 20번) — 도입 초기에 바로 부딪힐 항목이다
6. **6.2.4의 파라미터 값과 레이블 관계**(C-2의 12-2번) — 유일한 근거가 공개되지 않은 실측 보고이고 2026-04-02 기준이다. **10장의 오진 진단과 6.4 예제 7이 이 값 위에 서 있으므로, 계정이 생기면 가장 먼저 확인할 항목이다**
