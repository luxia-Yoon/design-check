---
name: design-check
description: 목업 코드의 디자인 시스템 준수 여부를 20개 차원 + 15개 패턴으로 자동 검증합니다. eslint-plugin-tailwindcss + jsx-a11y 규칙 통합. Quick Mode(-q), CI Mode(--ci), GitHub Actions 지원. mockup-builder Step 3.5 내장, 독립 호출 가능. "디자인 체크", "디자인 검수", "design check" 키워드로 호출.
metadata:
  argument-hint: "[대상 경로] [--quick|-q] [--ci]"
  allowed-tools: Read, Grep, Glob, Edit, Write, Bash
  model: sonnet
  user-invocable: true
---

# @design-check -- 디자인 시스템 자동 검증 + 수정

> **Trust Level: L1 (Draft)** - 자동 수정 후 PM 확인

## 역할

| AI가 하는 일 | 사람이 하는 일 |
|---|---|
| 디자인 시스템 소스 7개 파일 읽어 **규칙 세트 구성** | -- |
| 대상 코드 스캔하여 **16개 차원 위반 검출** | -- |
| 위반을 **자동 수정** (컨텍스트 인식 토큰 매핑) | -- |
| 수정 전/후 **변경 요약 리포트** 출력 | 리포트 확인 |

---

## 설계 원칙

- **Plan-first**: 수정 전 디자인 시스템 소스 6개를 모두 읽고 규칙 세트를 구성한다.
- **Tools-not-context**: 토큰 매핑을 SKILL.md에 하드코딩하지 않고, globals.css/tailwind.config.ts에서 동적 조회한다.
- **Bitter Lesson**: 규칙 목록을 고정하지 않고, 디자인 시스템 소스가 변경되면 자동으로 반영된다.
- **Style-only**: 로직, 데이터 바인딩, 이벤트 핸들러를 절대 변경하지 않는다.

---

## Trigger Gate

### Use This Skill When
- mockup-builder Step 3 완료 후 자동 실행 (내장 게이트, Step 3.5)
- PM이 기존 목업의 디자인 시스템 준수 여부를 검증할 때
- "디자인 린트", "디자인 검수", "design lint" 키워드로 호출할 때
- 목업 수정 후 재검증이 필요할 때
- **Quick Mode (`-q`)**: 개발 중 빠른 피드백이 필요할 때 (Pattern 1, 2, 4만)
- **CI Mode (`--ci`)**: GitHub Actions/pre-commit hook에서 자동 실행

### Route to Other Skills When
- 목업 자체가 없음 → **mockup-builder** 먼저 실행
- 디자인 시스템 자체를 수정하고 싶다 → 범위 밖 (PM이 직접 판단)
- UI/UX 품질 전체를 평가하고 싶다 → **ux-tester** 사용

### Boundary Checks
- 디자인 시스템 소스 파일은 **읽기 전용** (수정 대상 아님)
- 토큰 정합성만 검증. 시각적 위계, 정보 밀도 같은 의미적 품질은 범위 밖
- 프로토타입 코드만 대상. 프로덕션 코드 수정은 범위 밖

---

## Failure Handling

| 상황 | 증상 | 대응 |
|------|------|------|
| 대상 경로에 .tsx 파일 없음 | Glob 결과 0건 | PM에게 경로 확인 요청 |
| 디자인 시스템 소스 파일 누락 | globals.css 등 Read 실패 | PM에게 보고, 있는 파일만으로 검증 진행 |
| 자동 수정 후 빌드 실패 | `npm run build` 에러 | git stash pop으로 롤백, 에러 원인 보고 |
| 매핑할 시맨틱 토큰 없음 | 하드코딩 값이 어떤 토큰과도 불일치 | report-only로 PM에게 보고 (자동 수정 안 함) |
| cn() 내부 동적 표현식 | 템플릿 리터럴, 삼항 연산자 | 정적 문자열만 auto-fix, 동적 부분은 report-only |

---

## 입출력

| 구분 | 항목 | 위치 |
|------|------|------|
| 입력 | 검증 대상 TSX 파일들 | `web-{username}/src/app/{feature-id}/` 또는 지정 경로 |
| 입력 | CSS 토큰 정의 | `web/src/app/globals.css` |
| 입력 | Tailwind 확장 토큰 | `web/tailwind.config.ts` |
| 입력 | 토큰 아키텍처 | `web/src/app/design-system/sections/tokens.tsx` |
| 입력 | 컴포넌트 Do/Don't | `web/src/app/design-system/sections/components.tsx` |
| 입력 | 레이아웃 규칙 | `web/src/app/design-system/sections/layouts.tsx` |
| 입력 | 인터랙션 규칙 | `web/src/app/design-system/sections/micro-interactions.tsx` |
| 입력 | 접근성 규칙 | `web/src/app/design-system/sections/accessibility.tsx` |
| 출력 | 수정된 TSX 파일들 | 동일 경로 (in-place 수정) |
| 출력 | 변경 요약 리포트 | stdout (마크다운) |

---

## 진입 조건

> **유연 진입**: 대상 경로에 .tsx 파일이 있으면 언제든 실행 가능.

| 필수 입력 | 설명 |
|----------|------|
| 대상 경로 | 검증할 .tsx 파일이 있는 디렉토리 경로 |

---

## clarity-gate 미사용

이 스킬은 clarity-gate를 호출하지 않습니다. 입력이 코드 파일이므로 모호성 게이팅이 불필요합니다.

---

## 13개 검증 차원

### Tier 1: Auto-fix (구문 감지 → 자동 수정)

