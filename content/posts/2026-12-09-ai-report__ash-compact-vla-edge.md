---
weight: 219
title: "Ash — π0.5 로봇 모델을 60% 압축해 8GB Jetson에 올린다"
date: 2026-12-09T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 3.62B 로봇 모델 π0.5를 CompactifAI로 약 60% 줄여 8GB Jetson에 올리고, 시뮬레이션 벤치마크에서 원본을 넘긴 엣지 VLA 모델 Ash를 정리함 !

# 개요
- 무엇 : Multiverse Computing이 2026.12.04 공개한 엣지용 로봇 모델 Ash (범용 Ash-Droid · 시뮬레이션 특화 Ash-Libero)
- 한 줄 정의 : Ash는 Physical Intelligence의 오픈소스 VLA π0.5를 CompactifAI로 약 60% 압축한 뒤 복원 · 파인튜닝해 8GB 엣지 보드에서 돌리는 피지컬 AI 모델이다.
- 원문 : [Ash: a leading Physical AI model built for the edge](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model)

# 그래서 도대체 뭔데 ?
- 로봇의 저수준 제어는 온보드에서 돌지만 두뇌 역할인 VLA는 커서 보드에 올리기 어려움. 클라우드로 넘기면 네트워크 지연이 늘고 연결이 끊길 위험이 생김.
- 대표 오픈소스 VLA π0.5(3.62B · 7.47GB)는 8GB Jetson Orin Nano Super(JetPack 6.2.1 기본 PyTorch · TensorRT)에서 비양자화(bf16) 실행 시 OOM으로 못 뜸.
- Ash는 π0.5 두 버전(`pi05_droid_jointpos` · `pi05_libero`)을 1.51B · 1.46B로 줄여, 같은 bf16 TensorRT로 8GB 엣지 보드에서 초당 약 4회 의사결정을 돌림.
	- 💡 VLA (Vision-Language-Action) : 카메라 이미지와 텍스트 지시어로 로봇 행동을 출력하는 모델.
	- 💡 Decision (의사결정) : 1회 추론으로 연속 행동 묶음(DROID 15스텝 · LIBERO 10스텝)을 생성하는 단위.
	- 💡 CompactifAI : Multiverse Computing의 텐서 네트워크 분석 기반 압축 기술로, 로봇 모델에 처음 공개 적용됨.

# 어떻게 동작하나 ?
π0.5 두 버전에 동일한 4단계 파이프라인을 적용함.

1. Analyse (분석)
	- 텐서 네트워크 분석으로 원본 각 파트의 행동 기여도와 축소 한계를 파악함.
	→ 컴포넌트별 축소 가능 범위를 먼저 정함.
2. Compress (압축)
	- CompactifAI로 vision encoder · language model · action expert에 서로 다른 기법을 조합함 (세 모듈은 압축 반응이 다름).
	→ 파라미터를 약 60% 줄인 1.51B(Ash-Droid) · 1.46B(Ash-Libero) 구조를 만듦.
3. Heal (복원)
	- 풀사이즈 원본을 교사(teacher)로 삼아 동작을 재현할 때까지 재학습함.
	→ LIBERO 버전은 이 단계만으로 LIBERO-PRO 53.9%를 찍어 원본(53.7%)과 동급을 회복함.
4. Fine-tune (파인튜닝)
	- 작아진 모델로 학습 부담을 낮춘 뒤 원본 약점 데이터를 보강함.
	- Ash-Droid는 DROID · PolaRiS와 두 교사(`pi05_droid_jointpos` · `pi05_droid_jointpos_polaris`)를 썼고(MolmoSpaces · RoboLab 미사용), Ash-Libero는 LIBERO · LIBERO-Plus · 자체 생성 레이아웃(LIBERO-PRO 중복 폐기)으로 학습함.
	→ 크기는 원본의 40 ~ 42%지만 벤치마크 점수는 원본을 앞섬.

