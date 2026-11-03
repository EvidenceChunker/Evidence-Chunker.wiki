이 페이지는 **Evidence-Chunker v0.1.2**와 Docling `HybridChunker`의 청킹·검색 평가 조건 및 결과를 기록합니다. 연구용 검색 텍스트 변형은 정식 버전과 구분합니다.

## Environment and dataset

| 항목 | 설정 |
| --- | --- |
| PDF | 90개 |
| 평가 QA | 2,239개 (`QA_v2_verified`) |
| 원본 QA | 2,725개 (독립 구조 감사 후 486개 보류) |
| Evidence-Chunker | v0.1.2, commit `87a43e4f15e50b3ad27e91769ffe9e1864e06791` |
| Docling / Docling Core | 2.143.1 / 2.105.0 |
| Embedding | `sentence-transformers/all-MiniLM-L6-v2` |
| 문맥 설정 | `bbox_threshold=300.0`, `sim_threshold=0.0` |
| 비교 조건 | 동일 PDF, 동일 Docling 파싱 결과, 동일 QA/임베딩 모델 |
| 검색 집계 | 전체 검색 후보를 `chunk_id`별 max-pool로 집계 |
| 처리 실패 | 0 / 90 PDF |

최신 Docling 감사에서는 평가 대상 라이브러리를 사용하지 않고 문항의 표·문맥 근거를 확인했습니다. **602문항**의 표 인덱스는 최신 파싱에 맞춰 별도 매핑했습니다. 자세한 선정 절차는 [QA Generation](QA-Generation)을 참고하세요.

### PDF size and table distribution

아래 범위는 **평가에 사용된 90개 PDF에서 관측한 최솟값과 최댓값**입니다. 라이브러리의 공식 지원 페이지 수·표 개수 제한을 의미하지 않습니다. 페이지 및 표 개수는 평가 당시 Docling 파싱 결과 기준입니다.

| 항목 | 최솟값 | 최댓값 | 중앙값 | 전체 합계 |
| --- | ---: | ---: | ---: | ---: |
| PDF 페이지 수 | 5 | 173 | 36 | 4,185 |
| PDF당 표 개수 | 2 | 70 | 9 | 1,258 |

### Document categories

데이터셋은 학술 논문과 미국 정부·공공기관 보고서로 구성되어 있습니다. 아래 분류는 **문서 출처·파일 식별자 기준**이며, 페이지·표 범위는 평가 결과에서 집계했습니다.

