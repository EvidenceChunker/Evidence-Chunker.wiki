# Limitations & Roadmap

지금 상태에서 무엇을 어떻게 더 발전시킬지, 그리고 그 배경이 된 현재 한계를 함께 정리한다.

실측 수치의 출처는 [Benchmark](Benchmark)(최종 결과) 또는 [Experiments](Experiments)(중간 실험 과정)에 있다.

## 요약

| # | 항목 | 다음 단계 |
| --- | --- | --- |
| 1 | Recall@10 트레이드오프 | `chunk_id` 스코프 확장으로 해소 예정 |
| 2 | 문서 내 표 간 혼동 | 문서 내 고유 식별자 prefix로 개선 예정 |
| 3 | bbox_threshold | 문서 레이아웃 적응형 임계값으로 확장 검토 |
| 4 | 평가셋 | 계약서, 매뉴얼 등 도메인 확장 검증 예정 |
| 5 | API 기본값 (page_content trade-off) | 임베딩/LLM 컨텍스트 텍스트 분리 검토 |
| 6 | retrieval_text 내부 중복 제거 옵션 (trade-off) | 중복 제거 옵션 추가 검토 |
| 7 | page_span 누락 (분할 마지막 조각) | 다음 패치에서 수정 예정 |

---

## 1. Recall@10 트레이드오프

`sim_threshold`를 0.40→0.0으로 낮추면서 EM은 올랐지만(+2.3pp, maxpool 기준), Recall@10은 baseline 대비 -1.9pp(0.885 vs 0.904) 후퇴했다.  `sim_threshold=0.0`이 더 많은 문맥을 흡수하면서 분할이 늘었고(`n_split` 증가), 그만큼 위 구조적 한계가 더 크게 드러난 것으로 보인다.

이에 행 분할 조각에 원본 EU를 가리키는 식별자(`original_eu_id`)를 추가하고, `dedupe_by_chunk_id()`가 이 필드까지 그룹핑에 활용하도록 확장할 계획이다. 현재는 분할 조각들이 서로 다른 `chunk_id`(`f"{eu_id}-s{n}"`)를 가져 max-pool dedupe의 그룹핑 대상이 되지 못하는데, 이 확장이 들어가면 같은 원본 표에서 나온 조각들이 하나로 묶여 Recall@10에서도 baseline을 앞설 수 있을 것으로 예상한다.

## 2. 문서 내 표 간 혼동 문제

전체 829건의 "EU wrong page" 실패 사례를 문서별로 집계하면, 상위권이 전부 "구조적으로 비슷한 표가 한 문서 안에 반복되는" 유형의 문서(LLaMA 2, PaLM, Llama 3, SWE-bench, CodeLlama, T5 등 — 벤치마크 결과 표가 여러 개씩 반복되는 모델 리포트류)에 집중된. 예를 들어 LoRA 논문 부록의 "Table 9: RoBERTa 하이퍼파라미터", "Table 10: DeBERTa XXL 하이퍼파라미터"처럼 컬럼 구조가 거의 동일한 표가 여러 개 있을 때, 질문의 정답은 Table 9에 있는데 검색은 Table 10을 가져오는 식의 오류가 다수 발견된다. 

즉 캡션 문구가 겹쳐서가 아니라 표 안 컬럼 구조·셀 값 자체가 임베딩 공간에서 구분이 잘 안 될 만큼 유사해서 벌어지는 문제로 보인다.

따라서 캡션에 문서 내 고유 식별자(섹션 경로 등)를 더 강하게 prefix로 반영하거나, 문서 내 유사 표 간 검색 임계값을 별도로 조정하는 방안을 계획 중이다.

## 3. bbox_threshold을 적응형 임계값으로 확장

현재 `bbox_threshold`는 100~1000pt 스윕으로 검증된 값(기본 300pt)이지만, 검증 문서군(논문·금융공시·정부보고서 50종)에 한정된 결과이다. 레이아웃이 크게 다른 문서에서도 최적이라는 보장은 없다.

따라서 문서 레이아웃(슬라이드형, 다단 잡지형 등)에 따라 자동으로 조정되는 적응형 임계값 등의 방안을 검토하고 있다.

## 4. 평가셋 확장

계약서, 매뉴얼 등 다른 표 밀집 도메인으로 평가셋을 확장해 일반화 여부를 검증할 계획이다.

현재 PDF 50종, Q&A 200개(dev) / 90종·2725문항(full) 기준 Recall/EM의 95% CI 반폭이 ±1.88pp(전체 EM 기준)로 헤드라인 갭(+25.5pp)보다는 훨씬 작지만, `context_dependent`처럼 표본이 작은(n=536) 유형의 세부 지표는 상대적으로 신뢰구간이 넓다.

## 5. API 기본값 — trade-off 명시로 개선

`to_langchain()`의 `page_content`는 임베딩 대상이자 검색 후 LLM에 그대로 전달되는 컨텍스트이기도 하다(trade-off).

지금 기본값(`eu.text`, HTML 포함)은 생성 품질을 우선한 선택이다. 표 구조를 원본 그대로 LLM에 전달할 수 있지만, 원시 HTML 태그가 임베딩에 섞여 검색 정확도는 손해를 본다. 

반대로 `eu.retrieval_text`(HTML 제외, `flattened_rows` 기반 자연어 문장)를 쓰면 검색은 깨끗해지지만, 복잡한 표에서는 LLM에 전달되는 정보가 손실 압축된 버전이라 답변 품질이 떨어질 수 있다.

이에 검색용 임베딩 텍스트와 LLM에 전달할 컨텍스트 텍스트를 분리하는 방향(예: `to_langchain(page_content=eu.text, embedding_text=eu.retrieval_text)` 같은 시그니처)을 검토하고 있다.

## 6. `retrieval_text` 내부 중복 제거 옵션 추가

현재 `EvidenceUnit.retrieval_text`는 `safe_caption`, `safe_abstract`(캡션+섹션헤더+열 요약을 조합해 자동 생성), `section_header`를 각각 독립된 필드로 이어붙인다. `safe_abstract` 자체가 캡션과 섹션헤더 텍스트를 다시 포함하고 있어, 사람이 읽으면 같은 문구가 두세 번 반복되는 것처럼 보일 수 있다. 임베딩 모델의 positional bias에 대응해 핵심 정체성을 앞쪽에 반복 배치하려는 의도였지만, 토큰 사용량과 가독성 비용이 있다(trade-off).

따라서 반복 배치를 끌 수 있는 옵션(예: `include_redundant_prefix=False`)을 추가해, positional bias 대응과 가독성 사이에서 사용자가 선택할 수 있게 할 계획이다.

## 7. `page_span` 버그 수정

지금은 루프 중간에 끊기는 조각에는 `page_span`이 전파되지만 마지막 조각에는 이 필드가 빠져 있어 기본값(빈 set)으로 남는다. `EvidenceUnit.metadata`는 `page_span`이 비어 있으면 `[self.page_no]`로 fallback하므로 완전히 잘못된 값은 아니지만, 인접 페이지에서 문맥을 끌어온 표의 마지막 분할 조각은 그 사실이 metadata에서 누락될 수 있다. 영향 방향이 Recall 지표를 실제보다 보수적으로(낮게) 만드는 쪽이라 기존 벤치마크 수치의 신뢰성을 해치지는 않는다.

`split.split_eu()`의 마지막 분할 조각에도 `page_span=set(eu.page_span)`을 전파하도록 다음 패치에서 수정할 예정이다.
