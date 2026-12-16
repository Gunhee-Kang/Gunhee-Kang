# 조절 T 세포 (Regulatory T cells, Treg) — Janeway's Immunobiology 10판 기준 정리

> ⚠️ 참고: 노트북의 PDF 파일에 아직 접근하지 못해, 이 문서는 책의 원문을 직접 옮긴 것이 아니라
> Janeway 10판이 Treg를 다루는 구성과 내용을 기준으로 작성한 한국어 학습 정리본입니다.
> 파일이 연결되면 실제 본문과 대조해 쪽수·그림 번호까지 맞춘 버전으로 다시 만들 수 있습니다.

## 0. 책에서 Treg가 흩어져 있는 위치

| 장 | 다루는 내용 |
|---|---|
| **8장** Development of B and T Lymphocytes | 흉선에서의 tTreg 발생 (agonist selection) |
| **9장** T Cell-Mediated Immunity | Treg 아형, 분화 조건, 억제 기전 |
| **12장** The Mucosal Immune System | 장내 pTreg, 미생물총과의 상호작용 |
| **15장** Autoimmunity and Transplantation | FOXP3 결손(IPEX), 자가면역, 이식 관용 |
| **16장** Manipulation of the Immune Response | 종양면역에서의 Treg, 치료적 조작 |

---

## 1. 개념 — 왜 Treg가 필요한가

중추 관용(central tolerance)은 완벽하지 않습니다. 흉선의 음성 선택(negative selection)을 빠져나간
자가반응성 T 세포가 말초에 존재하며, 이들을 제어하는 것이 **말초 관용(peripheral tolerance)** 입니다.
Treg는 말초 관용의 **능동적(dominant, 우성)** 기전을 담당합니다.

- **수동적 관용**: anergy(무반응), deletion(제거), ignorance(무시) — 세포 자체의 상태 변화
- **능동적/우성 관용**: Treg가 *다른* 세포를 억제 → 세포를 옮겨주면 관용도 함께 전달됨 (transferable)

이 "우성"이라는 성질이 핵심 근거입니다. 정상 마우스의 CD4⁺CD25⁺ 세포를 제거하면 다장기 자가면역이
생기고, 다시 넣어주면 막아집니다.

## 2. 표지자와 전사인자

- **CD4⁺ CD25^high** (IL-2 수용체 α사슬, IL2RA)
- **FOXP3** — 계통 결정 전사인자(master transcription factor)
  - 사람: *FOXP3* 돌연변이 → **IPEX** (Immunodysregulation, Polyendocrinopathy, Enteropathy, X-linked)
  - 마우스: *scurfy* 돌연변이 (FOXP3 자연 결손) → 치명적 림프증식성 자가면역
  - ⚠️ 주의: 사람의 활성화된 일반 T 세포도 FOXP3를 일시적으로 낮게 발현 → 사람에서는 FOXP3만으로
    Treg를 단정할 수 없음
- **CD127 (IL-7Rα) 낮음** — 사람 Treg 분리에 유용한 음성 표지자
- 기타: CTLA-4(구성적 발현), GITR, LAG-3, Helios(tTreg 치우침), Neuropilin-1(마우스 tTreg)
- **TSDR** (Treg-specific demethylated region): *Foxp3* 유전자좌의 CNS2 부위가 탈메틸화되어야
  FOXP3 발현이 안정적으로 유지됨 → tTreg는 탈메틸화, 갓 유도된 iTreg는 메틸화 상태라 불안정

## 3. 아형 — 어디서 생겼는가

### (1) tTreg / nTreg — 흉선 유래 (thymic-derived)
- **agonist selection**: 자가항원에 대해 *상대적으로 높은* 친화도를 가진 TCR을 지닌 흉선세포가
  죽는 대신 Treg 계통으로 전환됨. 음성 선택의 역치 바로 아래 구간.
- CD28 공동자극과 **IL-2 신호**가 필수 (IL-2 또는 CD25 결손 마우스는 Treg가 부족해 자가면역 발생)
- 주로 **자가항원**에 특이적 → 자가면역 예방의 주축
- TSDR 탈메틸화 → 안정적

### (2) pTreg / iTreg — 말초 유래 (peripherally induced)
- 성숙한 naive CD4 T 세포가 말초에서 전환
- 유도 조건: **TGF-β + IL-2**, 강하지 않은 TCR 자극, 낮은 공동자극, **레티노산(retinoic acid)**
  (장 CD103⁺ 수지상세포가 생산)
- 주로 **외래·무해 항원**(음식물 항원, 공생 미생물)에 특이적 → 점막 관용의 핵심
- *in vitro* 유도분은 iTreg라고 구분해 부르기도 함

### (3) Tr1 세포
- FOXP3 음성, **IL-10 다량 생산**으로 억제. 만성 항원 노출 + IL-10/IL-27 환경에서 생김

### (4) 조직 특화 Treg
- Treg는 자신이 억제할 상대의 전사 프로그램을 일부 차용함
  - T-bet⁺ Treg → Th1 반응 억제
  - IRF4/STAT3⁺ Treg → Th2/Th17 반응 억제
  - Bcl-6⁺ **Tfr**(follicular regulatory) → 배중심(germinal center) 반응 억제
  - RORγt⁺ Treg → 장내 미생물총에 반응, 장 항상성 유지
- 지방조직, 근육, 피부 Treg는 면역 억제를 넘어 **조직 복구·대사 조절**에도 관여

## 4. 억제 기전 (mechanisms of suppression)

