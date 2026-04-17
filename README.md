# design-check

목업 코드의 디자인 시스템 준수 여부를 자동 검증하는 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 스킬.

Tailwind CSS 프로젝트에서 하드코딩 색상, 비표준 radius, 다크모드 미호환 등 디자인 토큰 위반을 잡고 시맨틱 토큰으로 자동 교체한다.

## 왜 필요한가

디자인 시스템을 만들어도 실제 코드에선 지켜지지 않는 경우가 많다.

```tsx
// 흔한 위반: Tailwind 기본 팔레트를 그대로 사용
<span className="text-green-400">+12.5%</span>
<div className="bg-[#1A1A1A] rounded-lg shadow-md">
```

이러면 다크모드 전환, 테마 변경, 브랜드 리뉴얼 때 전부 깨진다. `text-green-400`이 "성공"인지 "브랜드 색"인지 코드만 봐서는 모른다.

design-check는 이런 위반을 자동으로 찾아서 시맨틱 토큰으로 교체한다:

```tsx
// 수정 후: 의미가 명확한 시맨틱 토큰
<span className="text-design-text-positive">+12.5%</span>
<div className="bg-design-surface-card rounded-12 border border-design-line-small">
```

## 뭘 잡는가

20개 검증 차원을 5개 Tier로 나눠서 처리한다.

| Tier | 방식 | 뭘 하는가 | 예시 |
|------|------|----------|------|
| 1 | **Auto-fix** | 위반을 찾아서 자동 교체 | `text-green-400` → `text-design-text-positive` |
| 2 | **Auto-fix + Report** | 구문은 자동 수정, 의미는 보고 | 컴포넌트 Do/Don't, 아이콘 사이즈 |
| 3 | **Best-effort** | className 기반으로 가능한 만큼 | 레이아웃 구조, 마이크로 인터랙션 |
| 4 | **Report-only** | 감지만 하고 수정은 사람이 | 반응형, 상태 커버리지, 충돌 클래스 |
| 5 | **Report-only** | 접근성 심화 검증 | aria-label, focus, 3중 전달 원칙 |

### Tier 1 Auto-fix 상세 (가장 많이 잡히는 것들)

| 차원 | 위반 패턴 | 수정 예시 |
|------|----------|----------|
| 색상 토큰 (hex) | `bg-[#1A1A1A]` | → `bg-design-surface-card` |
| 색상 토큰 (팔레트) | `text-blue-400` | → `text-design-text-info` |
| 다크모드 | `text-white`, `bg-black` | → `text-design-text-high-gray` |
| border-radius | `rounded-lg` | → `rounded-12` |
| elevation | `shadow-md` | → `border border-design-line-small` |
| 타이포그래피 | `text-[17px]` | → `text-base` |
| 여백 | 4px 그리드 이탈 | → 4px 기반 Tailwind spacing |

### 컨텍스트 인식 매핑

단순 문자열 치환이 아니다. Tailwind prefix를 보고 카테고리를 결정한다:

| prefix | 매핑 대상 | 예시 |
|--------|----------|------|
| `text-` | `design.text.*` | `text-[#F0F0F0]` → `text-design-text-high-gray` |
| `bg-` | `design.bg.*` / `design.surface.*` | `bg-[#1A1A1A]` → `bg-design-surface-card` |
| `border-` | `design.line.*` | `border-[#333]` → `border-design-line-default` |

`bg-green-500/20` 같은 opacity modifier도 처리한다. opacity를 제거하고 시맨틱 토큰으로 교체한다(시맨틱 토큰에 적절한 opacity가 이미 정의되어 있으므로).

## 설치

### 1. 파일 복사

프로젝트 루트에서:

```bash
mkdir -p .claude/skills/design-check
curl -o .claude/skills/design-check/SKILL.md \
  https://raw.githubusercontent.com/luxia-Yoon/design-check/main/.claude/skills/design-check/SKILL.md
```

### 2. 경로 수정 (필수)

SKILL.md를 열고 자기 프로젝트에 맞게 경로를 바꾼다:

| 항목 | 기본값 (ALLSALE) | 바꿀 대상 |
|------|-----------------|----------|
| 글로벌 CSS | `web/src/app/globals.css` | CSS 변수/토큰이 정의된 파일 |
| Tailwind 설정 | `web/tailwind.config.ts` | Tailwind config 경로 |
| 디자인 시스템 | `web/src/app/design-system/sections/` | 토큰/컴포넌트/레이아웃 규칙이 있는 곳 |
| 스캔 대상 | `web-{username}/src/app/` | 검증할 코드가 있는 경로 |

### 3. 토큰 매핑 수정 (선택)

SKILL.md 안의 "Raw Tailwind 팔레트 → 시맨틱 토큰 매핑 테이블"을 자기 디자인 시스템의 토큰 이름으로 바꾼다. 예를 들어 `design-text-positive` 대신 `color-success`를 쓴다면 테이블을 수정한다.

### 4. 확인