- 원본 입출력(224×224 카메라 2대 · 상태 8값 · 10 denoising steps)을 그대로 유지해 기존 π0.5 클라이언트 코드를 수정 없이 쓸 수 있음. 레포에서 `openpi` 서버와 `LeRobot` 실행 코드도 제공함.

# 기존이랑 뭐가 다른가 ?
- 이전 방식 : 3.62B 원본 π0.5는 RTX 5080(TensorRT)에서 피크 7.0GB를 쓰고, 8GB Jetson(JetPack 6.2.1 기본 스택 · bf16)엔 OOM으로 못 올림.
- 이번 방식 : 파라미터를 약 2.4배 줄여 bf16 TensorRT로도 Jetson에서 약 2.9GB만 쓰며, 후속 파인튜닝으로 시뮬레이션 벤치마크 점수까지 원본을 앞섬.
→ 원문이 밝히듯 점수 상승은 압축 자체가 아니라 파인튜닝 데이터 덕분임. 압축 · 복원은 원본급 성능을 지키는 단계이고, 파인튜닝까지 마친 Ash-Droid(30.8%)가 42% 크기로 풀사이즈 교사(`pi05_droid_jointpos_polaris` · 29.9%) 수준을 맞춤.

# 숫자로 보면

### 크기 및 벤치마크 (공식 코드 · 동일 설정 자체 실행)

