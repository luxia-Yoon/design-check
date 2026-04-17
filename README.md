# design-check

목업 코드의 디자인 시스템 준수 여부를 자동 검증하는 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 스킬.

## 뭘 하는 스킬인가

- 20개 검증 차원 + 15개 Grep 패턴으로 디자인 토큰 위반을 잡는다
- Raw Tailwind 팔레트(`text-green-400`), 하드코딩 hex(`bg-[#1A1A1A]`), 비표준 radius(`rounded-lg`) 등을 시맨틱 토큰으로 자동 교체한다
- 접근성(aria-label, focus, 3중 전달), 반응형, 상태 커버리지는 report-only로 보고한다
- 빌드 검증까지 포함. 수정 후 `npm run build` 통과를 확인한다

## 설치

프로젝트 루트에 복사한다:

```bash
mkdir -p .claude/skills/design-check
curl -o .claude/skills/design-check/SKILL.md \
  https://raw.githubusercontent.com/luxia-Yoon/design-check/main/.claude/skills/design-check/SKILL.md
```

## 사용법

Claude Code에서:

```
/design-check web-luxia/src/app/campaign/
```

### 모드

| 모드 | 명령 | 용도 |
|------|------|------|
| Full | `/design-check {경로}` | 전체 검증 + 자동 수정 |
| Quick | `/design-check -q {경로}` | 빈번한 3개 패턴만 빠르게 |
| CI | `/design-check --ci {경로}` | GitHub Actions/pre-commit용 |

## 커스터마이징

이 스킬은 ALLSALE 디자인 시스템 경로에 맞춰져 있다. 자기 프로젝트에서 쓰려면 SKILL.md에서 아래 경로를 수정한다:

| 항목 | 기본값 | 수정 대상 |
|------|--------|----------|
| CSS 토큰 | `web/src/app/globals.css` | 프로젝트의 글로벌 CSS |
| Tailwind 설정 | `web/tailwind.config.ts` | 프로젝트의 Tailwind config |
| 디자인 시스템 | `web/src/app/design-system/sections/` | 프로젝트의 디자인 토큰 정의 |
| 스캔 대상 | `web-{username}/src/app/` | 검증할 코드 경로 |

## 검증 Tier

| Tier | 방식 | 차원 수 |
|------|------|--------|
| 1 | Auto-fix | 7개 (색상, 타이포, 여백, 다크모드, radius, elevation) |
| 2 | Auto-fix + Report | 2개 (컴포넌트 Do/Don't, 아이콘 사이즈) |
| 3 | Best-effort | 2개 (레이아웃, 마이크로 인터랙션) |
| 4 | Report-only | 4개 (접근성, 반응형, 상태 커버리지, 충돌 클래스) |
| 5 | Report-only (접근성 심화) | 7개 (aria-label, focus, 3중 전달, img alt 등) |

## 라이선스

MIT
