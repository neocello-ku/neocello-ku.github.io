---
title: "grad: 고정한 결정 모델 위에 내 질문용 머리만 학습하기"
date: "2026-12-25"
description: "기법은 오래된 전이 학습이고 제품과 도구 묶음이 중간 정도로 새롭습니다. \"하루 학습으로 Jev를 이겼다\"의 대부분은 출발 모델 KnowLine의 몫이고(학습으로 +0.8점), \"OpenRouter 요청의 21%\"는 출처가 없습니다."
tags:
  - "로컬 추론"
  - "블로그 글"
source: "https://www.gradiated.com/library/train-your-own-decision-model/"
repo: "https://github.com/Gradiated/grad"
lang: "ko"
---

![[grad-decision.mp4]]

[원문](https://www.gradiated.com/library/train-your-own-decision-model/) · [레포](https://github.com/Gradiated/grad) · [English](https://neocello-ku.github.io/trends/grad-decision)

## 요약

Gradiated가 결정 모델 linden-1과 학습 도구 grad를 소개하는 글을 냈습니다. 결정 모델이 "직접 만들어 쓰는 분류기" 단계로 넘어가는 흐름입니다. 기법은 오래된 전이 학습이고 제품과 도구 묶음이 중간 정도로 새롭습니다.

글의 큰 주장 두 개는 조건을 붙여 읽어야 합니다. "하루 학습으로 Jev를 이겼다"의 대부분은 출발 모델의 몫입니다. "결정 모델이 OpenRouter 요청의 21%"는 출처가 없습니다. 용어가 낯설면, 아래 '처음이라면' 섹션부터 읽으세요.

## 흐름 속 위치: 왜 지금 이 이야기인가

2026년 9월 15일, TypeSafe가 글을 쓰지 않고 답만 고르는 모델 Jev를 냈습니다. 그 뒤 석 달 동안 같은 일을 하는 공개 모델이 쏟아졌습니다. Decision Index 보드에만 406개 항목이 있습니다 (2026-12-21 원자료).

지난 노트 두 개가 이 흐름의 앞부분입니다. [로컬 LLM에게 글 대신 답을 고르게 하기](/trends/jev-local) (2026-10-06)는 추론 방식만 재현했습니다. [OneJev](/trends/onejev) (2026-11-13)는 학습한 공개 가중치를 다뤘습니다. 이번 글은 그다음 단계입니다. 남이 만든 결정 모델을 쓰지 않고 내 질문에 맞게 직접 학습하자고 말합니다.

```mermaid
%%{init: {'themeVariables': {'cScale0': '#2F6FDB', 'cScaleLabel0': '#FFFFFF', 'cScale1': '#11806F', 'cScaleLabel1': '#FFFFFF', 'cScale2': '#5B6878', 'cScaleLabel2': '#FFFFFF', 'cScale3': '#2F6FDB', 'cScaleLabel3': '#FFFFFF', 'cScale4': '#11806F', 'cScaleLabel4': '#FFFFFF', 'cScale5': '#5B6878', 'cScaleLabel5': '#FFFFFF', 'cScale6': '#2F6FDB', 'cScaleLabel6': '#FFFFFF', 'cScale7': '#11806F', 'cScaleLabel7': '#FFFFFF', 'cScale8': '#5B6878', 'cScaleLabel8': '#FFFFFF', 'cScale9': '#2F6FDB', 'cScaleLabel9': '#FFFFFF', 'cScale10': '#11806F', 'cScaleLabel10': '#FFFFFF', 'cScale11': '#5B6878', 'cScaleLabel11': '#FFFFFF'}}}%%
timeline
  2013년 10월 : 고정 특징 위에 작은 분류기 (DeCAF)
  2017년 6월 : 온도 하나로 확률 보정 (Temperature Scaling)
  2026년 9월 15일 : Jev 출시 (TypeSafe, 비공개)
  2026년 10월 : 공개 결정 모델 (OneJev 1.6, KnowLine-31B)
  2026년 11월 18일 : linden-1 (KnowLine 바탕 전체 미세 조정)
  2026년 12월 3일 : grad 결정 레시피 (고정 linden-1 + 질문별 머리)
  2026년 12월 21일 : 이 글 (직접 학습하라는 제안)
```

이 글은 마지막 단계입니다. 모델을 고르는 단계에서, 모델 위에 내 데이터를 얹는 단계로 넘어왔습니다.

### 이 기술은 무엇이 새로운가

| 무엇 | 새로운 정도 | 이유 |
| --- | --- | --- |
| 고정 바탕 + 작은 머리 + 온도 보정 (기법) | 낮음 | 2013년 전이 학습과 2017년 온도 보정의 조합입니다. 라벨 토큰 확률 읽기도 지난 노트의 방법 그대로입니다. |
| linden-1 + 결정 모델 레시피 (제품) | 중간 | 라벨 붙은 데이터만 넣으면 학습, 보정, 리포트, 배포가 이어집니다. 다만 바탕은 linden-1 하나이고 서빙은 Gradiated Cloud 전용입니다. |
| grad 도구 (인프라) | 중간 | CLI, SDK 4종, 로컬 대시보드, 쿠버네티스 배포를 MIT로 공개했습니다. 비슷한 학습 API(Tinker)는 이미 있습니다. |

정리하면 grad는 새 발명이 아닙니다. 오래된 전이 학습을 결정 모델 범주에 맞춰 제품으로 묶은 것입니다.

## 처음이라면: 이게 무슨 이야기인가요

### 결정 모델은 객관식만 푸는 학생입니다

ChatGPT 같은 모델은 서술형 시험을 봅니다. 질문을 받으면 문장으로 답을 씁니다. 결정 모델은 객관식만 봅니다. 답을 쓰지 않고 보기마다 자신 있는 정도를 숫자로 말합니다.

글의 예시는 "개를 위한 우버를 만들까?"입니다. 보통 모델은 농담을 섞어 171토큰을 씁니다. 결정 모델은 보기 세 개의 확률만 돌려줍니다. "아니오"가 59%, "개가 운전 안 하면 예"가 29.5%입니다.

### 머리만 바꿔 다는 방법

경력 많은 심판을 떠올려 보세요. 이 심판은 규칙을 잘 알지만 우리 리그만의 판정 습관은 모릅니다. 심판을 처음부터 다시 가르치지 않습니다. 옆에 보조 심판을 한 명 붙여서 "우리 리그에서는 이렇게 고친다"만 알려 줍니다.

grad가 하는 일이 이것입니다. 큰 결정 모델(linden-1)은 그대로 둡니다. 그 뒤에 작은 층(머리)을 붙이고 내 데이터로 머리만 학습합니다. 머리는 큰 모델의 답을 보고 그 위에 고칠 양만 더합니다.

### 왜 좋은가

- 쌉니다. 큰 모델은 데이터를 한 번만 읽고 작은 머리는 몇 초 만에 학습합니다.
- 데이터가 적어도 됩니다. 바꿀 수 있는 숫자가 적어서 작은 데이터에 과하게 맞출 위험이 적습니다.
- 확률이 정직합니다. 학습 뒤에 보류 데이터로 확률을 한 번 더 맞춥니다.

### 이런 곳에 씁니다

- 게시글이 커뮤니티 규칙을 어기는지 예/아니오로 거르기
- 고객 문의를 결제, 기술, 계정 팀 중 하나로 보내기
- 사고 보고서의 긴급도를 1~5점으로 매기기

### 이 글에 나오는 이름들

| 용어 | 쉬운 뜻 |
| --- | --- |
| 결정 모델 | 글을 쓰지 않고 정해진 보기마다 확률을 돌려주는 모델. |
| 토큰 | 모델이 글을 읽고 쓰는 최소 조각. |
| prefill | 모델이 입력 전체를 한 번에 읽는 단계. |
| decode | 모델이 답을 한 토큰씩 쓰는 단계. 결정 모델은 이 단계를 건너뜁니다. |
| 고정(frozen) | 학습할 때 큰 모델의 숫자를 바꾸지 않는 것. |
| 머리(head) | 큰 모델 뒤에 붙이는 작은 층. 이 층만 학습합니다. |
| 보정 | "90% 확신"한 답이 실제로 약 90% 맞도록 확률을 맞추는 일. |
| linden-1 | Gradiated의 31B 결정 모델. grad 결정 레시피의 고정 바탕. |
| grad | Gradiated의 오픈소스 학습 도구. MIT 라이선스. |

## 동작 방식

결정 모델은 prefill만 하고 decode는 하지 않습니다. 입력을 다 읽은 뒤, 다음 토큰 후보 262,144개 중 A, B, C 같은 보기 라벨의 점수만 봅니다. 그 점수를 합이 1이 되게 나누면 보기별 확률이 됩니다.

grad의 결정 레시피는 그 위에 머리를 하나 더 붙입니다. 질문마다 머리가 하나씩 생깁니다.

```mermaid
flowchart LR
  S["상태 + 질문<br/>(티켓, 보기 A·B·C)"] --> L["linden-1<br/>고정, forward 1번"]
  L --> Z["보기 라벨 점수<br/>(linden-1의 답)"]
  L --> H["마지막 은닉 상태"]
  H --> M["질문별 머리<br/>LayerNorm → 256 → 보기 수"]
  Z --> P["linden-1 점수 × alpha<br/>+ 머리의 보정분"]
  M --> P
  P --> T["온도 보정"]
  T --> R["billing 0.91 / technical 0.06 / other 0.03"]
```

코드에서 확인한 학습 순서는 이렇습니다.

1. 레코드와 질문마다 linden-1을 한 번 실행해 은닉 상태와 보기 점수를 저장합니다.
2. 큰 모델을 내리고 저장한 값 위에서 머리만 학습합니다.
3. 머리는 linden-1의 답 그대로와 빈 상태, 두 곳에서 따로 시작합니다.
4. 보류 데이터의 첫 폴드에서 더 나은 쪽을 고르고 온도를 맞춥니다.
5. 둘째 폴드로 정확도를 재고 0-shot linden-1과 나란히 보여 줍니다.

3번 덕분에, 선택 폴드에서는 머리가 0-shot linden-1보다 나빠지지 않습니다. 머리 하나는 보기 3개 기준으로 약 139만 파라미터입니다. 31B의 약 0.0045%입니다 (직접 계산).

## 준비물·실행

### 준비물

| 항목 | 요구 사항 |
| --- | --- |
| 데이터 | `state`와 `expected_output`이 있는 레코드. 글은 500개 이상, 이상적으로 수천 개를 권합니다. |
| 계정 | Gradiated 로그인 (`grad login`). 결정 모델 배포는 Cloud 전용입니다. |
| GPU | Cloud가 배정합니다. 직접 학습하면 80GB급 GPU가 필요합니다 (`min_gpu_memory_gb` 78). |
| 비용 | Cloud 학습 토큰 100만 개당 $0.5 (catalog 값). |

비용 감을 잡아 보겠습니다. 레코드 2,000개, 질문 1개, 프롬프트 약 500토큰이면 100만 토큰입니다. 그러면 약 $0.5입니다. 질문이 3개면 실행 횟수가 3배라서 약 $1.5입니다. 프롬프트 길이는 가정한 값입니다.

### 1단계. CLI를 설치하고 로그인하세요

```bash
brew install gradiated/tap/grad
grad login
```

SSH나 컨테이너 안이면 `grad login --device`를 쓰세요.

### 2단계. 데이터를 이 모양으로 준비하세요

레코드 한 줄에는 판단할 상태와 정답이 들어갑니다. 아래는 grad 문서의 형식을 따른 예시입니다.

```json
{"state": "I was charged twice. Please fix this today.", "expected_output": {"escalate": true, "category": "billing", "urgency": 4}}
```

### 3단계. 질문을 스키마로 정하세요

Python SDK에서는 Pydantic 모델의 필드 하나가 질문 하나입니다. `bool`은 예/아니오, `Literal`은 고르기, 범위가 있는 `int`는 점수입니다.

```python
from typing import Literal
from pydantic import BaseModel, Field

class Triage(BaseModel):
    escalate: bool = Field(description="Does this ticket need a human right now?")
    category: Literal["billing", "technical", "account"] = Field(description="Which team should handle it?")
    urgency: int = Field(ge=1, le=5, description="How urgent is it?")
```

### 4단계. 비용 상한을 걸고 학습하세요

```python
import grad
from grad import Grad

client = Grad()
run = client.runs.create(
    dataset="support-tickets",
    name="support-triage",
    recipe=grad.DecisionModelRecipe(schema=Triage),
    max_cost_usd=20,
)
```

CLI로 하려면 아래 명령을 쓰세요.

```bash
grad train --dataset ticket-triage --name ticket-triage --recipe decision-model --wait
```

### 5단계. 배포하고 호출하세요

```python
client.deploy(run, model="support-triage")
triage = client.decision("support-triage", schema=Triage)
r = triage.decide("I was charged twice. Please fix this today.")
print(r.category, r.answers.category.probabilities)
```

학습 리포트에서 0-shot linden-1과 비교한 정확도를 먼저 보세요. 머리가 이기지 못한 질문은 linden-1을 그대로 써도 됩니다.

## 팩트체크

| 글의 주장 | 확인 결과 | 판정 |
| --- | --- | --- |
| Jev는 13주 전에 나온 OpenRouter 첫 결정 모델 | Jev 출시 2026-09-15에서 글까지 97일, 약 13.9주입니다. "첫 번째"는 확인하지 못했습니다. | 일치 (날짜) |
| 결정 모델 요청이 OpenRouter 전체의 21% | 글에 출처가 없습니다. 공개 순위 페이지는 결정 모델 안의 점유율만 보여 줍니다. | 근거 없음 |
| 하루 학습으로 linden-1이 Jev를 이겼다 | 학습은 약 101 GPU시간입니다. 자체 측정 71.3 대 Jev 1.14 60.5입니다. 출발 모델 KnowLine-31B-Gen1.5가 이미 70.50이었습니다. 학습으로 오른 몫은 0.8점입니다. | 조건부 |
| (암시) Jev를 넘기는 어렵다 | 독립 보드(12-21) 406개 중 Jev 1.16은 Full 66.25로 67위입니다. 그 위에 66개가 있습니다. linden-1은 아직 보드에 없습니다. | 조건부 |
| 출력 토큰 0개 | 카드도 글을 생성하지 않는다고 씁니다. 다만 짧은 입력은 정확도를 위해 두 번 읽습니다. | 일치 |
| 예시 확률과 confidence 0.162 | 확률 합은 1.000입니다. confidence는 1 − (엔트로피 ÷ ln 3)으로 계산하면 0.1625입니다. 1위 확률이 아닙니다. | 일치 |
| Gemma 어휘 262,144토큰 | linden-1 config의 vocab_size가 262,144입니다. | 일치 |
| 고정 바탕 위 머리가 보정분을 배운다 | 코드가 질문별 잔차 MLP, 시작점 두 가지, 온도 보정을 씁니다. 바탕 가중치는 그대로입니다. | 일치 |
| 라벨 500개면 시작할 수 있다 | 코드에 최소 개수 검사가 없습니다. 근거 실험도 글과 레포에 없습니다. | 근거 없음 |
| 매우 싸다 | 학습 토큰 100만 개당 $0.5입니다. 2,000건, 질문 1개면 약 $0.5입니다 (직접 계산). | 일치 (Cloud 기준) |
| 내 GPU로 학습하고 받아서 직접 서빙 가능 | 학습은 80GB급 GPU가 필요합니다. `grad deploy`는 Cloud 전용입니다. 직접 서빙하려면 문서의 참조 로더로 코드를 짜야 합니다. | 조건부 |
| grad는 나온 지 일주일 남짓 | 레포 생성은 2026-11-26, 첫 릴리스는 11-27입니다. 글 날짜까지 25일입니다. | 조건부 |

독립 측정과 비교하면 그림이 조금 달라집니다. linden-1 카드의 비교 상대는 Jev 1.14입니다. 보드의 현재 Jev는 1.16이고 공개 부분 64.57점입니다 (2026-12-17 측정).

같은 보드에서 Gemma 4 31B 바탕 모델은 이미 상위권에 많습니다. KnowLine 31B Gen2는 Full 72.25로 8위입니다. 따라서 "Jev를 이겼다"는 이 범주에서 드문 성과가 아닙니다. grad의 가치는 점수보다 "내 질문에 맞게 고치는 길"에 있습니다.

카드의 한계도 함께 보세요. 증거가 없으면 예/아니오 답이 "예" 쪽으로 기웁니다. 영어 외 언어는 측정하지 않았습니다.

## 언제 무엇을 쓰나

| 상황 | 방법 |
| --- | --- |
| 질문이 일반적이고 라벨 데이터가 없음 | linden-1이나 Jev를 그대로 호출하세요. |
| 우리만의 판정 기준이 있고 라벨이 수백~수천 개 있음 | grad 결정 레시피로 머리를 학습하세요. |
| 데이터를 밖으로 보낼 수 없음 | 공개 결정 모델(OneJev, KnowLine)을 직접 서빙하세요. grad 결정 배포는 Cloud 전용입니다. |
| GPU가 24GB 이하임 | linden-1은 FP8로도 33GB라서 안 들어갑니다. 작은 공개 결정 모델을 쓰세요. |
| 판정이 아니라 글을 써야 함 | 결정 모델이 맞지 않습니다. grad의 SFT 레시피를 보세요. |

## 출처

- 원문: [You probably want to train your own decision model. (Gradiated, 2026-12-21)](https://www.gradiated.com/library/train-your-own-decision-model/)
- 레포: [Gradiated/grad](https://github.com/Gradiated/grad) (MIT, README, CHANGELOG, `server/trainer/grad_trainer/recipes/decision.py`, `decision_heads.py`, `core/data/catalog.json`, `docs/production/python.md`)
- 모델 카드: [gradiated/linden-1](https://huggingface.co/gradiated/linden-1), [PelaAI/KnowLine-31B-Gen1.5](https://huggingface.co/PelaAI/KnowLine-31B-Gen1.5)
- 독립 측정: [Decision Index 키트](https://github.com/apolinario/decision-index), 보드 원자료 `multimodalart/jev-decision-index` `data/index.json` (2026-12-21)
- OpenRouter: [결정 모델 순위](https://openrouter.ai/rankings/decisions)
- 지난 노트: [로컬 LLM에게 글 대신 답을 고르게 하기](/trends/jev-local) (2026-10-06)
- 지난 노트: [OneJev](/trends/onejev) (2026-11-13)

## 이어지는 글

- [[trends/jev-local|로컬 LLM에게 글 대신 답을 고르게 하기]]
- [[trends/onejev|OneJev: 화면·사진·영상에 확률로 답하는 공개 결정 모델]]