| 번호 | PDF 유형 | 개수 | 출처 | 페이지 범위 | 표 개수 범위 |
| --- | --- | ---: | --- | ---: | ---: |
| 1–30 | LLM/ML 논문 (Transformer, BERT, Llama, GPT-4, MMLU 등) | 30 | arXiv | 9–162 | 3–51 |
| 31–44, 90 | 미국 의회예산처(CBO) 보고서 (예산 전망, 주택금융, SNAP 등) | 15 | [cbo.gov](https://www.cbo.gov/) | 11–173 | 3–70 |
| 45–59 | 미국 회계감사원(GAO) 보고서 | 15 | [gao.gov](https://www.gao.gov/) | 12–88 | 3–54 |
| 60–74 | IEEE 기술·공학 논문 (15개 중 7개 IEEE Access) | 15 | IEEE Xplore | 5–44 | 2–17 |
| 75–89 | 금융·경제 연구 논문 (Fama–French, Damodaran 등) | 15 | SSRN | 8–159 | 5–46 |
| **전체** | **5개 문서 유형** | **90** | — | **5–173** | **2–70** |

## Latency

측정값은 동일 실험에서 기록된 **PDF별 단계 소요 시간**입니다. 90개 문서의 관측값을 집계했으며, 단위는 초/PDF입니다.

| 처리 단계 | 최솟값 | 중앙값 | 최댓값 |
| --- | ---: | ---: | ---: |
| Docling 파싱 | 2.21초 | 19.02초 | 134.70초 |
| HybridChunker 청킹 | 1.24초 | 2.38초 | 28.08초 |
| EvidenceUnit 구성 | 0.03초 | 0.19초 | 6.15초 |

임베딩 생성 단계의 PDF별 중앙값은 HybridChunker 검색 표현 **0.47초**, Evidence-Chunker v0.1.2 검색 표현 **0.61초**였습니다. 이는 각 방식의 검색 후보 전체를 임베딩한 시간이며, 생성되는 벡터 수가 다를 수 있습니다.

검색 랭킹 소요 시간(기록된 전체 랭킹 시간 ÷ 2,239개 QA)은 HybridChunker **0.0486ms/QA**, Evidence-Chunker v0.1.2 **1.0226ms/QA**입니다. 랭킹 외의 질의 임베딩 생성이나 전체 RAG 요청 시간은 포함하지 않습니다.

**측정 범위 및 해석상 주의사항**

- PDF 파싱은 문서당 한 번 실행한 **공통 단계**입니다. 각 방식별로 PDF를 따로 파싱한 독립 실행 시간은 아닙니다.
- 청킹·임베딩·검색 단계는 순차 측정되었으며, 캐시·모델 상태의 영향을 받을 수 있습니다.
- `HybridChunker 청킹`과 `EvidenceUnit 구성`은 작업 범위가 완전히 동일하지 않으므로, 단계별 중앙값만으로 어느 라이브러리의 전체 처리 속도가 더 빠르다고 결론 내릴 수 없습니다.
- 모델 다운로드·로딩, 패키지 설치, QA 데이터 생성, 실제 LLM 응답 생성 시간은 이 측정에 포함되지 않습니다.
- 실행 환경은 Python **3.13.15**, **NVIDIA Tesla T4 (CUDA)**입니다. 실험 설정과 원시 측정값은 `run_config.json` 및 `benchmark_summary.json`의 `latency`·`document_profiles`에서 확인할 수 있습니다.

## Metrics

| 지표 | 정의 |
| --- | --- |
| `PageHit@k` | 상위 k개 고유 부모 청크 중 정답 페이지를 포함한 결과가 있는 비율 |
| `TableHit@k` | 상위 k개에 최신 파싱의 정답 표에 해당하는 청크가 있는 비율 |
| `EvidenceHit@1` | 검색 1위 **한 청크**에 정답 값과 필수 문맥 키워드가 모두 존재하는 비율 |
| `Top-k combined EvidenceHit` | 상위 k개 청크의 텍스트를 **합쳤을 때** 값·키가 모두 존재하는 비율 |
| `EvidenceHit@TokenBudget` | 토큰 예산 내에 담긴 검색 결과를 합쳐 근거를 확보한 비율 |

이 지표는 **문자열 기반 근거 포함률**입니다. 답변을 생성하는 LLM을 실행하거나 실제 정답 정확도(Answer EM)를 측정한 결과가 아닙니다.

## v0.1.2 vs HybridChunker

| 지표 | HybridChunker | Evidence-Chunker v0.1.2 | 차이 (EU − Hybrid) |
| --- | ---: | ---: | ---: |
| PageHit@1 | 58.91% | 62.26% | +3.35%p |
| PageHit@5 | **83.34%** | 81.51% | −1.83%p |
| PageHit@10 | **90.00%** | 88.03% | −1.97%p |
| TableHit@1 | 52.43% | **59.00%** | +6.57%p |
| TableHit@5 | **78.96%** | 78.43% | −0.54%p |
| TableHit@10 | **86.42%** | 85.35% | −1.07%p |
| **EvidenceHit@1** | **31.22%** | **49.44%** | **+18.22%p** |

PDF 단위 군집 부트스트랩(10,000회)으로 계산한 EvidenceHit@1 차이의 95% CI는 **[+13.02, +23.79]%p**입니다. PageHit@1 차이의 CI는 **[−0.54, +7.44]%p**로 0을 포함합니다.

### EvidenceHit@1 by QA type

| QA 유형 | 문항 수 | HybridChunker | Evidence-Chunker |
| --- | ---: | ---: | ---: |
| `cell_value` | 1,429 | 40.59% | 59.97% |
| `table_about` | 397 | 28.72% | 44.84% |
| `context_dependent` | 413 | 1.21% | 17.43% |

#### QA Type Definitions

- **`cell_value` — 셀 값 조회 (1,429문항)**  
  특정 행과 열에 해당하는 값을 찾는 질문입니다. 정답 셀의 값뿐 아니라 이를 식별하는 행·열 정보가 중요합니다.

- **`table_about` — 표의 전반적인 정보 (397문항)**  
  개별 셀 값보다 표의 주제·구성·전체적인 내용을 묻는 질문입니다. 캡션과 헤더 등 표의 구조적 정보가 주요 근거입니다.

- **`context_dependent` — 주변 문맥 의존 (413문항)**  
  표 데이터만으로는 충분하지 않고 주변 설명 문단도 확인해야 하는 질문입니다. 표의 값과 관련 문맥이 하나의 검색 결과에 포함되는지가 중요합니다.

#### Results Interpretation

세 유형 모두 Evidence-Chunker v0.1.2의 `EvidenceHit@1`이 HybridChunker보다 높았습니다.

- `cell_value`: **+19.38%p**
- `table_about`: **+16.12%p**
- `context_dependent`: **+16.22%p**

`context_dependent`는 표와 주변 문맥을 연결하는 설계를 평가하는 유형입니다. 1.21%에서 17.43%로 개선됐지만, 절대적인 근거 확보율은 여전히 낮아 개선 여지가 있습니다.

> **Note:** 유형별 수치는 검색 1위의 **문자열 기반 근거 포함률**이며, 실제 LLM의 답변 정확도를 의미하지 않습니다.

## Token efficiency replay

**동일 90개 PDF·2,239 QA 재평가**에서 LLM에 전달할 부모 `text`의 길이를 `cl100k_base`로 측정했습니다. 아래 `Prefix-removed`는 **정식 v0.1.2에 없는 연구용 변형**입니다.

### Top-k combined evidence retrieval

| 방식 | Top-1 | Top-3 | Top-5 |
| --- | ---: | ---: | ---: |
| HybridChunker | 31.22% | 53.37% | 63.02% |
| Evidence-Chunker v0.1.2 | 49.44% | 64.49% | 70.79% |
| Prefix-removed (experimental) | 64.14% | 76.06% | 80.62% |

### Average context tokens sent per query

| 방식 | Top-1 | Top-3 | Top-5 |
| --- | ---: | ---: | ---: |
| HybridChunker | 199 | 601 | 1,003 |
| Evidence-Chunker v0.1.2 | 1,507 | 3,868 | 5,942 |
| Prefix-removed (experimental) | 1,572 | 4,333 | 6,749 |

### EvidenceHit@TokenBudget

| 예산 | HybridChunker | v0.1.2 | Prefix-removed (experimental) |
| --- | ---: | ---: | ---: |
| 512 | 44.62% | 32.96% | 41.54% |
| 1,024 | 61.14% | 39.48% | 47.39% |
| 2,048 | 71.42% | 50.65% | 59.45% |
| 4,096 | 72.58% | 61.81% | 70.39% |
| 8,192 | 72.58% | 71.51% | 80.21% |

**계산 규칙:** 상위 고유 청크를 순서대로 통째로 넣다가 다음 청크가 예산을 넘으면 중단합니다. 청크 압축·자르기·건너뛰기는 하지 않으며 최대 Top-10까지만 평가합니다. 프롬프트 지시문·질문·모델 출력 및 실제 API 요금은 제외한 **근거 텍스트 토큰 수**입니다.

## Limitations

- `EvidenceHit`은 정답 값과 키의 문자열 포함 여부만 검사하며 의미적 정확성·LLM 정답률을 보증하지 않습니다.
- 300pt 문맥 탐색 반경과 문맥 토큰 한도 때문에 범위 밖의 근거는 연결되지 않을 수 있습니다.
- QA는 규칙 기반 생성 및 최신 파서에서 구조 검증한 데이터입니다. 수동 정답 검수가 아닙니다.
- 검증 가능 문항만 평가하므로 파싱이 쉬운 표에 대한 선정 편향이 있을 수 있습니다.
- 캡션 반복 제거 변형은 **동일 데이터에서 선택·재평가한 탐색적 결과**로, 독립 홀드아웃 검증이 필요합니다.
- 토큰 비용에서는 작은 예산에서 HybridChunker가 우세하며, EU Top-5 전체 전달이 토큰을 절약한다고 주장할 수 없습니다.

## Reproducibility artifacts

결과를 다시 계산하거나 검토하려면 다음 파일을 **실험 산출물과 함께 공개**해야 합니다.

- `environment_manifest.json`, `parser_config.json`, `pip_freeze.txt`
- `qa_audit_summary.json`, `verified_qa_mapping.json`, `QA_v2_verified`
- `benchmark_summary.json`, `rows_checkpoint.json`, `documents_checkpoint.json`, `failures.json`
- Step 3 전체 평가 및 Token Efficiency Replay 실행 코드

> 위 파일명은 평가에 사용한 산출물 이름입니다. **저장소에 포함됐다는 뜻은 아닙니다.** 실제 재현용 릴리스에 업로드한 파일만 공개 다운로드 링크로 연결하세요.

설계 비교와 Ablation은 [Experiments](Experiments), 데이터셋 생성은 [QA Generation](QA-Generation)을 참고하세요.
