[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

# Awesome Startup Skills

<!-- 배지 -->
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![CI](https://github.com/liangzhengtao/awesome-startup-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/liangzhengtao/awesome-startup-skills/actions/workflows/ci.yml)

> **아이디어에서 IPO까지. 모든 창업자에게 필요한 12가지 AI 스킬.**

---

창업자, 인디 해커, 사이드 프로젝트 빌더를 위한 AI 기반 스킬 큐레이션 컬렉션. 각 스킬은 완전하고 실행 가능한 플레이북입니다 — 프레임워크, 템플릿, 사례 연구, 피해야 할 함정 포함.

**누구를 위한 것인가?**

- 스타트업 아이디어를 검증하는 첫 번째 창업자
- 사이드 프로젝트를 구축하는 솔로 개발자
- 초기 스타트업의 프로덕트 매니저
- 제품을 만들고, 성장시키고, 투자받고, 확장하려는 모든 사람

## 스킬 목록

### 제품 검증

| 스킬 | 설명 | 경로 |
|-------|-------------|------|
| MVP 빌딩 | 72시간 안에 MVP 출시 — 노코드, 로우코드, 또는 풀코드 | [`skills/产品验证/mvp-building.md`](skills/产品验证/mvp-building.md) |
| 사용자 리서치 | 구조화된 인터뷰, 종합, 의사결정 | [`skills/产品验证/user-research.md`](skills/产品验证/user-research.md) |
| 시장 검증 | 시장 존재부터 결제까지 5단계 검증 피라미드 | [`skills/产品验证/market-validation.md`](skills/产品验证/market-validation.md) |

### 그로스 해킹

| 스킬 | 설명 | 경로 |
|-------|-------------|------|
| 콘텐츠 마케팅 | 콘텐츠 피라미드 프레임워크, 재활용, 배포 | [`skills/增长黑客/content-marketing.md`](skills/增长黑客/content-marketing.md) |
| SEO 성장 | 키워드 리서치, 기술 SEO, 스타트업을 위한 링크 빌딩 | [`skills/增长黑客/seo-growth.md`](skills/增长黑客/seo-growth.md) |
| 커뮤니티 빌딩 | 커뮤니티 플라이휠, 참여 의식, 앰배서더 프로그램 | [`skills/增长黑客/community-building.md`](skills/增长黑客/community-building.md) |

### 펀딩

| 스킬 | 설명 | 경로 |
|-------|-------------|------|
| 피치 덱 | 12슬라이드 투자자 스토리와 템플릿, 사례 연구 | [`skills/融资谈判/pitch-deck.md`](skills/融资谈判/pitch-deck.md) |
| 투자자 아웃리치 | 파이프라인 구축, 따뜻한 소개 받기, 펀딩 관리 | [`skills/融资谈判/investor-outreach.md`](skills/融资谈判/investor-outreach.md) |
| 텀 시트 | 경제적 조건, 통제 조건, 협상 전략 | [`skills/融资谈判/term-sheet.md`](skills/融资谈判/term-sheet.md) |

### 기술 스택

| 스킬 | 설명 | 경로 |
|-------|-------------|------|
| SaaS 아키텍처 | 멀티테넌시, 인증, 결제, API 설계 패턴 | [`skills/技术选型/saas-architecture.md`](skills/技术选型/saas-architecture.md) |
| MVP 기술 스택 | 제품 유형별 적절한 스택 선택 의사결정 매트릭스 | [`skills/技术选型/mvp-tech-stack.md`](skills/技术选型/mvp-tech-stack.md) |
| 확장 전략 | 0에서 1M+ 사용자까지 4단계 확장 모델 | [`skills/技术选型/scaling-strategy.md`](skills/技术选型/scaling-strategy.md) |

## 빠른 시작

```bash
# 저장소 클론
git clone https://github.com/liangzhengtao/awesome-startup-skills.git
cd awesome-startup-skills

# 카테고리별로 스킬 둘러보기
ls skills/

# 특정 스킬 읽기
cat skills/产品验证/mvp-building.md
```

**또는 GitHub에서 직접 둘러보세요.** 각 스킬 파일은 다음을 포함한 독립적인 가이드입니다:

- **사용 시점** — 명확한 트리거 조건
- **프레임워크** — 핵심 방법론
- **단계별 가이드** — 실행 가능한 지침
- **템플릿** — 바로 사용 가능한 체크리스트와 워크시트
- **사례 연구** — 실제 스타트업 스토리 (Airbnb, Stripe, Notion 등)
- **함정** — 흔한 실수와 회피 방법

## 추천 읽기 순서

```
첫 번째 창업자 여정:

1. market-validation.md    → 이 아이디어는 가치가 있을까?
2. user-research.md        → 내 사용자는 누구인가?
3. mvp-building.md         → 첫 번째 버전을 어떻게 만들까?
4. mvp-tech-stack.md       → 어떤 기술을 사용해야 할까?
5. content-marketing.md    → 어떻게 첫 사용자를 얻을까?
6. seo-growth.md           → 어떻게 유기적 트래픽을 구축할까?
7. community-building.md   → 어떻게 충성 사용자 기반을 만들까?
8. pitch-deck.md           → 어떻게 투자를 유치할까?
9. investor-outreach.md    → 어떻게 투자자를 찾을까?
10. term-sheet.md          → 어떻게 제안을 평가할까?
11. saas-architecture.md   → 어떻게 확장을 위해 설계할까?
12. scaling-strategy.md    → 어떻게 성장을 다룰까?
```

## 함께 보기

창업자와 빌더를 위한 다른 멋진 컬렉션:

- [awesome-startup](https://github.com/kailashahirwar/awesome-startup) — 스타트업 리소스
- [awesome-entrepreneurship](https://github.com/nicholasgasior/awesome-entrepreneurship) — 창업 리소스
- [awesome-indie](https://github.com/mezod/awesome-indie) — 인디 개발자 리소스
- [awesome-saas](https://github.com/relferreira/awesome-saas) — SaaS 도구 및 리소스
- [awesome-design-tools](https://github.com/LisaDziuba/Awesome-Design-Tools) — 스타트업을 위한 디자인 도구
- [awesome-cto](https://github.com/kuchin/awesome-cto) — CTO 리소스
- [awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) — 셀프호스팅 대안
- [awesome-scalability](https://github.com/binhnguyennus/awesome-scalability) — 확장성 패턴
- [awesome-pitch-decks](https://github.com/jamesmurdza/awesome-pitch-decks) — 피치덱 예시
- [awesome-open-source-businesses](https://github.com/opencompany/awesome-open-source-businesses) — 오픈소스 비즈니스
- [awesome-product-management](https://github.com/dend/awesome-product-management) — 프로덕트 관리 리소스
- [awesome-growth-hacking](https://github.com/benthehuman/awesome-growth-hacking) — 그로스 해킹 리소스

## 기여

기여를 환영합니다! 먼저 [기여 가이드](CONTRIBUTING.md)를 읽어주세요.

참고: [행동 강령](CODE_OF_CONDUCT.md) | [보안 정책](SECURITY.md)

## 라이선스

[MIT](LICENSE) © [liangzhengtao](https://github.com/liangzhengtao)