| # | 차원 | 위반 패턴 | 수정 매핑 |
|---|------|----------|----------|
| 1 | **색상 토큰 (하드코딩)** | `#0099FF`, `rgb(...)`, `rgba(...)` 등 하드코딩 | → `design.*` 시맨틱 토큰 (컨텍스트 인식) |
| 1a | **색상 토큰 (Raw Tailwind 팔레트)** | `text-green-400`, `bg-blue-600/30`, `border-orange-500/20` 등 **22개 Tailwind 팔레트 색상** 직접 사용 | → 시맨틱 토큰 (아래 매핑 테이블 참조) |
| 2 | **타이포그래피** | `text-[17px]`, 디자인 스케일 외 임의 크기 | → `text-sm`, `text-base` 등 Framer 2024 Type Scale |
| 3 | **여백/간격** | 4px 그리드 이탈, 비표준 margin/padding | → 4px 그리드 기반 Tailwind spacing |
| 3a | ↳ 동일 계층 gap 일관성 | 같은 레벨 카드/항목 간 gap이 불균일 | → 동일 부모 내 gap 통일 |
| 7 | **다크모드 호환** | `text-white`, `bg-black` 등 absolute 색상 | → `text-design-text-*`, `bg-design-bg-*` 시맨틱 토큰 |
| 8 | **border-radius** | `rounded-[10px]`, `rounded-lg` 비표준 | → `rounded-8`, `rounded-12` 등 Framer 2024 scale |
| 9 | **elevation** | `shadow-md`, `shadow-lg` box-shadow | → `border border-design-line-*` (다크모드: border-opacity 패턴) |

> **#1a가 가장 빈번한 위반 유형**. MVP 토큰 전환 후에도 578건이 잔존한 실측 결과에 근거.

### Tier 2: 2-tier (구문 auto-fix + 의미 report-only)

| # | 차원 | Auto-fix 대상 | Report-only 대상 |
|---|------|--------------|-----------------|
| 4 | **컴포넌트 Do/Don't** | variant prop 누락, 금지 prop 조합 | 같은 그룹 내 primary 버튼 중복 등 의미적 규칙 |
| 10 | **아이콘 + 컴포넌트 사이즈** | 비표준 아이콘 크기 (w-3.5 → w-4) | 컨텍스트 의존적 사이즈 (compact 레이아웃 등) |

### Tier 3: Best-effort (className 기반만 검증)

| # | 차원 | 검증 가능 | 한계 |
|---|------|----------|------|
| 5 | **레이아웃 구조** | NavigationRail w-[72px], Page Anatomy zone 유무 | 복잡한 중첩 레이아웃 판별 불가 |
| 6 | **마이크로 인터랙션** | `transition-*`, `duration-*` className 토큰 | inline style `transition:` 파싱은 best-effort |

### Tier 4: Report-only (감지만, 수정 안 함)

| # | 차원 | 감지 방법 | 리포트 내용 |
|---|------|----------|-----------|
| 11 | **WCAG 접근성 (기본)** | `text-*/[0-6]0` opacity, `disabled-gray` 오용 Grep | 접근성 위반 위치 + 수정 제안 |
| 12 | **반응형 브레이크포인트** | `md:`, `lg:` prefix 존재 여부 Grep | "반응형 미적용 파일" 목록 |
| 13 | **상태 커버리지** | `loading`, `error`, `empty`, `skeleton` 분기 Grep | "빠진 상태" 목록 (정상/빈/에러/로딩 중 미구현) |

### Tier 4b: Tailwind 품질 (eslint-plugin-tailwindcss 기반)

| # | 차원 | 감지 방법 | 리포트 내용 |
|---|------|----------|-----------|
| 17 | **충돌 클래스** | 같은 속성 그룹의 중복 (예: `p-2 p-4`) | 충돌 위치 + 마지막 값만 유지 제안 |

### Tier 5: 접근성 심화 (WCAG 2.1 AA + eslint-plugin-jsx-a11y 기반)

> **v2.0 추가**: `accessibility.tsx`에서 정의된 A1-A8 규칙 기반

| # | 차원 | 감지 방법 | 리포트 내용 |
|---|------|----------|-----------|
| 14 | **aria-label 누락** | 아이콘 버튼(`<Button>` 내부에 아이콘만 있음)에 `aria-label` 없음 | 누락 위치 + `aria-label="동작 설명"` 추가 제안 |
| 15 | **포커스 인디케이터** | 인터랙티브 요소에 `focus-visible:` 또는 `focus:` 스타일 없음 | 누락 파일 목록 + `focus-visible:ring-2` 추가 제안 |
| 16 | **3중 전달 원칙** | 상태를 색상만으로 표현 (아이콘/텍스트 레이블 없이 `text-red`, `text-green` 등만 사용) | "색상+아이콘+텍스트" 3중 전달 미준수 위치 |
| 18 | **img alt 누락** | `<img` 태그에 `alt=` 속성 없음 | 누락 위치 + alt 추가 제안 |
| 19 | **키보드 이벤트 누락** | `onClick` 있는데 `onKeyDown`/`onKeyUp` 없음 | 키보드 접근 불가 요소 목록 |
| 20 | **tabindex 양수 금지** | `tabindex={1}` 이상의 양수 값 | tabindex={0} 또는 삭제 제안 |

### 참고: WCAG A1-A8 규칙 (accessibility.tsx 기준)

