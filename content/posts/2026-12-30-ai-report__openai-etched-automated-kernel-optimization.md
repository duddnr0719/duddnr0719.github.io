---
weight: 237
title: "OpenAI · Etched 커널 자동 최적화 — 학습에 없던 칩에서 28시간 만에 Kimi-K3 Roofline 97%에 도달한다"
date: 2026-12-30T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 학습 데이터에 없던 AI 칩의 문서와 실측 피드백으로 OpenAI 모델이 28시간 만에 Kimi-K3 Gated MLA 커널을 처음부터 짜서 성능 상한(Roofline) 97%에 도달했다 !

# 개요
- 무엇 : OpenAI가 2026.12.18 AI 추론 하드웨어 개발사 Etched와의 협업 결과를 공개함. Etched 하드웨어에서 OpenAI 모델이 추론 커널을 작성 · 최적화한 사례임.
- 한 줄 정의 : 새 AI 칩의 문서와 실측 피드백을 활용해 OpenAI 모델이 추론 소프트웨어 · 커널을 자동 작성 · 최적화하는 방식이다.
- 원문 : [From better models to faster inference with Etched](https://openai.com/index/faster-inference-with-etched)

# 그래서 도대체 뭔데 ?
- 새 AI 칩이 나오면 타깃 하드웨어에 맞춘 추론 커널을 팀이 수주 ~ 수개월씩 직접 짜고 튜닝해야 했음.
- OpenAI와 Etched는 학습 데이터에 없던 Etched 환경에서 문서와 실측 피드백으로 모델이 커널을 짜고 최적화하게 했음.
- 처음부터 짠 Kimi-K3 Gated MLA 커널이 28시간 만에 Roofline 97%에 닿았고, 기존 최적화된 Kimi-K3-2.8T(Prefill) · DeepSeek-V3.1 671B(Decode) 모델과 Kimi KDA Decode 커널에서도 추가 향상을 얻음.
	- 💡 Roofline : 하드웨어의 연산 · 메모리 대역폭 한계에서 추정한 워크로드별 성능 상한선.
	- 💡 Prefill · Decode : 입력 프롬프트를 처리하는 단계가 Prefill, 사용자에게 돌려줄 출력을 생성하는 단계가 Decode.
	- 💡 Gated MLA · KDA : Kimi-K3(2.8T · 활성 104B MoE) 어텐션 구조 · 커널. KDA(Kimi Delta Attention)는 세밀한 게이팅을 넣은 선형 어텐션으로, Kimi Linear(48B · 활성 3B)에서 MLA(Multi-Head Latent Attention)와 층별로 섞어 KV 캐시를 최대 75% 줄임.
	- 💡 Etched 1세대 시스템 : TSMC N4P 공정 A0 실리콘을 수령해 첫 랙 스케일 제품을 검증 중인 추론 클러스터. 저전압 연산 LVI(Low Voltage Inference)와 HBM/SRAM 하이브리드 공유 메모리 CSM(Cluster Scale Memory)을 함께 설계함.

# 어떻게 동작하나 ?
1. 하드웨어 문서 제공
	- Etched 프로그래밍 모델 · 아키텍처 문서를 모델에 제공함.
	→ 학습 데이터에 없던 하드웨어에서도 커널 작성 출발점을 잡음.
2. 신규 작성과 기존 구현 개선
	- Kimi-K3 Gated MLA는 처음부터 작성함.
	- 기존 개선은 Kimi-K3-2.8T(엔지니어 · AI 에이전트 최적화) · DeepSeek-V3.1 671B(기존 최적화) · Kimi KDA 커널(엔지니어 최적화)에서 각각 출발함.
	→ 신규 작성뿐 아니라 기존 모델과 다른 커널(KDA)에도 적용됨.
3. 실측 피드백 최적화와 검증
	- 코드를 고치고 Etched 실측 피드백을 받아 성능이 오르는 변경을 찾아냄.
	- Kimi-K3(Gated MLA · Prefill)는 Cosine Similarity `> 0.999`, DeepSeek-V3.1 Decode는 KL Divergence `<= 0.015`를 유지함.
	→ Gated MLA는 28시간 만에 Roofline 97%, Prefill은 30시간 만에 칩당 처리량 +14.2%를 얻음 (Decode 2종은 소요 시간 미기재).

# 기존이랑 뭐가 다른가 ?
- 이전 방식 : 새 AI 칩마다 하드웨어를 깊이 아는 팀이 수주 ~ 수개월씩 커널을 직접 짜고 튜닝해야 했음.
- 이번 방식 : 문서와 실측 피드백으로 모델이 커널을 작성 · 개선함. Kimi-K3-2.8T Prefill은 30시간 만에 칩당 처리량을 14.2% 높였고, DeepSeek-V3.1 671B Decode는 동시성(C) 256에서 속도를 116% 개선함.
→ 수주 ~ 수개월 걸리던 커널 개발 기간을 수 시간 ~ 수일(Kimi-K3 사례 28 ~ 30시간)로 줄일 가능성을 보임.

# 숫자로 보면
| 항목 | 이전 (기준) | 이번 (OpenAI 모델 최적화) | 정확도 검증 · 조건 | 출처 |
|---|---|---|---|---|
| Kimi-K3 Gated MLA 커널 | 없음 (처음부터 작성) | Roofline 97% (28시간) | Cosine Similarity > 0.999 | [OpenAI Blog](https://openai.com/index/faster-inference-with-etched) |
| Kimi-K3-2.8T Prefill (칩당 처리량) | 엔지니어 · AI 에이전트 최적화 구현 | +14.2% (차트 표기 +14.21%, 30시간) | Cosine Similarity > 0.999 | [OpenAI Blog](https://openai.com/index/faster-inference-with-etched) |
| DeepSeek-V3.1 671B Decode (동시성 C=1) | 기존 최적화 구현 | +27% | KL Divergence <= 0.015 | [OpenAI Blog](https://openai.com/index/faster-inference-with-etched) |
| DeepSeek-V3.1 671B Decode (동시성 C=16) | 기존 최적화 구현 | +49% | KL Divergence <= 0.015 | [OpenAI Blog](https://openai.com/index/faster-inference-with-etched) |
| DeepSeek-V3.1 671B Decode (동시성 C=256) | 기존 최적화 구현 | +116% | KL Divergence <= 0.015 | [OpenAI Blog](https://openai.com/index/faster-inference-with-etched) |
| Kimi KDA Decode 커널 (동시성 C=8) | 엔지니어 최적화 베이스라인 | +21.25% | 정확도 수치 별도 미기재 | [OpenAI Blog](https://openai.com/index/faster-inference-with-etched) |

- 참고 : [Etched 공식 페이지](https://www.etched.com/) 기준 A0 실리콘은 TSMC N4P 공정이며, LVI로 1조 파라미터급 희소 MoE에서 Peak FLOPs 80% 이상 유지를 목표로 함 (협업 실측치 아님).

# 주의할 점 / 한계
- 초기 결과 : OpenAI가 초기 결과로 명시했고, Etched 1세대 시스템도 고객 검증 · 양산 확대 단계임.
- 상대 지표 중심 : 모두 자체 측정이며 절대 tok/s · 지연 시간(ms)이나 타 칩 비교가 없음. Kimi-K3-2.8T Prefill 증가폭도 본문 14.2%와 차트 14.21%로 자릿수가 다름.
- 조건 누락 : 입력 · 출력 길이 · 양자화 정밀도와 Decode 2종 소요 시간이 빠졌고, Kimi KDA Decode(동시성 C=8 · +21.25%)는 정확도 검증치도 없음.
- 비용 · 코드 미기재 : 28 ~ 30시간 동안의 모델 호출 수 · 토큰 비용 · 프로파일링 횟수와 커널 코드 · 하네스 링크가 원문에 없음.
- 아직 확인 안 된 것 : OpenAI 모델명 · 버전 · Etched 칩 스펙(Peak FLOPs · HBM/SRAM 용량 · 인터커넥트 · 소비전력) · 프로그래밍 언어 · 컴파일러 · 최적화 하네스 구조는 원문에 없음.

# 정리
- 학습 데이터에 없던 Etched 하드웨어에서 문서와 실측 피드백으로 28시간 만에 Roofline 97% 커널을 짜고, 기존 최적화 모델 · 커널의 Prefill · Decode 성능도 추가로 끌어올린 초기 사례임.
- 새 AI 칩이나 여러 하드웨어용 커널 개발 기간을 줄이려는 팀이 참고할 만함. 단, 절대 처리량 · 지연 시간 · 최적화 비용과 모델 버전은 원문에 없어 현 결과만으로 타 하드웨어와 비교하기는 어려움.

# 참고
- [From better models to faster inference with Etched](https://openai.com/index/faster-inference-with-etched) — OpenAI Blog
- [Etched](https://www.etched.com/) — Etched Official
- [Kimi Linear: An Expressive, Efficient Attention Architecture](https://arxiv.org/abs/2510.26692) — arXiv
- [Kimi K3: Open Frontier Intelligence](https://arxiv.org/abs/2607.24653) — arXiv
