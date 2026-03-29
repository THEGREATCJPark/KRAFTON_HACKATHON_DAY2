<div align="center">

# SparseTap
### KRAFTON AI R&D Hackathon · Day 2

<p>
  <img alt="Tracks" src="https://img.shields.io/badge/Tracks-4-0A66C2">
  <img alt="Winner" src="https://img.shields.io/badge/Winner-PRO_Wild_Start-2DA44E">
  <img alt="Runtime" src="https://img.shields.io/badge/GPT--5.4_Pro-84_min-6F42C1">
  <img alt="Final Zip" src="https://img.shields.io/badge/Final_ZIP-91__sparsetap__submission.zip-black">
</p>

**Started as a multi-track AI solving experiment.**  
**Finished by selecting the strongest submission candidate and polishing it into the final hackathon ZIP.**

여러 AI 실행 전략을 실제로 분기해 보고, 각 결과물을 비교 평가한 뒤, 가장 점수 기대값이 높은 제출본을 최종 선택한 기록입니다.
</div>

---

## 프로젝트 한눈에 보기

이번 Day 2 문제 `SparseTap`은 단순 시퀀스 예측이 아니라, noisy binary sequence에서 **숨겨진 XOR offset 구조를 복원**하고 새로운 prefix의 다음 192비트를 예측해야 하는 문제였습니다.

제가 이 문제를 푼 방식의 핵심은 하나였습니다.

> "한 번에 잘 푸는 것"보다,  
> **서로 다른 AI 워크플로로 여러 제출 후보를 만들고, 그중 가장 강한 답을 선별하자.**

즉, 이 프로젝트는 단순한 프롬프트 실험이 아니라 아래를 모두 포함합니다.

- 서로 다른 AI 풀이 전략 설계
- 후보 제출본 생성
- 보고서 / 코드 / answer 재현성 비교
- 심사위원 관점의 냉정한 선별
- 최종 제출본 마감

---

## 문제 설명

`SparseTap`은 겉보기에는 랜덤처럼 보이는 binary sequence가 사실은 **고정된 XOR 규칙과 noise**로 생성된다는 설정의 문제였습니다.

핵심 생성 규칙은 아래와 같습니다.

```text
seq[n] = seq[n - d1] ⊕ seq[n - d2] ⊕ ... ⊕ seq[n - dS] ⊕ e[n]
```

여기서

- `d1 < d2 < ... < dS` 는 숨겨진 offsets
- `S` 역시 숨겨진 값
- `W = dS`
- 초기 `seq[0] ... seq[W-1]` 는 random seed
- `e[n] ~ Bernoulli(0.2)` 로 각 비트는 20% 확률로 뒤집힘

즉, 이 문제는 일반적인 시계열 예측이라기보다 **noisy sparse parity recovery**에 더 가까운 과제였습니다.

문제 원문은 별도 파일로 [SPARSETAP_PROBLEM_STATEMENT.md](./SPARSETAP_PROBLEM_STATEMENT.md)에 정리해 두었습니다.

---

## 입력과 제출 조건

### 입력 데이터

| Item | Value |
| --- | --- |
| Training file | `problem2_data.txt` |
| Number of sequences | 2,000 |
| Sequence length | 256 bits |
| Format | one binary string per line |
| Shared rule | 모든 sequence가 같은 hidden offsets 공유 |
| Noise | seed 이후 각 비트에 20% flip noise |

### 테스트 입력

- 새로운 noise-free test sequence의 앞 64비트만 공개
- 목표는 positions `64..255`의 192비트를 예측하는 것

### 제출 형식

| Item | Requirement |
| --- | --- |
| `answer` | 0/1로만 이루어진 정확히 192자 |
| ZIP | 단일 `.zip` 파일 |
| PDF report | 최대 2페이지 |
| Report contents | 최소 두 가지 접근, numerical method 1개 이상, failed attempts |
| Code | 결과를 재현할 수 있는 단일 Python 파일 |

즉, 정답만 맞히는 게 아니라 **풀이 과정과 실패 시도까지 설명 가능한 제출물 전체를 만들어야 하는 문제**였습니다.

---

## 최종 결과

| Item | Result |
| --- | --- |
| Problem | SparseTap |
| Candidate tracks | 4 |
| Final selected line | `[PRO]Wild_Start_submission` |
| Final submitted file | `91_sparsetap_submission.zip` |
| Final answer length | 192 bits |
| Main solving frame | sparse parity / noisy GF(2) recovery |
| Runtime note | GPT-5.4 Pro extended mode, about 84 minutes |

---

## 왜 이 작업이 포트폴리오 가치가 있나

이 작업에서 보여주고 싶은 건 단순한 "정답 제출"이 아닙니다.

### 보여주고 싶은 것

- **AI workflow design**  
  모델 하나에 바로 맡기지 않고, 서로 다른 역할과 프롬프트 구조를 가진 실험 라인을 분기했습니다.

- **multi-candidate decision making**  
  여러 후보를 만든 뒤, 느낌이 아니라 재현성과 정답 plausibility 기준으로 비교했습니다.

- **technical framing**  
  문제를 막연한 sequence modeling이 아니라 sparse parity / noisy XOR structure recovery로 재해석했습니다.

- **finish quality**  
  실험에서 끝내지 않고, 실제 제출 가능한 PDF + Python + ZIP 패키지까지 마감했습니다.

---

## 실험 트랙