| ID | 규칙 | 자동 검증 | 비고 |
|---|------|:--------:|------|
| A1 | 색상 대비 4.5:1 (일반) / 3:1 (큰 텍스트) | 부분 | opacity 낮은 텍스트 감지 |
| A2 | 키보드 내비게이션 (Tab 접근) | ❌ | 런타임 검증 필요 |
| A3 | 포커스 인디케이터 | ✅ | **차원 15** |
| A4 | 대체 텍스트 (img alt, aria-label) | ✅ | **차원 14** |
| A5 | 색상 단독 정보 금지 | ✅ | **차원 16** (3중 전달) |
| A6 | 모션 감소 (prefers-reduced-motion) | 부분 | 애니메이션 파일에서 검증 |
| A7 | 터치 타겟 44×44px | 부분 | `min-w-[44px]` 없는 버튼 감지 |
| A8 | aria 레이블 | ✅ | **차원 14** |

---

## 컨텍스트 인식 토큰 매핑 전략

하드코딩 값을 시맨틱 토큰으로 교체할 때, **Tailwind utility prefix로 카테고리를 결정**한다:

| 코드 내 prefix | 토큰 카테고리 | 예시 |
|---------------|-------------|------|
| `text-` | `design.text.*` | `text-[#F0F0F0]` → `text-design-text-high-gray` |
| `bg-` | `design.bg.*` 또는 `design.surface.*` | `bg-[#1A1A1A]` → `bg-design-surface-card` |
| `border-` | `design.line.*` | `border-[#333]` → `border-design-line-default` |
| `ring-` | `design.palette.primary.*` | `ring-[#0099FF]` → `ring-design-palette-primary-4` |
| `shadow-` | 삭제 → border 패턴 | `shadow-md` → `border border-design-line-small` |
| `placeholder-` | `design.text.disabled-*` | `placeholder-[#666]` → `placeholder-design-text-disabled-gray` |

**매핑 우선순위**: 시맨틱 토큰 > 팔레트 토큰 > raw 값

**가장 가까운 토큰 선택**: 하드코딩 hex 값과 globals.css에 정의된 토큰 값을 비교하여, 색상 거리가 가장 가까운 시맨틱 토큰을 선택한다. 정확히 일치하는 토큰이 없으면 report-only로 보고.

### Raw Tailwind 팔레트 → 시맨틱 토큰 매핑 테이블

> **578건 실측 위반의 90%+를 차지하는 핵심 매핑**. 이 테이블이 없으면 스킬이 가장 흔한 위반을 못 잡는다.

#### 의미 기반 매핑 (색상의 용도에 따라)

| Raw Tailwind 색상 | 용도 맥락 | text- prefix | bg- prefix | border- prefix |
|-------------------|----------|-------------|-----------|---------------|
| `green-*`, `emerald-*` | 긍정/성공/증가 | `text-design-text-positive` | `bg-design-surface-positive` | `border-design-line-positive` |
| `red-*`, `rose-*` | 부정/에러/감소 | `text-design-text-negative` | `bg-design-surface-negative` | `border-design-line-negative` |
| `blue-*`, `sky-*`, `indigo-*` | 정보/링크/강조 | `text-design-text-info` | `bg-design-surface-info` | `border-design-line-info` |
| `orange-*`, `amber-*`, `yellow-*` | 경고/지연/주의 | `text-design-text-delay` | `bg-design-surface-delay` | `border-design-line-delay` |
| `gray-*`, `slate-*`, `zinc-*`, `neutral-*`, `stone-*` | 텍스트/배경 | shade별 매핑 (아래 참조) | shade별 매핑 | `border-design-line-default` |
| `white` | 밝은 텍스트 | `text-design-text-high-gray` | `bg-design-bg-base` | — |
| `black` | 어두운 배경 | — | `bg-design-bg-dim` | — |
| `purple-*`, `violet-*`, `fuchsia-*`, `pink-*` | 장식/브랜드 | **report-only** (시맨틱 토큰 없음) | **report-only** | **report-only** |

#### Gray 계열 shade → 시맨틱 매핑

| Shade 범위 | text- 매핑 | bg- 매핑 |
|-----------|-----------|---------|
| `*-100` ~ `*-300` | `text-design-text-high-gray` | `bg-design-surface-card` |
| `*-400` ~ `*-500` | `text-design-text-medium-gray` | `bg-design-bg-base` |
| `*-600` ~ `*-700` | `text-design-text-low-gray` | `bg-design-bg-dim` |
| `*-800` ~ `*-950` | `text-design-text-disabled-gray` | `bg-design-bg-deep` |

#### Opacity modifier 처리

| 패턴 | 처리 방법 |
|------|----------|
| `bg-green-500/20` | opacity 무시, 기본 색상으로 매핑 → `bg-design-surface-positive` |
| `text-blue-400/80` | opacity 무시 → `text-design-text-info` |
| `border-orange-500/30` | opacity 무시 → `border-design-line-delay` |

> opacity modifier(`/20`, `/30` 등)가 붙어도 **기본 색상 의미가 동일**하므로, opacity를 제거하고 시맨틱 토큰으로 교체한다. 시맨틱 토큰 자체에 적절한 opacity가 이미 정의되어 있기 때문이다.

---

## 스캔 Grep 패턴 (실행 가능한 정규식)

> **TDD 원칙**: 스킬이 "무엇을 잡아야 하는지"를 정규식으로 명확히 정의한다.
> 이 패턴들은 실측 578건 위반에서 추출한 것이며, 스킬의 "테스트 케이스" 역할을 한다.

### Pattern 1: Raw Tailwind 팔레트 색상 (가장 빈번)

```
(text|bg|border|ring|from|to|via)-(red|blue|green|yellow|orange|purple|pink|indigo|violet|emerald|teal|cyan|amber|lime|rose|fuchsia|sky|slate|zinc|neutral|stone)-\d+(/\d+)?
```

> 실측 578건 중 **90%+**를 잡는 패턴. `/\d+`는 opacity modifier.

### Pattern 2: Absolute 색상 (text-white, bg-black 등)

