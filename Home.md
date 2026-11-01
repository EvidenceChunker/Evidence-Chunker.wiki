# Evidence-Chunker Wiki

Evidence-Chunker의 설치·사용·내부 설계·평가 방법을 정리한 개발자 문서입니다. 시작하기 전에 [README](https://github.com/EvidenceChunker/Evidence-Chunker#readme)의 Quick Start를 참고하세요.

## User guide

| 문서 | 내용 |
| --- | --- |
| [Architecture](Architecture) | 파서 입력, 문맥 연결, EvidenceUnit, 검색 단위 생성 |
| [API Reference](API-Reference) | `EvidenceChunker`, `EvidenceUnit`, 내보내기 인터페이스 |
| [Configuration](Configuration) | 생성자 옵션, 내부 한도, 파서·오프라인 설정 |
| [Examples](Examples) | Python 사용 예제, LangChain·LlamaIndex 연동 |

## Evaluation

| 문서 | 내용 |
| --- | --- |
| [Benchmark](Benchmark) | 재현 조건, 지표 정의, v0.1.2 비교 결과 |
| [Experiments](Experiments) | Ablation, 검색 표현 변형, 토큰 예산 분석 |
| [QA Generation](QA-Generation) | 규칙 기반 QA 생성, 독립 검증, 평가셋 선정 |

## Version scope

이 문서는 **Evidence-Chunker 0.1.2** (commit [`87a43e4`](https://github.com/EvidenceChunker/Evidence-Chunker/commit/87a43e4f15e50b3ad27e91769ffe9e1864e06791))를 기준으로 작성됐습니다. 별도로 표기된 **실험용 변형**은 해당 릴리스의 기본 API에 포함되지 않습니다.
