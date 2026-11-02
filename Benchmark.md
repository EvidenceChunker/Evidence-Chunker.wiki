이 페이지는 **Evidence-Chunker v0.1.2**와 Docling `HybridChunker`의 청킹·검색 평가 조건 및 결과를 기록합니다. 

연구용 검색 텍스트 변형은 정식 버전과 구분합니다.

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

최신 Docling 감사에서는 평가 대상 라이브러리를 사용하지 않고 문항의 표·문맥 근거를 확인했습니다. 

**602문항**의 표 인덱스는 최신 파싱에 맞춰 별도 매핑했습니다. 

자세한 선정 절차는 [QA Generation](QA-Generation)을 참고하세요.

## Metrics

| 지표 | 정의 |
| --- | --- |
| `PageHit@k` | 상위 k개 고유 부모 청크 중 정답 페이지를 포함한 결과가 있는 비율 |
| `TableHit@k` | 상위 k개에 최신 파싱의 정답 표에 해당하는 청크가 있는 비율 |
| `EvidenceHit@1` | 검색 1위 **한 청크**에 정답 값과 필수 문맥 키워드가 모두 존재하는 비율 |
| `Top-k combined EvidenceHit` | 상위 k개 청크의 텍스트를 **합쳤을 때** 값과 키가 모두 존재하는 비율 |
| `EvidenceHit@TokenBudget` | 토큰 예산 내에 담긴 검색 결과를 합쳐 근거를 확보한 비율 |

이 지표는 **문자열 기반 근거 포함률**입니다. 답변을 생성하는 LLM을 실행하거나 실제 정답 정확도(Answer EM)를 측정한 결과가 아닙니다.

## v0.1.2 vs HybridChunker

| 지표 | HybridChunker | Evidence-Chunker v0.1.2 | 차이 (EU − Hybrid) |
| --- | --- | --- | --- |
| [PageHit@1](mailto:PageHit@1) | 58.91% | 62.26% | +3.35%p |
| [PageHit@5](mailto:PageHit@5) | **83.34%** | 81.51% | −1.83%p |
| [PageHit@10](mailto:PageHit@10) | **90.00%** | 88.03% | −1.97%p |
| [TableHit@1](mailto:TableHit@1) | 52.43% | **59.00%** | +6.57%p |
| [TableHit@5](mailto:TableHit@5) | **78.96%** | 78.43% | −0.54%p |
| [TableHit@10](mailto:TableHit@10) | **86.42%** | 85.35% | −1.07%p |
| [**EvidenceHit@1**](mailto:EvidenceHit@1) | **31.22%** | **49.44%** | **+18.22%p** |

PDF 단위 군집 부트스트랩(10,000회)으로 계산한 [EvidenceHit@1](mailto:EvidenceHit@1) 차이의 95% CI는 **[+13.02, +23.79]%p**입니다. [PageHit@1](mailto:PageHit@1) 차이의 CI는 **[−0.54, +7.44]%p**로 0을 포함합니다.

### [EvidenceHit@1](mailto:EvidenceHit@1) by QA type

| QA 유형 | 문항 수 | HybridChunker | Evidence-Chunker |
| --- | --- | --- | --- |
| `cell_value` | 1,429 | 40.59% | 59.97% |
| `table_about` | 397 | 28.72% | 44.84% |
| `context_dependent` | 413 | 1.21% | 17.43% |

#### QA Type Definitions

- **`cell_value`: 셀 값 조회 (1,429문항)**
    
    특정 행과 열에 해당하는 값을 찾는 질문입니다. 정답 셀의 값뿐 아니라 이를 식별하는 행·열 정보가 중요합니다.
    
- **`table_about`: 표의 전반적인 정보 (397문항)**
    
    개별 셀 값보다 표의 주제, 구성 또는 전체적인 내용을 묻는 질문입니다. 캡션, 헤더 등 표의 구조적 정보가 주요 근거로 활용됩니다.
    
- **`context_dependent`: 주변 문맥 의존 (413문항)**
    
    표 데이터만으로는 충분하지 않고 주변 설명 문단을 함께 확인해야 하는 질문입니다. 표의 값과 관련 문맥이 동일한 검색 결과에 포함되는지가 중요합니다.
    

#### Results Interpretation

세 유형 모두 Evidence-Chunker의 EvidenceHit@1이 HybridChunker보다 높았습니다.