```
(text|bg|border)-(white|black)(/\d+)?
```

### Pattern 3: 하드코딩 hex/rgb

```
(text|bg|border|ring|from|to|via)-\[#[0-9a-fA-F]+\]
```
```
(text|bg|border)-\[rgb
```

### Pattern 4: 비표준 border-radius

```
rounded-(sm|md|lg|xl)(?![\w-])
```

> **주의**: `rounded-2xl`, `rounded-3xl`은 허용 목록에 있으므로 regex에서 제외한다. `(?![\w-])`는 `rounded-lg`는 잡되 `rounded-2xl`의 일부로 잡히지 않게 한다.
>
> 허용 목록: `rounded-xs`, `rounded-4`, `rounded-6`, `rounded-8`, `rounded-12`, `rounded-16`, `rounded-2xl`, `rounded-3xl`, `rounded-full`, `rounded-none`
>
> 위반 → 수정 매핑:
> | 위반 | 수정 |
> |------|------|
> | `rounded-sm` | `rounded-4` |
> | `rounded-md` | `rounded-6` |
> | `rounded-lg` | `rounded-12` |
> | `rounded-xl` | `rounded-16` |
>
> **실측 743건** — Raw 팔레트(578건) 다음으로 빈번한 위반 유형. MVP 토큰 전환에서도 누락됨.

### Pattern 5: Box-shadow

```
shadow-(sm|md|lg|xl|2xl|inner)
```

### Pattern 6: 하드코딩 arbitrary 값

```
(text|bg|border)-\[\S+\]
```

> Pattern 1~3에 안 잡히는 나머지 arbitrary 값 포획. 오탐 가능하므로 Pattern 1~5 실행 후 보조적으로 사용.

### 스캔 실행 순서 (실측 건수 기반 우선순위)

| 순서 | 패턴 | 실측 건수 | 차원 |
|------|------|----------|------|
| 1 | **Pattern 4** (Radius) | ~500건 | #8 border-radius |
| 2 | **Pattern 1** (Raw 팔레트) | ~578건 | #1a 색상 |
| 3 | **Pattern 2** (Absolute) | ~400건 | #7 다크모드 |
| 4 | **Pattern 3** (Hex/RGB) | ~80건 | #1 색상 |
| 5 | **Pattern 5** (Shadow) | ~30건 | #9 elevation |
| 6 | **Pattern 6** (Arbitrary) | 보조 | report-only |
| 7 | **Pattern 7** (aria-label 누락) | - | #14 접근성 |
| 8 | **Pattern 8** (focus 스타일 누락) | - | #15 접근성 |
| 9 | **Pattern 9** (3중 전달 미준수) | - | #16 접근성 |
| 10 | **Pattern 10** (Heading 순서) | - | 접근성 |
| 11 | **Pattern 11** (Form label 누락) | - | 접근성 |

> **총 실측 위반: ~1,600건+** (design-system/, components/ui/ 제외 후 추정)

### Pattern 7: aria-label 누락 (아이콘 버튼)

```
<Button[^>]*>[^<]*<[A-Z][a-zA-Z]+Icon?\s*/>[^<]*</Button>
```

> 아이콘만 있는 버튼에 `aria-label`이 없으면 스크린 리더가 버튼 용도를 인식할 수 없다.
> **예외**: `<Button><ChevronDown />선택</Button>`처럼 텍스트가 함께 있는 경우는 정상.

### Pattern 8: focus-visible 스타일 누락

```
(onClick|onPress|href=)
```

> `onClick`, `onPress`, `href`가 있는 요소에 `focus-visible:` 또는 `focus:` 스타일이 없으면 키보드 사용자가 현재 위치를 알 수 없다.
> **검증 방법**: 해당 요소의 className에 `focus-visible:` 또는 `focus:` 문자열 존재 여부 확인.

### Pattern 9: 3중 전달 원칙 미준수

```
(text|bg)-(red|green|amber|emerald|rose|yellow)-\d+
```

> 위 색상 패턴이 있는데, **동일 JSX 블록 내에** 다음이 없으면 3중 전달 미준수:
> 1. 아이콘 컴포넌트 (`<CheckCircle`, `<XCircle`, `<AlertTriangle` 등)
> 2. 텍스트 레이블 (span 내 한글/영문 텍스트)
>
> **예외**: 디자인 시스템 데모, 장식용 그라데이션 등

### Pattern 10: Heading 순서 (eslint-plugin-jsx-a11y)

```
<h[1-6]
```

> 페이지 내 heading 순서가 점프하면 스크린 리더 사용자가 문서 구조를 파악하기 어려움.
> **검증 방법**: 파일 내 h1→h2→h3 순서가 지켜지는지 확인. h1 다음 h3가 오면 위반.
> **예외**: 컴포넌트 파일(Card, Modal 등)은 사용처에서 순서가 결정되므로 report-only.

### Pattern 11: Form label 연결 누락

```
<input[^>]*(?!.*id=)[^>]*>
```

> `<input>`에 `id`가 없거나, 해당 id를 참조하는 `<label htmlFor>`가 없으면 위반.
> **검증 방법**: input의 id와 label의 htmlFor 매칭 확인.
> **예외**: `aria-label`, `aria-labelledby`, placeholder만 있는 검색창 등

### Pattern 12: 충돌 클래스 (eslint-plugin-tailwindcss)

```
(p|m|gap|w|h)-\d+\s+(p|m|gap|w|h)-\d+
```

> 같은 속성 그룹의 중복 클래스 감지. 예: `p-2 p-4`, `mt-2 mt-4`
> **처리**: tailwind-merge처럼 마지막 값만 유지 권장
> **예외**: 반응형 prefix가 다르면 허용 (`p-2 md:p-4`)