### A. IL-2 경쟁 (cytokine deprivation)
Treg는 CD25^high라 IL-2를 고친화도로 흡수하지만, 스스로는 IL-2를 만들지 못함(FOXP3가
*Il2* 전사를 억제). 결과적으로 주변 이펙터 T 세포의 생존·증식에 필요한 IL-2를 빼앗음.
→ Treg는 생존을 위해 다른 세포가 만든 IL-2에 의존하는 **"IL-2 의존적 기생"** 구조

### B. CTLA-4를 통한 공동자극 차단
- Treg는 CTLA-4를 구성적으로 높게 발현
- CTLA-4가 수지상세포 표면의 **B7 (CD80/CD86)** 을 **trans-endocytosis**로 뜯어가 제거
  → APC의 공동자극 능력 자체를 떨어뜨림 (세포 외재적 억제)
- Treg 특이적 *Ctla4* 결손 마우스 → 치명적 자가면역. 사람의 CTLA-4 haploinsufficiency도 면역이상
- 임상 연결: 항-CTLA-4 항체(ipilimumab)의 항종양 효과 일부는 종양 내 Treg 억제 해제/제거에서 옴

### C. 억제성 사이토카인
- **IL-10**: APC의 MHC class II·B7 발현 감소, 염증성 사이토카인 억제. 장 점막에서 특히 중요
  (*IL10*/*IL10RA/B* 결손 → 조기발병 중증 대장염)
- **TGF-β**: 증식 억제 + 추가 pTreg 유도 (양성 되먹임, infectious tolerance)
- **IL-35** (IL-12 계열 이종이량체)

### D. 대사성 억제
- **CD39 / CD73** 외향효소: ATP → AMP → **아데노신** 생성.
  아데노신이 이펙터 T 세포의 A2A 수용체를 자극해 cAMP 상승 → 기능 억제

### E. 세포독성
- 일부 Treg는 **그랜자임 B/퍼포린**으로 이펙터 세포나 APC를 직접 제거

### F. APC와의 물리적 경쟁
- 수지상세포 주변을 둘러싸 naive T 세포의 접근·안정적 시냅스 형성을 방해

> 정리 포인트: **직접 억제(사이토카인, 아데노신, 세포독성) vs. APC 조작(CTLA-4, 물리적 차단) vs.
> 자원 고갈(IL-2)** 세 축으로 묶어서 외우면 시험에 쓰기 좋습니다.

## 5. 임상·질환 연결

| 상황 | 내용 |
|---|---|
| **IPEX** | *FOXP3* 돌연변이 → 신생아기 설사(장염), 1형 당뇨, 갑상선염, 습진, 자가면역 혈구감소. 조혈모세포이식이 근치적 치료 |
| **IL-2/CD25 결손** | Treg 수·기능 저하 → 자가면역, 림프증식 |
| **다발성 경화증·1형 당뇨·류마티스 관절염** | Treg 수보다 **기능 저하 / 불안정성**(ex-Treg로 전환)이 문제로 제시됨 |
| **알레르기** | 알레르겐 면역요법(SIT)의 기전 중 하나가 알레르겐 특이 Treg 유도 및 IgG4 전환 |
| **종양** | 종양 내 Treg 침윤은 대개 **예후 불량**. Treg 제거·약화가 면역항암 전략 (항-CTLA-4, 항-CCR4) |
| **이식** | Treg 기반 세포치료로 이식편 관용 유도 시도 중 |
| **치료적 응용** | 저용량 IL-2 (Treg 선택적 확장), Treg 입양이식, CAR-Treg |

## 6. 시험 대비 핵심 문장 10개

1. Treg는 말초 관용의 **우성(dominant)** 기전이며, 세포 이식으로 관용이 전달된다.
2. FOXP3는 Treg의 계통 결정 전사인자이고, 결손 시 사람은 IPEX, 마우스는 scurfy.
3. tTreg는 흉선에서 자가항원에 대한 중간~높은 친화도 TCR로 **agonist selection**을 거쳐 생긴다.
4. pTreg는 말초에서 **TGF-β + IL-2 (+레티노산)** 환경에서 외래·식이 항원에 대해 유도된다.
5. Treg는 IL-2를 만들지 못하지만 IL-2에 의존하며, CD25^high로 주변 IL-2를 고갈시킨다.
6. CTLA-4는 B7을 trans-endocytosis로 제거해 APC의 공동자극 능력을 떨어뜨린다.
7. IL-10은 특히 장 점막 항상성에, TGF-β는 억제와 추가 Treg 유도(infectious tolerance)에 작용한다.
8. CD39/CD73 → 아데노신 경로는 대사성 억제 기전이다.
9. TSDR(CNS2) 탈메틸화가 FOXP3 발현의 안정성을 결정하며, iTreg는 상대적으로 불안정하다.
10. 종양 내 Treg는 항종양 면역을 억제하므로, 치료는 Treg를 줄이는 방향(자가면역에서는 늘리는 방향)이다.

## 7. 헷갈리기 쉬운 포인트

- **CD25 = Treg 표지자?** 아닙니다. 활성화된 일반 T 세포도 CD25를 올립니다. CD25^high + CD127^low + FOXP3 조합으로 봐야 합니다.
- **TGF-β는 Treg도 만들고 Th17도 만든다.** 결정 요인은 **IL-6**(+IL-23) 유무 — 염증 환경이면 Th17, 아니면 pTreg.
- **Treg는 항상 좋은 것?** 자가면역·알레르기·이식에서는 유익, 감염·종양에서는 방해가 됩니다.
- **tTreg vs pTreg 항원 특이성**: tTreg → 주로 자가항원 / pTreg → 주로 외래·공생 항원.
