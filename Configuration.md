## Constructor options

```python
from evidence_chunker import EvidenceChunker

chunker = EvidenceChunker(
    bbox_threshold=300.0,
    sim_threshold=0.0,
)
```

| 옵션 | 기본값 | 설명 |
| --- | --- | --- |
| `parser` | `None` | 기본 Docling 외 파서 주입. `chunk()`에 적용 |
| `artifacts_path` | `None` | Docling 로컬 모델 아티팩트 경로 |
| `bbox_threshold` | `300.0` | 표 주변 문맥 탐색 거리, PDF point |
| `sim_threshold` | `0.0` | 캡션·문단 유사도 필터의 최소 코사인 유사도 |

## Context selection

기본 설정은 표의 위·아래에서 문단 후보를 선택합니다.

- 거리: 기본 **300pt 이내**. 페이지 끝단에 가까운 표는 인접 페이지 탐색 규칙을 적용합니다.
- 레이아웃: 같은 컬럼 우선, 섹션 경계 고려.
- 텍스트 예산: 채택한 문단 전체를 합쳐 최대 **192토큰**.
- 유사도: `sim_threshold=0.0`이면 별도 SentenceTransformer 추론 없이 거리·구조 조건만 사용.

`bbox_threshold=300.0`은 프로젝트에서 사전에 튜닝해 선택한 기본값입니다. 

다른 레이아웃에 맞춰 변경할 수 있지만, 연결 문맥과 출력 크기가 함께 달라집니다.

### Optional similarity filter

```bash
pip install -e '.[similarity]'
```

```python
chunker = EvidenceChunker(sim_threshold=0.25)
```

`0.25`는 **호출 예시**이며, 권장 임계값을 의미하지 않습니다. 

캡션이 없거나 `sentence-transformers`를 사용할 수 없으면 추가 유사도 필터가 적용되지 않을 수 있습니다.

## Table splitting

| 내부 설정 | 기본값 | 위치 |
| --- | --- | --- |
| Context token budget | 192 | `context.py` |
| Column overlap tolerance | 20pt | `context.py` |
| Adjacent-page edge ratio | 15% | `context.py` |
| EU token limit | 512 | `tokens.py`, `split.py` |
| Oversized fallback threshold | 3,072 | `split.py` |

이 값들은 **생성자 옵션이 아닌 내부 상수**입니다. 

큰 표는 가능하면 행 단위로 분할하지만, 분할이 불가능하거나 매우 긴 경우 원본 EU를 그대로 반환할 수 있습니다. 

`split.py`의 `llm_summary` 전략 이름은 자동 LLM 요약을 뜻하지 않습니다.

## Parser and offline use

기본 파싱은 Docling `PdfPipelineOptions()`를 사용합니다. `artifacts_path`를 지정하면 로컬 모델 아티팩트 경로를 전달합니다.

```python
chunker = EvidenceChunker(artifacts_path="/path/to/docling/models")
```

근거 구성에는 LLM 또는 임베딩 모델이 필요하지 않습니다. 

다만 **Docling의 PDF 레이아웃·표 추출 모델 및 Python 의존성은 별도**로 준비해야 하며, 임베딩 기반 검색을 수행하려면 검색 모델이 추가로 필요합니다. 

완전한 오프라인 실행은 관련 모델 파일을 미리 준비한 환경에서 확인하세요.

## Reproducibility

벤치마크와 동일한 파싱, 평가 결과를 재현하려면 라이브러리 버전만 아니라 **Docling/Core 버전, 모델 파일, PDF, 파서 옵션, QA 버전, 임베딩 모델 및 검색 설정**도 함께 고정해야 합니다.

고정 평가 환경은 [Benchmark](Benchmark), QA 생성과 파서 정합성 검증은 [QA Generation](QA-Generation)에 정리돼 있습니다.