### Pattern 13: img alt 누락 (jsx-a11y)

```
<img[^>]*(?!.*alt=)[^>]*>
```

> 스크린 리더가 이미지 설명을 읽을 수 없음
> **예외**: 장식용 이미지는 `alt=""` (빈 문자열) 허용

### Pattern 14: 키보드 이벤트 누락 (jsx-a11y)

```
onClick={[^}]+}(?!.*onKey)
```

> `onClick`이 있지만 `onKeyDown` 또는 `onKeyUp`이 없으면 키보드 사용자가 상호작용 불가
> **예외**: button, a 태그는 기본 키보드 지원이 있음

### Pattern 15: tabindex 양수 (jsx-a11y)

```
tabindex={[1-9][0-9]*}
```

> 양수 tabindex는 자연스러운 탭 순서를 깨트림
> **Auto-fix**: `tabindex={0}` 또는 삭제

---

## 동적 클래스 파싱 전략

| 패턴 | 처리 방법 |
|------|----------|
| 정적 문자열 `className="text-white p-4"` | **Auto-fix** — 정규식으로 클래스 추출, 위반 교체 |
| `cn('text-white', 'p-4')` | **Auto-fix** — 각 문자열 인자를 독립 처리 |
| `cn('base', isActive && 'text-primary')` | **부분 auto-fix** — 정적 문자열만 수정, `isActive && ...` 부분은 각 문자열 내부만 수정 |
| 템플릿 리터럴 `` className={`text-${color}`} `` | **Report-only** — 동적 변수가 포함되어 값을 확정할 수 없음 |
| `style={{ color: '#FF0000' }}` | **Report-only** — inline style은 감지만, 수정은 className 패턴으로 전환 제안 |

---

## Ignore 메커니즘

ESLint 스타일의 주석 기반 무시:

| 주석 | 범위 | 예시 |
|------|------|------|
| `{/* design-check-ignore-next-line */}` | 바로 다음 1줄 | 특정 하드코딩 값을 의도적으로 유지 |
| `{/* design-check-disable */}` | 파일 전체 (상단에 배치) | 디자인 시스템 쇼케이스 파일 등 |
| `{/* design-check-disable color */}` | 파일 전체, 특정 차원만 | 색상만 무시하고 나머지는 검증 |
| `{/* design-check-enable */}` | disable 해제 (이후부터 검증 재개) | 파일 일부분만 무시 |

---

## 스캔 범위

### 스캔 대상
- 지정된 대상 경로의 모든 `.tsx` 파일
- 대상 경로 내 `.css` 파일 (컴포넌트 로컬 스타일)

### 스캔 제외 (SOURCE-OF-TRUTH 파일)
- `web/src/app/design-system/` — 디자인 시스템 소스
- `web/src/components/ui/` — shadcn/ui 기본 컴포넌트
- `web/src/app/globals.css` — CSS 토큰 정의
- `web/tailwind.config.ts` — Tailwind 설정
- `web/src/lib/utils.ts` — cn() 유틸리티
- `node_modules/`

---

## 워크플로우

### Step A: 롤백 준비 — AI 전담

수정 전 안전장치:

```bash
cd {target-dir} && git stash push -m "design-check-backup" -- .
```

> 게이트: git stash 성공 (또는 변경 사항 없으면 스킵)

### Step B: 디자인 시스템 규칙 로딩 — AI 전담

1. `web/src/app/globals.css` Read → CSS 변수 목록 + 시맨틱 토큰 매핑 추출
2. `web/tailwind.config.ts` Read → `design.*` 네임스페이스 전체 토큰 추출
3. `web/src/app/design-system/sections/tokens.tsx` Read → 토큰 아키텍처(3-Layer), 사이즈 규격 확인
4. `web/src/app/design-system/sections/components.tsx` Read → Do/Don't 패턴 추출
5. `web/src/app/design-system/sections/layouts.tsx` Read → 레이아웃 규격(NavigationRail 72px, 브레이크포인트) 추출
6. `web/src/app/design-system/sections/micro-interactions.tsx` Read → easing/duration 토큰 추출

> 게이트: 6개 파일 모두 정상 로딩 완료

### Step C: 대상 코드 스캔 — AI 전담

1. 대상 경로의 모든 `.tsx` 파일 Glob
2. `{/* design-check-disable */}` 주석이 있는 파일 제외
3. 각 파일을 Read → 13개 차원별 위반 패턴 검출
4. 위반 목록을 `{파일:라인} → {차원#} → {현재값} → {수정값}` 형태로 수집
5. `{/* design-check-ignore-next-line */}` 주석 다음 줄은 스킵

> 게이트: 스캔 대상 파일이 1개 이상 존재

### Step D: 자동 수정 — AI 전담

1. Tier 1 (auto-fix) 차원부터 순서대로 수정 (1→2→3→7→8→9)
2. Tier 2 (2-tier) 차원의 auto-fix 대상만 수정 (4a→10a)
3. Tier 3 (best-effort) 차원의 className 기반 수정
4. Tier 4 (report-only)는 수정하지 않고 리포트에만 기록
5. 수정 시 Edit 도구로 파일별 일괄 적용

> 게이트: 수정 완료

### Step E: 빌드 검증 — AI 전담

```bash
cd {target-project} && npm run build
```

- 빌드 성공 → Step F로
- 빌드 실패 → `git stash pop`으로 롤백, 에러 원인 분석 후 문제 수정 재시도 (최대 2회)
- 2회 실패 → 롤백 상태 유지, PM에게 에러 보고

> 게이트: `npm run build` 0 에러

### Step F: 변경 리포트 출력 — AI 전담

