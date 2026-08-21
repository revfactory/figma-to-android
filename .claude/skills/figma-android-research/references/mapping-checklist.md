# Figma → Jetpack Compose 대응 규칙 체크리스트

아래 대응은 조사 출발점이다. API 시그니처와 안정화 상태는 반드시 공식 문서로 확인하고, 확인한 내용을 기록하라. 대응이 **깨지는 지점**을 찾는 것이 이 조사의 핵심이다.

## 목차

1. [레이아웃](#1-레이아웃)
2. [크기와 제약](#2-크기와-제약)
3. [스타일](#3-스타일)
4. [타이포그래피](#4-타이포그래피)
5. [컴포넌트와 Variant](#5-컴포넌트와-variant)
6. [이미지와 벡터](#6-이미지와-벡터)
7. [테마와 다크 모드](#7-테마와-다크-모드)
8. [대응이 깨지는 지점](#8-대응이-깨지는-지점)
9. [실무 통과 기준](#9-실무-통과-기준)

---

## 1. 레이아웃

| Figma | Compose | 확인할 것 |
|-------|---------|----------|
| Auto Layout 세로 | `Column` | 정렬 파라미터 이름과 기본값 |
| Auto Layout 가로 | `Row` | 상동 |
| Auto Layout 줄바꿈(Wrap) | `FlowRow` / `FlowColumn` | 어느 아티팩트·버전부터 안정 API인가 |
| Auto Layout 아님(절대 배치) | `Box` + `Modifier.offset` | 권장하지 않는 이유를 함께 정리 |
| 간격(item spacing) | `Arrangement.spacedBy()` | 음수 간격, 자동 간격(space between) 대응 |
| 정렬 | `horizontalAlignment` / `verticalAlignment` / `Arrangement` | 주축·교차축이 Figma와 반대로 읽히는 지점 주의 |
| 패딩 | `Modifier.padding()` | 방향별 개별 패딩, 콘텐츠 패딩과의 차이 |
| 스크롤 프레임 | `verticalScroll` / `LazyColumn` | 언제 Lazy를 써야 하는가의 판단 기준 |
| 겹침(Absolute position + z) | `Box` 안 배치 순서 | 그리기 순서 대응 |

**확인 포인트:** Figma의 `space between`은 `Arrangement.SpaceBetween`으로 대응되지만, 고정 높이가 없으면 결과가 달라진다. 이런 조건부 대응을 찾아내라.

## 2. 크기와 제약

| Figma | Compose | 확인할 것 |
|-------|---------|----------|
| Fixed | `Modifier.size()` / `width()` / `height()` | px → dp 변환 규칙 |
| Hug contents | 기본 동작 (`wrapContentSize`) | 명시가 필요한 경우 |
| Fill container | `Modifier.weight(1f)` 또는 `fillMaxWidth()` | 두 가지를 언제 구분해 쓰는가 |
| Min/Max width·height | `Modifier.widthIn()` / `heightIn()` | |
| Constraints (좌우 고정 등) | `ConstraintLayout` / `BoxWithConstraints` | Compose에서 ConstraintLayout을 권장하는가 |
| Aspect ratio | `Modifier.aspectRatio()` | |

**단위 문제를 반드시 확인하라.** Figma의 px 값을 Android의 dp로 그대로 옮기는 관행이 널리 쓰이지만, 디자인 파일이 어떤 배율을 기준으로 그려졌는지에 따라 달라진다. 어떤 전제에서 1:1 대응이 성립하는지, 폰트 크기는 dp가 아니라 sp를 쓰는데 그 차이가 접근성 설정에서 어떤 결과를 낳는지 정리하라.

## 3. 스타일

| Figma | Compose | 확인할 것 |
|-------|---------|----------|
| Fill (단색) | `Modifier.background()` / `Surface(color=)` | 테마 색상 참조로 바꾸는 방법 |
| Fill (그라디언트) | `Brush.linearGradient()` 등 | 각도·스톱 변환 |
| Stroke | `Modifier.border()` | 내부/외부/중앙 stroke 대응 차이 |
| Corner radius | `Modifier.clip(RoundedCornerShape())` | 모서리별 개별 반경, `Shape` 파라미터와의 차이 |
| Drop shadow | `Modifier.shadow()` | Figma 그림자와 시각적으로 어긋나는 정도, elevation과의 관계 |
| Inner shadow / Blur | | Compose에 직접 대응이 있는가. 없으면 우회 방법 |
| Opacity | `Modifier.alpha()` | |
| Blend mode | `Modifier.graphicsLayer` | 지원 범위 |

## 4. 타이포그래피

- Figma Text Style → `TextStyle` / `MaterialTheme.typography` 대응
- 확인할 속성: font family, weight, size, line height, letter spacing, paragraph spacing, text case, decoration
- **line height 대응 방식을 반드시 확인하라.** Figma의 행간 계산과 Compose의 `lineHeight`가 텍스트 상하 여백에서 다르게 동작한다. `includeFontPadding`, `LineHeightStyle` 관련 설정을 확인하라
- 텍스트 자동 크기 조절(auto width / auto height / fixed)의 대응
- 폰트 적용 — Figma의 폰트 이름을 Android 리소스로 연결하는 절차, 가변 폰트 지원
- 텍스트 문자열을 `stringResource`로 빼는 규칙

## 5. 컴포넌트와 Variant

- Figma Component → Composable 함수 대응
- Component Property (Boolean, Text, Instance swap, Variant) → Composable 파라미터 대응. Variant를 enum으로 받을지 sealed interface로 받을지, 개별 boolean으로 받을지의 판단 기준
- Component Set의 조합 폭발을 코드에서 어떻게 다룰 것인가
- Instance override를 어떻게 표현하는가 (slot 파라미터, `content: @Composable () -> Unit`)
- Nested component → 하위 Composable 분리 기준
- **Material 3 컴포넌트와의 대조**: 디자인이 Material 3 컴포넌트에 대응되면 새로 만들지 말고 기존 컴포넌트에 매핑해야 한다. 어떤 Figma 패턴이 어떤 M3 컴포넌트에 해당하는지 정리하라

## 6. 이미지와 벡터

- 벡터 → Vector Drawable → `ImageVector` 경로와 Android Studio 변환 도구
- SVG 변환에서 자주 깨지는 것: 그라디언트, 마스크, 클리핑, 텍스트 요소, 블렌드 모드
- 래스터 이미지 → drawable 밀도별 배치 vs `Coil` 등 원격 로딩
- `painterResource`, `Image`, `Icon`의 사용 구분과 `contentDescription` 규칙

## 7. 테마와 다크 모드

- Figma Variables의 모드 → Compose 테마 전환 대응
- `MaterialTheme.colorScheme` 매핑 — Figma의 의미 기반 색상 이름(surface, onSurface 등)이 정돈되어 있는가에 따라 난이도가 갈린다
- Dynamic color(Material You)와 디자인 지정 색상의 충돌 처리
- 커스텀 디자인 시스템을 쓰는 경우 `CompositionLocal` 기반 테마 구성

## 8. 대응이 깨지는 지점

별도 절로 모아 정리한다. 아래는 조사 시작점이며, 발견한 것을 추가하라.

- Figma에는 있으나 Compose에 직접 대응이 없는 것 (inner shadow, 일부 blend mode, 특정 blur)
- Compose에서 필요하지만 Figma에 정보가 없는 것 (recomposition 경계, 상태 호이스팅, 접근성 semantics, 문자열 리소스, 화면 크기 대응)
- 시각적으로는 같아 보이지만 구현이 달라야 하는 것 (긴 목록의 Lazy 처리, 텍스트 오버플로, RTL 레이아웃)
- 디자인 파일이 정돈되지 않았을 때 대응 자체가 성립하지 않는 경우 (Auto Layout 미사용, 컴포넌트화 안 됨, 색상 하드코딩)

## 9. 실무 통과 기준

생성된 코드가 팀 코드베이스에 머지되려면 아래를 충족해야 한다. 각 항목을 자동 생성이 채워주는지, 사람이 채워야 하는지 판정하라. 이 목록은 dev-guide-writer가 리뷰 체크리스트로 쓴다.

- 색상·간격·타이포가 하드코딩이 아니라 테마·토큰을 경유하는가
- 문자열이 `stringResource`로 분리되었는가
- 상태가 호이스팅되어 있고 Composable이 재사용 가능한가
- `@Preview`가 있고 다크 모드 프리뷰를 포함하는가
- 접근성 정보(`contentDescription`, 터치 타깃 크기, semantics)가 있는가
- 화면 크기·글꼴 크기 변화에 대응하는가
- 절대 좌표·마법 숫자에 의존하지 않는가
- 불필요한 중첩과 중복 Composable이 없는가
