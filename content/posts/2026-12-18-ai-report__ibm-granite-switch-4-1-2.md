---
weight: 227
title: "IBM Granite Switch 4.1.2 — 단일 패스 결정 어댑터와 MCP 도구로 프론티어 에이전트를 보강한다"
date: 2026-12-18T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 소형 오픈 모델에 단일 패스 결정 어댑터와 MCP 도구를 얹어 프론티어 모델의 라우팅 · 검증을 분업하는 업데이트다 !

# 개요
- 무엇 : IBM Research가 2026.12.17 모듈형 어댑터 프로젝트 Granite Switch의 4.1.2 버전을 공개함.
- 한 줄 정의 : 동결된 Granite 4.1(8B · 30B)에 Decision 어댑터를 붙이고 검증 기능을 MCP로 노출해 프론티어 모델과 분업하는 구조다.
- 원문 : [Granite Switch 4.1.2: Augmenting Frontier Models with Granite Switch](https://huggingface.co/blog/ibm-granite/granite-switch-4-1-2)

# 그래서 도대체 뭔데 ?
- 프론티어 LLM의 매 턴 라우팅은 지연이 크고, 모호성 판단 · 환각 탐지 · 인용 생성도 단독 수행보다 전문 어댑터 병행 시 성능이 오름.
- Granite Switch는 기능별 LoRA / aLoRA를 단일 체크포인트로 묶어 베이스 재학습 없이 개별 기능만 교체하는 방식임.
- 4.1.2의 핵심은 두 가지임.
	- Decision 어댑터를 새 손실 함수로 재학습해 Jev Decision Index 점수를 올리고, 라이브 채팅에서 마커 없이 켜지도록 바꿈.
	- 검증 어댑터를 MCP 서버로 노출해 Claude Opus 같은 폐쇄형 에이전트도 도구 호출로 불러 쓰게 만듦.
	- 💡 Decision 어댑터 : 생성 없이 1회 순전파 로짓에서 지정 선택지 확률만 뽑는 판단 어댑터.
	- 💡 aLoRA (Activated LoRA) : 호출 토큰 이후부터만 LoRA 가중치를 켜 앞선 대화의 KV 캐시를 베이스와 공유하는 기법.

# 어떻게 동작하나 ?
1. 단일 패스 Decision 판독
	- `state` · `question` · 선택지에 `A ~ Z` 단일 토큰 라벨을 매핑함(`choice` 다지선다, `noul` 참/거짓).
	- 1회 순전파 마지막 선택지 로짓만 softmax해 질문당 1스텝(`max_completion_tokens: 1`, `temperature: 0.0`)으로 끝남.
	→ 선택지 밖 출력이 차단되고, vLLM `/v1/systemone`으로 여러 질문을 한 요청에 처리함.
2. 대조 손실 + Brier score 학습
	- 4.1.2 Decision(`r=64`, dropout `0.05`)을 cross-entropy 대조 손실(margin hinge)과 Brier score로 학습함.
	- 💡 Brier score : 예측 확률이 실제 신뢰도와 맞도록 보정(calibration)하는 손실 지표.
	→ 순위와 보정을 함께 학습해 Jev Decision Index 전 영역 점수가 올랐고, 8B 모델도 기준선 Jev 1.14(60.7)를 넘김.
3. 마커 없는 캐시 공유 (4.1.2 aLoRA)
	- 4.1.1 aLoRA는 `State:` 래퍼와 `### DECISION` 마커가 필요했으나, 4.1.2는 질문 user 턴만 붙이면 마지막 user 역할 헤더에서 자동 켜짐.
	→ 앞선 대화의 prefill KV 캐시를 메인 모델과 재사용함.
4. MCP 서버로 프론티어 에이전트 보강
	- `granite-switch-mcp`가 Granite Switch OpenAI 호환 엔드포인트를 감쌈. 블로그는 질의 명확화 · 답변 가능성 · 환각 탐지 · 인용 생성 4개, 레포는 `rewrite_query`까지 5개를 제공함.
	- 검색은 에이전트가 맡고(Bring your own retrieval) 문서만 넘겨 검증받음.
	→ 폐쇄형 프론티어 모델을 포함한 도구 호출 에이전트가 RAG 검증을 소형 모델에 맡김.

# 기존이랑 뭐가 다른가 ?
- 이전 방식 : 일반 LoRA는 어댑터마다 KV 분포가 달라 전환 시 캐시를 재계산해야 함. AskIBM도 매 턴 라우팅을 Claude Sonnet (버전 5)에 맡겨 중앙값 8.5초가 걸림.
- 이번 방식 : 공통 정규화 KV 캐시를 쓰는 aLoRA를 단일 체크포인트로 묶음. AskIBM 랩 테스트는 8B에 quick-action · router(캐시 공유) · guardrail 3종을 조합해(용량 약 3.5% 증가) 1 GPU에서 전체 턴 중앙값 3.65초를 기록함.
→ 매 턴 대형 모델 대신 캐시 공유 소형 어댑터로 분업해 지연과 서빙 비용을 줄임.

# 숫자로 보면
| 항목 | 이전 | 이번 | 출처 |
|---|---|---|---|
| Jev Decision Index Overall (30B LoRA, 공개셋) | 53.8 (4.1.1) | 67.6 (4.1.2) | [Decision 모델 카드](https://huggingface.co/ibm-granite/granitelib-core-r1.0/blob/main/decision/README.md) |
| Jev Decision Index Overall (30B aLoRA, 공개셋) | 51.3 (4.1.1) | 66.2 (4.1.2) | [Decision 모델 카드](https://huggingface.co/ibm-granite/granitelib-core-r1.0/blob/main/decision/README.md) |
| Jev Decision Index Overall (8B LoRA / aLoRA, 공개셋) | 48.2 / 46.7 (4.1.1) | 64.4 / 62.1 (4.1.2) | [Decision 모델 카드](https://huggingface.co/ibm-granite/granitelib-core-r1.0/blob/main/decision/README.md) |
| Jev Decision Index 기준선 비교 | 60.7 (Jev 1.14) | 62.1 ~ 67.6 (4.1.2 4종) | [Decision 모델 카드](https://huggingface.co/ibm-granite/granitelib-core-r1.0/blob/main/decision/README.md) |
| KV 캐시 히트율 · 완료 수 (라이브 레이스, 동일 모델 · 하드웨어) | 29% · 1/16 (LoRA) | 74% · 5/16 (aLoRA) | [Granite Switch 레포](https://github.com/generative-computing/granite-switch) |
| AskIBM 턴 중앙값 지연 | 8.5초 (Claude Sonnet (버전 5) 라우팅 단독) | 3.65초 (랩 테스트, 1 GPU, 8B + 어댑터 3종 전체) | [공식 블로그](https://huggingface.co/blog/ibm-granite/granite-switch-4-1-2) |
| AskIBM quick-action 정확도 | 69% (이전 Decision 기본) | 87% (사내 데이터 파인튜닝) | [공식 블로그](https://huggingface.co/blog/ibm-granite/granite-switch-4-1-2) |
| AskIBM 라우터 일치율 (미학습 실제 1,000턴) | — | 85% (Claude 판단과 일치) | [공식 블로그](https://huggingface.co/blog/ibm-granite/granite-switch-4-1-2) |
| MT-RAG-UN 모호한 질문 명확화 (507개 대화 중 78건) | 31/78 (Claude Opus 에이전트 단독) | 67/78 (+ Granite Switch MCP) | [공식 블로그](https://huggingface.co/blog/ibm-granite/granite-switch-4-1-2) |

# 주의할 점 / 한계
- 선택지 의존성 : 선택지 밖 출력은 불가하며, state · question · 선택지 설명이 모호하면 품질이 떨어짐.
- 수치 조건 : 하루 약 20,000건(임직원 250,000명 이상)을 처리하는 AskIBM 3.65초는 랩 테스트 결과이며, quick-action · router도 초기 Decision을 사내 데이터로 파인튜닝한 버전임.
- 서명 및 성숙도 : 4.1.2에는 아직 `model.sig` 분리 서명이 없고 SHA-256 해시만 제공됨. `granite-switch-mcp`도 보증 없는 IBM Labs 실험 프로젝트임.
- 스택 요구사항 : `granite-switch[vllm]`은 Python 3.11+ · PyTorch 2.11+ (CUDA 13+) · `transformers>=5.16` · vLLM 0.26.x ~ 0.32.x를 요구함.
- 아직 확인 안 된 것 : AskIBM 랩 테스트 GPU 기종 · 라우터 불일치 구간 정답 측 · MT-RAG-UN 나머지 2개 지표 · 한국어 성능은 원문에 없음 (언어 태그는 `en`만 표기).

# 정리
- Granite Switch 4.1.2는 Decision 어댑터를 Jev 1.14 이상으로 올리고, 마커 없는 aLoRA 캐시 공유와 MCP로 소형 모델이 프론티어 에이전트의 라우팅 · 팩트체킹을 맡는 구조를 제시함.
- 라우팅 지연을 줄이거나 질의 명확화 · 환각 탐지 · 인용 검증을 보강하려는 팀이 Apache 2.0 어댑터와 vLLM `/v1/systemone` · `granite-switch-mcp`를 검토해 볼 만함.

# 참고
- [Granite Switch 4.1.2: Augmenting Frontier Models with Granite Switch](https://huggingface.co/blog/ibm-granite/granite-switch-4-1-2) — Hugging Face Blog (IBM Granite)
- [Decision Adapter Model Card (granitelib-core-r1.0)](https://huggingface.co/ibm-granite/granitelib-core-r1.0/blob/main/decision/README.md) — Hugging Face
- [generative-computing/granite-switch](https://github.com/generative-computing/granite-switch) — GitHub
- [ibm-labs/granite-switch-mcp](https://github.com/ibm-labs/granite-switch-mcp) — GitHub