```markdown
## 디자인 시스템 린트 결과

**대상**: {경로}
**파일**: {N}개 스캔 → {M}개 수정

### Auto-fix 완료

| # | 차원 | 위반 | 수정 | 예시 (before → after) |
|---|------|:----:|:----:|----------------------|
| 1 | 색상 토큰 | 23 | 23 | `text-[#F0F0F0]` → `text-design-text-high-gray` |
| 7 | 다크모드 | 12 | 12 | `text-gray-400` → `text-design-text-medium-gray` |
| 8 | radius | 8 | 8 | `rounded-lg` → `rounded-12` |
| ... | ... | ... | ... | ... |

### Report-only (PM 확인 필요)

| # | 차원 | 파일 | 내용 |
|---|------|------|------|
| 12 | 반응형 | page.tsx | `md:` / `lg:` prefix 없음 — 반응형 미적용 |
| 13 | 상태 커버리지 | page.tsx | `error` 상태 분기 없음 |
| 11 | 접근성 | card.tsx:42 | `text-white/40` — 대비율 부족 가능 |

### 빌드 검증
npm run build → 0 에러

### 멱등성 확인
재실행 시 추가 변경 0건 (= 모든 수정 완료 확인)
```

---

## mockup-builder 연동

mockup-builder Step 3 (프로토타입 생성) 직후에 자동 실행:

```
Step 3. 변형 생성 완료
  ↓
Step 3.5. design-check 자동 실행 (내장 게이트)
  - Tier 1~3 auto-fix → 빌드 검증
  - 리포트는 내부 로그 (PM에게 별도 출력 안 함)
  - Tier 4 report-only 항목만 Step 5 리포트에 포함
  ↓
Step 4. ux-tester 평가
```

독립 호출 시에는 전체 리포트를 PM에게 출력.

---

## Before/After 예시

> **실측 기반**: 아래 예시는 실제 코드베이스 스캔에서 발견된 578건 위반 패턴으로 구성했다.

### 예시 1: Raw Tailwind 팔레트 색상 (가장 빈번 — 전체 위반의 90%+)

**실제 위반 코드** (report/v02-card-dashboard/page.tsx 기반):
```tsx
<div className="flex items-center gap-1.5">
  <TrendingUp className="w-3.5 h-3.5 text-blue-400" />
  <span className="text-blue-400 font-medium">#{report.rank}</span>
</div>
<div className="w-7 h-7 rounded-full bg-blue-600/30 flex items-center justify-center text-xs text-blue-300">S</div>
{errors.email && <p className="text-red-400 text-xs mt-1">{errors.email}</p>}
<ShoppingCart className="w-4 h-4 text-green-400" />
<span className="text-green-400 font-semibold">{overview.price}</span>
```

**수정 후:**
```tsx
<div className="flex items-center gap-1.5">
  <TrendingUp className="w-3.5 h-3.5 text-design-text-info" />
  <span className="text-design-text-info font-medium">#{report.rank}</span>
</div>
<div className="w-7 h-7 rounded-full bg-design-surface-info flex items-center justify-center text-xs text-design-text-info">S</div>
{errors.email && <p className="text-design-text-negative text-xs mt-1">{errors.email}</p>}
<ShoppingCart className="w-4 h-4 text-design-text-positive" />
<span className="text-design-text-positive font-semibold">{overview.price}</span>
```

**변경 내역:**
| 차원 | Before | After | Grep 패턴 |
|------|--------|-------|----------|
| 1a Raw 팔레트 | `text-blue-400` (x2) | `text-design-text-info` | Pattern 1 |
| 1a Raw 팔레트 | `bg-blue-600/30` | `bg-design-surface-info` | Pattern 1 (opacity) |
| 1a Raw 팔레트 | `text-blue-300` | `text-design-text-info` | Pattern 1 |
| 1a Raw 팔레트 | `text-red-400` | `text-design-text-negative` | Pattern 1 |
| 1a Raw 팔레트 | `text-green-400` (x2) | `text-design-text-positive` | Pattern 1 |

### 예시 2: Opacity modifier + 복합 패턴

**실제 위반 코드** (f06-campaign-integration 기반):
```tsx
const SEQUENCES = [
  { label: '첫 이메일', badge: 'Day 0', color: 'bg-green-500/10 text-green-400' },
  { label: '3일 리마인더', badge: 'Day 3', color: 'bg-orange-500/10 text-orange-400' },
  { label: '7일 리마인더', badge: 'Day 7', color: 'bg-red-500/10 text-red-400' },
];
// ...
<p className={`text-xs mt-1 ${kpi.positive ? 'text-green-400' : 'text-red-400'}`}>
```

**수정 후:**
```tsx
const SEQUENCES = [
  { label: '첫 이메일', badge: 'Day 0', color: 'bg-design-surface-positive text-design-text-positive' },
  { label: '3일 리마인더', badge: 'Day 3', color: 'bg-design-surface-delay text-design-text-delay' },
  { label: '7일 리마인더', badge: 'Day 7', color: 'bg-design-surface-negative text-design-text-negative' },
];
// ...
{/* design-check-report: 템플릿 리터럴 내 동적 클래스 — 수동 확인 필요 */}
<p className={`text-xs mt-1 ${kpi.positive ? 'text-green-400' : 'text-red-400'}`}>
```

**변경 내역:**
| 차원 | Before | After | 방식 |
|------|--------|-------|------|
| 1a Raw 팔레트 | `bg-green-500/10` | `bg-design-surface-positive` | auto-fix (정적 문자열) |
| 1a Raw 팔레트 | `text-green-400` | `text-design-text-positive` | auto-fix |
| 1a Raw 팔레트 | `bg-orange-500/10` | `bg-design-surface-delay` | auto-fix |
| 1a Raw 팔레트 | `text-orange-400` | `text-design-text-delay` | auto-fix |
| 1a Raw 팔레트 | `bg-red-500/10` | `bg-design-surface-negative` | auto-fix |
| 1a Raw 팔레트 | `text-red-400` | `text-design-text-negative` | auto-fix |
| -- | 삼항 내 `text-green-400`/`text-red-400` | -- | **report-only** (동적 표현식) |

### 예시 3: 하드코딩 hex + radius + shadow (복합)

```tsx
<div className="bg-[#1A1A1A] rounded-lg p-5 shadow-md">
  <h2 className="text-white text-lg font-semibold">Campaign Stats</h2>
  <p className="text-gray-400 text-sm">Last updated 5 min ago</p>
  <Button className="bg-[#0099FF] text-white rounded-[10px]">View Details</Button>
</div>
```

**수정 후:**
```tsx
<div className="bg-design-surface-card rounded-12 p-5 border border-design-line-small">
  <h2 className="text-design-text-high-gray text-lg font-semibold">Campaign Stats</h2>
  <p className="text-design-text-medium-gray text-sm">Last updated 5 min ago</p>
  <Button className="bg-design-palette-primary-4 text-design-text-on-color rounded-8">View Details</Button>
</div>
```

| 차원 | Before | After | Grep 패턴 |
|------|--------|-------|----------|
| 1 Hex | `bg-[#1A1A1A]` | `bg-design-surface-card` | Pattern 3 |
| 1 Hex | `bg-[#0099FF]` | `bg-design-palette-primary-4` | Pattern 3 |
| 7 Absolute | `text-white` (x2) | `text-design-text-high-gray`, `text-design-text-on-color` | Pattern 2 |
| 1a Raw 팔레트 | `text-gray-400` | `text-design-text-medium-gray` | Pattern 1 |
| 8 Radius | `rounded-lg` | `rounded-12` | Pattern 4 |
| 8 Radius | `rounded-[10px]` | `rounded-8` | Pattern 3 |
| 9 Shadow | `shadow-md` | `border border-design-line-small` | Pattern 5 |

---

## 품질 체크리스트

| # | 항목 | 검증 방법 |
|---|------|---------|
| 1 | 디자인 시스템 소스 **7개** 파일 정상 로딩 | Read 결과 확인 (accessibility.tsx 포함) |
| 2 | 스캔 대상 파일이 1개 이상 | Glob 결과 > 0 |
| 3 | 스캔 제외 파일이 수정되지 않음 | design-system/, components/ui/ 등 미수정 확인 |
| 4 | 모든 auto-fix가 컨텍스트 인식 매핑 사용 | text-prefix → design.text.*, bg-prefix → design.bg.* |
| 5 | 매핑 불가 값은 report-only로 보고 | 자동 수정 시도 안 함 |
| 6 | 동적 클래스(템플릿 리터럴)는 auto-fix 안 함 | report-only로 분류 |
| 7 | `npm run build` 0 에러 | 빌드 통과 |
| 8 | **멱등성**: 재실행 시 추가 변경 0건 | 2회차 실행 결과 변경 없음 |
| 9 | 로직/데이터/이벤트 핸들러 미변경 | style-only 확인 |
| 10 | ignore 주석 존재 시 해당 줄/파일 스킵 | ignore 주석 처리 확인 |
| 11 | 변경 리포트에 차원별 before→after 포함 | 리포트 구조 검증 |
| 12 | 롤백 준비 (git stash) 완료 | 수정 전 stash 확인 |
| 13 | **접근성 리포트** 포함 (차원 14~16) | aria-label, focus, 3중 전달 검증 결과 |
| 14 | 접근성 위반은 report-only로 보고 | 자동 수정하지 않고 PM에게 제안 |

---

## 금지된 작업

| # | 금지 | 이유 |
|---|------|------|
| 1 | 디자인 시스템에 없는 토큰을 **새로 만드는 것** | 디자인 시스템 확장은 이 스킬의 범위 밖 |
| 2 | 매핑 불가 위반을 **무시하고 넘어가는 것** | 매핑할 토큰이 없으면 반드시 PM에게 보고 |
| 3 | **빌드 깨트리는 수정** | 수정 후 반드시 `npm run build` 검증. 실패 시 롤백 |
| 4 | **로직/기능 변경** | className, style prop만 수정. 컴포넌트 구조, 데이터, 이벤트 핸들러 절대 미수정 |
| 5 | **디자인 시스템 소스 파일 수정** | globals.css, tailwind.config.ts 등은 읽기 전용 |
| 6 | **동적 클래스를 억지로 auto-fix** | 템플릿 리터럴, 삼항 연산자 내부는 report-only |
| 7 | **ignore 주석 무시** | design-check-ignore, design-check-disable 주석은 반드시 존중 |

---

## 합리화 대응 테이블

| 합리화 | 현실 반박 |
|-------|---------|
| "시맨틱 토큰이 너무 길어서 하드코딩이 빠름" | 하드코딩하면 다크모드/테마 변경 시 전부 깨짐. 토큰은 한 번만 쓰면 영구 호환 |
| "이 정도 차이는 눈에 안 보임" | PM이 못 보는 차이도 누적되면 보임. 자동 검수니까 비용이 0 |
| "빌드만 통과하면 됨" | 빌드는 TypeScript 타입만 검사. 디자인 토큰 오용은 빌드에서 안 잡힘 |
| "컴포넌트 Do/Don't까지 체크하면 과함" | Do/Don't가 가장 많이 어기는 부분. 구문 감지 가능한 것만 auto-fix |
| "16개 차원이 너무 많지 않나" | auto-fix 7개 + 2-tier 2개 + best-effort 2개 + report-only 5개(접근성 3개 추가). 레이어링이 핵심 |
| "동적 클래스도 고치면 되지 않나" | 동적 값은 런타임에 결정됨. 잘못 수정하면 기능이 깨짐. report-only가 안전 |
| "매번 디자인 시스템 파일을 다 읽으면 느리지 않나" | 6개 파일 Read는 수 초. 수동 검수 수십 분 대비 무시할 수 있는 비용 |
| "MVP 폴더는 이미 전환했으니 전체 스캔 안 해도 됨" | 실측: MVP 폴더 0건이었지만 나머지 32개 파일에서 578건 발견. **전체 스캔이 필수** |
| "Tailwind 팔레트 색상(green-400 등)은 토큰이니까 괜찮지 않나" | Tailwind 기본 팔레트는 시맨틱 의미가 없음. `green-400`이 성공인지 브랜드 색인지 코드만 봐서는 모름. `design-text-positive`가 의미를 명확히 함 |
| "opacity modifier(/20)까지 잡는 건 과함" | `bg-green-500/20`은 `bg-design-surface-positive`로 교체 가능. 시맨틱 토큰에 적절한 opacity가 이미 정의되어 있음 |
| "접근성은 B2C에서나 필요함" | B2B SaaS도 접근성 규정 준수 필요 (ADA, WCAG). 키보드 사용자, 저시력 사용자도 대상 |
| "aria-label까지 체크하면 개발 속도가 느려짐" | report-only이므로 빌드를 막지 않음. 인지만 시키고 PM 판단에 맡김 |
| "3중 전달은 너무 엄격함" | 색각이상 사용자 8%. 색상만으로 상태를 표현하면 이들은 구별 불가. 아이콘+텍스트 1줄 추가 비용 |

---

## 다른 스킬과의 관계

| 관계 | 스킬 | 설명 |
|------|------|------|
| 내장 | mockup-builder | Step 3.5로 자동 실행 (내장 게이트) |
| 독립 | PM 직접 호출 | `/design-check {경로}`로 기존 목업 검수 |
| 선행 | mockup-builder | 목업 코드가 존재해야 검증 가능 |
| 후행 | ux-tester | 디자인 린트 통과 후 UX 테스트 진행 |
| 참조 | design-system sections | 토큰/컴포넌트/레이아웃/인터랙션 규칙의 source-of-truth |

---

## 허용된 작업

- 디자인 시스템 소스 **7개** 파일 Read (규칙 로딩, accessibility.tsx 포함)
- 대상 경로의 .tsx/.css 파일 Glob/Read/Grep (스캔)
- 위반 부분 Edit (auto-fix)
- `npm run build` Bash 실행 (빌드 검증)
- `git stash` Bash 실행 (롤백 준비)
- 변경 리포트 텍스트 출력 (stdout)
- 접근성 위반 리포트 출력 (차원 14~16)

---

## Quick Mode (개발 반복용)

> **빠른 피드백**: 전체 스캔 대신 가장 흔한 3개 패턴만 검사

**호출**: `/design-check --quick {경로}` 또는 `/design-check -q {경로}`

### Quick Mode가 검사하는 것

| 순서 | 패턴 | 실측 커버리지 |
|------|------|-------------|
| 1 | **Pattern 4** (radius) | ~30% |
| 2 | **Pattern 1** (Raw 팔레트) | ~35% |
| 3 | **Pattern 2** (Absolute) | ~25% |

> **총 커버리지 ~90%**: 가장 흔한 위반의 대부분을 잡음

### Quick Mode가 스킵하는 것

- Hex/RGB 하드코딩 (Pattern 3)
- Shadow (Pattern 5)
- Arbitrary 값 (Pattern 6)
- 접근성 패턴 전체 (Pattern 7~11)
- 빌드 검증 (`npm run build` 스킵)
- Git stash (롤백 준비 스킵)

### Quick Mode 사용 시나리오

| 상황 | 권장 모드 |
|------|----------|
| 코드 작성 중 빠른 피드백 | **Quick** |
| PR 제출 전 최종 검수 | **Full** |
| mockup-builder Step 3.5 (내장) | **Full** (자동) |
| CI/CD 파이프라인 | **Full** |

---

## CI/CD 통합

> **자동 강제**: PR에서 디자인 시스템 위반을 자동으로 차단

### GitHub Actions 연동

```yaml
# .github/workflows/design-check.yml
name: Design Check

on:
  pull_request:
    paths:
      - 'web-*/src/**/*.tsx'
      - 'web-*/src/**/*.css'

jobs:
  design-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - name: Run design-check
        run: npx claude-code "/design-check web-luxia/src/app/" --ci
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

### CI Mode 동작

`--ci` 플래그가 있으면:

| 변경 | 이유 |
|------|------|
| Exit code 1 (위반 있음) | PR 차단용 |
| JSON 리포트 출력 | 파싱 가능 |
| Auto-fix 비활성화 | 사람이 수정해야 학습 |
| Git stash 스킵 | CI는 클린 상태 |

### Pre-commit Hook

```bash
# .husky/pre-commit
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

# Quick mode로 빠르게 체크
npx claude-code "/design-check --quick ." --ci

if [ $? -ne 0 ]; then
  echo "❌ Design system violations detected. Run '/design-check' to fix."
  exit 1
fi
```

### 권장 설정

| 단계 | 모드 | 목적 |
|------|------|------|
| Pre-commit | Quick + CI | 빠른 로컬 피드백 |
| PR | Full + CI | 완전한 검증 |
| Merge to main | Full + Auto-fix | 자동 정리 |
