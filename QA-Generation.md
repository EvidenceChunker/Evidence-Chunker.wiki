벤치마크용 QA의 **생성 규칙, 검증 조건, 최종 평가셋 선정 절차**를 설명합니다.

## Generator

| 항목 | 설정 |
| --- | --- |
| 코드 | [`benchmarks/generate_qa_docling.py`](https://github.com/EvidenceChunker/Evidence-Chunker/blob/87a43e4f15e50b3ad27e91769ffe9e1864e06791/benchmarks/generate_qa_docling.py) |
| Generator version | `3.4.0-docling-shared` |
| 소스 | Docling으로 추출한 표·문단·페이지 메타데이터 |
| 외부 LLM | 사용하지 않음 |
| 난수 | 사용하지 않음 |
| 평가 대상 청커 import | 금지 (`assert_isolation()`) |

```bash
python benchmarks/generate_qa_docling.py \
  --pdf-dir ./data/pdfs \
  --out-dir ./auto_qa
```

생성기는 PDF를 Docling으로 파싱하지만 `evidence_chunker`나 `HybridChunker`의 **검색 출력은 사용하지 않습니다.** 

문항 선정에 `bbox_threshold=300pt` 또는 `sim_threshold`를 적용하지 않습니다.

## Question types

| 유형 | 생성 기준 | 근거 검증 |
| --- | --- | --- |
| `cell_value` | 표 행·열 라벨과 특정 셀 값 | 표 단독 PASS |
| `table_about` | 같은 페이지에 표 1개, 유효한 열 헤더 3개 이상 | 일부 희소 헤더 키가 표에 존재하면 PASS |
| `context_dependent` | 표 셀 값과 주변 문단의 고유 문맥 키 조합 | 표 단독 FAIL / 문단 단독 FAIL / 결합 PASS |

`cell_value`, `context_dependent`는 표마다 최대 2문항씩 생성합니다. 

`context_dependent`는 문단과 표 사이의 **공통 숫자 단서** 또는 **명시적인 표 언급 + 공통 숫자 단서**를 사용합니다. 문맥 키는 문단에 존재하면서 표에 없는 요소에서 선택합니다.

### Source-only invariant

```python
# answer_spec = {"value": ..., "context_keys": [...]}
def em_hit(spec, chunk_text):
    content = normalize_for_em(chunk_text)
    return has_token(spec["value"], content) and all(
        has_token(key, content) for key in spec["context_keys"]
    )
```

| 유형 | Table only | Paragraph only | Combined |
| --- | --- | --- | --- |
| `cell_value`, `table_about` | PASS | — | PASS 가능 |
| `context_dependent` | FAIL | FAIL | PASS |

이 검사는 **정답 문자열과 문맥 키가 같은 근거 안에 공존하는지** 확인합니다. 자연어 질문에 대한 실제 답변의 정확성을 판정하지 않습니다.

## QA record

```json
{
  "qid": "paper::auto_p6_t0_c0",
  "type": "cell_value",
  "question": "In the table on page 6, what is ...?",
  "question_delabeled": "What is ...?",
  "answer": "<display-value>",
  "answer_spec": {
    "value": "<table-value>",
    "context_keys": ["<row-key>", "<column-key>"]
  },
  "page": 6,
  "meta": {"table_index": 0}
}
```

위 JSON은 **필드 형태 예시**입니다. 검색에는 페이지 힌트를 제거한 `question_delabeled`를 사용합니다. 

`meta.table_index`는 생성 당시의 파서 순서에 종속된 값입니다.

## Independent QA audit

초기 90개 PDF에서 **2,725문항**을 생성했습니다. 

최신 Docling 환경에서 원본 QA를 변경하지 않고, **청커를 import하지 않는 감사 코드**로 다시 검증했습니다.

| 감사 상태 | 문항 수 |
| --- | --- |
| `verified_structural` | **2,239** |
| `unmatched_latest_parse` | 395 |
| `ambiguous_multiple_tables` | 39 |
| `ambiguous_evidence` | 20 |
| `needs_review_paragraph_changed` | 26 |
| `invariant_violation_latest` | 6 |
| **합계** | **2,725** |

검증 통과율 **82.2%**이며, 나머지 **486문항**은 삭제하지 않고 판정 사유와 함께 보류합니다.

| 유형 | 원본 | 검증 통과 |
| --- | --- | --- |
| `cell_value` | 1,727 | 1,429 |
| `table_about` | 462 | 397 |
| `context_dependent` | 536 | 413 |
| **합계** | **2,725** | **2,239** |

검증된 QA 중 **602문항**은 최신 Docling의 표 인덱스와 기존 `meta.table_index`가 달랐습니다. 

TableHit 평가에서는 **별도 매핑 파일**을 사용하고 원본 QA의 값을 덮어쓰지 않았습니다.

`verified_structural`은 파서 추출물에 채점용 근거가 존재한다는 뜻입니다. **사람이 PDF 원문을 대조해 의미적 정확성을 보증했다는 뜻은 아닙니다.**

## Evaluation set policy

1. 생성 원본 `QA_v1_original`(2,725) 보존.
2. 성능 비교 전에 독립 구조 검증을 통과한 `QA_v2_verified`(2,239) 확정.
3. 보류된 QA의 원본·제외 사유 보존.
4. 두 비교군과 Ablation에 **동일한 평가셋** 적용.
5. TableHit에는 최신 표 인덱스 매핑 적용.
6. QA 생성/선정에 청커별 검색 성능을 사용하지 않음.

## Limitations

- 규칙 기반 QA이며 수동 주석 데이터셋이 아닙니다.
- `context_dependent`의 숫자 공통성은 의미적 문단-표 관계를 완전히 보증하지 않습니다.
- `table_about`은 전체 열 목록이 아니라 **일부 헤더 키**의 동시 존재를 채점합니다.
- `has_token()`은 숫자 경계 중심의 부분 문자열 검사여서 일부 영문 부분 문자열 오탐 가능성이 있습니다.
- 검증에 통과한 표·문단은 최신 공통 파서에서 비교적 추출하기 쉬운 사례로 편향될 수 있습니다.

참고: [Benchmark](Benchmark) · [Experiments](Experiments).