| 항목 (조건) | 이전 (원본 π0.5) | 이번 (Ash) | 출처 |
|---|---|---|---|
| 파라미터 수 (Ash-Droid / Ash-Libero) | 3.62B | 1.51B (-58.3%) / 1.46B (-59.7%) | [Ash-Droid 카드](https://huggingface.co/MultiverseComputingCAI/Ash-DROID) |
| 가중치 파일 (bf16, Ash-Droid / Ash-Libero) | 7.47GB | 3.02GB / 2.92GB | [Ash-Droid 카드](https://huggingface.co/MultiverseComputingCAI/Ash-DROID) |
| MolmoSpaces (9태스크 평균 · 미학습, Ash-Droid) | 20.5% | 30.8% (+10.3%p, 95% 구간 +9.1 ~ +11.4) | [Ash-Droid 카드](https://huggingface.co/MultiverseComputingCAI/Ash-DROID) |
| RoboLab (Isaac Sim 120태스크 · 1,200에피소드 · 미학습, Ash-Droid) | 30.6% | 41.8% (+11.2%p, 95% 구간 +7.6 ~ +15.1) | [Ash-Droid 카드](https://huggingface.co/MultiverseComputingCAI/Ash-DROID) |
| LIBERO-PRO (20스위트 · 10,000에피소드, Ash-Libero) | 53.7% | 58.1% (+4.4%p, 95% 구간 +3.4 ~ +5.4) | [Ash-Libero 카드](https://huggingface.co/MultiverseComputingCAI/Ash-LIBERO) |
| LIBERO-PRO 세부 (Position / Environment, Ash-Libero) | 26.9% / 56.5% | 39.0% / 66.9% | [Ash-Libero 카드](https://huggingface.co/MultiverseComputingCAI/Ash-LIBERO) |

- 공개 리더보드(2026.12.04 조회) 대조 시, Ash-Droid는 MolmoSpaces 미학습 · 크기 명시 모델 중 4B 미만에서 더 높은 모델이 없고 약 5B 모델 3개를 앞섬.
- RoboLab 역시 공식 제출은 아니지만 동일 산정 방식으로 공개 리더보드(2026.12.04 조회)와 비교하면 21개 중 8위 수준임. VLA 중 BiMind v0.5(8B · 49.2%) 다음으로 HiDream-O1-Embodied(6B · 39.9%) 등을 앞서고, 월드 모델 정책인 Cosmos3-Nano-Policy(16B · 36.8%)보다도 높음.

### 추론 지연 및 메모리 (배치 1 · 224×224 이미지 2장 · 64토큰 · 10 denoising steps 중앙값)

| 하드웨어 (실행 조건) | 이전 (원본 π0.5) | 이번 (Ash-Droid / Ash-Libero) | 출처 |
|---|---|---|---|
| NVIDIA H200 (TensorRT · bf16) | 30.2ms / 26.1ms (7.3GB) | 17.1ms (3.6GB) / 15.6ms (3.7GB) | [공식 블로그](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model) |
| NVIDIA RTX 5080 16GB (TensorRT · bf16) | 53.6ms / 50.7ms (7.0GB) | 25.7ms (3.3GB) / 24.2ms (3.4GB) | [공식 블로그](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model) |
| Jetson Orin Nano Super 8GB (TensorRT · bf16) | 실행 불가 (OOM · JetPack 6.2.1) | 230ms / 221ms (약 2.9GB · 약 21W · 회당 약 5J) | [공식 블로그](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model) |
| Raspberry Pi 5 8GB (CPU · ONNX INT8 + SmoothQuant) | 16.9초 (5.3GB) | 7.1초 (3.8GB · 2.4배 빠름 · Ash-Droid) | [Ash-Droid 카드](https://huggingface.co/MultiverseComputingCAI/Ash-DROID) |

# 주의할 점 / 한계
- 시뮬레이션 한정 : 성공률은 전부 시뮬레이션 기준이며 실제 물리 로봇 비교 평가는 아직 미측정임.
- 체크포인트 선택 : 최종 체크포인트와 학습 설정을 별도 held-out 대신 평가 벤치마크(MolmoSpaces · LIBERO-PRO) 점수로 고름 (RoboLab은 미사용).
- 비교 조건 : Ash는 파인튜닝 모델이고 원본은 배포 체크포인트 그대로 자체 실행 비교함 (공식 리더보드 제출 아님). Jetson도 JetPack 6.2.1 기본 스택 기준임 (PyTorch 팀의 JetPack 7.2.1 · TensorRT 11 · ExecuTorch 분할 실행 약 450ms · 5.4GB는 50-action chunk 등 조건이 달라 직접 비교 불가).
- 엣지 지연 : Jetson 221 ~ 230ms의 충분 여부는 로봇과 의사결정당 실행 액션 수에 따라 다르고, Raspberry Pi 5의 7.1초는 대부분의 폐루프 제어엔 너무 느린 구동 실증 수준임.
- 안전 · 라이선스 : 미학습 성공률(30.8% · 41.8%)은 무인 운용엔 낮고 안전 시스템도 아님. Franka 암 기준이며 학습 데이터에 드문 물체명 · 표현 지시어엔 약할 수 있음. 연 매출 2,000만 달러(USD 20 million) 미만은 상업 무료, 이상은 비상업 · 최대 90일 내부 평가만 무료이며 상업 이용은 별도 라이선스가 필요함.
- 아직 확인 안 된 것 : CompactifAI 압축 수식 · 모듈별 압축 비율 · 실제 로봇 정량 성공률 · 학습 GPU 비용은 원문에 없음.

# 정리
- 3.62B 로봇 VLA를 약 60% 압축해 8GB Jetson에 비양자화로 올리고, 후속 파인튜닝으로 시뮬레이션 벤치마크에서 원본을 넘긴 사례다.
- `openpi` · `LeRobot` 실행을 지원하고 기존 π0.5 클라이언트 코드도 그대로 쓸 수 있어, 약 21W 온보드에서 클라우드 없이 정책을 돌리거나 자체 로봇 팔(예: SO-101)용 베이스 모델로 파인튜닝하려는 연구 · 개발자가 써먹을 만함.

# 참고
- [Ash: a leading Physical AI model built for the edge](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model) — Hugging Face Blog (Multiverse Computing)
- [MultiverseComputingCAI/Ash-DROID](https://huggingface.co/MultiverseComputingCAI/Ash-DROID) — Hugging Face Model Card
- [MultiverseComputingCAI/Ash-LIBERO](https://huggingface.co/MultiverseComputingCAI/Ash-LIBERO) — Hugging Face Model Card
- [π0.5: a Vision-Language-Action Model with Open-World Generalization](https://arxiv.org/abs/2504.16054) — arXiv (Physical Intelligence)