Claude Code에서 `/design-check`을 입력하면 스킬이 인식된다.

## 사용법

### 기본 사용

```
/design-check src/app/dashboard/
```

이렇게 하면:
1. 디자인 시스템 소스 파일을 읽어서 규칙 세트를 구성한다
2. 대상 경로의 `.tsx` 파일을 전부 스캔한다
3. 위반을 찾아서 Tier 1~3은 자동 수정, Tier 4~5는 리포트로 보고한다
4. `npm run build`로 빌드가 깨지지 않았는지 확인한다
5. 변경 요약 리포트를 출력한다

### 3가지 모드

| 모드 | 명령 | 언제 쓰는가 |
|------|------|-----------|
| **Full** | `/design-check {경로}` | PR 제출 전 최종 검수, 전체 검증 + 자동 수정 |
| **Quick** | `/design-check -q {경로}` | 코드 작성 중 빠른 피드백 (상위 3개 패턴만, 빌드 검증 스킵) |
| **CI** | `/design-check --ci {경로}` | GitHub Actions, pre-commit hook (자동 수정 안 함, exit code 반환) |

### Quick Mode가 잡는 것

전체 위반의 약 90%를 커버한다:

| 패턴 | 커버리지 |
|------|---------|
| 비표준 border-radius | ~30% |
| Raw Tailwind 팔레트 색상 | ~35% |
| Absolute 색상 (white/black) | ~25% |

나머지 hex 하드코딩, shadow, 접근성 등은 Full 모드에서 잡는다.

## 리포트 예시

실행 후 이런 리포트가 출력된다:

```markdown
## 디자인 시스템 린트 결과

**대상**: src/app/dashboard/
**파일**: 12개 스캔 → 8개 수정

### Auto-fix 완료

| # | 차원 | 위반 | 수정 | 예시 (before → after) |
|---|------|:----:|:----:|----------------------|
| 1a | 색상 (팔레트) | 23 | 23 | text-blue-400 → text-design-text-info |
| 7 | 다크모드 | 12 | 12 | text-white → text-design-text-high-gray |
| 8 | radius | 8 | 8 | rounded-lg → rounded-12 |
| 9 | elevation | 3 | 3 | shadow-md → border border-design-line-small |

### Report-only (확인 필요)

| # | 차원 | 파일 | 내용 |
|---|------|------|------|
| 12 | 반응형 | page.tsx | md:/lg: prefix 없음 |
| 14 | 접근성 | card.tsx:42 | 아이콘 버튼에 aria-label 누락 |
| 16 | 3중 전달 | stats.tsx:18 | 색상만으로 상태 표현 (아이콘/텍스트 없음) |

### 빌드 검증
npm run build → 0 에러
```

## 안전장치

- **롤백**: 수정 전 `git stash`로 백업. 빌드 실패 시 자동 롤백
- **Style-only**: className, style prop만 수정. 로직, 데이터 바인딩, 이벤트 핸들러는 절대 건드리지 않는다
- **동적 클래스 보호**: 템플릿 리터럴(`` `text-${color}` ``), 삼항 연산자 내부는 자동 수정하지 않고 report-only로 보고
- **빌드 검증**: 수정 후 `npm run build` 통과 확인. 2회 실패 시 롤백 상태 유지
- **멱등성**: 2회 연속 실행해도 추가 변경 0건

## Ignore 주석

특정 줄이나 파일을 검증에서 제외할 수 있다:

```tsx
{/* design-check-ignore-next-line */}
<div className="bg-[#FF0000]">의도적 하드코딩</div>

{/* design-check-disable */}        // 파일 전체 무시
{/* design-check-disable color */}  // 색상 차원만 무시
{/* design-check-enable */}         // 무시 해제
```

## CI/CD 연동

### GitHub Actions

```yaml
# .github/workflows/design-check.yml
name: Design Check

on:
  pull_request:
    paths:
      - 'src/**/*.tsx'
      - 'src/**/*.css'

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
        run: npx claude-code "/design-check src/app/ --ci"
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

### Pre-commit Hook

```bash
# .husky/pre-commit
npx claude-code "/design-check -q . --ci"
if [ $? -ne 0 ]; then
  echo "Design system violations detected. Run '/design-check' to fix."
  exit 1
fi
```

### 권장 구성

| 단계 | 모드 | 목적 |
|------|------|------|
| 로컬 개발 중 | Quick | 빠른 피드백 |
| Pre-commit | Quick + CI | 커밋 전 기본 검수 |
| PR | Full + CI | 완전한 검증 |

## 전제 조건

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 설치
- Tailwind CSS 기반 프로젝트
- 시맨틱 디자인 토큰이 정의되어 있어야 한다 (globals.css 또는 tailwind.config에 `design.*` 같은 커스텀 토큰)

시맨틱 토큰이 아직 없다면, 이 스킬은 "위반은 찾지만 교체할 대상이 없는" 상태가 된다. 먼저 디자인 토큰 체계를 만들고 사용하는 것을 권장한다.

## 라이선스

MIT
