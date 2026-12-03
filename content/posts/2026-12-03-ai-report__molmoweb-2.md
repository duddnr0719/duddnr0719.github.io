---
weight: 215
title: "MolmoWeb 2 — 비동기 라이브 웹 RL과 단일 호출 저지로 오픈 비주얼 웹 에이전트를 구현한다"
date: 2026-12-03T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 가중치부터 데이터 · 코드 · 비동기 RL 레시피까지 통째로 공개한 오픈 비주얼 웹 에이전트 ! 27B로 12배 큰 교사 모델에 맞먹고, 라이브 웹 RL을 스텝당 약 3배 가속하는 법을 풀어놓음.

# 개요
- 무엇 : Allen Institute for AI(Ai2)가 2026.12.02에 완전 공개 비주얼 웹 에이전트 MolmoWeb 2(4B · 9B · 27B)와 데이터 · 코드(Apache 2.0)를 공개함.
- 한 줄 정의 : MolmoWeb 2는 Qwen3.5에 2단계 SFT와 라이브 웹 비동기 RL을 얹어 스크린샷을 보고 긴 웹 과업을 수행하는 오픈소스 웹 에이전트다.
- 원문 : [Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning](https://huggingface.co/blog/allenai/molmoweb2)

# 그래서 도대체 뭔데 ?
- 상용 에이전트는 비공개 API로만 제공돼 학습 방식을 알 수 없고, Fara · GUI-Owl도 가중치만 공개해 재현이 안 됨. 기존 오픈 레시피(MolmoWeb 1 · OpenWebRL)는 성능 격차가 컸음.
- MolmoWeb 2는 데이터 정제 · 2단계 SFT · 라이브 웹 비동기 RL · 소량 안전 학습까지 전 과정을 적용 · 공개했으며, 27B가 Online-Mind2Web 75.3% · Odysseys 완벽 해결 46.0%를 기록함.
	- 💡 비주얼 웹 에이전트 : 웹 화면 스크린샷을 보고 클릭 · 입력 · 스크롤 같은 동작을 직접 내리는 에이전트(MolmoWeb 2는 0 ~ 1000 정규화 좌표 사용).
	- 💡 오픈 레시피 : 가중치뿐 아니라 데이터 · 파이프라인 · 학습 코드 · 평가 하네스까지 공개해 재현할 수 있는 형태.

# 어떻게 동작하나 ?
1. 데이터 재필터링 · 확장 (MolmoWebMix2)
	- 기존 MolmoWebMix의 고유 합성 궤적 108.4K를 GPT-6 Luna로 재채점(35.7K)하고 1280 × 720 외 해상도를 빼 29.3K만 추림.
	- 신규 33K 추가(필터링분 합산 62K) : 579개 롱테일 사이트(11.9K) · GLM-5.3-Flash(320B) 난제(14.3K) · 멀티 사이트(3.3K) · 안전(3.4K : 1스텝 거부 3.1K + 정상 319).
	→ 오답 라벨을 덜고 롱테일 · 멀티 사이트 · 안전 거부까지 넓힘.

2. 경량 하네스와 2단계 SFT
	- 현재 스크린샷 1장과 직전 30스텝 텍스트 액션 이력을 입력하며, 시스템 프롬프트는 액션 설명 없이 단일 단어만 씀(Fara-1.5 시스템 프롬프트 1,713 토큰). Qwen 표준 tool-call(`computer_use`) 출력이라 vLLM · SGLang에 바로 붙음.
	- 9B 기준 Stage 1(38시간)은 넓은 궤적(88%) · 그라운딩(6%) · VQA(6%), Stage 2(5시간)는 VQA를 빼고 난제 · 멀티 사이트 궤적(93%) · 그라운딩(6%) · 안전(1%)을 학습함. `k + 1` 가중치로 후반 스텝 비중을 높임(Stage 1 스텝 인덱스 30 이상 11% → 37%).
	→ 초반 편향을 깨고 5시간 Stage 2만으로 안전 · 난제를 반영함.

3. 비동기 라이브 웹 RL과 단일 호출 저지
	- 9B 기준 `slime`으로 32장 NVIDIA GB300을 트레이너 24장 · 롤아웃 8장으로 나눠 대기 없이 새 가중치를 푸시함(6버전 초과 폐기 · 18개 중 선착순 16개). WebGym 20K에서 걸러낸 태스크로 GRPO(KL `beta = 0` · TIS `C = 2` · 40시간) 학습.
	- 오픈 저지는 리워드 해킹이 났고 Universal Verifier는 $400/1K로 비쌈. 궤적 전체를 GPT-6 Luna 1회 호출로 판정(인간 합의율 76% · $1.2/1K).
	→ 스텝당 약 3배 가속했고 반복 루프는 줄며 뒤로가기(DeepShop 35.3% → 59.6%)와 스텝당 추론 단어 수(약 3 ~ 4배)가 늘어남.

# 기존이랑 뭐가 다른가 ?
- 이전 방식 : MolmoWeb 1은 SFT만 써 장기 과업(MolmoWeb-8B Odysseys 완벽 해결 1.2%)에 약했고, OpenWebRL은 데이터 다양성이 제한적이며 동기식 RL이라 트레이너 GPU 유휴가 컸고 오픈 저지는 리워드 해킹이 발생함.
- 이번 방식 : GLM-5.3-Flash 교사 + 선형 가중치 2단계 SFT 뒤에 비동기 라이브 웹 RL과 단일 호출 저지를 결합함.
→ 27B가 기존 오픈 레시피를 모두 앞서고 12배 큰 교사(320B)에 맞먹음. 27B는 유해 거부 3.1K만으로 WTB-Refusals 95.5%를 찍고 안전 보상 없는 RL 뒤에도 유지되며 분포 밖 SafeArena도 함께 오름.

# 숫자로 보면
조건 : 자체 평가 기준 Browser-Use · 최대 100스텝 · 1280 × 720 · temp 0.7 · top-p 0.8 (1회 실행 후 3회 채점 평균), Online-Mind2Web은 WebJudge(GPT-6 Luna). 인간 평가(72.7%)는 Careerflow AI 수행이며 Gemini 2.5 Computer Use · GPT-5.4 · MolmoWeb-8B DeepShop은 공식 보고치.

| 항목 | 이전 | 이번 | 출처 |
|---|---|---|---|
| Online-Mind2Web (27B, RL 전후) | Stage 2 SFT 64.8% | RL 75.3% (인간 72.7%) | 테크 리포트 Table 6 · 7 |
| Odysseys 완벽 해결 (27B, RL 전후) | Stage 2 SFT 37.8% (Rubric 63.0%) | RL 46.0% (Rubric 73.3%) | 테크 리포트 Table 7 |
| Online-Mind2Web (오픈 레시피 비교) | MolmoWeb-8B 29.9% / OpenWebRL-8B 28.3% | MolmoWeb2-4B 60.3% / 9B 66.8% / 27B 75.3% | 테크 리포트 Table 6 |
| WebVoyager (교사 · API 비교) | GLM-5.3-Flash(320B) 95.4% / Gemini 2.5 Computer Use 88.9% | MolmoWeb2-27B 94.2% | 테크 리포트 Table 6 |
| Odysseys 완벽 해결 (교사 · API 비교) | GLM-5.3-Flash(320B) 39.2% / GPT-5.4 33.5% | MolmoWeb2-27B 46.0% (9B 38.5%) | 테크 리포트 Table 6 |
| DeepShop (오픈 모델 비교) | Fara1.5-27B 60.4% / MolmoWeb-8B 42.3% | MolmoWeb2-27B 68.4% | 테크 리포트 Table 6 |
| 안전성 WTB-Refusals / SafeArena (27B) | Stage 1 SFT 61.9% / 38.3 | Stage 2 95.5% / 55.8 → RL 95.5% / 58.2 | 테크 리포트 Table 8 |
| 리워드 저지 비용 · 인간 합의율 (CUAVerifierBench 106건) | Universal Verifier $400/1K · 88% | 단일 호출 GPT-6 Luna $1.2/1K · 76% | 테크 리포트 Table 4 |
| RL 행동 변화 — 반복 루프 / 평균 스텝 (Online-Mind2Web) | Stage 2 SFT 13.9% / 38.2스텝 | RL 3.8% / 25.5스텝 | 테크 리포트 Table 5 |

# 주의할 점 / 한계
- 단일 턴 궤적만 학습해 중간 사용자 대화는 다루지 않으며, 롱테일 수집과 RL 태스크 풀에서 로그인 · 결제 태스크는 제외됨.
- 레시피는 공개지만 RL 리워드는 상용 API(GPT-6 Luna)에 의존함. 단일 호출 저지도 FPR 26%로 오판 여지가 있고, 안전 보상 없는 RL 후 9B는 WTB-Refusals가 93.7% → 88.9%로 하락함.
- 라이브 웹 평가는 시점 · 위치 · A/B 테스트와 저지에 따라 변동이 큼. 일부 외부 모델은 공식 보고치를 썼고 WTB-Refusals는 Ai2 자체 저지로 측정함.
- 로컬 vLLM 서빙 시 `vllm==0.19.1` · `transformers==5.18.0` 고정(`transformers 5.25` 실패), `--chat-template` 덮어쓰기 금지, `nvcc` 없으면 `--gdn-prefill-backend triton` 필수.
- 아직 확인 안 된 것 : 4B · 27B 학습 시간(9B 기준 SFT 38시간 + 5시간 · RL 40시간만 기재), RL 총 API 비용, 추론 속도(tok/s)는 원문에 없음.

# 정리
- MolmoWeb 2는 데이터 정제 · 2단계 SFT · 비동기 라이브 웹 RL · 안전 거부 전이까지 재현 가능한 레시피로 묶은 오픈 비주얼 웹 에이전트다.
- 도메인용 웹 에이전트를 파인튜닝하거나 vLLM · Chrome 확장(허용 목록 제한)으로 로컬 자동화를 실험할 개발자 · 연구자가 기반으로 삼기 좋음(27B는 80GB GPU 2장 권장, 4B · 9B도 함께 공개됨).

# 참고
- [Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning](https://huggingface.co/blog/allenai/molmoweb2) — Hugging Face Blog (AllenAI)
- [MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning](https://allenai.org/papers/molmoweb2) — Allen Institute for AI Tech Report
- [allenai/molmoweb](https://github.com/allenai/molmoweb) — GitHub
- [MolmoWeb2 Models Collection](https://huggingface.co/collections/allenai/molmoweb2) — Hugging Face
