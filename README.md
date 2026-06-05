# Three Saints RAG

> 성경 · 불경 · 유학을 비교해 인생 고민에 답하는 RAG 상담 도슨트
> AIFFEL DLthon2 팀 프로젝트

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/irealand-fearP/three-saints-rag/blob/main/notebook/Three_Saints_RAG.ipynb)

<img width="1536" height="1024" alt="Three_Saints_image_v2_zep" src="https://github.com/user-attachments/assets/67e9dd7c-3a29-45cf-8125-a8c42e3153ca" />


하나의 고민을 입력하면 **세 명의 가상 현자**(Bible Saint · Buddhist Saint · Humanist Saint)가
각자의 경전·고전에서 근거를 찾아, 공통점 · 차이점 · 현대적 실천 원칙까지 비교해 답합니다.

```
"신혼집인데 엄마가 자주 찾아와. 아내가 싫어해. 누구 편을 들어야 해?"
                 │
   ┌─────────────┼─────────────┐
 성경 관점   불경 관점   유학 관점
   └─────────────┼─────────────┘
            비교 · 종합 답변
```

---

## ✨ 핵심 특징

- **멀티-관점 비교**: 단일 출처가 아니라 세 전통을 한 화면에서 비교
- **Step-back 검색**: "수업이 지루해" 같은 일상 고민을 보편 주제(배움·인내)로 끌어올려 검색
- **하이브리드 검색**: BM25 + TF-IDF 결합 후 RRF(Reciprocal Rank Fusion)로 융합·재정렬
- **환각 방지**: 근거가 부족하면 지어내지 않고 보편 원리로 답하도록 제약
- **Gradio 웹 UI**: 공개 링크로 바로 시연 가능

---

## 📁 레포 구조

```
.
├── notebook/
│   └── Three_Saints_RAG.ipynb     # 전체 파이프라인 (Colab 실행)
├── proposal/
│   └── PROPOSAL.md                # 프로젝트 제안서
├── evaluation/
│   ├── scoring_sheet.xlsx         # Rubric 채점 시트 (채점자별 탭 + 종합)
│   └── rubric_result.csv          # 평가 결과 집계
├── docs/
│   └── images/                    # 결과 그래프
├── requirements.txt
└── README.md
```

---

## 🚀 실행 방법

이 프로젝트는 **Google Colab**에서 실행하도록 만들어졌습니다.

1. `notebook/Three_Saints_RAG.ipynb` 를 Colab에서 엽니다
2. `런타임 → 런타임 다시 시작`
3. `런타임 → 모두 실행` (위에서부터 순서대로)
4. 중간에 **OpenAI API Key** 입력
5. 마지막 셀에서 출력되는 `gradio.live` 링크를 새 탭에서 열기

> 검색(BM25+TF-IDF)은 CPU로 즉시 동작하며, 답변 생성에만 OpenAI API를 사용합니다.

---

## 🏗️ 시스템 구조

```
질문 입력
   → 도메인 감지 (Step-back: 일상 고민을 보편 주제로 변환)
   → 그룹별 독립 검색 (BM25 + TF-IDF)
   → RRF 융합 + 재정렬
   → GPT 비교 답변 생성 (세 관점 + 공통점/차이점 + 실천 원칙)
```

| 그룹 | Persona | 자료 |
|---|---|---|
| 성경 | Bible Saint | 신약·구약 (개역개정) 66개 파일 |
| 불경 | Buddhist Saint | 금강경·법구경·반야심경 등 9개 파일 |
| 유학/인문 | Humanist Saint | 논어 · 명언 모음 6개 파일 |

---

## 🔧 기술 선택 — 왜 BM25+TF-IDF인가

초기 기획은 dense embedding(BGE-M3)이었으나, 다음 이유로 **키워드 매칭 기반**을 선택했습니다.

- **데이터 특성**: 경전은 "사랑·자비·효·군자"처럼 핵심어가 뚜렷한 짧은 텍스트 → 키워드 매칭이 효과적
- **실행 효율**: 무거운 임베딩 모델 없이 CPU로 즉시 동작, 인덱싱·재현 간편

의미 기반 검색이 필요해지면 BGE-M3로 교체할 수 있도록 검색기를 모듈화해 두었습니다. (→ Future Work)

---

## 📊 평가

정답이 정해지지 않은 **상담 태스크**라 Accuracy·BLEU 같은 자동 metric이 부적합하여,
**사람 채점 Rubric**을 설계했습니다.

- **영역**: 성경 · 불경 · 유학/인문 · 대표답변 (Saint별로 분리해 약점 진단)
- **항목**: 정확성 · 실용성 (각 1~5점)
- **비교**: Before(템플릿) vs After(GPT+패치)

### 결과 (채점자 2인 평균)

| 영역 | Before 종합 | After 종합 | 개선 |
|---|---|---|---|
| 성경 | 2.11 | 4.39 | +2.28 |
| 불경 | 1.91 | 4.52 | **+2.61** |
| 유학/인문 | 1.80 | 4.30 | +2.50 |
| 대표답변 | 2.95 | 4.66 | +1.71 |
| **전체** | **2.19** | **4.47** | **+2.27** |

![Before vs After — 종합 점수 (Bar)](docs/images/chart_bar.png)
![영역별 Before vs After (Radar)](docs/images/chart_radar.png)

**핵심 발견**: Before에서 가장 약했던 관점(불경·유학)일수록 GPT 적용 후 개선폭이 가장 컸습니다.
→ GPT가 세 관점의 균형을 맞췄음을 정량적으로 확인.

---

## 🛠️ 기술 스택

- **검색**: BM25 (rank-bm25), TF-IDF (scikit-learn), RRF
- **답변 생성**: OpenAI GPT
- **UI**: Gradio
- **데이터**: Hugging Face Dataset (`nenae18/life-advice-rag-dataset`)
- **환경**: Google Colab

---

## 🔭 Future Work

- **Dense Embedding 전환**: BGE-M3로 교체 시 Saint별 검색기를 contrastive learning으로 fine-tuning 가능
- **채점자 확대**: 현재 2인 → 4인 이상으로 평가자 간 신뢰도 확보
- **멀티모달 확장**: ColPali 등으로 PDF 원전을 이미지째 검색

---

## ⚠️ 참고

- 답변은 종교·철학 텍스트에 기반한 **참고용 조언**이며, 전문 상담을 대체하지 않습니다.
- 세 전통의 해석을 비교 제시할 뿐, 특정 신앙·사상을 권장하지 않습니다.
