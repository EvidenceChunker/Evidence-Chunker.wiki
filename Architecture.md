Evidence-Chunker는 PDF 파싱 결과에서 **표를 중심으로 캡션과 관련 문맥을 연결**한 `EvidenceUnit`을 생성합니다.

## Processing flow

```
PDF
 └─ Docling (default parser)
     └─ ParsedDoc
         ├─ TableBlock ── caption mapping ──┐
         ├─ TextBlock  ── context selection ─┤
         └─ page geometry / references ─────┤
                                            ▼
                                       EvidenceUnit
                                            │
                      ┌─────────────────────┴─────────────────────┐
                      ▼                                           ▼
                 text (full)                            retrieval_units (small)
                 LLM context                             vector-search inputs
```

기본 `chunk()` 경로에서는 Docling으로 PDF를 파싱한 뒤 내부 `ParsedDoc` 구조로 변환합니다. 

파서 교체 시에도 이후의 표 처리 단계는 `ParsedDoc`만 사용합니다.

## Modules

| 소스 | 책임 |
| --- | --- |
| `parser/base.py` | `PdfParser`, `ParsedDoc`, `TableBlock`, `TextBlock`, 좌표 계약 |
| `parser/docling.py` | Docling 결과를 `ParsedDoc`으로 변환 |
| `filters.py` | 중복·목차/표 목록 오인식 표 필터링 |
| `caption.py` | 표 캡션 참조 연결 및 fallback 탐색 |
| `context.py` | 섹션 제목, 표 인접 문단 선택 및 토큰 예산 적용 |
| `flatten.py` | 표의 행·열 헤더와 셀 값을 문장으로 변환 |
| `unit.py` | `EvidenceUnit` 데이터·검색/표시 텍스트 뷰 |
| `split.py` | 긴 표의 행 단위 분할 및 fallback |
| `export/` | 일반 본문 `TextChunk`, LangChain·LlamaIndex 변환 |

## EvidenceUnit creation

1. **표 필터링:** 중복 인식 표와 목차/그림·표 목록으로 오인식된 후보를 제외합니다.
2. **캡션 연결:** 명시적 캡션 참조를 우선 사용하고, 없으면 위치, 인접 페이지, 병합 헤더를 검사합니다.
3. **문맥 연결:** 표 위/아래의 설명 문단을 거리와 섹션 경계로 선택합니다. 같은 컬럼을 우선하며 기본 문맥 거리 `300pt`, 문맥 총 예산 `192 tokens`가 적용됩니다.
4. **표 표현 생성:** 표 HTML, 행별 평탄화 문장, 캡션·열 헤더 기반 표 요약을 구성합니다.
5. **EvidenceUnit 생성:** 표, 문맥, 캡션, 각주·=, 페이지/표 메타데이터를 하나의 데이터 객체로 제공합니다.
6. **크기 처리:** 512토큰을 초과하면 가능한 경우 행 단위로 분할합니다. 모든 큰 표가 반드시 512토큰 이하로 분할되는 것은 아닙니다.

## Search and returned context

`EvidenceUnit`은 목적별로 서로 다른 텍스트 표현을 노출합니다.

| 필드 | 구성 | 사용처 |
| --- | --- | --- |
| `text` | 캡션, 설명, 표 HTML, 행 문장, 각주 | LLM에 전달할 전체 근거 |
| `retrieval_text` | `text`에서 표 HTML을 제외한 텍스트 | EvidenceUnit당 하나의 벡터를 만드는 검색 |
| `retrieval_units` | 표 요약, 각 행, 주변 문단 등 여러 검색 표현 | Small-to-big 검색 |

`retrieval_units`로 인덱싱할 때는 하나의 EvidenceUnit에서 여러 검색 결과가 나올 수 있습니다. 

검색 후 같은 `chunk_id`를 묶어 중복을 제거하고, 최종 프롬프트에는 `metadata["parent_text"]`에 보존된 부모 근거를 사용할 수 있습니다.

**검색 유닛들을 함께 검색하고 같은 부모 근거로 연결하는 구조**입니다.

```python
from evidence_chunker.export.langchain import to_langchain_units

search_docs = to_langchain_units(chunks)
# Document.page_content = 검색 유닛
# Document.metadata["parent_text"] = 전체 부모 근거 (EvidenceUnit인 경우)
```

> v0.1.2에서는 행/문맥 검색 유닛에 캡션 prefix가 반복됩니다. Prefix 제거는 [Experiments](Experiments)의 **실험 변형**이지 정식 설정이 아닙니다. (추후 옵션 제공 예정)
> 

## `chunk()` vs `build_corpus()`

| 경로 | 생성 결과 | 파서 교체 |
| --- | --- | --- |
| `chunk(pdf_path)` | 표 기반 `EvidenceUnit` | `PdfParser` 주입 가능 |
| `build_corpus(pdf_path)` | `EvidenceUnit` + 일반 `TextChunk` | 기본 Docling 경로만 지원 |

`build_corpus()`는 일반 본문을 Docling `HybridChunker`로 생성합니다. EvidenceUnit에 편입된 설명 문단과 겹치는 일반 청크는 제거합니다. 커스텀 `parser`를 주입하면 `build_corpus()`는 `NotImplementedError`를 발생시킵니다.

## Parser contract

파서가 `ParsedDoc`을 생성해야 합니다. 

내부 좌표(`BBox`)는 **TOPLEFT, PDF point 단위**이며, 공개 `EvidenceUnit.bbox`는 **BOTTOMLEFT 기반 0~1 정규화 좌표**입니다. 

위치·인덱스·셀 구조가 계약과 다르면 캡션/문맥 연결에 영향을 줄 수 있습니다.

자세한 형식은 [`parser/base.py`](https://github.com/EvidenceChunker/Evidence-Chunker/blob/87a43e4f15e50b3ad27e91769ffe9e1864e06791/src/evidence_chunker/parser/base.py) 및 [API Reference](API-Reference)를 참고하세요.