<div align="center">

# 🧭 Pricing Distilled

**"가격을 정하는 것과, WTP 분포 위에 구조를 설계해 흘리던 잉여를 회수하는 것은 다르다"**

<br/>

> *"경쟁사보다 조금 싸게 매기는 것과, 고객마다 다른 지불의사(WTP)를 측정해 자기 선택 구조로 잉여를 회수하는 것은 다르다"*

가격 1%가 왜 이익 ~11%를 움직이는 가장 센 레버인지,
단일 가격이 WTP 분포 위에서 잉여를 어떻게 두 방향으로 흘리는지,
티어·버전·번들이 어떻게 고객 스스로 자기 WTP를 신고하게 만드는지,
디코이·앵커·9 엔딩이 실제로 얼마나 작동하고 어디서 역효과가 나는지 —
**메커니즘과 효과 크기, 깨지는 경계까지** 해부해 가격표를 다시 쓰는 손을 쥐여줍니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-phronesis--lab-181717?style=flat-square&logo=github)](https://github.com/phronesis-lab)
[![Series](https://img.shields.io/badge/Phronesis-Applied-D4AF37?style=flat-square&logo=compass&logoColor=white)](https://github.com/phronesis-lab)
[![Docs](https://img.shields.io/badge/Docs-33개-C9A227?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org)
[![Lever](https://img.shields.io/badge/가격_1%25-이익_~11%25-B8860B?style=flat-square)](./price-as-information/04-strongest-lever.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

가격 전략 콘텐츠는 넘쳐납니다. 하지만 대부분은 **"원가에 마진을 붙이거나, 경쟁사를 보고 조금 깎는"** 데서 멈춥니다.
가격표는 3년째 그대로인데, 그 사이 흘려보낸 잉여는 장부에 찍히지 않습니다.

이 레포는 가격을 *정하는* 법이 아니라, WTP 분포 위에 **구조(티어·지표·버전·번들)를 설계해 회수하는** 법을 다룹니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "가치 기반으로 가격을 매겨라" | 단일 가격이 WTP 분포 위에서 잉여를 *두 방향으로 흘리는 기하학*(못 받은 잉여 + 놓친 고객)을 그림과 수치로, 티어·번들이 *분포의 어느 면적을 회수하는지*까지 |
| "가격이 중요하다" | 평균 손익 구조에서 가격 +1% → 이익 ~11%를 *유도*하고, 물량·변동비·고정비 레버와 비교 — 그런데 회의 시간은 비용 절감 9 : 가격 1이라는 *비대칭의 증명* |
| "티어를 세 개 만들어라" | 2급 가격 차별 — 버저닝·펜스가 *고WTP 고객이 스스로 자기 분류를 신고하게* 만드는 메뉴 설계, 정보 비대칭을 우회하는 메커니즘 디자인 |
| "디코이·9 엔딩이 효과적이다" | 심리 기법의 *실측 효과 크기*(수 %대)와 구조 변경의 효과(수십 %대)를 정직하게 구분, 프리미엄 시장에서 9 엔딩이 *역효과* 나는 경계까지 |
| "가격을 올려라" | 인상 손익분기를 숫자로 — 공헌이익률 50% 제품은 +10% 인상 시 *16.7%가 떠나도 본전*, 공포는 분포가 아니라 일화에서 온다 |
| "동적 가격이 미래다" | 차별이 *분노를 사는 조건*(준거 가격·투명성), 우버 서지·아마존 가격 실험이 남긴 공정성 제약의 교훈 |
| 가격 팁 모음 | 깊게 다룬 33개 + numpy 시뮬레이션 + **WTP 실측 프로토콜** + **잉여 누수·번들 시뮬레이션** + **가격 전면 재설계 워크스루** |

> **이 레포의 존재 이유**: 가격은 한 번 정하는 숫자가 아니라 *분포 위에 까는 구조물*이다. 이 레포는 어느 잉여부터 회수할지, 그리고 기법들이 충돌할 때(차별 vs 공정성, 인상 vs 이탈)의 *판단 규칙*을 다룬다.

> **함께 보면 좋은 레포**: [unit-economics-distilled](https://github.com/phronesis-lab) — 가격은 공헌이익·LTV의 최상류입니다. 민감도 1위 레버를 실제로 당기는 곳이 이 레포입니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![Price as Information](https://img.shields.io/badge/🧭_Ch1-가격이라는_정보-D4AF37?style=for-the-badge)](./price-as-information/01-price-distributes-value.md)
[![WTP](https://img.shields.io/badge/🧭_Ch2-지불의사_WTP-C9A227?style=for-the-badge)](./willingness-to-pay/01-wtp-is-distribution.md)
[![Discrimination](https://img.shields.io/badge/🧭_Ch3-가격_차별-B8860B?style=for-the-badge)](./price-discrimination/01-economics-of-discrimination.md)
[![Psychology](https://img.shields.io/badge/🧭_Ch4-심리적_가격-CD853F?style=for-the-badge)](./psychological-pricing/01-anchoring.md)
[![Structure](https://img.shields.io/badge/🧭_Ch5-구조_설계-DAA520?style=for-the-badge)](./structure-design/01-saas-tiers.md)
[![Elasticity](https://img.shields.io/badge/🧭_Ch6-탄력성_실측-BDB76B?style=for-the-badge)](./elasticity-measurement/01-elasticity-optimum.md)
[![Practice](https://img.shields.io/badge/🧭_Ch7-실전-8B7500?style=for-the-badge)](./pricing-in-practice/01-pricing-diagnostic.md)

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 🧭 Chapter 1: 가격이라는 정보

> **핵심 질문:** 가격은 무엇을 하는가 — 수익·선별·신호, 그리고 왜 원가가 아니라 WTP에서 출발해야 하는가?

<details>
<summary><b>가치의 분배, 원가 기반의 오류, 신호 기능, 가장 센 레버의 증명까지 (4개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 가격 = 가치의 분배](./price-as-information/01-price-distributes-value.md) | 소비자 잉여와 마진의 줄다리기, 가격이 하는 *세 가지 일*(수익·선별·신호) |
| [02. 원가 기반의 오류](./price-as-information/02-cost-plus-fallacy.md) | 원가는 *바닥일 뿐 출발점이 아니다* — WTP에서 거꾸로 내려오는 순서 |
| [03. 가격의 신호 기능](./price-as-information/03-price-as-signal.md) | 비싼 것이 좋아 보이는 조건(품질 불확실성), *포지셔닝과의 결속*(brand 직결) |
| [04. 가장 센 레버의 증명](./price-as-information/04-strongest-lever.md) | 평균 손익 구조에서 가격 1% → 이익 ~11% *유도*, 물량·원가 레버와의 비교 (ue 민감도의 완결) |

</details>

<br/>

### 🧭 Chapter 2: 지불의사(WTP)

> **핵심 질문:** WTP는 고객마다 다른 분포다 — 단일 가격은 이 분포 위에서 어디를 흘리는가?

<details>
<summary><b>분포로서의 WTP, 측정법, 가치 기반 가격, 세그먼트, WTP를 만드는 법까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. WTP는 분포다](./willingness-to-pay/01-wtp-is-distribution.md) | 고객마다 다르다 — 단일 가격이 잉여를 *두 방향으로 흘리는 기하학* |
| [02. WTP 측정](./willingness-to-pay/02-measuring-wtp.md) | Van Westendorp·컨조인트·실거래 데이터, 설문의 *체계적 과대보고*(stat 직결) |
| [03. 가치 기반 가격](./willingness-to-pay/03-value-based-pricing.md) | 경제적 가치 추정(EVC) — 차선책 가격 + 차별 가치의 *정량화 절차* |
| [04. 세그먼트별 WTP](./willingness-to-pay/04-segment-wtp.md) | 누가 왜 더 내나 — 용도·긴급도·대체재·지갑의 *4요인* |
| [05. WTP를 만드는 법](./willingness-to-pay/05-creating-wtp.md) | 가격을 받는 게 아니라 *가치 인식을 설계한다*(persuasion 직결), 가치 커뮤니케이션 |

</details>

<br/>

### 🧭 Chapter 3: 가격 차별

> **핵심 질문:** 고객마다 다른 가격을 어떻게 정당하게, 그리고 분노 없이 받아낼 것인가?

<details>
<summary><b>차별의 경제학, 자기 선택(2급), 3급 차별, 시간 차별, 공정성 제약까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 차별의 경제학](./price-discrimination/01-economics-of-discrimination.md) | 1·2·3급의 구조, *잉여 회수의 기하학*(microeconomics 예고), 차익거래 방지 조건 |
| [02. 자기 선택(2급)](./price-discrimination/02-self-selection.md) | 버저닝·티어·수량 할인 — 고객이 *스스로 WTP를 신고하게* 만드는 메뉴 설계 |
| [03. 3급 차별](./price-discrimination/03-third-degree.md) | 학생·지역·신규 할인 — 관측 가능한 신호로 분리, *경계 누수*의 관리 |
| [04. 시간 차별](./price-discrimination/04-temporal-discrimination.md) | 스키밍 vs 침투의 선택 기준, 동적 가격(수요 연동)의 *조건과 반발* |
| [05. 공정성 제약](./price-discrimination/05-fairness-constraint.md) | 차별이 *분노를 사는 조건*(준거 가격·투명성), 우버 서지·아마존 실험의 교훈 |

</details>

<br/>

### 🧭 Chapter 4: 심리적 가격

> **핵심 질문:** 심리 가격 기법은 실제로 얼마나 작동하며, 어디서 역효과가 나는가?

<details>
<summary><b>앵커링, 단수 가격, 디코이, 프레이밍과 분할, 무료의 마력까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 앵커링](./psychological-pricing/01-anchoring.md) | 정가-할인 구조·프리미엄 옵션의 앵커 효과(bias 직결), 첫 가격이 *준거점이 되는* 구조 |
| [02. 단수 가격](./psychological-pricing/02-charm-pricing.md) | 9 엔딩의 실증(좌측 자릿수 효과)과 *한계* — 프리미엄 포지셔닝에선 역효과 |
| [03. 디코이 효과](./psychological-pricing/03-decoy-effect.md) | 비대칭 지배 대안의 메커니즘(이코노미스트 사례), 설계 절차와 *윤리 경계* |
| [04. 프레이밍과 분할](./psychological-pricing/04-framing-partitioning.md) | 월 환산·하루 커피값·수수료 분리의 심리, 드립 프라이싱의 경계(*방어 겸용*) |
| [05. 무료의 마력](./psychological-pricing/05-power-of-free.md) | 0의 특수성(거래 비용·손실 부재), 프리미엄 전환율의 수학과 *무료의 숨은 비용* |

</details>

<br/>

### 🧭 Chapter 5: 구조 설계

> **핵심 질문:** 티어·지표·번들을 어떻게 설계해 분포의 더 넓은 면적을 회수할 것인가?

<details>
<summary><b>SaaS 티어, 가격 지표, 프리미엄·트라이얼, 번들링, 인상의 기술, 할인의 규율까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. SaaS 티어 설계](./structure-design/01-saas-tiers.md) | Good-Better-Best의 근거, 기능 배분 원칙(*펜스*: 가치 큰 기능을 위로), 티어 수의 실증 |
| [02. 가격 지표 선택](./structure-design/02-pricing-metric.md) | per seat·usage·flat — 가치와 비용에 *정렬된 지표*의 판정 기준, 잘못된 지표의 마찰 |
| [03. 프리미엄·트라이얼](./structure-design/03-freemium-trial.md) | 무료의 범위 설계(가치 맛보기 vs 잠식), 전환 퍼널의 수학(funnel 직결) |
| [04. 번들링](./structure-design/04-bundling.md) | 번들이 *WTP 이질성을 회수하는* 수학(2상품 수치 예제), 순수·혼합 번들의 선택 |
| [05. 인상의 기술](./structure-design/05-price-increase.md) | grandfathering·고지·가치 동반 인상, 인상 후 *이탈의 손익분기* 계산 |
| [06. 할인의 규율](./structure-design/06-discount-discipline.md) | 할인이 *학습되는 메커니즘*(준거 가격 하락), 영업 할인 권한의 통제 설계(incentive 예고) |

</details>

<br/>

### 🧭 Chapter 6: 탄력성 실측

> **핵심 질문:** 이익을 최대화하는 가격은 어디이며, 탄력성을 어떻게 실제로 측정하는가?

<details>
<summary><b>탄력성과 최적점, 측정법, 이질성, 경쟁과 가격까지 (4개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 탄력성과 최적점](./elasticity-measurement/01-elasticity-optimum.md) | 가격 탄력성의 정의, 이익 최대 가격의 조건(*한계수입=한계비용*의 실전 번역) |
| [02. 탄력성 측정](./elasticity-measurement/02-measuring-elasticity.md) | 가격 실험(Ch5 퍼널의 특수 절차)·자연 실험·과거 변동 데이터, *각각의 함정* |
| [03. 탄력성의 이질성](./elasticity-measurement/03-elasticity-heterogeneity.md) | 세그먼트·채널·시점마다 다르다 — *평균 탄력성의 함정*(stat 심슨 경계) |
| [04. 경쟁과 가격](./elasticity-measurement/04-competition-pricing.md) | 가격 인하의 *보복 균형*, 가격 전쟁이 시작되고 끝나는 구조(game-theory 예고) |

</details>

<br/>

### 🧭 Chapter 7: 실전

> **핵심 질문:** 내가 지금 흘리고 있는 잉여는 어디 있고, 가격표를 어떻게 전면 재설계하는가?

<details>
<summary><b>가격 진단, B2B 협상, 가격으로 거짓말하는 법, 종합 워크스루까지 (4개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 가격 진단 체크리스트](./pricing-in-practice/01-pricing-diagnostic.md) | 흘리는 잉여 찾기 — 단일 가격·지표 불일치·할인 누수·*동결 연수* |
| [02. B2B 가격과 협상](./pricing-in-practice/02-b2b-negotiation.md) | 리스트 가격의 역할, *할인 사다리와 양보 설계*(negotiation 직결) |
| [03. 가격으로 거짓말하는 법](./pricing-in-practice/03-deceptive-pricing.md) | 드립 프라이싱·숨은 갱신 인상·미끼 가격 — *방어용 카탈로그* |
| [04. 종합](./pricing-in-practice/04-synthesis.md) | 가상 제품의 가격 *전면 재설계* — WTP 측정→구조→심리→실험 검증 풀 워크스루 |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 "지금 흘리는 잉여를 당장 막고 싶다" — 가격 동결 중인 운영자 (2주)</b></summary>

<br/>

**Week 1 — 레버와 분포의 직관**
```
Ch1-04  가장 센 레버의 증명   (가격 1% = 이익 ~11%)
Ch2-01  WTP는 분포다          (단일 가격이 흘리는 두 잉여)
Ch5-05  인상의 기술           (이탈 손익분기 계산)
Ch7-01  가격 진단 체크리스트   (내 가격표의 누수 지점)
```

**Week 2 — 구조로 회수하기**
```
Ch3-02  자기 선택(2급)        (티어가 WTP를 신고하게)
Ch5-01  SaaS 티어 설계        (펜스로 회수)
Ch5-04  번들링                (이질성 회수의 수학)
Ch7-04  종합                  (전면 재설계 워크스루)
```

</details>

<details>
<summary><b>🔵 가격 설계를 체계적으로 익히고 싶은 사람 (7주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — 가격이라는 정보
Week 2  Chapter 2 전체 — 지불의사(WTP)
Week 3  Chapter 3 전체 — 가격 차별
Week 4  Chapter 4 전체 — 심리적 가격
Week 5  Chapter 5 전체 — 구조 설계
Week 6  Chapter 6 전체 — 탄력성 실측
Week 7  Chapter 7 전체 — 실전
```

</details>

<details>
<summary><b>🔴 "심리 가격을 제대로 쓰고 싶다" — 효과 크기를 알고 싶은 마케터 (집중 코스)</b></summary>

<br/>

```
핵심 경로 (각 문서의 "🔨 반례"에서 역효과 조건을 반드시 확인)

Step 1  Ch4-01  앵커링            (첫 가격이 준거점이 되는 구조)
Step 2  Ch4-03  디코이 효과        (비대칭 지배 대안의 메커니즘)
Step 3  Ch4-02  단수 가격          (9 엔딩의 한계와 역효과)
Step 4  Ch4-04  프레이밍과 분할    (월 환산·드립 프라이싱)
Step 5  Ch4-05  무료의 마력        (0의 특수성과 숨은 비용)
Step 6  Ch3-05  공정성 제약        (기법이 분노를 사는 경계)
Step 7  Ch7-03  가격으로 거짓말하는 법 (윤리 경계 — 방어 겸용)

심리 기법(수 %대)과 구조 변경(수십 %대)의 효과 크기 차이를 늘 의식하세요.
```

</details>

---

## 📖 각 문서 구성 방식 (phronesis 표준)

모든 문서는 동일한 10개 섹션으로 작성됩니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서가 바꾸려는 *결정* (가격표의 실제 변경) |
| 🌍 **어디서 마주치나** | 사업·일상에서 이 원리가 작동하는 장면 |
| 🔍 **통념** | 흔한 오해, 그 오해가 *비싼 이유* |
| ⚙️ **메커니즘** | 잉여의 기하학(수요곡선)과 수치 예제로 — 왜 그렇게 작동하는가 |
| 📜 **사례** | 공개된 가격 변경·실험의 *전후 데이터* |
| 🔨 **반례** | *깨지는 조건* — 효과 크기의 한계와 역효과 (이 레포의 심장) |
| 🧬 **횡단 연결** | 다른 레이어에서 반복되는 같은 구조 |
| ⚖️ **트레이드오프** | 이 원리를 적용하는 비용 |
| 🧭 **판단 규칙** | Principle → Boundary → Rule |
| 🤔 **다음 질문** | 미해결 질문, 다음 문서 연결 |

> 이 레포에서 **🔨 반례가 가장 중요합니다.** 가격 레포의 실패 양식은 "기법의 효과 과대평가"이므로, 모든 문서는 *그 기법이 역효과를 낸 실제 사례*(프리미엄 시장의 9 엔딩, 공정성 분노, 준거 가격 학습 등)를 최소 1개 포함합니다.

### 🔨 반례 데이터베이스 (맛보기)

각 챕터에서 *기법이 실제로 깨진* 공개 사례를 가져옵니다. 성공 사례와 같은 비중으로 실패 사례를 함께 봅니다.

| 챕터 | 기법이 깨진 실제 사례 |
|------|----------------------|
| 1. 가격이라는 정보 | JCPenney의 "공정 가격"(앵커 제거) 실패 · 원가 기반 가격의 마진 누수 |
| 2. 지불의사 | 설문 WTP ≠ 실제 지불(체계적 과대보고) · 신제품 WTP 과대 추정 |
| 3. 가격 차별 | 아마존 DVD 가격 차별 실험 철회(2000) · 코카콜라 날씨 연동 자판기 반발 |
| 4. 심리적 가격 | 프리미엄 브랜드의 9 엔딩 역효과 · 드립 프라이싱 규제(항공·티켓) |
| 5. 구조 설계 | 과도한 티어 수의 선택 마비 · Netflix 2011 분리 인상(Qwikster) 역풍 |
| 6. 탄력성 실측 | 평균 탄력성의 심슨 함정 · 가격 전쟁(항공·통신)의 공멸 |
| 7. 실전 | 숨은 갱신 인상의 신뢰 붕괴 · 할인 학습으로 정가가 무의미해진 사례 |

---

## 🔬 검증 프로토콜

> WTP 실측 + 탄력성·번들 시뮬레이션 + 가격 실험 설계. 핵심은 **"가격 구조의 수학적 골격을 코드로 재현하고, 실측·반례로 경계를 친다"** 입니다.
>
> 각 문서의 코드는 `pip install numpy` 환경(필요 시 미니 설문 n≥30)에서 문서 위에서부터 순서대로 실행됩니다.

```python
# 환경: Python 3 + numpy + 미니 설문(지인/커뮤니티 n≥30)

# 1) 가격 레버의 증명  ── 이 레포의 척추
#    평균 손익 구조(영업이익률 ~9%) 가정: 가격/물량/변동비/고정비 1% 개선
#    → 이익 영향 각각 계산 → 가격 ~11% > 변동비 > 물량 > 고정비 확인

# 2) Van Westendorp 실측
#    내 프로젝트(또는 가상 제품)로 4질문 설문 n≥30
#    → 수용 가격 범위 도출 + "설문 WTP ≠ 실제 지불"의 보정 문헌 대조

# 3) 단일 가격의 잉여 누수 시뮬레이션
#    WTP ~ 로그정규 분포 가정: 단일 가격 최적점 vs 2티어 vs 3티어
#    → 회수 잉여 비교 → 티어 추가의 한계 효용 체감 확인

# 4) 번들링 수치 재현
#    2고객×2상품 WTP 매트릭스(역상관 케이스)
#    → 개별 판매 vs 순수 번들 vs 혼합 번들 수익 비교 → 번들 우위 조건 도출

# 5) 디코이 자기 실험
#    2옵션 vs 디코이 추가 3옵션 선택지를 지인 두 그룹에
#    → 타깃 옵션 선택률 변화 측정, 문헌 효과 크기와 대조

# 6) 인상 손익분기 계산
#    가격 +10% 시 허용 가능한 이탈률 상한 = f(공헌이익률) 유도
#    → "인상이 손해가 되려면 얼마나 떠나야 하는가"를 숫자로 (대부분 직관보다 큼)
```

---

## 🧠 핵심 분석 대상

```
단일 가격의 잉여 누수 (WTP 분포의 기하학):
  WTP
   │╲  ← 이 위 고객: 더 낼 수 있었다 (못 받은 잉여)
   │  ╲
  P├────╲─────── 단일 가격
   │      ╲ ← 이 아래 고객: 살 뻔했다 (놓친 판매)
   │        ╲
   └──────────╲──→ 고객 수
  → 티어·버전·번들 = 분포의 더 넓은 면적을 회수하는 구조물
  → 가격 설계의 질문: "어느 잉여부터 회수할 것인가"

가격 1% = 이익 ~11% (가장 센 레버):
  매출 100, 변동비 60, 고정비 31 → 이익 9
  가격 +1% (물량 불변) → 매출 101 → 이익 10 (+11.1%)
  물량 +1% → 공헌이익 +0.4 → 이익 9.4 (+4.4%)
  → 가격은 전액이 이익으로 직행한다 (원가가 안 붙으므로)
  → 그런데 회의 시간은 비용 절감 9 : 가격 1 — 비대칭의 수정이 이 레포의 일

자기 선택 메뉴 (2급 차별의 마법):
  고WTP 고객에게 "당신 비싼 거 사세요"라고 말할 수 없다
  → 대신 메뉴를 깐다: Basic(제한) / Pro(핵심 가치) / Enterprise(보장·통제)
  → 펜스(fence): 고WTP가 Basic으로 못 내려가게 막는 기능 차이
  → 고객이 스스로 자기 분류를 신고한다 (정보 비대칭의 우회 — game theory 예고)

인상의 손익분기 (인상 공포의 해독제):
  공헌이익률 50% 제품, 가격 +10%
  → 이익 유지에 허용되는 이탈 상한 = 10/(50+10) ≈ 16.7%
  → "10% 올리면 고객 16%가 떠나도 본전" — 실제 이탈은 대개 그보다 작다
  → 공포는 분포가 아니라 일화(항의 메일)에서 온다 (prob 가용성)

판단 규칙 예시 (Principle → Boundary → Rule):
  Principle : 가격은 원가나 경쟁사가 아니라 측정된 WTP에서 출발한다
  Boundary  : 순수 커머디티(차별 가치 0, 비교 완전)에선 시장가가 곧
              천장이다 — 이때 가격 설계의 여지는 번들·서비스 결합으로만 열린다
  Rule      : 연 1회 가격 리뷰를 캘린더에 박는다(동결은 결정이지 디폴트가
              아니다). 리뷰에선 ①최근 WTP 신호 ②인상 손익분기 ③티어
              펜스 누수 3가지를 점검하고, 인상 시엔 가치 추가와 함께,
              기존 고객 유예와 함께 집행한다
```

---

## 🔗 레포 연결

```
⬆️ 선행 학습
  unit-economics-distilled     → 가격은 공헌이익·LTV의 최상류 (민감도 1위 레버)
  cognitive-bias-distilled     → 앵커·프레이밍·손실회피 (심리 가격의 원료)

🤝 시너지
  positioning-brand-distilled  → 가격은 포지셔닝 신호 — 브랜드가 WTP를 만든다
  persuasion-psychology-distilled → 가치 인식 = 설득의 결과

🧬 수렴
  microeconomics-distilled     → L3, 가격 차별·탄력성의 이론적 토대
  negotiation-distilled        → B2B 가격은 협상으로 완성
  game-theory-distilled        → L3, 가격 전쟁의 게임 구조
```

---

## 🙏 Reference

- *Monetizing Innovation* — Madhavan Ramanujam (제품 전에 가격, WTP 우선)
- *Confessions of the Pricing Man* — Hermann Simon (가격 레버의 증명과 실전)
- *Priceless* — William Poundstone (심리 가격의 실증사)
- *The Strategy and Tactics of Pricing* — Nagle & Müller (교과서의 표준)
- Van Westendorp PSM 원 방법론 자료
- Patrick Campbell(ProfitWell/Paddle) 공개 연구 — SaaS 가격 데이터

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with 🧭 by [Phronesis Lab](https://github.com/phronesis-lab)

<br/>

**"가격을 정하는 것과, WTP 분포 위에 구조를 설계해 흘리던 잉여를 회수하는 것은 다르다"**

</div>
