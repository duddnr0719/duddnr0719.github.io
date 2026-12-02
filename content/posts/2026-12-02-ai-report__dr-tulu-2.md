---
weight: 214
title: "DR Tulu 2 — 로컬 BM25 시뮬레이션과 순수 RL로 4B 오픈 딥 리서치 에이전트를 끌어올린다"
date: 2026-12-02T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 로컬 BM25 시뮬레이션에서 순수 RL만 돌려 4B 모델이 평균 기준 30B ~ 35B급 오픈 딥 리서치 에이전트와 120B급 모델까지 앞선 연구 !

# 개요
- 무엇 : Ai2가 2026.12.01에 오픈 딥 리서치(DR) 에이전트 **DR-Tulu2-4B**와 환경 자동 구축 프레임워크 **DR-Anything**을 Apache 2.0으로 공개함 (UW · Waterloo · CMU 공동).
- 한 줄 정의 : DR Tulu 2는 문서 모음과 시드로 로컬 검색 환경을 자동 생성해 교사 증류 없이 순수 RL로 훈련한 4B DR 에이전트다.
- 원문 : [Introducing DR Tulu 2](https://huggingface.co/blog/allenai/dr-tulu2)

# 그래서 도대체 뭔데 ?
- 딥 리서치 RL 병목은 GPU가 아니라 웹 검색 API임. 질문 1회 시도에 검색 100회를 넘기는 경우가 잦고 1회 학습이면 약 1,000만 건에 달해 비용 · 요청 제한에 막힘.
- Ai2는 **DR-Anything**으로 오프라인 시뮬레이션 환경을 자동 생성해 4B 모델을 훈련함.
	- 💡 DR-Anything : 문서 컬렉션과 100개 수준의 소수 시드만으로 질문 · 검증기 · 로컬 검색 환경을 구축하는 프레임워크.
	- 💡 Sim-to-Real 격차 : 시뮬레이션 학습 에이전트를 라이브 웹에 올릴 때 생기는 성능 하락.
- 오프라인 학습만으로도 라이브 웹 전이 격차가 없었고(3개 평균 38.2 vs 라이브 웹 35.4), 약한 검색기(BM25) 학습이 임베딩 검색기 학습보다 라이브 웹 정확도가 높았음.

# 어떻게 동작하나 ?
1. 질문 · 검증기 합성 (DR-Anything)
	- 이미 학습된 DR 에이전트가 시드로 문서를 탐색해 근거 사실을 모으고, 그 사실만으로 질문 · 검증기(정답 또는 루브릭)를 작성함.
	→ 근거 문서가 대상 컬렉션 안에 반드시 포함됨.
2. 노이즈 코퍼스 · BM25 로컬 환경
	- LLM이 질문을 하위 쿼리로 쪼개 쿼리당 상위 10개 웹 결과를 1회 수집해 대상 컬렉션에 방해 문서로 합치고(hard-negative mining), CPU BM25로 서빙함.
	→ 롤아웃당 평균 검색 대기가 186초 → 0.8초로 줄어 128K 컨텍스트 · 최대 150회 도구 호출 RL이 가능해짐.
3. 순수 RL (DR-Tulu2-4B)
	- `Qwen3.5-4B`에 SFT 없이 DPPO(GRPO 변형) 적용(이전 턴 thinking 유지용 chat template 수정).
	- 도구는 `search`(상위 10개 · 각 180자 스니펫)와 `webterminal`(`grep` · `head` · `sed`로 원문 탐색) 두 개임.
	- `Qwen3.8-27B` 심판 보상(미답변 -1 / 도구 호출 실패당 -0.05)으로 General Web(1,131개 · 400스텝) → Science(100개 · 200스텝) → Finance(100개 · 100스텝) 순 학습(제로샷 6개 평균 33.4 → 49.7).

# 기존이랑 뭐가 다른가 ?
- 이전 방식 :
	- 웹 검색 API 의존으로 비용이 크고(초기 DR Tulu API만 약 $5,000), 캐시를 써도 300 req/s 한도에서 롤아웃 GPU 약 64장 부근부터 상한에 걸림.
	- 기존 오픈 DR 에이전트(Tongyi-DR · QUEST · ABSeeker)는 SFT 증류와 외부 30B 요약기(평가 기준 `Qwen3-30B-A3B`, +2.0 ~ +11.7점)에 의존했고 컨텍스트도 16K ~ 64K가 많았음.
- 이번 방식 :
	- 코퍼스 구축에만 Serper 35,030회($17.52)를 쓰고 학습은 로컬 BM25로 돌려 검색 비용을 약 260배 줄임. SFT · 요약기 없이 4B 모델이 `webterminal`로 원문을 직접 읽음.
→ 이유 : 약한 검색기(BM25)와 방해 문서 덕에 더 끈질기게 탐색하도록 학습됨. 400스텝 기준 임베딩 학습(`Qwen3-Embedding-8B`)은 BrowseComp 22.7%로 베이스(23.9%)보다 낮았지만, BM25 학습은 41.9%(포기율 5.4% vs 17.4%)를 내고 BrowseComp-Plus 임베딩 평가도 동점(63.1%)임. 비검색(7.9) 대비 검색(48.8) 격차도 암기가 아닌 탐색 능력 학습의 근거임.

# 숫자로 보면
| 항목 | 이전 | 이번 | 출처 |
|---|---|---|---|
| 검색 API 비용 (910만 건, $0.50/1,000쿼리) | $4,548 (라이브 웹) | $17.52 (DR-Anything 구축, 약 260배 절감) | 테크 리포트 |
| 롤아웃당 평균 / p95 검색 대기 시간 | 186초 (라이브 웹) / 207초 (캐시 라이브 웹) | 0.8초 / 2.54초 (로컬 BM25, 평균 233배 단축) | 테크 리포트 |
| 24시간 RL 처리량 (General Web, B300 16+16장) | 211 업데이트 (캐시 웹) | 320 업데이트 (+52%) | 테크 리포트 · 모델 카드 |
| 라이브 웹 전이 평균 (3개 벤치마크, 200스텝) | 35.4 (라이브 웹 학습) | 38.2 (시뮬레이션 학습, 베이스 27.5) | 블로그 · 테크 리포트 |
| 10개 벤치마크 평균 (오픈 DR 에이전트) | 39.6 (Tongyi-DR 30B + 30B 요약기) / 30.8 (Qwen3.5-4B) | 49.3 (DR-Tulu2-4B, 요약기 없음, Tongyi-DR 대비 +9.7점) | 테크 리포트 표 1 |
| 10개 벤치마크 평균 (대형 모델 참고) | 40.8 (Nemotron 3 Super 120B) / 50.2 (Qwen3.5-397B) | 49.3 (DR-Tulu2-4B, 397B와 0.9점 차) | 테크 리포트 표 1 |
| BrowseComp / FinSearchComp / FrontierScience-Research | 23.9 / 43.0 / 15.6 (Qwen3.5-4B) | 44.6 / 57.8 / 39.0 (DR-Tulu2-4B) | 테크 리포트 표 1 |
| 비검색 → 검색 사용 (9개 벤치마크 평균) | 6.9 → 31.4 (Qwen3.5-4B) | 7.9 → 48.8 (DR-Tulu2-4B) | 테크 리포트 Fig. 7 |
| 학습 검색기 비교 (BrowseComp 라이브 웹 / 포기율) | 22.7% / 17.4% (Qwen3-Embedding-8B 학습) | 41.9% / 5.4% (BM25 학습) | 테크 리포트 표 2 |

- 평가 조건 : BrowseComp-Plus(BM25 · 830문항) 외 9개는 Serper + Jina 라이브 웹 평가(Hugging Face 차단). 오픈 에이전트 중 10개 중 9개 1위(BrowseComp-Plus만 Tongyi-DR+요약기 53.6 vs 53.1).

# 주의할 점 / 한계
- **영어 · 검색 전용** : 영어만 지원하며 일반 코딩 · 비검색 과제(비검색 9개 평균 7.9점)엔 부적합함.
- **학습 GPU 비용** : API는 $17.52지만 전체 RL에 B300 약 100,000 GPU 시간(약 36.74톤 CO2e, GPU 전력 기준) 투입. 단일 세션 추론(BF16 · 128K)은 24GB VRAM · 32GB RAM · 모델용 10GB 디스크 권장.
- **안전성 하락 · 오남용 미검증** : Ai2 safety-eval(4,469건 · 비도구 단일 턴) 유해 방어율이 91.5 → 89.8로 하락(XSTest unsafe -6.0 · JailbreakTrigger -2.7). 도구 사용 오남용 평가 · 추가 적대적 테스트는 미수행.
- **평가 조건 · 문서 불일치** : 대부분 LLM 심판 채점이며 일부 베이스라인의 컨텍스트 압축 · 재시도는 끔. GitHub README 학습 순서(`General Web → Finance → Science`)가 테크 리포트 · 모델 카드(`General Web → Science → Finance`)와 다름. GPT-5(52.0) · GPT-6.1-sol(67.9)과는 격차가 있음.
- **아직 확인 안 된 것** : 한국어 성능, INT4 · GGUF 양자화 정확도, 24GB GPU 추론 지연은 원문에 없음.

# 정리
- 방해 문서를 섞은 로컬 BM25 시뮬레이션만으로 라이브 웹 전이 격차 없는 RL이 가능하며, 증류 · 요약기 없이 4B 모델이 10개 평균에서 30B ~ 35B급 오픈 DR 에이전트와 120B 모델(Nemotron 3 Super)을 앞섰음.
- 전용 문서 컬렉션으로 도메인 에이전트를 이어 학습하려는 연구자 · 개발자에게는 DR-Anything이, 24GB GPU 1장에서 요약기 없이 단일 세션 추론을 돌리려는 경우에는 Apache 2.0 체크포인트가 참고할 만함.

# 참고
- [Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments](https://huggingface.co/blog/allenai/dr-tulu2) — Hugging Face Blog (Ai2)
- [DR Tulu 2: Scaling Simulated Environments for Deep Research Agents](https://allenai.org/papers/dr-tulu2) — Ai2 Technical Report
- [allenai/DR-Tulu2-4B](https://huggingface.co/allenai/DR-Tulu2-4B) — Hugging Face Model Card
- [allenai/dr-tulu2](https://github.com/allenai/dr-tulu2) — GitHub
- [allenai/dr-tulu2](https://huggingface.co/collections/allenai/dr-tulu2) — Hugging Face Dataset Collection