- `cell_value`: **+19.38%p**
- `table_about`: **+16.12%p**
- `context_dependent`: **+16.22%p**

`context_dependent`는 표와 주변 문맥을 연결하는 설계의 효과를 확인하기 위한 유형입니다.

> **Note:** EvidenceHit@1은 검색 결과 1위에 정답 값과 평가에 필요한 문맥 키워드가 포함되어 있는지를 측정합니다. LLM이 생성한 답변의 정확도는 아닙니다.
> 

## Token efficiency replay

**동일 90개 PDF·2,239 QA 재평가**에서 LLM에 전달할 부모 `text`의 길이를 `cl100k_base`로 측정했습니다. 아래 `Prefix-removed`는 **정식 v0.1.2에 없는 연구용 변형**입니다.

### Top-k combined evidence retrieval

| 방식 | Top-1 | Top-3 | Top-5 |
| --- | --- | --- | --- |
| HybridChunker | 31.22% | 53.37% | 63.02% |
| Evidence-Chunker v0.1.2 | 49.44% | 64.49% | 70.79% |
| Prefix-removed (experimental) | 64.14% | 76.06% | 80.62% |

### Average context tokens sent per query

| 방식 | Top-1 | Top-3 | Top-5 |
| --- | --- | --- | --- |
| HybridChunker | 199 | 601 | 1,003 |
| Evidence-Chunker v0.1.2 | 1,507 | 3,868 | 5,942 |
| Prefix-removed (experimental) | 1,572 | 4,333 | 6,749 |

### [EvidenceHit@TokenBudget](mailto:EvidenceHit@TokenBudget)

| 예산 | HybridChunker | v0.1.2 | Prefix-removed (experimental) |
| --- | --- | --- | --- |
| 512 | 44.62% | 32.96% | 41.54% |
| 1,024 | 61.14% | 39.48% | 47.39% |
| 2,048 | 71.42% | 50.65% | 59.45% |
| 4,096 | 72.58% | 61.81% | 70.39% |
| 8,192 | 72.58% | 71.51% | 80.21% |

**계산 규칙:** 상위 고유 청크를 순서대로 통째로 넣다가 다음 청크가 예산을 넘으면 중단합니다. 청크 압축·자르기·건너뛰기는 하지 않으며 최대 Top-10까지만 평가합니다. 프롬프트 지시문·질문·모델 출력 및 실제 API 요금은 제외한 **근거 텍스트 토큰 수**입니다.

## Limitations

- `EvidenceHit`은 정답 값과 키의 문자열 포함 여부만 검사하며 의미적 정확성, LLM 정답률을 보증하지 않습니다.
- 300pt 문맥 탐색 반경과 문맥 토큰 한도 때문에 범위 밖의 근거는 연결되지 않을 수 있습니다.
- QA는 규칙 기반 생성 및 최신 파서에서 구조 검증한 데이터입니다. 수동 정답 검수가 아닙니다.
- 검증 가능 문항만 평가하므로 파싱이 쉬운 표에 대한 선정 편향이 있을 수 있습니다.
- 캡션 반복 제거 변형은 **동일 데이터에서 선택 및 재평가한 탐색적 결과**로, 독립 홀드아웃 검증이 필요합니다.
- 토큰 비용에서는 작은 예산에서 HybridChunker가 우세하며, EU Top-5 전체 전달이 토큰을 절약한다고 주장할 수 없습니다.

## Reproducibility artifacts

결과를 다시 계산하거나 검토하려면 다음 파일을 **실험 산출물과 함께 공개**해야 합니다.

- `environment_manifest.json`, `parser_config.json`, `pip_freeze.txt`
- `qa_audit_summary.json`, `verified_qa_mapping.json`, `QA_v2_verified`
- `benchmark_summary.json`, `rows_checkpoint.json`, `documents_checkpoint.json`, `failures.json`
- Step 3 전체 평가 및 Token Efficiency Replay 실행 코드

> 위 파일명은 평가에 사용한 산출물 이름입니다. **저장소에 포함됐다는 뜻은 아닙니다.** 실제 재현용 릴리스에 업로드한 파일만 공개 다운로드 링크로 연결하세요.
> 

설계 비교와 Ablation은 [Experiments](Experiments), 데이터셋 생성은 [QA Generation](QA-Generation)을 참고하세요.