이번에는 정답 하나를 바로 만들기보다, **서로 다른 AI 활용 방식 자체를 비교 실험**했습니다.

| Track | Description | Intent |
| --- | --- | --- |
| `[Codex]interview_plan_submission` | Codex에서 Ouroboros 흐름을 적용해 구조적으로 문제를 푼 버전 | 계획 기반 탐색과 구조화된 문제 해결 |
| `[Codex]Prompt_Subagent_submission` | GPT-5.4 Thinking에게 Codex + subagent 실행에 적합한 프롬프트를 먼저 설계하게 한 뒤 진행한 버전 | 프롬프트 설계 + 서브에이전트 활용 |
| `[PRO]Prompt_Start_submission` | Gemini 3.1 Pro로 GPT-5.4 Pro용 시작 프롬프트를 먼저 만든 뒤 진행한 버전 | 모델 간 역할 분리형 워크플로 |
| `[PRO]Wild_Start_submission` | GPT-5.4 Pro에 문제와 아주 짧은 지시만 주고 제출본까지 생성하게 한 버전 | 최소 제약 고성능 생성 실험 |

포인트는, 네 접근 모두 같은 문제를 향하지만 **문제를 푸는 메타 전략 자체가 달랐다**는 점입니다.

---

## 내가 실제로 한 일

```mermaid
flowchart LR
    A["Hackathon Problem"] --> B["Split into 4 AI tracks"]
    B --> C1["Codex + Ouroboros"]
    B --> C2["Thinking -> prompt for Codex subagents"]
    B --> C3["Gemini -> prompt for GPT-5.4 Pro"]
    B --> C4["Wild prompt to GPT-5.4 Pro"]
    C1 --> D["Submission candidates"]
    C2 --> D
    C3 --> D
    C4 --> D
    D --> E["Judge-style comparison"]
    E --> F["Pick strongest answer"]
    F --> G["Minor polish on file name / PDF text"]
    G --> H["Final ZIP: 91_sparsetap_submission.zip"]
```

이 흐름에서 중요한 건 "생성"보다 "선별"이었습니다.

- 답을 여러 개 만들고
- 각 답의 코드와 보고서를 읽고
- 실제 재현 가능성을 점검하고
- hidden score plausibility가 가장 높은 후보를 선택했습니다

---

## 후보를 어떻게 평가했나

후보 제출본은 아래 기준으로 비교했습니다.

1. 보고서가 규정을 정확히 충족하는가
2. 최소 두 가지 접근과 numerical method가 명확히 설명되는가
3. failed attempts가 솔직하고 설득력 있게 정리되어 있는가
4. Python 코드가 answer를 재현하는가
5. recovered offsets와 training error가 문제의 noise model과 잘 맞는가
6. 최종 answer의 plausibility가 다른 후보보다 높은가

즉, 단순히 "설명이 그럴듯한가"가 아니라 아래 두 가지를 더 중요하게 봤습니다.

- **재현 가능한가**
- **정답일 가능성을 뒷받침하는 수치 신호가 있는가**

---

## 무엇이 최종 승자가 되었나

최종적으로는 `[PRO]Wild_Start_submission` 계열이 가장 강하다고 판단했습니다.

### 선정 이유

- recovered offsets가 강한 수학적 일관성을 보였음
- training error가 문제에서 제시한 noise rate와 매우 근접했음
- 보고서가 짧지만 구조가 단단했음
- Python 코드가 재현성과 설명 가능성 측면에서 균형이 좋았음
- 과도한 지시 없이도 강한 제출본을 생성했다는 점이 인상적이었음

이후 실제 제출 직전에는 다음 정도만 다듬었습니다.

- 파일명 정리
- PDF 텍스트 일부 최소 수정
- 공식 데이터 파일명 `problem2_data.txt` 기준 재현성 확인

즉, 본질적인 풀이 로직을 다시 만드는 대신 **가장 강한 후보를 골라 마감 품질만 끌어올리는 방향**으로 갔습니다.

---

## 최종 제출본

- Final ZIP: `91_sparsetap_submission.zip`
- Final selected line: `[PRO]Wild_Start_submission`
- Final handling: 파일명과 PDF 텍스트 일부만 최소 수정 후 제출

이 작업 방식은 제가 중요하게 보는 문제 해결 방식이기도 합니다.

좋은 결과물은 종종 "처음부터 완벽한 한 번의 생성"보다,

- 여러 후보를 만들고
- 비교하고
- 가장 강한 후보를 선택하고
- 제출 규격에 맞게 최소 수정하는

과정에서 나옵니다.

---

## 이 프로젝트가 보여주는 역량

### 1) AI Workflow Design

모델 하나에 질문만 던진 게 아니라, 서로 다른 생성 전략을 실제로 분기해 실험했습니다.

### 2) Prompt Strategy as Engineering

프롬프트를 단순 요청문이 아니라, 결과물의 품질을 바꾸는 설계 변수로 다뤘습니다.

### 3) Multi-Candidate Evaluation

여러 후보를 만든 뒤 감으로 고르지 않고, 재현성과 수치 신호를 기준으로 선별했습니다.

### 4) Technical Reframing

문제를 generic sequence modeling이 아니라 sparse parity / noisy GF(2) 구조 복원 문제로 해석했습니다.

### 5) Finish Quality

실험에서 끝내지 않고, 실제 제출 가능한 형태로 마감했습니다.

---

