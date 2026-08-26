## Evidence Chunker Wiki
Docling으로 파싱한 PDF에서 표+캡션+설명 단락을 하나의 검색 단위(Evidence Unit)로 묶어 RAG 정답률을 높이는 라이브러리의 상세 문서. 

핵심 내용은 [README](https://github.com/osscontest/docling-evidence-chunker#readme) 참고.

## 문서 목록

| 문서 | 설명 |
| --- | --- |
| [Architecture](Architecture) | 파이프라인 동작 순서 및 각 모듈 역할 |
| [API Reference](API-Reference) | `EvidenceChunker`, `EvidenceUnit`, `export.langchain`/`export.llamaindex`의 실제 메서드 시그니처 |
| [Configuration](Configuration) | 파라미터 결정 근거 |
| [Benchmark](Benchmark) | baseline 대비 최종 결과 |
| [Experiments](Experiments) | 전체 실험 히스토리 |
| [QA Generation](QA-Generation) | 벤치마크 평가셋(Q&A)을 어떻게 자동 생성했는지, 왜 편향이 없는지 |
| [Limitations & Roadmap](Limitations-and-Roadmap) | 향후 개선해볼 점 및 trade-off |
| [Examples](Examples) | README보다 더 긴 실전 예제, 커스텀 설정·엣지케이스 처리 |