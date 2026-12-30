<div align="center">

![logo](./images/logo.png)

</div>

<div align="center">

![visitors](https://visitor-badge.laobi.icu/badge?page_id=jingyaogong/minimind)
[![GitHub Repo stars](https://img.shields.io/github/stars/jingyaogong/minimind?style=social)](https://github.com/jingyaogong/minimind/stargazers)
[![GitHub Code License](https://img.shields.io/github/license/jingyaogong/minimind)](LICENSE)
[![GitHub last commit](https://img.shields.io/github/last-commit/jingyaogong/minimind)](https://github.com/jingyaogong/minimind/commits/master)
[![GitHub pull request](https://img.shields.io/badge/PRs-welcome-blue)](https://github.com/jingyaogong/minimind/pulls)
[![Collection](https://img.shields.io/badge/%20-MiniMind%20Collection-624aff?logo=modelscope&labelColor=555)](https://www.modelscope.cn/profile/gongjy)
[![Collection](https://img.shields.io/badge/🤗-MiniMind%20%20Collection-blue)](https://huggingface.co/collections/jingyaogong/minimind-66caf8d999f5c7fa64f399e5)
[![Open in ModelScope Notebook](https://img.shields.io/badge/%20-Open%20in%20ModelScope%20Notebook-624aff?logo=modelscope&labelColor=555)](https://modelscope.cn/gallery/gongjy/a8f1390d-78a9-4570-910c-7a360cad66a4)

</div>

<div align="center">

![GitHub Trend](https://trendshift.io/api/badge/repositories/12586)

</div>

<div align="center">
  <h3>"대도지간(大道至簡): 위대한 도리는 지극히 단순하다"</h3>
</div>

<div align="center">

[中文](https://github.com/jingyaogong/minimind/blob/master/README.md) | 한국어 | [English](./README_en.md)

</div>

> **번역 안내**: 이 문서는 [원본 중국어 README](https://github.com/jingyaogong/minimind/blob/master/README.md)를 한국어로 번역한 것입니다. 문서에 나오는 "저"는 원저자(jingyaogong)를 가리킵니다. 대화·평가 예시의 모델 출력은 원래 중국어이며, 오류와 어색한 반복까지 원문의 품질이 드러나도록 그대로 옮겼습니다. MiniMind는 주로 중국어로 학습된 모델이므로 한국어로 질문하면 예시와 다른 결과가 나오거나 응답 품질이 낮아질 수 있습니다.

* 이 오픈소스 프로젝트는 완전히 0에서 시작하여, 단돈 3위안의 비용과 2시간의 학습만으로 약 64M 규모의 초소형 언어 모델 MiniMind를 학습시키는 것을 목표로 합니다.
* MiniMind 시리즈는 극도로 가벼우며, 메인라인 최소 버전의 크기는 GPT-3의 약 $\frac{1}{2700}$ 에 불과합니다. 평범한 개인용 GPU로도 빠르게 학습하고 재현할 수 있도록 하는 데 힘썼습니다.
* 대규모 모델의 극도로 간결한 구조와 전체 학습 파이프라인을 함께 오픈소스로 공개합니다. MoE, 데이터 정제, 사전학습(Pretrain), 지도 미세조정(SFT), LoRA, RLHF(DPO), RLAIF(PPO / GRPO / CISPO), Tool Use, Agentic RL, 적응형 사고(Adaptive Thinking), 모델 증류 등 전 과정의 코드를 포괄합니다.
* MiniMind는 시각 모달리티 모델 [MiniMind-V](https://github.com/jingyaogong/minimind-v), 멀티모달 Omni 모델 [MiniMind-O](https://github.com/jingyaogong/minimind-o), 확산 언어 모델(MiniMind-dLM), 선형 모델(MiniMind-Linear)로도 확장되었습니다. 자세한 내용은 [Discussion](https://github.com/jingyaogong/minimind/discussions)을 참고하세요.
* 프로젝트의 모든 핵심 알고리즘 코드는 PyTorch만으로 0에서부터 네이티브로 구현했으며, 서드파티 라이브러리가 제공하는 고수준 추상화 인터페이스에 의존하지 않습니다.
* 이 프로젝트는 대규모 언어 모델의 전 단계를 오픈소스로 재현한 프로젝트일 뿐만 아니라, LLM 입문과 실습을 위한 튜토리얼이기도 합니다.
* 이 프로젝트가 더 많은 사람에게 재현 가능하고, 이해할 수 있고, 확장할 수 있는 출발점이 되어 함께 창조의 즐거움을 느끼고, 더 넓은 AI 커뮤니티의 발전에 보탬이 되기를 바랍니다.

> 참고: 이 프로젝트는 Apache 2.0 라이선스로 공개되며 완전히 무료입니다. "2시간"은 NVIDIA 3090 한 장으로 SFT 단계를 `1 epoch` 완주하는 데 걸린 실측 시간이고, "3위안"은 해당 시간 동안의 GPU 대여 비용입니다.

---

<div align="center">

![minimind-3](./images/minimind-3.gif)

[🔗 온라인 체험](https://www.modelscope.cn/studios/gongjy/MiniMind) | [🔗 영상 소개](https://www.bilibili.com/video/BV12dHPeqE72) | [🔗 ModelScope에서 무료로 학습하기](https://modelscope.cn/gallery/gongjy/a8f1390d-78a9-4570-910c-7a360cad66a4)


<div align="center">
  <table>
    <tr>
      <td align="center">
        <a href="https://huggingface.co/collections/jingyaogong/minimind" style="text-decoration: none;">
          <img src="./images/with_huggingface.png" alt="Hugging Face Logo" style="vertical-align: middle; width: auto; max-width: 100%;" />
        </a>
      </td>
      <td align="center">
        <a href="https://www.modelscope.cn/profile/gongjy" style="text-decoration: none;">
          <img src="./images/with_modelscope.png" alt="ModelScope Logo" style="vertical-align: middle; width: auto; max-width: 100%;" />
        </a>
      </td>
    </tr>
  </table>
</div>


</div>

---

## ❤️ 후원

<div align="center">

<table>
  <tr>
    <td align="center" width="76">
      <a href="https://www.infistar.cc/register?aff=VCHAAHCH&ref_source=link">
        <img src="https://infistar.cc/logo.png" width="48" alt="Infistar AI" />
      </a>
    </td>
    <td>
      <b>MiniMind × <a href="https://www.infistar.cc/register?aff=VCHAAHCH&ref_source=link">Infistar.cc</a></b>: Claude, GPT, Gemini, DeepSeek 등 200개 이상의 모델을 Key 하나로 해결. 공식 가격의 1%까지 저렴하게(99% 절약), 100% 공식 정품으로 검증 가능하며 천 개의 회선을 자동 전환합니다. <a href="https://www.infistar.cc/register?aff=VCHAAHCH&ref_source=link"><b>전용 링크</b></a>로 가입하면 ¥5를 드립니다.
    </td>
  </tr>
</table>

</div>

<details>
<summary>후원 및 협력 안내</summary>
<br>

MiniMind는 Apache 2.0 라이선스로 완전히 공개되며 영원히 무료입니다. 후원은 전적으로 자발적인 것으로, 어떠한 특권도 주어지지 않으며 프로젝트 이용에도 영향을 주지 않습니다. 여가 시간에 관리되는 이 프로젝트가 계속될 수 있도록 도와주시는 모든 후원자께 감사드립니다.

월 단위로 후원사 소개 공간을 이용하거나 GPU 서버를 직접 제공하는 방식으로 후원할 수 있습니다. 제공된 연산 자원은 이 프로젝트와 관련된 연구뿐만 아니라 그 밖의 탐색적 연구에도 사용될 수 있습니다.

관심이 있으시면 [이메일](mailto:gongjy.cs@foxmail.com)로 연락해 주세요.

</details>

---

# 📌 프로젝트 소개

대규모 언어 모델(Large Language Model, LLM)의 등장은 전 세계적으로 AI에 대한 전례 없는 관심을 불러일으켰습니다. ChatGPT든 DeepSeek든 Qwen이든, 모두 놀라운 성능으로 이 기술 물결의 충격을 실감하게 해 주었습니다. 그러나 걸핏하면 수백억 개에 달하는 파라미터 규모 때문에, 개인 장비로는 학습은커녕 배포조차 까마득한 일처럼 보입니다. 대규모 모델의 "블랙박스"를 열고 내부 작동 원리를 진정으로 이해하는 일은 본래 가슴 뛰는 일이어야 합니다. 하지만 안타깝게도 대부분의 탐구는 LoRA 같은 기술로 기존 대규모 모델을 약간 미세조정하여 새로운 지시나 특정 작업을 조금 가르치는 데서 멈추고 맙니다. 이는 뉴턴에게 21세기 스마트폰 사용법을 가르치는 것과 비슷합니다. 재미는 있지만, 물리의 본질을 이해한다는 본래의 취지에서는 벗어난 일입니다.

한편 `transformers` / `trl` / `peft` 같은 서드파티 대규모 모델 프레임워크와 도구 라이브러리는 고도로 추상화된 인터페이스만 노출하는 경우가 많습니다. 단 십여 줄의 코드만으로 "모델 로드 + 데이터셋 로드 + 추론 + 강화학습"의 전체 학습 과정을 끝낼 수 있습니다. 이런 효율적인 캡슐화는 물론 편리하지만, 어느 정도는 개발자를 저수준 구현으로부터 격리시켜 LLM 핵심 코드를 깊이 이해할 기회를 줄입니다. 저는 "레고로 직접 비행기를 조립하는 것이 일등석에 앉아 비행하는 것보다 훨씬 더 신난다"고 생각합니다. 그런데 더 현실적인 문제는, 인터넷에 유료 강좌와 마케팅 콘텐츠가 넘쳐나고, 허점투성이에 어설프게 아는 설명을 이른바 AI 튜토리얼로 포장하고 있다는 점입니다. 바로 그렇기 때문에 이 프로젝트의 초심은 LLM 학습의 문턱을 최대한 낮추어, 누구나 코드 한 줄 한 줄을 이해하는 것에서 시작해 극히 작은 언어 모델을 0부터 직접 학습시킬 수 있게 하는 것입니다. 그렇습니다. 단순히 **추론** 수준에 머무르는 것이 아니라 **0부터 학습**하는 것입니다. 최소 3위안도 안 되는 서버 비용으로 언어 모델을 0에서 1까지 만들어 가는 전 과정을 직접 체험할 수 있습니다.

😊 함께 창조의 즐거움을 느껴 봅시다!

---

#### 🎉 이 프로젝트에 포함된 내용

- 완전한 MiniMind-LLM 구조 코드(Dense + MoE)를 제공하며, 현재 메인라인 구조는 `Qwen3 / Qwen3-MoE` 생태계에 맞춰져 있습니다.
- Tokenizer와 토크나이저 학습 코드를 제공하며, `<tool_call>`, `<tool_response>`, `<think>` 등의 템플릿 태그를 지원합니다.
- Pretrain, SFT, LoRA, RLHF-DPO, RLAIF(PPO / GRPO / CISPO), Tool Use, Agentic RL, 적응형 사고, 모델 증류 등 전체 학습 과정을 포괄합니다.
- 수집, 증류, 정제, 중복 제거를 거친 고품질 데이터셋을 전 단계에 걸쳐 오픈소스로 제공합니다.
- 핵심 학습 알고리즘과 주요 모듈을 모두 0부터 구현했으며, 서드파티 프레임워크의 래핑에 의존하지 않습니다.
- `transformers`, `trl`, `peft` 등 주류 프레임워크와 `llama.cpp`, `vllm`, `ollama` 등 널리 쓰이는 추론 엔진, 그리고 `Llama-Factory` 등의 학습 프레임워크와 호환됩니다.
- 단일 머신 단일 GPU 및 단일 머신 다중 GPU(DDP, DeepSpeed) 학습을 지원하며, wandb / swanlab 시각화와 학습의 동적 중단·재개를 지원합니다.
- C-Eval, C-MMLU, OpenBookQA 등 서드파티 벤치마크 평가를 지원하고, YaRN을 통한 RoPE 긴 텍스트 외삽을 지원합니다.
- OpenAI API 프로토콜과 호환되는 초간단 서버를 제공하여 FastGPT, Open-WebUI 등 서드파티 Chat UI에 쉽게 연동할 수 있으며, `reasoning_content`, `tool_calls`, `open_thinking`을 지원합니다.
- Streamlit 기반의 초간단 채팅 WebUI를 제공하며, 사고 과정 표시, 도구 선택, 멀티턴 Tool Call을 지원합니다.
- 실험적 확장으로 이산 확산 언어 모델([dLM](https://github.com/jingyaogong/minimind/discussions/618))과 선형 어텐션 모델([Linear Attention](https://github.com/jingyaogong/minimind/discussions/704))을 포함하며, 둘 다 메인라인 AR 모델을 기반으로 이어서 학습할 수 있습니다.

#### 🎉 공개된 모델 목록

| 모델 | 파라미터 수 | Release |
|------|--------|---------|
| minimind-3 | 64M | 2026.04.01 |
| minimind-3-moe | 198M-A64M | 2026.04.01 |
| minimind2-small | 26M | 2025.04.26 |
| minimind2-moe | 145M | 2025.04.26 |
| minimind2 | 104M | 2025.04.26 |
| minimind-v1-small | 26M | 2024.08.28 |
| minimind-v1-moe | 4×26M | 2024.09.17 |
| minimind-v1 | 108M | 2024.09.01 |


---

#### 📝 업데이트 로그

<details> 
<summary> <b>🔥 2026-04-01</b> </summary>

 - `minimind-3` / `minimind-3-moe` 공개: 구조, Tokenizer, 학습 파이프라인, 추론 인터페이스, 기본 설정을 전면 업데이트
- 메인라인 구조를 `Qwen3 / Qwen3-MoE` 생태계에 맞춤: Dense 약 `64M`, MoE 약 `198M-A64M`이며, shared expert 설계를 제거
- 기본 학습 데이터를 `pretrain_t2t(_mini).jsonl`, `sft_t2t(_mini).jsonl`, `rlaif.jsonl`, `agent_rl.jsonl`, `agent_rl_math.jsonl`로 전환
- 독립 스크립트 `train_reason.py` 제거. 사고 능력은 `chat_template + <think>`와 `open_thinking` 적응형 스위치로 통합 제어
- `toolcall` 능력을 `sft_t2t / sft_t2t_mini` 메인라인 데이터에 혼합하여 기본 `full_sft`만으로도 기초적인 Tool Call 능력을 갖춤. 아울러 `scripts/chat_api.py` 등의 추론 예제 추가
- 네이티브 `Agentic RL` 학습 스크립트 `train_agent.py` 추가, 멀티턴 Tool-Use 시나리오에서 `GRPO / CISPO` 지원
- RLAIF / Agentic RL 학습 과정에서 `rollout engine`을 분리하여 생성 백엔드를 더 유연하게 전환할 수 있도록 지원
- `serve_openai_api.py`와 `web_demo.py`에 `reasoning_content` / `tool_calls` / `open_thinking` 지원 추가
- Tokenizer를 `BPE + ByteLevel` 기반으로 업데이트하고 도구 호출 및 사고 태그를 추가했으며, 향후 확장을 위해 buffer token을 예약
- LoRA 가중치 병합·내보내기 과정 추가. `scripts/convert_model.py`로 베이스 모델과 LoRA 가중치를 새로운 전체 모델 가중치로 병합 가능
- 구조도 리소스 업데이트, README 대폭 업데이트

</details>

<details> 
<summary> <b>2025-10-24</b> </summary>

- 🔥 RLAIF 학습 알고리즘 추가: PPO, GRPO, SPO(0부터 네이티브 구현)
- 체크포인트 이어서 학습 기능 추가: 학습 자동 복구, 서로 다른 GPU 개수 간 복구, wandb 기록 연속성 지원
- RLAIF 데이터셋 추가: rlaif-mini.jsonl(SFT 데이터에서 1만 건 무작위 샘플링). DPO 데이터셋을 간소화하고 중국어 데이터 추가
- YaRN 알고리즘 추가: RoPE 긴 텍스트 외삽을 지원하여 긴 시퀀스 처리 능력 향상
- Adaptive Thinking: Reason 모델에서 사고 사슬 사용 여부를 선택 가능
- chat_template이 Tool Calling과 Reasoning 태그(`<tool_call>`, `<think>` 등)를 전면 지원
- RLAIF 전체 장(章), 학습 곡선 비교, 알고리즘 원리 접이식 설명 추가
- WandB를 [SwanLab](https://swanlab.cn/)으로 대체(중국 내 접속이 원활하고 API가 완전히 호환)
- 모든 코드 규범화 & 알려진 버그 일부 수정

</details>

<details> 
<summary> <b>2025-04-26</b> </summary>

- 중요 업데이트
- 호환성이 필요한 경우 [🔗이전 저장소 내용🔗](https://github.com/jingyaogong/minimind/tree/7da201a944a90ed49daef8a0265c959288dff83a)을 참고하세요.
- MiniMind 모델 파라미터 이름을 전면 변경하여 Transformers 라이브러리 모델에 맞춤(명명 통일).
- generate 방식을 리팩터링하여 GenerationMixin 클래스를 상속.
- 🔥llama.cpp, vllm, ollama 등 인기 서드파티 생태계 지원.
- 코드와 디렉터리 구조 규범화.
- 어휘 사전 변경 `<s></s>`->`<|im_start|><|im_end|>`

```text
서드파티 추론 프레임워크 llama.cpp, vllm과 호환되도록 하기 위해, 이번 업데이트에는 상당한 대가가 따릅니다.
이번 업데이트부터는 25-04-26 이전의 구버전 모델을 「직접」 로드하여 추론하는 것을 더 이상 지원하지 않습니다.
Llama의 위치 인코딩 방식이 minimind와 다르기 때문에, Llama 모델로 매핑하면 QK 값에 차이가 생깁니다.
minimind2 시리즈의 구버전 모델은 모두 가중치 매핑 + (미세조정 학습) QKVO 선형층 보정을 거쳐 복원한 것입니다.
이번 업데이트 이후 `minimind-v1` 전체 시리즈의 유지보수를 중단하고 저장소에서 내립니다.
```

</details>

<details>
<summary> <b>More...</b> </summary>

**2025-02-09**
- 공개 이후 최대 규모의 업데이트, Release minimind2 Series.
- 코드를 거의 전부 리팩터링하여 더 간결하고 명확한 통일 구조를 사용합니다.
  이전 코드와의 호환성이 필요하면 [🔗이전 저장소 내용🔗](https://github.com/jingyaogong/minimind/tree/6e9cd28ef9b34a0a10afbdf6f59e65cb6e628efb)을 참고하세요.
- 데이터 전처리 단계를 없앴습니다. 데이터셋 형식을 통일하고 `jsonl` 형식으로 교체하여 데이터셋 다운로드가 혼란스러웠던 문제를 차단했습니다.
- minimind2 시리즈는 MiniMind-V1에 비해 성능이 크게 향상되었습니다.
- 자잘한 문제: {kv-cache 작성 방식을 더 표준적으로 변경, MoE의 부하 분산 loss를 반영 등}
- 모델을 자체 데이터셋으로 이전하는 학습 방안 제공(의료 모델, 자기 인식 예제).
- 사전학습 데이터셋을 간소화하고 데이터 품질을 크게 높여, 개인이 빠르게 학습하는 데 필요한 시간을 대폭 단축했습니다. 3090 한 장으로 2시간이면 재현 가능!
- 업데이트: LoRA 미세조정을 peft 래핑에서 분리하여 LoRA 과정을 0부터 구현, DPO 알고리즘을 PyTorch로 0부터 네이티브 구현, 모델 화이트박스 증류를 네이티브 구현.
- minimind2-DeepSeek-R1 시리즈 증류 모델 탄생!
- minimind2가 어느 정도의 영어 능력을 갖추었습니다!
- 더 많은 대규모 모델 리더보드 테스트를 기반으로 한 minimind2와 서드파티 모델의 성능 결과를 업데이트.

**2024-10-05**
- MiniMind에 멀티모달 능력 중 하나인 시각을 확장
- 자세한 내용은 쌍둥이 프로젝트 [minimind-v](https://github.com/jingyaogong/minimind-v)를 확인하세요!

**2024-09-27**
- 09-27 pretrain 데이터셋의 전처리 방식을 업데이트. 텍스트의 완전성을 보장하기 위해 .bin으로 전처리해 학습하는 방식을 포기했습니다(학습 속도는 약간 희생).
- 현재 pretrain 전처리 후의 파일 이름은 pretrain_data.csv입니다.
- 불필요한 코드를 일부 삭제했습니다.

**2024-09-17**
- minimind-v1-moe 모델 업데이트
- 혼동을 막기 위해 mistral_tokenizer를 더 이상 사용하지 않고, 모두 자체 제작한 minimind_tokenizer를 토크나이저로 사용합니다.

**2024-09-01**
- minimind-v1 (108M) 모델 업데이트. minimind_tokenizer를 사용하고 사전학습 3 epoch + SFT 10 epoch로 더 충분히 학습하여 성능이 더 강해졌습니다.
- 프로젝트가 ModelScope 스튜디오에 배포되어 다음 사이트에서 체험할 수 있습니다:
- [🔗ModelScope 온라인 체험🔗](https://www.modelscope.cn/studios/gongjy/minimind)

**2024-08-27**
- 프로젝트 최초 오픈소스 공개

</details>

---

# 📌 빠른 시작

<details>
<summary>작성자의 소프트웨어·하드웨어 구성(참고용)</summary>

* CPU: Intel(R) Core(TM) i9-10980XE CPU @ 3.00GHz
* RAM: 128 GB
* GPU: NVIDIA GeForce RTX 3090 (24GB) * 8
* Ubuntu==20.04
* CUDA==12.2
* Python==3.10.16
* [requirements.txt](./requirements.txt)

</details>

## 0단계

```bash
# 저장소 클론 및 의존성 설치
git clone --depth 1 https://github.com/jingyaogong/minimind
cd minimind && pip install -r requirements.txt -i https://mirrors.aliyun.com/pypi/simple
```

## Ⅰ 🚀 모델 추론

### 1' 모델 다운로드

프로젝트 루트 디렉터리에서:
```bash
# 방법 1
modelscope download --model gongjy/minimind-3 --local_dir ./minimind-3
# 방법 2
git clone https://huggingface.co/jingyaogong/minimind-3
```

### 2' CLI 추론

```bash
# 방법 1: Transformers 형식 모델 사용
python eval_llm.py --load_from ./minimind-3
# 방법 2: PyTorch 모델 기반 (./out 디렉터리에 해당 가중치가 있어야 함)
python eval_llm.py --load_from ./model --weight full_sft
```

### 3' (선택) WebUI

```bash
# `python>=3.10`이 필요할 수 있음, `pip install streamlit`으로 설치
# ⚠️ 먼저 transformers 형식의 모델 폴더를 ./scripts/ 디렉터리로 복사해야 합니다(예: cp -r minimind-3 ./scripts/minimind-3). web_demo 스크립트는 이 디렉터리에서 가중치 파일이 들어 있는 하위 폴더를 자동으로 스캔하며, 없으면 오류가 발생합니다
cd scripts && streamlit run web_demo.py
```

### 4' (선택) 서드파티 추론 프레임워크

```bash
# ollama
ollama run jingyaogong/minimind-3
# vllm
vllm serve /path/to/model --served-model-name "minimind"
```

## Ⅱ 🛠️ 모델 학습

<details>
<summary>참고: Torch에서 사용 가능한 백엔드를 미리 확인하세요</summary>

```python
import torch
print(torch.cuda.is_available())
```

CUDA로 학습할 계획이라면 먼저 현재 환경에서 GPU가 올바르게 인식되는지 확인하는 것이 좋습니다.  
`cuda`를 사용할 수 없더라도 장비에 따라 `CPU`나 `MPS`로 실행할 수 있지만, 학습 속도와 호환성에는 매우 큰 차이가 있습니다.  
PyTorch를 설치하거나 버전을 변경해야 한다면 [torch_stable](https://download.pytorch.org/whl/torch_stable.html)과 [이 링크](https://blog.csdn.net/weixin_45456738/article/details/141029610?ops_request_misc=&request_id=&biz_id=102&utm_term=%E5%AE%89%E8%A3%85torch&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduweb~default-2-141029610.nonecase&spm=1018.2226.3001.4187)를 참고하세요.

</details>

### 1' 데이터 다운로드

아래에서 제공하는 [데이터셋 다운로드 링크](https://www.modelscope.cn/datasets/gongjy/minimind_dataset/files)에서 필요한 데이터 파일을 내려받아 `./dataset` 디렉터리에 넣어 주세요.

> 현재 기본 설정에서는 `pretrain_t2t_mini.jsonl`과 `sft_t2t_mini.jsonl`만 내려받으면 `MiniMind Zero` 대화 모델을 비교적 빠르게 재현할 수 있습니다.
더 많은 요구가 있다면 아래에 제시한 여러 조합 가운데 자신의 작업 목표와 GPU 자원에 맞게 유연하게 선택하세요.

### 2' 학습 시작

<details>
<summary>💡 체크포인트 중단 후 이어서 학습</summary>

모든 학습 스크립트는 체크포인트 저장을 지원합니다. `--from_resume 1` 인자를 추가하면 학습 진행 상황을 자동으로 감지하여 복원합니다:

```bash
python train_pretrain.py --from_resume 1
python train_full_sft.py --from_resume 1
# ...
```

**이어서 학습하기 설명:**
- 학습 과정에서 전체 체크포인트(모델, 옵티마이저, 학습 진행 상황 등)가 `./checkpoints/` 디렉터리에 자동 저장됩니다
- 체크포인트 파일 이름: `<가중치이름>_<차원>_resume.pth` (예: `full_sft_512_resume.pth`)
- 서로 다른 GPU 개수 간 복원을 지원합니다(step 자동 조정)
- wandb 학습 기록의 연속성을 지원합니다(동일한 run을 자동 복원)

> 장시간 학습이나 불안정한 환경에 적합하며, 학습이 중단되어 진행 상황을 잃을 걱정이 없습니다

</details>

#### 2.1 사전학습(필수)

```bash
cd trainer && python train_pretrain.py
```

> 학습이 끝나면 `out/pretrain_*.pth`가 출력 가중치로 생성됩니다(여기서 `*`는 모델의 dimension이며 기본값은 `768`)

#### 2.2 지시 미세조정(필수)

```bash
cd trainer && python train_full_sft.py
```

> 학습이 끝나면 `out/full_sft_*.pth`가 출력 가중치로 생성됩니다(여기서 `full`은 전체 파라미터 미세조정을 의미)

#### 2.3 학습된 모델 테스트(선택)

테스트할 모델의 `*.pth` 파일이 `./out/` 디렉터리에 있는지 확인하세요. 제가 학습해 둔 `*.pth` 가중치를 [여기](https://www.modelscope.cn/models/gongjy/minimind-3-pytorch/files)에서 바로 내려받을 수도 있습니다.

```bash
python eval_llm.py --weight full_sft
```

> `--weight`는 가중치 이름 접두사를 지정하며, 예를 들어 `pretrain`, `full_sft` 등이 있습니다. 더 많은 인자는 `eval_llm.py`를 직접 참고하세요

<details>
<summary>참고: 기타 알아 둘 사항</summary>

1. 모든 학습 스크립트는 PyTorch 네이티브 구현을 기반으로 하며 다중 GPU 가속을 지원합니다.

2. 장비에 GPU가 `N (N > 1)`장 있다면 다음 방법으로 단일 머신 `N`장 학습을 시작할 수 있습니다(DDP, 다중 머신 다중 GPU로도 확장 가능):

```bash
torchrun --nproc_per_node N train_xxx.py
```

3. 필요에 따라 wandb를 켜서 학습 과정을 기록할 수 있습니다.

```bash
... train_xxx.py --use_wandb
```
`2025`년 `6`월 이후 중국 내 네트워크 환경에서는 보통 WandB에 직접 접속할 수 없습니다. 이에 MiniMind는 현재 학습 시각화 도구로 [SwanLab](https://swanlab.cn/)을 기본으로 사용합니다. 인터페이스가 WandB와 거의 호환되므로 보통 `import wandb`를 `import swanlab as wandb`로 바꾸기만 하면 되고, 나머지 호출 방식은 거의 수정할 필요가 없습니다.

</details>

---

# 📌 데이터 소개

## Ⅰ Tokenizer

토크나이저는 거칠게 말해 LLM이 사용하는 한 권의 "사전"으로 이해할 수 있습니다. 자연어를 token id로 매핑하고, token id를 다시 텍스트로 디코딩하는 역할을 합니다. 프로젝트에는 어휘 사전 학습 예제로 `train_tokenizer.py`도 제공됩니다. 다만 tokenizer를 다시 학습하는 것은 권장하지 않습니다. 어휘 사전과 분할 규칙이 바뀌면 모델 가중치, 데이터 형식, 추론 인터페이스, 커뮤니티 생태계의 호환성이 모두 떨어지고 모델의 확산력도 약해지기 때문입니다. 또한 tokenizer는 PPL처럼 token 단위로 집계하는 지표에도 영향을 주므로, 서로 다른 tokenizer를 비교할 때는 BPB(Bits Per Byte)가 더 참고할 만한 경우가 많습니다. [이 글](https://skeptric.com/perplexity/)을 참고하세요.
MiniMind 같은 소형 모델에서는 어휘 크기가 embedding 층과 출력층의 파라미터 비중에도 직접 영향을 주므로, 어휘 사전을 간결하게 유지하는 것이 대체로 더 알맞은 선택입니다.

<details>
<summary>Tokenizer 소개</summary>

Yi, Qwen2, ChatGLM, Mistral, Llama 3 등 강력한 서드파티 오픈소스 모델의 tokenizer 어휘 크기는 다음과 같습니다:

<table>
  <tr><th>Tokenizer 모델</th><th>어휘 크기</th><th>출처</th></tr>
  <tr><td>Yi</td><td>64,000</td><td>01.AI(중국)</td></tr>
  <tr><td>Qwen2</td><td>151,643</td><td>Alibaba Cloud(중국)</td></tr>
  <tr><td>ChatGLM</td><td>151,329</td><td>Zhipu AI(중국)</td></tr>
  <tr><td>Mistral</td><td>32,000</td><td>Mistral AI(프랑스)</td></tr>
  <tr><td>Llama 3</td><td>128,000</td><td>Meta(미국)</td></tr>
  <tr><td>MiniMind</td><td>6,400</td><td>자체 제작</td></tr>
</table>

> 현재 메인라인은 과거 버전과의 혼동을 피하고 전체 크기를 통제하기 위해 `minimind_tokenizer`로 통일했으며, `mistral_tokenizer` 버전은 더 이상 유지보수하지 않습니다.

`minimind_tokenizer`의 어휘 크기는 `6400`에 불과해 `qwen2`, `glm` 등 중국어에 더 친화적인 tokenizer보다 인코딩·디코딩 효율이 떨어지지만, embedding 층과 출력층의 파라미터 비중을 크게 줄일 수 있어 MiniMind 같은 소형 모델의 크기 제약에 더 적합합니다.
실제 사용해 보면 이 tokenizer가 희귀 단어 디코딩 실패 같은 문제를 눈에 띄게 일으키지는 않았고, 전반적으로 충분히 안정적이고 쓸 만합니다. 따라서 현재 메인라인 학습도 이 어휘 사전을 계속 사용하며, 다른 tokenizer 버전을 별도로 분기해 유지하지 않습니다.

</details>

## Ⅱ Pretrain 데이터

`MiniMind-3`의 현재 메인라인 사전학습 데이터는 `pretrain_t2t.jsonl` / `pretrain_t2t_mini.jsonl`입니다.  
두 데이터는 이미 통일된 `text -> next token prediction` 학습 형식으로 정리되어 있으며, 비교적 적은 연산 자원으로 다음을 두루 만족시키는 것이 목표입니다:

- 텍스트 품질
- 길이 분포
- 중국어·영어 혼합 능력
- 이후 SFT / Tool Calling / RLAIF 단계와의 템플릿 연계

데이터 출처는 범용 텍스트 코퍼스, 대화 정리 코퍼스, 증류 보충 코퍼스, 그리고 각종 **제약이 적은 오픈소스 라이선스**로 사용할 수 있는 데이터셋 등을 포함하며 이에 한정되지 않습니다. 메인라인 데이터는 정제, 중복 제거, 길이 제어, 형식 통일을 거친 뒤 학습에 투입됩니다. 주요 출처로는 [Jiangshu(匠数) 대규모 모델 데이터셋](https://www.modelscope.cn/datasets/deepctrl/deepctrl-sft-data), [Magpie-Align](https://www.modelscope.cn/organization/Magpie-Align) 등의 공개 데이터 소스가 있습니다.

이 중:

- `pretrain_t2t_mini.jsonl`은 빠른 재현에 더 적합합니다.
- `pretrain_t2t.jsonl`은 `MiniMind-3` 메인라인 모델을 온전히 학습하는 데 더 적합합니다.

파일의 데이터 형식은 다음과 같습니다

```jsonl
{"text": "어떻게 하면 미루는 습관에서 벗어날 수 있을까요? 미루는 습관을 고치기는 쉽지 않지만, 다음 조언이 도움이 될 수 있습니다."}
{"text": "이른 아침 햇살이 커튼 사이로 방 안에 쏟아지고, 책상 위 책장이 바람에 가볍게 넘어간다."}
{"text": "Transformer는 셀프 어텐션 메커니즘으로 문맥 관계를 모델링하며, 현대 대규모 언어 모델의 중요한 기초 구조이다."}
```

## Ⅲ SFT 데이터

`MiniMind-3`의 현재 메인라인 SFT 데이터는 `sft_t2t.jsonl` / `sft_t2t_mini.jsonl`입니다. 더 이전의 `sft_512 / sft_1024 / sft_2048` 방안과 비교해 현재 버전은 다음을 더 강조합니다:

- 템플릿 통일
- 대화 + 사고 태그 + Tool Calling의 혼합 학습에 더 적합
- 데이터 전처리 분기를 최대한 줄여 재현 비용을 낮춤

데이터 출처는 고품질 지시 수행 데이터, 공개 대화 데이터, 모델 증류 합성 데이터, 그리고 라이선스 조건이 유연한 오픈소스 데이터셋 등을 포함하며 이에 한정되지 않습니다. `t2t` 메인라인에 들어가기 전에 현재 저장소에서 사용하는 멀티턴 대화 형식으로 통일됩니다. 현재 메인라인에는 합성 데이터도 많이 포함되어 있는데, 예를 들어 제가 `qwen3-4b`로 합성한 약 `10만` 건의 `tool call` 데이터와 `qwen3` 시리즈의 `reasoning` 데이터 등이 있습니다. 커뮤니티의 주요 출처로는 [Jiangshu(匠数) 대규모 모델 데이터셋](https://www.modelscope.cn/datasets/deepctrl/deepctrl-sft-data), [Magpie-Align](https://www.modelscope.cn/organization/Magpie-Align), [R1-Distill-SFT](https://www.modelscope.cn/datasets/AI-ModelScope/R1-Distill-SFT), [COIG](https://huggingface.co/datasets/BAAI/COIG), [Step-3.5-Flash-SFT](https://huggingface.co/datasets/stepfun-ai/Step-3.5-Flash-SFT) 등이 있습니다. 공개 버전에서는 데이터 출처와 처리 과정이 각 오픈소스 라이선스에서 파생물에까지 요구하는 조건을 충족하도록 하며, Apache-2.0, CC-BY-NC-2.0 등 관련 라이선스 요구 사항을 준수합니다.

이 중:

- `sft_t2t_mini.jsonl`: 대화 모델을 빠르게 학습하기에 적합
- `sft_t2t.jsonl`: 메인라인 버전을 온전히 재현하기에 적합
- `toolcall` 능력은 이미 메인라인 SFT 데이터에 통합되어 있습니다.

모든 SFT 파일의 데이터 형식은 다음과 같습니다(대화 데이터, Tool Use 데이터 포함)

```jsonl
{
    "conversations": [
        {"role": "user", "content": "안녕"},
        {"role": "assistant", "content": "안녕하세요!"},
        {"role": "user", "content": "잘 가"},
        {"role": "assistant", "content": "안녕히 가세요!"}
    ]
}
{
    "conversations": [
        {"role": "system", "content": "# Tools ...", "tools": "[...]"},
        {"role": "user", "content": "'안녕 세상'을 english로 번역해 줘"},
        {"role": "assistant", "content": "", "tool_calls": "[{\"name\":\"translate_text\",\"arguments\":{\"text\":\"안녕 세상\",\"target_language\":\"english\"}}]"},
        {"role": "tool", "content": "{\"translated_text\":\"Hello World\"}"},
        {"role": "assistant", "content": "Hello World"}
    ]
}
```

## Ⅳ RL 데이터

`MiniMind`의 현재 메인라인 RL 데이터는 `dpo.jsonl`입니다. 데이터는 [DPO-En-Zh-20k](https://huggingface.co/datasets/llamafactory/DPO-En-Zh-20k)에서 추출했습니다.

메인라인에서는 이 샘플들을 현재 저장소에서 사용하는 선호 학습 형식으로 통일해 재구성하며, 보상 모델이나 선호 최적화 단계의 학습에 사용합니다. 여기서 `chosen`은 선호에 더 부합하는 응답, `rejected`는 상대적으로 좋지 않은 응답을 나타냅니다.

`dpo.jsonl`의 데이터 형식은 다음과 같습니다

```json
{
  "chosen": [
    {"content": "Q", "role": "user"}, 
    {"content": "good answer", "role": "assistant"}
  ], 
  "rejected": [
    {"content": "Q", "role": "user"}, 
    {"content": "bad answer", "role": "assistant"}
  ]
}
```

이 밖의 RL 데이터는 SFT 데이터와 형식이 동일합니다. 보통 SFT 데이터에서 전체 길이와 대화 턴 수를 기준으로 선별한 것이며, 마지막 `assistant` 자리를 비워 두어 rollout 단계에서 이어 쓰도록 합니다.

## Ⅴ MiniMind 학습 데이터셋

> [!NOTE]
> 현재 메인라인 학습에 필요한 핵심 데이터셋은 이미 공개되어 있으므로, 대규모 데이터셋을 직접 전처리할 필요가 없어 반복적인 데이터 처리 작업을 피할 수 있습니다.

MiniMind 학습 데이터셋 다운로드 주소: [ModelScope](https://www.modelscope.cn/datasets/gongjy/minimind_dataset/files) | [HuggingFace](https://huggingface.co/datasets/jingyaogong/minimind_dataset/tree/main)

> 전부 clone할 필요 없이 필요한 파일만 따로 내려받을 수 있습니다

내려받은 데이터셋 파일을 `./dataset/` 디렉터리에 넣어 주세요(✨는 권장하는 필수 항목)

```bash
./dataset/
├── agent_rl.jsonl (86MB)
├── agent_rl_math.jsonl (18MB)
├── dpo.jsonl (53MB)
├── pretrain_t2t_mini.jsonl (1.2GB, ✨)
├── pretrain_t2t.jsonl (10GB)
├── rlaif.jsonl (24MB, ✨)
├── sft_t2t_mini.jsonl (1.6GB, ✨)
└── sft_t2t.jsonl (14GB)
```

<details>
<summary>참고: 각 데이터셋 소개</summary>

* `agent_rl.jsonl` -- Agentic RL 메인라인 학습 데이터, `train_agent.py`의 멀티턴 Tool-Use / CISPO / GRPO 학습에 사용
* `agent_rl_math.jsonl` -- Agentic RL 순수 수학 보충 데이터, 최종 검증 목표가 있는 멀티턴 추론/도구 사용 시나리오에 적합(RLVR용)
* `dpo.jsonl` -- RLHF 단계의 선호 학습 데이터(DPO)
* `pretrain_t2t_mini`✨ -- `minimind-3` 경량 사전학습 데이터, 빠른 재현에 적합(권장 설정 `max_seq_len≈768`)
* `pretrain_t2t` -- `minimind-3` 메인라인 사전학습 데이터(권장 설정 `max_seq_len≈380`)
* `rlaif.jsonl`✨ -- RLAIF 학습 데이터셋, PPO/GRPO/CISPO 등 강화학습 알고리즘 학습에 사용
* `sft_t2t_mini.jsonl`✨ -- `minimind-3` 경량 SFT 데이터(Zero 모델의 빠른 학습용), 권장 설정 `max_seq_len≈768`, Tool Call 샘플이 일부 섞여 있음
* `sft_t2t.jsonl` -- `minimind-3` 메인라인 SFT 데이터, 온전한 재현에 적합하며 마찬가지로 Tool Call 샘플이 섞여 있음


학습 인자 `max_seq_len`은 현재 절대적인 문자 수가 아니라 tokens 길이를 가리킵니다.
이 프로젝트의 tokenizer는 중국어 텍스트에서 대략 `1.5~1.7 문자/token`, 순수 영어에서는 `4~5 문자/token`의 압축률을 보이며, 데이터 분포에 따라 변동이 있습니다.
데이터셋 이름에 표기된 "최대 길이"는 모두 문자 수 기준이며, 길이 100인 문자열은 대략 `100/1.5≈67` tokens 길이로 환산할 수 있습니다.

예를 들어:

* 중국어: `白日依山尽`("해는 산에 기대어 저물고") 5글자는 [`白日`,`依`,`山`,`尽`] 4개의 tokens로 나뉠 수 있습니다.
* 영어: `The sun sets in the west` 24글자는 [`The `,`sun `,`sets `,`in `,`the`,`west`] 6개의 tokens로 나뉠 수 있습니다.

"권장 설정"은 각 데이터셋에서의 최대 tokens 길이를 대략적으로 추정한 값입니다.
`max_seq_len`은 공격적 / 보수적 / 균형 있게 조정할 수 있다는 점을 알아 두세요. 더 크게 하든 더 작게 하든 부작용은 피할 수 없습니다. 일부 샘플은 `max_seq_len`보다 짧아 padding되면서 연산 자원이 낭비되고, 일부 샘플은 `max_seq_len`보다 길어 의미가 잘려 나갑니다.

연산 효율과 의미의 완전성 사이에서 균형점을 찾으면 됩니다

</details>


![dataset](./images/dataset.jpg)

> MiniMind 메인라인 학습 데이터 구성 및 권장 조합 도식

<details>
<summary>설명 & 권장 학습 방안</summary>

* `minimind-3` 메인라인에는 `pretrain_t2t` + `sft_t2t` + `rlaif/agent_rl`의 단계별 학습 조합을 권장합니다.

* 가장 빠르게 0부터 Zero 모델을 만들고 싶다면 `pretrain_t2t_mini.jsonl` + `sft_t2t_mini.jsonl` 데이터 조합을 권장합니다.

* 연산 자원이 어느 정도 있거나 성능을 더 중시하는 분께는 `minimind-3`의 온전한 재현을 권장하고, GPU가 한 장뿐이거나 빠른 재현을 더 중시하는 분께는 mini 조합을 강력히 권장합니다.

* 현재 `sft_t2t / sft_t2t_mini`에는 이미 Tool Call 데이터가 섞여 있으므로, 보통은 별도의 Tool Calling 지도 미세조정을 추가로 할 필요가 없습니다.

</details>

# 📌 모델

## 구조

`minimind-3` Dense는 Transformer Decoder-Only 구조를 사용하며, 전체 설정을 `Qwen3` 생태계에 맞추어 이후 `transformers / llama.cpp / ollama / vllm`으로 변환하기 쉽게 했습니다:

* 사전 정규화(Pre-Norm) + RMSNorm을 채택합니다.
* SwiGLU 활성화 함수를 사용합니다.
* RoPE 회전 위치 인코딩을 사용하며 YaRN 외삽을 지원합니다.
* `q_heads=8`, `kv_heads=4`, `max_position_embeddings=32768`, `rope_theta=1e6`.

`minimind-3-moe`는 같은 구조에서 MoE 피드포워드 층을 확장한 것으로, `Qwen3-MoE` 스타일 설정과 호환되도록 구현되었습니다(shared expert 제거).

* 현재 기본 설정은 `4 experts / top-1 routing`이며, 더 적은 활성 파라미터로 더 큰 용량을 얻기 위한 것입니다.
* Experts를 계속 늘리면 실제 소요 시간이 같은 크기의 dense 모델보다 훨씬 길어지는 경우가 많습니다. "MoE가 추론이 더 빠르다"는 말과 나란히 놓고 보면 다소 직관에 어긋나지만, 학습 시에는 token을 먼저 전문가별로 묶은 뒤 각각 forward를 수행하므로, 네이티브 학습에서는 `kernel`의 시작·종료와 스케줄링 오버헤드가 급격히 무거워집니다. 이 자체는 매우 자연스러운 현상입니다. 이를 최적화하려면 `Triton` 기반 커스텀 kernel, `DeepSpeed-MoE`, `Megatron-LM`처럼 MoE kernel-fused를 지원하는 연산자 라이브러리에 의존해야 합니다. 물론 이 프로젝트는 네이티브 PyTorch의 보편성을 유지하고자 하므로 여기서는 현실적인 절충을 택했습니다. 현재 구현에서 `4 experts / top-1`이라는 스위트 스폿 설정은 dense 모델보다 약 `50%` 정도만 느립니다.

`minimind-3` 시리즈의 구조는 아래 그림과 같습니다:

![structure](./images/LLM-structure.jpg)
![structure-moe](./images/LLM-structure-moe.jpg)

모델 설정을 바꾸려면 [./model/model_minimind.py](./model/model_minimind.py)를 참고하세요. 참고용 모델 파라미터 버전은 아래 표와 같습니다:

| Model Name | params | len_vocab | max_pos | rope_theta | n_layers | d_model | kv_heads | q_heads | note |
|------------|--------|-----------|---------|------------|----------|---------|----------|---------|------|
| minimind-3 | 64M | 6400 | 32768 | 1e6 | 8 | 768 | 4 | 8 | Dense |
| minimind-3-moe | 198M-A64M | 6400 | 32768 | 1e6 | 8 | 768 | 4 | 8 | 4 experts / top-1 |
| minimind2-small | 26M | 6400 | 32768 | 1e6 | 8 | 512 | 2 | 8 | 과거 버전 |
| minimind2-moe | 145M | 6400 | 32768 | 1e6 | 8 | 640 | 2 | 8 | 과거 버전 |
| minimind2 | 104M | 6400 | 32768 | 1e6 | 16 | 768 | 2 | 8 | 과거 버전 |


## 모델 설정

LLM의 파라미터 설정에 관해서는 [MobileLLM](https://arxiv.org/pdf/2402.14905)이 소형 모델을 대상으로 매우 대표적인 체계적 연구를 수행했습니다. MiniMind 같은 1억(100M)급 모델에서 `d_model`과 `n_layers`의 선택은 단순한 파라미터 배분 문제가 아니라 학습 안정성과 최종 성능에도 직접 영향을 줍니다.

현재 `minimind-3` 메인라인은 `dim=768, n_layers=8`을 선택했는데, 이는 본질적으로 공학적 절충입니다. 더 얕은 네트워크는 학습이 빠르고, `dim`도 모드 붕괴를 일으킬 만큼 작지 않아 학습 효율, 안정성, 최종 성능 사이에서 비교적 균형을 이룹니다.

<details>
<summary>자세한 설명 보기</summary>

Scaling Law는 소형 모델에서 대형 모델과 다른 현상을 보이는 경우가 많습니다. Transformer 파라미터 규모의 변화를 결정하는 핵심 파라미터는 보통 `d_model`과 `n_layers`입니다:

* `d_model`↑ + `n_layers`↓ -> 땅딸보
* `d_model`↓ + `n_layers`↑ -> 키다리

고전적인 Scaling Law는 학습 데이터양, 파라미터 수, 학습 스텝 수의 결정적 역할을 더 강조하고 아키텍처 차이 자체의 영향은 대개 작게 봅니다. 그러나 소형 모델 구간에서는 이 결론이 항상 완전히 성립하지는 않습니다.
MobileLLM의 핵심 관찰 하나는, 파라미터 수가 고정되어 있을 때 깊이가 너비보다 더 중요한 경우가 많다는 것입니다. 즉, "넓고 얕은" 구조보다 "깊고 좁은" 모델이 추상적인 개념을 더 쉽게 학습합니다.
예를 들어 모델 파라미터 수를 `125M`이나 `350M`으로 고정하면, `30~42`층의 길쭉한 구조가 `12`층 안팎의 땅딸막한 구조보다 대체로 우수하며, 상식 추론, 질의응답, 독해 등 여러 벤치마크에서 비슷한 경향을 보입니다.

이는 MiniMind 학습 과정에서 `d_model`과 `n_layers`를 두고 파라미터 배분 실험을 하며 관찰한 현상과 일치합니다. 다만 "깊고 좁은"의 "좁은"에도 하한이 있습니다. `d_model < 512`이면 단어 임베딩 차원이 너무 좁아 생기는 열세가 뚜렷이 커지고, layers를 추가로 늘려도 고정된 `q_head`에서 `d_head`가 작아지는 문제를 완전히 메우기에는 부족한 경우가 많습니다.
반대로 `d_model > 1536`이면 단순히 너비를 계속 늘리는 것보다 층수를 늘리는 편이 더 이득인 경우가 많고, 파라미터 대비 성능 이득도 더 얻기 쉽습니다.

참고로 GPT-3의 파라미터 설정은 다음과 같습니다:
![gpt3_config.png](./images/gpt3_config.png)

</details>

---

# 📌 실험

## Ⅰ 학습 비용

- **시간 단위**: 시간(h)
- **비용 단위**: 위안(¥); `7¥ ≈ 1달러`
- **3090 GPU 대여 단가**: 약 `1.3¥/h`(실제 가격은 직접 확인하세요)
- **설명**: 아래 결과는 `3090` 한 장에서의 `minimind` 모델에 대한 경험적 추정치로, 학습 문턱을 빠르게 가늠하기 위한 것입니다

| Model Name | params | pretrain_t2t_mini | sft_t2t_mini | toolcall | RLAIF |
|------------|--------|-------------------|--------------|----------|-------|
| minimind-3 | 64M | ≈1.21h<br/>≈1.57¥ | ≈1.10h<br/>≈1.43¥ | ≈0.9h<br/>≈1.17¥ | ≈1.1h<br/>≈1.43¥ |
| minimind-3-moe | 198M-A64M | ≈1.69h<br/>≈2.20¥ | ≈1.54h<br/>≈2.00¥ | ≈1.26h<br/>≈1.64¥ | ≈1.54h<br/>≈2.00¥ |

---

<details>
<summary>학습 비용 요약 & 예측</summary>

> `minimind-3`
>> `pretrain_t2t_mini` + `sft_t2t_mini`
<br/>`3090` 한 장, `1 epoch` 기준 약 `2.31`시간, 비용 약 `3.0`위안 예상
<br/>0부터 `minimind-3 Zero` 대화 모델을 학습할 수 있습니다.

> `minimind-3-moe`
>> `pretrain_t2t_mini` + `sft_t2t_mini`
<br/>`3090` 한 장, `1 epoch` 기준 약 `3.23`시간, 비용 약 `4.2`위안 예상
<br/>`minimind-3-moe`의 기초 대화 버전을 빠르게 얻을 수 있습니다.

> 위 수치는 모두 추정치이며, 학습 문턱을 빠르게 가늠하기 위한 용도입니다.

</details>

`NVIDIA 3090` 한 장 기준으로 `minimind zero`를 0부터 학습하는 데 여전히 약 `2`시간 수준이면 충분하며, 개인 개발자도 낮은 문턱으로 빠르게 시작할 수 있습니다.

`8x H100` 같은 더 높은 사양의 다중 GPU 환경을 사용하면 전체 학습 시간을 분 단위까지 더 줄일 수 있습니다. 가능한 한 낮은 문턱으로 재현 가능하고, 쉽게 시작할 수 있으며, 지속적으로 개선할 수 있는 LLM 학습 경험을 실현하는 것, 이것이 MiniMind 시리즈가 줄곧 지켜 가고자 하는 방향입니다. 저비용 빠른 재현은 과장 광고가 아닙니다. 아래에 초기 Zero 스타일의 대화 예시를 참고용으로 남겨 둡니다:

```text
👶: 자기소개를 해 주세요.
🤖️: 인공지능으로서 저는 실제 생활이 없고 자아의식도 없으므로 저 자신의 생활이 없습니다. 저는 사용자의 질문에 답하고, 정보를 제공하고, 대화를 나누는 등의 일을 돕도록 설계되었습니다. 저의 설계와 기능은 컴퓨터 과학, 머신러닝, 인공지능 기술과 알고리즘으로 구축되었으며, 저는 프로그래밍과 알고리즘을 통해 구현됩니다.

👶: 항저우의 특색 있는 먹거리를 추천해 주세요.
🤖️: 항저우에는 닭고기 꼬치, 장어 머리, 수이주위(매운 국물에 익힌 생선 요리), 더우푸나오(중국식 순두부) 등 맛있는 특색 음식이 많습니다. 이 음식들은 모두 매우 맛있고 독특한 풍미와 식감을 지니고 있어 꼭 한번 먹어 볼 만한 음식입니다.

👶: "대규모 언어 모델"이라는 개념을 설명해 주세요.
🤖️: 대규모 언어 모델은 인공지능 기술의 하나로, 대량의 텍스트 데이터를 사용해 모델을 학습시키고 끊임없는 반복 속에서 모델을 계속 최적화합니다. 그 목표는 입력된 데이터에 따라 특정 요구에 맞는 텍스트를 생성하는 것이며, 이 텍스트는 당신이 관심 있는 어떤 주제든 될 수 있습니다.

👶: Introduce the history of the United States, please.
🤖️: 말씀하신 "Introok's the believeations of theument."라는 이름은 중국 고대의 "groty of of the change."에서 유래했습니다.
```

이 버전은 기초적인 대화 능력을 갖추었지만 사실 지식과 일반화 성능은 아직 제한적입니다. Zero 학습 경로의 실현 가능성을 보여 주는 초기 참고 자료로 보는 편이 더 적절합니다.
Zero 모델 가중치는 `full_sft_zero_768.pth`로 저장되어 있습니다(아래 MiniMind 모델 파일 링크 참고). 관심이 있으면 내려받아 대화 성능을 체험해 보세요.


---

## Ⅱ 주요 학습(필수)

> 모든 학습 스크립트는 `cd ./trainer` 디렉터리에서 실행합니다

### 1' 사전학습 (Pretrain):

LLM이 가장 먼저 배워야 할 것은 가능한 한 많은 기초 지식과 언어 규칙을 파라미터 안으로 흡수하는 일입니다. 이 단계가 탄탄해야 모델이 이후 질문을 이해하고 표현을 구성하며 점차 그럴듯한 생성 능력을 갖출 수 있습니다. 사전학습이 하는 일은 본질적으로 모델이 우선 위키백과, 뉴스, 책, 대화 코퍼스 등 대량의 텍스트를 묵묵히 읽으면서 사실 지식, 언어 패턴, 문맥 사이의 통계적 관계를 배우게 하는 것입니다. 이 단계는 보통 "비지도" 방식입니다. 사람이 모델에게 무엇이 맞고 틀린지 하나하나 알려 줄 필요 없이, 모델이 방대한 텍스트에서 스스로 규칙을 정리하며 세계 지식과 언어 구조에 대한 내부 표현을 점차 구축하게 합니다.
더 쉽게 말하면, 이 단계에서 모델의 핵심 목표는 **수준 높은 단어 이어 말하기를 배우는 것**입니다. 예를 들어 "진시황"을 입력하면 "은 중국 역사상 최초의 황제이다"처럼 의미와 상식에 맞는 뒷내용을 이어서 생성할 수 있어야 합니다.

```bash
# 방법 1
torchrun --nproc_per_node 1 train_pretrain.py # 1은 단일 GPU 학습이며, 하드웨어 상황에 따라 직접 조정 가능 (>=2로 설정)
# 방법 2
python train_pretrain.py
```

> 학습된 모델 가중치 파일은 기본적으로 `save_interval step`마다 `pretrain_*.pth`로 저장됩니다(*는 모델의 구체적인 dimension이며, 저장할 때마다 새 파일이 이전 파일을 덮어씁니다)

![pretrain_loss](./images/pretrain_loss.jpg)
> `768dim` 설정의 사전학습 단계 loss 곡선

```bash
# 사전학습 결과를 간단히 테스트할 수 있습니다:
python eval_llm.py --weight pretrain

💬: 하늘은 왜 파란색인가요
🧠: 하늘이 파랗게 보이는 주된 이유는 태양광이 대기층에 들어온 뒤 파장이 짧은 파란빛이 공기 분자에 의해 더 쉽게 산란되어, 사람의 눈이 여러 방향에서 받아들이는 파란빛이 더 많기 때문입니다.

💬: 머신러닝이 무엇인지 설명해 줘
🧠: 머신러닝은 인공지능의 중요한 한 분야로, 데이터를 통해 모델을 학습시켜 시스템이 자동으로 규칙을 배우고 분류, 예측, 추천, 자연어 처리 등의 작업에서 지속적으로 성능을 개선할 수 있게 합니다.
```

### 2' 지도 미세조정 (Supervised Fine-Tuning):

SFT는 모델을 단순히 "대화를 더 잘하게" 다듬는 것만이 아니라, 모델에 새로운 지식, 행동 패턴, 답변 스타일을 계속 주입할 수도 있습니다. 특히 MiniMind의 현재 메인라인처럼 `14GB`에 달하는 SFT 데이터는 그 자체로 이미 단순한 형식 정렬을 넘어, `mid training` 성격을 띤 지속적인 강화 과정에 더 가깝습니다.
사전학습을 모델이 폭넓게 책을 읽으며 기초 언어 능력을 쌓는 과정으로 이해한다면, SFT는 고품질이면서 목표가 더 뚜렷한 데이터로 심화 가공을 이어 가는 과정에 가깝습니다. 한편으로는 모델을 멀티턴 대화, 질의응답, 도구 호출, 사고 태그 등의 상호작용 형식에 적응시키고, 다른 한편으로는 특정 지식 분포, 작업 패턴, 어시스턴트 스타일을 파라미터 속에 계속 압축해 넣습니다.
MiniMind의 경우 SFT 단계에서 모델은 현재 저장소가 사용하는 멀티턴 대화 템플릿에 적응합니다. 모델은 `user / assistant / system / tool` 등의 역할 구조를 점차 이해하고, 동시에 지시 수행, 안정적인 응답, 작업 완수 능력을 더욱 강화합니다.
현재 학습에서는 지시와 답변의 길이를 잘라 제한하는데, 이는 주로 VRAM 사용량과 학습 효율을 함께 고려한 것입니다. 이후 더 긴 문맥이 필요하다면 소량의 긴 샘플을 추가로 준비해 증분 미세조정을 하면 됩니다. 추론 시 YaRN 외삽을 켜면 추가 학습 없이 문맥 길이를 2048 이상으로 확장할 수 있습니다.

```bash
# 방법 1
torchrun --nproc_per_node 1 train_full_sft.py
# 방법 2
python train_full_sft.py
```

> 학습된 모델 가중치 파일은 기본적으로 `save_interval step`마다 `full_sft_*.pth`로 저장됩니다(*는 모델의 구체적인 dimension이며, 저장할 때마다 새 파일이 이전 파일을 덮어씁니다)

![sft_loss](./images/sft_loss.jpg)
> `768dim` 설정의 SFT 단계 loss 곡선

```bash
# SFT 결과를 간단히 테스트할 수 있습니다:
python eval_llm.py --weight full_sft

💬: 머신러닝이 무엇인지 설명해 줘
🧠: 머신러닝은 인공지능의 핵심 기술 중 하나로, 알고리즘을 통해 컴퓨터가 데이터에서 규칙을 배우고 예측이나 의사결정 성능을 지속적으로 개선하게 합니다. 흔한 응용으로는 추천 시스템, 이미지 인식, 음성 인식, 자연어 처리가 있습니다.

💬: 중국의 맛있는 음식을 추천해 줘
🧠: 예를 들어 베이징 카오야, 란저우 라몐, 쓰촨 훠궈, 광둥 자오차(딤섬), 샤오룽바오, 마파두부 등이 있습니다. 이 음식들은 각기 다른 지역의 풍미를 대표하며, 중국 음식 문화를 알아 가는 입문용으로도 아주 좋습니다.
```

## Ⅲ 기타 학습(선택)

> 모든 학습 스크립트는 `cd ./trainer` 디렉터리에서 실행합니다

### 3' 지식 증류 (Knowledge Distillation, KD)

지식 증류는 크게 블랙박스와 화이트박스 두 가지로 나눌 수 있습니다. MiniMind의 현재 메인라인은 두 접근을 모두 다루되 중점이 다릅니다.
* 블랙박스 증류: 더 흔하고, 현재 메인라인의 실제 방식에도 더 가깝습니다. 엄밀히 말하면 본질적으로는 여전히 교사의 출력 결과에 대한 지도 미세조정, 즉 하드 라벨 기반의 추가 학습입니다. 다만 LLM이 유행하면서 "강력한 모델의 출력으로 FT를 하는" 방식도 점차 넓은 의미의 증류에 포함되었고, 그래서 보통 블랙박스 증류라고 부릅니다. 여기서 주로 배우는 것은 답변, 스타일, 행동 패턴입니다. 학생 모델은 "선생님이 무엇을 말했는지"만 볼 수 있고, 선생님이 내부적으로 어떻게 그런 판단을 내렸는지는 볼 수 없습니다. `DeepSeek R1`, `Qwen3`의 고품질 답변과 `tool call`, `reasoning`, 사고 사슬 등의 데이터는 모두 블랙박스 증류 신호로 볼 수 있으며, MiniMind의 현재 메인라인 `full_sft` 데이터에는 사실 이런 접근이 이미 상당 부분 섞여 있습니다.
* 화이트박스 증류: 한 걸음 더 나아가, 교사가 내놓은 최종 출력뿐 아니라 token 분포 수준에서의 교사의 선호까지 학습합니다. 블랙박스 증류와 비교해 교사 모델 출력층의 더 세밀한 분포 정보를 추가로 활용하므로, 학생 모델은 "표준 정답"뿐 아니라 후보 token들 사이에서 교사가 보이는 상대적 성향까지 배웁니다. `train_distillation.py`의 현재 구현은 이미 SFT를 마친 가중치를 바탕으로 교사 모델이 제공하는 분포 신호를 이용해 학생 모델을 계속 학습시키는 것이므로, MiniMind의 증류 과정을 이해하기 위한 참고 구현으로 더 적합합니다.

블랙박스 증류는 본질적으로 teacher가 생성한 답변에 대한 지도 미세조정과 같습니다:
```math
\mathcal{L}_{blackbox} = \mathrm{CE}(y_{teacher}, p_{student})
```

화이트박스 증류는 보통 지도 손실에 더해 교사 분포를 추가로 맞춥니다:
```math
\mathcal{L}_{whitebox} = \alpha \mathcal{L}_{CE} + (1-\alpha) T^2 \mathrm{KL}(p_t^T \parallel p_s^T)
```

저장소에서 제공하는 `train_distillation.py`는 화이트박스 증류 과정을 이해하기 위한 참고 구현으로 더 적합합니다. 교사/학생 두 모델의 로드, `CE + KL` 혼합 손실, temperature 스케일링, MoE와 dense를 조합한 증류, 그리고 체크포인트 이어서 학습과 분산 학습 등의 핵심 세부 사항을 온전히 보여 줍니다.

```bash
# 방법 1
torchrun --nproc_per_node 1 train_distillation.py
# 방법 2
python train_distillation.py
```

### 4' LoRA (Low-Rank Adaptation)

LoRA는 널리 쓰이는 파라미터 효율적 미세조정(Parameter-Efficient Fine-Tuning, PEFT) 방법입니다. 전체 파라미터 미세조정과 달리 새로 추가한 소량의 파라미터만 업데이트하고 원래 모델의 본체 가중치는 그대로 유지하므로, 학습 비용이 더 낮고 수직 도메인 적응에도 더 적합합니다.
핵심 아이디어는 원래 가중치 행렬 옆에 저랭크 증분 분기를 도입하고 이 저랭크 파라미터만 학습하여, 비교적 적은 비용으로 능력을 이전하는 것입니다. 관련 구현은 `model_lora.py`와 `train_lora.py`에서 볼 수 있으며, 전체 과정이 서드파티 래핑에 의존하지 않는 순수 직접 구현입니다.

```bash
# train_lora.py는 CPU에서도 보통 비교적 가볍게 완료할 수 있습니다
# 방법 1
cd trainer && torchrun --nproc_per_node 1 train_lora.py
# 방법 2
cd trainer && python train_lora.py
```

> 학습된 모델 가중치 파일은 기본적으로 `save_interval step`마다 `lora_xxx_*.pth`로 저장됩니다(*는 모델의 구체적인 dimension이며, 저장할 때마다 새 파일이 이전 파일을 덮어씁니다)


LoRA는 모델의 범용 능력을 최대한 유지하면서 조직 내부의 비공개 지식이나 특정 전문 분야에 모델을 빠르게 적응시키는 데 적합합니다. 예를 들어 베이스 모델의 의학 지식이 부족하다면 의료 분야에 맞춰 학습한 LoRA 가중치를 추가해 비교적 적은 비용으로 해당 분야의 성능을 높일 수 있습니다.
보통은 동일한 멀티턴 대화 형식의 데이터를 준비해 `lora_xxx.jsonl`에 넣고, 저장소 루트 디렉터리에서 `cd trainer && python train_lora.py`를 실행하면 새로운 `LoRA` 모델 가중치를 얻을 수 있습니다.

예 1: 특정 분야에 특화된 데이터

```jsonl
 {"conversations": [{"role": "user", "content": "경추 질환이 있는 사람은 베개 높이가 어느 정도가 가장 좋은가요?"}, {"role": "assistant", "content": "경추 질환 환자의 베개 높이는 ...에 따라 선택해야 합니다"}]}
 {"conversations": [{"role": "user", "content": "xxx가 궁금합니다"}, {"role": "assistant", "content": "xxx..."}]}
```

예 2: 자기 인식 데이터

```jsonl
 {"conversations": [{"role": "user", "content": "이름이 뭐야?"}, {"role": "assistant", "content": "안녕하세요, 저는 Jingyao Gong이 개발한 인공지능 어시스턴트 MiniMind입니다. 번역, 콘텐츠 추천 등 다양한 문제 해결을 도와드릴 수 있습니다."}]}
 {"conversations": [{"role": "user", "content": "넌 누구야"}, {"role": "assistant", "content": "안녕하세요, 저는 Jingyao Gong이 만든 MiniMind입니다. 저의 주요 역할은 정확한 답변과 도움을 제공하는 것입니다."}]}
```

이제 [베이스 모델 + LoRA 가중치]를 조합해 사용하면, 베이스 모델의 범용 능력을 유지하면서 특정 도메인의 성능을 강화할 수 있습니다. 학습이 끝난 뒤에는 `eval_llm.py`로 간단히 테스트할 수도 있습니다.

```bash
# 주의: weight 인자는 베이스 모델 유형을 지정하며, train_lora 학습 시 사용한 베이스 모델과 일치해야 합니다
python eval_llm.py  --weight full_sft --lora_weight lora_medical

👶: 요즘 자주 어지러운데, 원인이 뭘까요?
🤖️: 어지러움에는 여러 원인이 있을 수 있으며, 다음을 포함하되 이에 한정되지 않습니다: 심장 질환, 눈 손상, 알레르기 반응, 피부 문제, 알레르기 반응, 스트레스, 불안, 피로, 약물 부작용, 성기능 장애 또는 기타...

python eval_llm.py  --weight full_sft --lora_weight lora_identity

👶: 너는 openai와 무슨 관계야?
🤖️: 저는 Jingyao Gong이 개발한 인공지능 어시스턴트 MiniMind입니다. 자연어 처리와 알고리즘 학습을 통해 사용자와 상호작용합니다.
```

PS: 데이터가 더 충분하다면 `full_sft` 전체 파라미터 미세조정을 직접 해도 됩니다. 다만 이 경우 범용 데이터와 도메인 데이터를 더 신중하게 섞어야 하며, 그렇지 않으면 도메인 샘플에 과적합되어 모델 본래의 범용성을 잃기 쉽습니다.


> `LoRA` 가중치는 베이스 모델에 병합하여 새로운 전체 모델 가중치로 내보낼 수 있으며, `scripts/convert_model.py`의 `convert_merge_base_lora`를 사용하면 됩니다:

```bash
cd scripts && python convert_model.py
```

### **5' 도구 호출 & 적응형 사고**

`2026-03`부터 저장소에서 독립 스크립트 `train_reason.py`를 제거했습니다.  
현재 버전은 `reason_*.pth` 가중치를 따로 유지하지 않고, `chat_template`, `<think>` 태그, `open_thinking` 스위치, 그리고 이후의 SFT / RLAIF 과정을 통해 "사고 과정을 명시적으로 출력할지 여부"를 통합적으로 모델링합니다.

#### 5.1 Tool Calling

현재 `toolcall` 능력은 이미 `sft_t2t` / `sft_t2t_mini` 메인라인 데이터에 통합되어 있어, 보통은 Tool Calling을 별도로 한 차례 더 학습할 필요가 없습니다. 기본 `full_sft` 가중치가 이미 기초적인 Tool Call 능력을 갖추고 있습니다. 이 부분의 학습 데이터는 주로 `qwen3-4b`로 샘플링한 약 `10만` 건으로 구성되고, 도구 목록도 주로 약 `10`개의 모의 커스텀 도구(예: 시간 조회, 수학 계산, 날씨 조회 등)를 다루므로, 아직 뚜렷한 일반화 능력이 있다고 말하기는 어렵습니다. Tool Calling 샘플은 모두 OpenAI 스타일의 멀티턴 메시지 형식을 따릅니다:

```jsonl
{
  "conversations": [
    {"role": "system", "content": "# Tools ...", "tools": "[...]"},
    {"role": "user", "content": "256 곱하기 37이 얼마인지 계산해 줘"},
    {"role": "assistant", "content": "", "tool_calls": "[{\"name\":\"calculate_math\",\"arguments\":{\"expression\":\"256 * 37\"}}]"},
    {"role": "tool", "content": "{\"result\":\"9472\"}"},
    {"role": "assistant", "content": "256 곱하기 37은 9472입니다."}
  ]
}
```

여기서 `tools`는 `system` 메시지에, `tool_calls`는 `assistant` 메시지에 붙습니다. 학습 시 `chat_template`이 이를 `<tool_call>...</tool_call>`과 `<tool_response>...</tool_response>` 조각으로 자동 전개하므로, 이제 네이티브 tool call 형식을 직접 학습할 수 있습니다.

Tool Calling의 chat template은 다음과 같은 형태로 파싱하도록 통일되어 있습니다:

```text
<tool_call>{"name": "...", "arguments": {...}}</tool_call>
<tool_response>{...tool result...}</tool_response>
```

`eval_toolcall.py`로 바로 간단히 테스트할 수도 있습니다:

```bash
python eval_toolcall.py --weight full_sft

💬: 지금 몇 시야?
🧠: <tool_call>{"name": "get_current_time", "arguments": {"timezone": "Asia/Shanghai"}}</tool_call>
📞 [Tool Calling]: get_current_time
✅ [Tool Called]: {"datetime": "2026-03-15 17:18:22", "timezone": "Asia/Shanghai"}
🧠: 지금은 2026년 3월 15일 17시 18분 22초입니다.
```

#### 5.2 Adaptive Thinking

`minimind`는 명시적 사고 능력을 템플릿 계층으로 통합했으며, 이는 현재 많은 주류 대규모 모델의 템플릿 설계와도 일치합니다:

- `open_thinking=0`: 기본적으로 빈 `<think>\n\n</think>`를 주입하여 모델이 바로 답변하는 쪽으로 기울게 합니다.
- `open_thinking=1`: 템플릿이 `<think>` 시작 태그를 미리 주입하고, 모델이 이어서 명시적 사고 과정과 최종 답변을 출력합니다.
- CLI, OpenAI-API, WebUI 세 진입점 모두 이 스위치를 지원합니다.

더 정확히 말하면, 이제는 "사고 모델을 따로 학습"하지 않고 "명시적으로 사고할지 여부"를 `chat_template`으로 내려보냈습니다. 템플릿 계층이 `<think></think>` 구조를 미리 마련해 두고, 같은 모델이 추론 시 `open_thinking`으로 동적으로 전환합니다. 학습 시에는 빈 `think`, 명시적 `reasoning_content`, `thinking_ratio` 샘플링을 섞어서 모델이 "생각해야 할 때는 생각하고, 바로 답해야 할 때는 바로 답하는" 혼합 패턴을 점차 접하게 합니다.

```bash
# 답변 테스트
python eval_llm.py --load_from ./minimind-3 --open_thinking 1
```

OpenAI-API-SDK 사용법:

```python
response = client.chat.completions.create(
    model="minimind",
    messages=[{"role": "user", "content": "你是谁？"}], # "넌 누구야?" (모델이 주로 중국어로 학습되어 원문 유지)
    # ...
    extra_body={"chat_template_kwargs": {"open_thinking": True}} # 사고 스위치
)
```

참고: 현재 Tool Call과 명시적 사고를 동시에 켜면 모델이 사고 과정을 안정적으로 출력하지 못하는 경우가 많습니다. 현 단계의 학습 데이터에는 "reasoning과 tool call이 동시에 존재하는" 결합 증류 샘플이 부족하여, 모델이 두 능력을 함께 발휘하는 법을 아직 충분히 배우지 못했기 때문입니다.

## Ⅳ 강화학습(선택)

LLM의 사후 학습(post-training) 실무에서 흔히 쓰이는 강화학습 경로는 크게 두 가지입니다:

1. **인간 피드백 기반 강화학습 (Reinforcement Learning from Human Feedback, RLHF)**

- 모델 출력에 대한 **인간**의 선호 평가를 통해 모델을 학습시켜, 인간의 가치관과 선호에 더 부합하는 내용을 생성하게 합니다.

2. **AI 피드백 기반 강화학습 (Reinforcement Learning from AI Feedback, RLAIF)**

- **AI 모델** 또는 자동으로 검증 가능한 다른 메커니즘을 사용해 피드백을 제공하며, 인간의 라벨링에 직접 의존하지 않습니다.
- 여기서 "AI feedback"은 넓은 의미로 규칙 보상, Ground Truth 검증, 코드 인터프리터, 환경 피드백 등의 자동화된 신호까지 확장할 수 있습니다.

| 유형    | 심판 | 장점        | 단점         |
|-------|----|-----------|------------|
| RLHF  | 인간 | 실제 인간의 선호에 더 가까움 | 비용이 높고 효율이 낮음    |
| RLAIF | 모델 | 자동화 가능, 확장성이 뛰어남 | 인간의 실제 선호에서 벗어날 수 있음 |

둘 다 본질적으로는 어떤 형태의 "**피드백**"을 이용해 모델의 행동을 최적화하는 강화학습 패러다임에 속합니다.

실제로는 피드백의 출처 외에도 여러 차이가 있습니다. 보상을 검증할 수 있는지, 보상이 연속적인지, 환경과의 상호작용에 의존하는지, 한 라운드가 끝난 뒤에야 보상을 계산하는지에 따라 학습 방식과 구현이 달라집니다.


### 👀 PO 알고리즘을 보는 통일된 관점

구체적인 알고리즘 구현을 소개하기에 앞서, 제가 개인적으로 이해한 극도로 간결한 관점에서 모든 Policy Optimization (PO) 알고리즘의 공통점을 설명하겠습니다.

결국 여기서 논의하는 PO 알고리즘은 모두 하나의 기댓값을 최적화하는 것일 뿐입니다:

$$\mathcal{J}_{PO} = \mathbb{E}_{q \sim P(Q),\, o \sim \pi_\theta(\cdot \mid q)} \left[ \underbrace{\Phi(r_t, A_t)}_{\text{정책 목표}} - \underbrace{h(\text{KL}_t)}_{\text{규제항}} \right]$$

학습할 때는 **목적 함수의 음수를 최소화**하기만 하면 됩니다. 즉:

$$\mathcal{L}_{PO} = -\mathcal{J}_{PO}$$

이 프레임워크에는 세 가지 핵심 구성 요소만 있습니다:
* **정책 항** $\Phi(r_t, A_t)$: 확률비 $r_t$ 와 어드밴티지 $A_t$ 를 어떻게 결합해 정책을 업데이트할 것인가
* **어드밴티지 항** $A_t$: 어드밴티지를 어떻게 계산할 것인가. 이것이 매우 중요합니다! 대형 모델은 정적분을 맞혀도 놀랍지 않지만, 소형 모델은 덧셈·뺄셈만 맞혀도 어드밴티지가 대개 양수입니다
* **규제항(regularization term)** $h(\text{KL}_t)$: 정책이 지나치게 벗어나지 않으면서도 자유롭게 학습할 수 있도록 변화 폭 $\text{KL}_t$ 를 어떻게 제한할 것인가

<details>
<summary>(펼치기) 기호 설명</summary>

| 기호 | 의미 | 설명 | 치역 |
|------|------|------|------|
| $q$ | 질문/프롬프트 | 데이터셋 $P(Q)$ 에서 샘플링 | - |
| $o$ | 모델 출력 시퀀스 | 정책 $\pi$ 가 생성 | - |
| $r_t$ | 확률비 | $r_t = \frac{\pi_\theta(o_t \mid q, o_{<t})}{\pi_{\mathrm{old}}(o_t \mid q, o_{<t})}$ | $(0, +\infty)$ |
| $A_t$ | 어드밴티지 함수 | 어떤 행동이 베이스라인보다 얼마나 좋은지 측정 | $(-\infty, +\infty)$ |
| $\text{KL}_t$ | KL 발산 | 정책이 참조 모델에서 너무 멀리 벗어나는 것을 방지 | $[0, +\infty)$ |

</details>

서로 다른 **xxPO 알고리즘**은 본질적으로 이 세 구성 요소를 서로 다르게 설계한 사례일 뿐입니다!

---

### **6' 인간 피드백 기반 강화학습 (Reinforcement Learning from Human Feedback, RLHF)**

앞선 학습 단계에서 모델은 이미 기본적인 대화 능력을 갖추었지만, 이 능력은 전적으로 단어 이어 말하기에 기반한 것이며 좋은 예와 나쁜 예를 통한 자극이 부족합니다.
이 시점의 모델은 어떤 답변이 좋고 어떤 답변이 나쁜지 아직 모릅니다. 우리는 모델이 인간의 선호에 더 부합하고, 인간이 만족하지 못할 답변을 낼 확률을 낮추기를 바랍니다.
이 과정은 모델을 새로운 연수에 참가시켜, 우수 직원의 행동을 모범 사례로, 소극적인 직원의 행동을 반면교사로 삼아 더 잘 응답하는 법을 배우게 하는 것과 같습니다.

#### 6.1 Direct Preference Optimization
직접 선호 최적화(DPO) 알고리즘의 손실은 다음과 같습니다:

$$\mathcal{L}_{DPO} = -\mathbb{E}\left[\log \sigma\left(\beta \left[\log \frac{\pi_\theta(y_w|x)}{\pi_{ref}(y_w|x)} - \log \frac{\pi_\theta(y_l|x)}{\pi_{ref}(y_l|x)}\right]\right)\right]$$

여기서:
- **정책 항**: $f(r_t) = \log r_w - \log r_l$ (chosen과 rejected의 확률비 비교)
- **어드밴티지 항**: $g(A_t)$ = 명시적 어드밴티지 항 없음(선호 비교를 통해 암묵적으로 반영)
- **규제항**: $h(\text{KL}_t)$ = $\beta$ 에 암묵적으로 포함 (참조 모델에서 벗어나는 정도를 제어)

특히,
- DPO는 KL 제약이 있는 PPO의 목적 함수로부터 선호 쌍에 대한 해석적 학습 목표를 유도하여, "chosen이 rejected보다 낫다"는 로그 오즈를 직접 최대화합니다. Reward/Value 모델을 함께 학습할 필요가 없습니다. DPO는 `actor`와 `ref` 두 모델만 실행하면 되므로 VRAM 사용량이 적고, 수렴이 안정적이며, 구현이 간단합니다.
- 학습 패러다임: off‑policy. 정적인 선호 데이터셋을 사용하며 여러 epoch를 반복할 수 있습니다. Ref 모델은 고정됩니다(출력을 미리 캐시).
- DPO의 한계는 온라인 탐색을 하지 않는다는 점입니다. "선호/안전"에 관한 인간 가치 정렬에 주로 쓰이며, "문제를 맞힐 수 있는가"라는 지적 능력의 향상은 제한적입니다(물론 이는 데이터셋에도 달려 있으며, 긍정·부정 샘플을 대규모로 수집해 사람이 평가하기는 매우 어렵습니다).

```bash
# 방법 1
torchrun --nproc_per_node 1 train_dpo.py
# 방법 2
python train_dpo.py
```

> 학습된 모델 가중치 파일은 기본적으로 `save_interval step`마다 `dpo_*.pth`로 저장됩니다(*는 모델의 구체적인 dimension이며, 저장할 때마다 새 파일이 이전 파일을 덮어씁니다)

### 7' AI 피드백 기반 강화학습 (Reinforcement Learning from AI Feedback, RLAIF)

지면을 조금 들여 설명하자면, 엄밀히 말해 완전히 정확한 명칭은 아니지만 저는 그래도 이 절을 `RLAIF`라고 부르고 싶습니다. RLVR처럼 검증 가능한 보상에 의존하는 노선은 그 자체로 비교적 독립적인 맥락이 있어, 좁은 의미의 AI feedback에 단순히 묶어 넣기 어렵습니다.
하지만 "AI"를 조금 넓게 이해한다면 이 이름이 전혀 말이 안 되는 것도 아니라고 생각합니다. 보상은 보상 모델이나 judge model 같은 명시적인 지능체에서 올 수도 있고, 규칙 함수, Ground Truth 검증, 도구 호출 결과, 환경이 돌려주는 상태처럼 자동으로 얻을 수 있는 신호에서 올 수도 있습니다. 규칙이 충분히 복잡하고 기호 체계가 충분히 풍부하다면, 그것들과 "지능적 피드백" 사이의 경계는 원래 그렇게 분명하지 않을지도 모릅니다.
그래서 이 장에서 정말 논의하고 싶은 것은, LLM이 SFT 이후에 **사람이 만들지 않고 자동으로 얻을 수 있는 다양한 피드백 신호**를 활용해 강화학습 최적화를 이어 가는 방법입니다. 예를 들어 수학 문제의 답이 맞는지, 도구를 호출해 실행한 코드가 테스트 케이스를 통과하는지, 추론 과정이 형식에 맞는지 등은 모두 자동으로 판단할 수 있습니다.
한 번의 응답으로 결과를 검증할 수 있는 작업에서는 대개 즉시 점수를 매깁니다. 반면 Agentic RL에서는 여러 단계의 상호작용을 마친 뒤에 보상을 계산하는 경우가 많으며, 환경 자체에서 직접 보상을 받기도 합니다.
이들의 공통점은 대체로 **On-Policy**이고 **확장성이 뛰어나다**는 것입니다. 값비싼 인간 라벨링 없이 방대한 학습 샘플을 생성할 수 있어, 모델이 온라인에서 수많은 시행착오를 거치며 빠르게 진화하게 합니다.

MiniMind는 **2+N**가지의 기본 + 최신 RLAIF 방법 구현에 착수했습니다:
* **PPO**, **GRPO**: 대규모로 검증된 고전적 RL 알고리즘
* N가지 최신 RL 알고리즘(Exp 성격으로 비정기 업데이트)

**1️⃣ 데이터셋 준비 (필수)**

현재 메인라인은 `rlaif.jsonl`을 RLAIF 학습 데이터로 사용합니다. 크기는 약 `20MB`로 초기의 `rlaif-mini.jsonl`보다 더 완전하며, PPO / GRPO / CISPO의 학습 효과를 직접 검증하기에 더 적합합니다.

데이터 형식은 SFT와 같지만, 학습 과정에서 내용을 전적으로 $\Pi$ 정책 모델이 실시간으로 샘플링해 생성하므로 assistant 필드에는 실제 내용이 필요 없습니다. 따라서 다음과 같은 형태입니다:

```json
{
    "conversations": [
        {"role": "user", "content": "광합성이 무엇인지 설명해 주세요."},
        {"role": "assistant", "content": "없음"}
    ]
}
```

RLAIF 학습 과정에서 모델은 user의 질문을 바탕으로 1개 이상의 후보 답변을 생성하고, 이어서 보상 함수/모델이 답변에 점수를 매깁니다.
점수가 높은 답변은 장려되고($\Pi$ 정책 확률 증가), 점수가 낮은 답변은 억제됩니다($\Pi$ 정책 확률 감소). 이 "채점->조정"의 순환이 바로 강화학습의 핵심입니다.

**2️⃣ 보상 메커니즘 준비 (필수)**

RLAIF 학습에는 계산 가능한 어떤 보상 신호가 필요합니다. 보상 모델에서 올 수도 있고, 규칙 함수, Ground Truth 검증, 환경 피드백에서 올 수도 있습니다. MiniMind가 현재 기본으로 시연하는 것은 Reward Model 경로입니다.

여기서는 작으면서도 품질이 높은 `InternLM2-1.8B-Reward` ([ModelScope](https://modelscope.cn/models/Shanghai_AI_Laboratory/internlm2-1_8b-reward) | [HuggingFace](https://huggingface.co/internlm/internlm2-1_8b-reward))를 기본 보상 모델로 선택했습니다.

보상 모델을 내려받은 뒤에는 minimind 프로젝트와 **같은 수준의 디렉터리**에 두어야 하며, 권장 구조는 다음과 같습니다:

```
root/
├── minimind/                    # MiniMind 프로젝트
│   ├── model/
│   └── ...
└── internlm2-1_8b-reward/       # 보상 모델
    ├── config.json
    ├── model.safetensors
    └── ...
```

<details>
<summary><b>보상 메커니즘의 선택과 MiniMind의 한계 설명(클릭하여 펼치기)</b></summary>

**1. 보상 메커니즘의 다양성**

RLAIF에서 "보상 신호"의 출처는 매우 유연할 수 있습니다:

- **Model-based 보상**: 전용 Reward Model(예: InternLM2-Reward)을 쓸 수도 있고, 범용 LLM + 프롬프트로 채점할 수도 있습니다(예: Qwen3-as-a-Judge). 보상 모델의 규모와 아키텍처는 모두 자유롭게 선택할 수 있습니다.

- **Rule-based 보상**: 규칙 함수를 바탕으로 보상 신호를 구성할 수 있습니다. 예를 들어:
  - 수학 문제 답의 정확성 검증(Ground Truth 비교)
  - SQL 실행 성공률과 결과의 정확성
  - 코드 인터프리터 실행 결과(pass@k)
  - 도구 호출 반환 상태(API 성공/실패)
  - 형식 적합성 검사(JSON/XML 파싱)
  - 추론 사슬의 완전성 평가(CoT 단계 수)

- **Environment-based 보상**: Agent 시나리오에서는 환경 피드백 자체가 자연스러운 보상입니다(예: 게임 점수, Research 완성도, 작업 완료도).

"답변의 질"을 정량화할 수 있는 메커니즘이라면 무엇이든 RL의 보상 출처가 될 수 있습니다. DeepSeek R1이 대표적인 사례로, 규칙 함수로 수학 답의 정확성을 검증해 보상으로 사용하며 별도의 Reward Model이 필요 없습니다.

**2. MiniMind의 한계: 보상 희소성 문제**

RLAIF 학습은 추론 모델과 비추론 모델 모두를 대상으로 할 수 있으며, 차이는 형식뿐입니다.

그러나 MiniMind처럼 파라미터가 0.1B 규모이고 능력이 약한 모델은 범용 작업(예: R1 스타일의 수학 데이터셋)에서 심각한 보상 희소성(Reward Sparsity) 문제를 겪습니다:

- **현상**: 모델이 생성한 후보 답변이 거의 전부 틀려서 모든 보상 점수가 $r(x,y) \approx 0$ 이 됩니다
- **결과**: 어드밴티지 함수 $A(x,y) = r(x,y) - b(x) \approx 0$ 이 되어 정책 그래디언트 신호가 사라지고, 파라미터 $\theta$ 를 효과적으로 업데이트할 수 없습니다

초등학생에게 대학 입시 수학 문제를 풀게 하는 것과 같습니다. 몇 번을 시도해도 0점이라면 점수 차이를 통해 전략을 개선하는 법을 배울 수 없습니다. 이는 보상이 희소한 상황에서 RL 알고리즘이 갖는 근본적인 한계입니다.

이 문제를 완화하기 위해 MiniMind의 구현은 **model-based의 연속적 보상 신호**를 선택했습니다:

- Reward Model은 이진적인 0/1이 아니라 연속적인 점수(예: -2.5에서 +3.0)를 출력합니다
- 답변의 질이 모두 나쁘더라도 "더 나쁨"(-3.0)과 "그렇게까지 나쁘지는 않음"(-2.8)의 미세한 차이를 구분할 수 있습니다. 따라서 이런 **조밀하고 연속적인** 보상 신호는 어드밴티지 함수 $A(x,y)$ 에 0이 아닌 그래디언트를 제공하여 정책 네트워크가 점진적으로 최적화되게 합니다
- 여러 보상원을 섞을 수도 있습니다: $r_{\text{total}} = \alpha \cdot r_{\text{model}} + \beta \cdot r_{\text{rule}}$ (예를 들어 thinking 태그 형식 보상을 확인하면서 답변 자체의 품질에 대한 reward 점수도 함께 반영)
- MiniMind 실무에서는 rule-based 이진 보상 + 수준을 넘어서는 난도의 데이터(예: MATH500)를 직접 사용하는 것을 피합니다. 보상이 전부 0이 되기 쉽기 때문입니다.
- 학습을 모니터링할 때 보상 점수의 분산 $\text{Var}(r)$ 을 관찰하고, 계속 0에 가깝다면 데이터나 보상 메커니즘을 조정해야 합니다

**프로덕션급 대규모 모델의 Agentic RL 시나리오에서는**:

코드 생성, 도구 호출, 검색·계획·실행처럼 여러 단계의 상호작용이 필요한 실제 에이전트 시스템에서는 한 라운드가 모두 끝난 뒤 보상을 계산합니다.

- LLM은 도구 호출 명령(tool_call)을 token 단위로 생성하고, 파싱(tool_parse)과 도구 실행(tool_exec)을 거친 뒤, 결과를 다시 문맥에 이어 붙여 다음 단계로 나아가야 합니다. 완료될 때까지 이를 반복합니다.
- 하나의 완전한 작업 파이프라인은 여러 번의 호출 + 사고를 포함하며, 종료 조건이 충족될 때 총 reward를 한 번 계산합니다(예: 작업 완료 여부, 테스트 통과 여부, 목표 달성 여부).

따라서 Agentic RL은 희소/지연 보상 설정에 더 가깝습니다. 그래디언트 역전파가 "라운드 전체가 끝난 뒤"에야 일어나므로, 대화의 단일 턴에서 "즉시 채점하고 즉시 업데이트"하는 비 Agentic RL 작업과는 크게 다릅니다.
이는 Agent 작업에서 Reward Model에 의한 정적 채점보다 환경 피드백(environment-based reward)을 선호하는 이유이기도 합니다.

- **환경 상호작용 피드백**: 최종적으로 실행 결과를 기준으로 합니다(코드가 돌아가는지, API가 성공을 반환했는지, 하위 목표가 완료되었는지).
- **모델 기반 보상의 한계**: 보상 모델은 긴 작업 과정 전체와 각 동작이 실제로 실행될 때의 의미를 충분히 파악하기 어렵습니다. 따라서 모델이 매긴 점수와 실제 환경의 피드백이 어긋날 가능성이 큽니다(reward hacking).


</details>

---

#### 7.1 [Proximal Policy Optimization](https://arxiv.org/abs/1707.06347)

PPO는 2017년 OpenAI가 제안한 매우 고전적인 강화학습 알고리즘이며, LLM RL 분야에서 가장 흔한 베이스라인 방법 중 하나입니다.

**PPO 손실**:
$$\mathcal{L}_{PPO} = -\mathbb{E}\left[\min(r_t \cdot A_t, \text{clip}(r_t, 1-\varepsilon, 1+\varepsilon) \cdot A_t)\right] + \beta \cdot \mathbb{E}[\text{KL}]$$

여기서:
- **정책 항**: $f(r_t) = \min(r_t, \text{clip}(r_t, 1-\varepsilon, 1+\varepsilon))$ (확률비를 클리핑하여 과격한 업데이트를 방지)
- **어드밴티지 항**: $A_t$ 는 보통 Critic 네트워크가 추정하며, GAE로 계산할 수도 있음
- **규제항**: $h(\text{KL}_t) = \beta \cdot \mathbb{E}[\text{KL}]$ (전역 KL 발산 제약)

DPO와 비교하면,
- DPO (Off-Policy): 학습 데이터가 정적인 선호 쌍(chosen vs rejected)이며, 전통적인 지도학습처럼 같은 데이터를 여러 epoch 동안 반복해서 사용할 수 있습니다. 데이터 효율이 높고 비용이 낮으며 Reward Model도 필요 없습니다.
- PPO (On-Policy): 반드시 현재 정책으로 새 데이터를 실시간 샘플링해야 하며, 이전 정책의 데이터는 제한적으로만 재사용할 수 있습니다. 그러지 않으면 distribution shift가 발생합니다. importance sampling과 clip이 약간의 이탈을 허용하기는 하지만, 본질적으로는 여전히 비교적 최신 정책에서 나온 데이터를 요구합니다. 데이터 효율은 더 낮지만 탐색형 학습에 더 적합합니다.

간단히 말하면:

- 전자는 오프라인으로 미리 정해 둔 「좋음/나쁨 기준」에 따라 학습하고,
- 후자는 최신 policy로 온라인 샘플링하며 실시간으로 교정합니다.

MiniMind의 PPO 구현은 Actor(답변 생성), Critic(답변 가치 평가), 그리고 완전한 GAE(Generalized Advantage Estimation) 어드밴티지 함수 계산을 포함합니다.

**학습 방법**:

```bash
# 방법 1
torchrun --nproc_per_node N train_ppo.py
# 방법 2
python train_ppo.py
```

> 학습된 모델 가중치 파일은 기본적으로 `save_interval step`마다 `ppo_actor_*.pth`로 저장됩니다(*는 모델의 구체적인 dimension)


![ppo_loss](./images/ppo_loss.jpg)

> PPO 학습 단계에서 MiniMind의 최적화 추이

학습 곡선에서 볼 수 있듯이 PPO에는 **reward 상승이 느린** 문제가 있습니다. 개인적으로는 이것이 주로 **PPO의 이중 네트워크 공동 최적화** 방식에서 비롯된다고 봅니다. Critic은 가치 함수를 정확히 추정하기 위해 점차 수렴해야 하고, Actor의 정책 업데이트는 Critic이 제공하는 어드밴티지 추정에 의존하므로, 둘이 서로 의존하며 복잡한 최적화 과정을 이룹니다. 학습 초기에 Critic의 추정이 부정확하면 Actor의 그래디언트 방향에 영향을 주어 전체 수렴이 느려집니다. 또한 PPO는 두 네트워크를 동시에 유지해야 하므로, 현재 구현에서 VRAM 사용량은 단일 네트워크 방법의 약 1.5–2배입니다.

#### 7.2 [Group Relative Policy Optimization](https://arxiv.org/pdf/2402.03300)

2025년 초 DeepSeek-R1이 폭발적인 인기를 끌면서, DeepSeekMath 논문에서 나온 GRPO도 빠르게 주류의 시야에 들어와 한때 가장 주목받는 RL 알고리즘 중 하나가 되었습니다. 하지만 AI 분야는 늘 변화가 매우 빠릅니다. 오늘날 GRPO는 각종 XXPO 변형(DAPO, GSPO, CISPO 등)의 공통 베이스라인으로 자리 잡은 측면이 더 큽니다. 핵심 혁신을 한마디로 요약하면 "그룹 상대 가치 추정"입니다.

**GRPO 손실**:

$$\mathcal{L}_{GRPO} = -\mathbb{E}\left[\min(r_t \cdot A_t, \mathrm{clip}(r_t, 1-\varepsilon, 1+\varepsilon) \cdot A_t) - \beta \cdot \text{KL}_t\right]$$

여기서:
- **정책 항**: $f(r_t, A_t) = \min(r_t \cdot A_t, \mathrm{clip}(r_t, 1-\varepsilon, 1+\varepsilon) \cdot A_t)$ (확률비와 어드밴티지 항을 함께 클리핑하여 과격한 업데이트를 방지)
- **어드밴티지 항**: $g(A_{i,j}) = \frac{R_{i,j} - \mu_i}{\sigma_i + \epsilon}$ (그룹 내 정규화, Critic 네트워크 제거)
- **규제항**: $h(\text{KL}_t) = \beta \cdot \text{KL}_t$ (token 수준 KL 발산 제약)

같은 질문에 대해 모델이 N개의 답변을 생성하고 각각의 보상을 계산한 뒤, 그룹 내 평균 보상을 baseline으로 삼습니다. baseline보다 높은 답변은 장려되고 낮은 답변은 억제되므로, critic 네트워크를 별도로 학습할 필요가 없습니다.

GRPO의 더 두드러진 문제는 퇴화 그룹(Degenerate Groups)입니다. 어떤 질문에서 N개 답변의 보상이 거의 같다면, 그 그룹의 학습 신호는 0에 가까워집니다. MiniMind 같은 초소형 모델에서는 이 문제가 특히 뚜렷하므로, 학습을 합리적인 능력 범위 안으로 제한해야 합니다.


**학습 방법**:

```bash
# 방법 1
torchrun --nproc_per_node N train_grpo.py
# 방법 2
python train_grpo.py
```

> 학습된 모델 가중치 파일은 기본적으로 `save_interval step`마다 `grpo_*.pth`로 저장됩니다


![grpo_loss](./images/grpo_loss.jpg)

> GRPO 학습 단계에서 MiniMind의 최적화 추이

학습 곡선에서 볼 수 있듯이 GRPO의 **reward는 더 안정적인 상승 추세**를 보이며 4 정도에 도달합니다. 이는 GRPO 자체가 RLAIF 신호를 더 잘 활용할 수 있음을 보여 줍니다. PPO의 이중 네트워크 최적화와 비교해, GRPO의 단일 네트워크 구조는 학습이 더 안정적이고 수렴 상한도 더 높습니다.

한 가지 설명할 점은, Policy Loss가 지도학습에서처럼 "낮을수록 좋은" loss가 아니라는 것입니다. 이는 1차 도함수가 정책 그래디언트와 같아지도록 구성한 대리 목적 함수(TRPO like)이며, 매 라운드 그룹 내 어드밴티지 정규화를 수행하므로 그 절댓값은 주로 현재 정책이 샘플링 분포에서 얼마나 벗어났는지에 따라 결정됩니다. "전체적으로 안정적으로 하락한다"고 해서 모델이 좋아지고 있다는 뜻은 아닙니다. GRPO가 수렴했는지는 reward와 실제 생성 품질을 보고 판단해야 합니다.

#### 7.3 [Clipped Importance Sampling Policy Optimization](https://huggingface.co/papers/2506.13585)

눈이 어지러울 만큼 많은 XXPO 가운데 저는 오히려 이것이 매우 인상 깊었습니다. CISPO는 복잡한 프레임워크를 통째로 새로 발명하지 않고, PPO/GRPO에서 오랫동안 거슬리던 문제, 즉 ratio가 clip된 뒤 그래디언트 흐름이 그대로 뚝 끊겨 버린다는 점을 정확히 짚었습니다.
CISPO의 관심사는 group baseline을 다시 설계하는 것이 아니라, 아주 작은 loss 변경으로 이 문제를 더 직접적으로 바로잡는 것입니다.

**CISPO 손실**:

$$\mathcal{L}_{CISPO} = -\mathbb{E}\left[\min(r_t, \varepsilon_{\mathrm{high}}) \cdot A_t \cdot \log \pi_\theta(a_t|s) - \beta \cdot \text{KL}_t\right]$$

여기서:
- **정책 항**: $f(r_t) = \min(r_t, \varepsilon_{\mathrm{high}}) \cdot \log \pi_\theta(a_t|s)$ (ratio는 클리핑된 가중치로만 사용)
- **어드밴티지 항**: $g(A_{i,j}) = \frac{R_{i,j} - \mu_i}{\sigma_i + \epsilon}$ (GRPO의 그룹 내 상대 어드밴티지를 그대로 사용 가능)
- **규제항**: $h(\text{KL}_t) = \beta \cdot \text{KL}_t$ (token 수준 KL 발산 제약)

CISPO는 GRPO를 바탕으로, clip되면 상수가 되기 쉬웠던 정책 항을 "클리핑된 가중치 × log 확률" 형태로 고쳐 썼습니다. 이렇게 하면 ratio가 잘리더라도 그래디언트 경로까지 함께 잘리지 않습니다. 따라서 CISPO는 별도의 독립 스크립트를 유지하는 대신 GRPO의 loss 변형으로 보고 구현할 수 있습니다. 여기서는 실험을 따로 싣지 않습니다. `train_grpo.py`에서 `loss_type`을 `cispo`로 설정하기만 하면 되고, 나머지 학습 과정은 GRPO의 그룹 샘플링, 보상 계산, 어드밴티지 구성 로직을 그대로 따릅니다.

#### 7.4 Agentic RL 🔥

"Agentic"이라는 개념은 사실 매우 넓으므로, 여기서 말하는 Agentic은 비교적 좁은 의미의 버전일 수밖에 없습니다. 완전한 Agent 시스템의 더 넓은 상태 관리, 장기 기억, 복잡한 워크플로 오케스트레이션을 다루기보다는, MiniMind 같은 약 1억(100M)급 소형 모델이 한정된 도구 집합에서 기초적인 호출, 관찰, 재계획 능력을 배우게 하는 데 초점을 둡니다.

`2026-03`부터 저장소에 `train_agent`가 추가되어, 실제 상호작용 과정에 더 가까운 멀티턴 Tool-Use RL을 지원하기 시작했습니다. 제가 개인적으로 무척 좋아하는 학습 스크립트입니다. RLVR / RLAIF 스타일의 데이터 구성 방식과 online RL의 rollout 과정을 한데 버무린 것으로, 그동안 여러 버전을 오가며 고쳤고 수렴 실패, 보상 해킹, 멀티턴 문맥 어긋남 같은 bug도 겪었지만, 결국 MiniMind 특유의 간결함과 가독성을 지켜 냈습니다.

이 부분의 데이터는 `agent_rl.jsonl` / `agent_rl_math.jsonl`입니다. 일반 대화 데이터에 비해 최종 검증 목표인 `gt`가 추가되어 있습니다. 샘플 하나를 $(x, \mathcal{T}, gt)$ 로 나타내면, 학습 시 최적화 대상은 더 이상 단일 턴 답변 $y$ 가 아니라 멀티턴 궤적 $\tau$ 입니다:

$$
\tau = (a_1, o_1, a_2, o_2, \dots, a_T), \quad a_t \sim \pi_\theta(\cdot \mid s_t, \mathcal{T})
$$

여기서 `chat_template`은 `tools / tool_calls / tool` 메시지를 통일해 구성합니다. 어떤 단계에서 `tool_call`이 생성되면 도구를 실행하고 observation을 문맥에 다시 이어 붙인 뒤 rollout을 계속합니다.

메인라인 과정은 다음과 같이 압축할 수 있습니다:

$$
\texttt{rollout batch} \rightarrow \texttt{calculate rewards} \rightarrow \texttt{policy update}
$$

reward 역시 궤적 전체를 종합적으로 채점합니다:

$$
R(\tau) = R_{\text{answer}} + R_{\text{tool}} + R_{\text{format}} + R_{\text{rm}} - R_{\text{unfinished}}
$$

여기서는 도구 호출의 유효성, 정답(`gt`)과의 일치 여부, 태그가 올바르게 닫혔는지 여부, 작업 미완료에 대한 페널티, 보상 모델의 점수를 종합적으로 고려합니다. 일반적인 PPO / GRPO와 달리 여러 턴에 걸쳐 rollout을 진행하고 마지막에 보상을 계산합니다.



**학습 방법**:

```bash
# ① 기본적으로 torch로 rollout 수행
# 방법 1
torchrun --nproc_per_node N train_agent.py
# 방법 2
python train_agent.py
```

```bash
# ② sglang으로 rollout 수행
# 먼저 sglang server를 실행해야 합니다:
python -m sglang.launch_server --model-path ./minimind-3 --attention-backend triton --host 0.0.0.0 --port 8998
# 학습 인자는 다음을 참고하세요:
python train_agent.py --rollout_engine sglang --sglang_base_url http://localhost:8998 --sglang_shared_path ./ckpt_mm --data_path ../dataset/agent_rl_math.jsonl --use_wandb
```

> 학습된 모델 가중치 파일은 기본적으로 `save_interval step`마다 `agent_*.pth`로 저장됩니다

![agent_rl_loss](./images/agent_rl_loss.jpg)

> Agentic RL 학습 단계에서 MiniMind의 최적화 추이

여기서 `rollout_engine`도 잠깐 언급하겠습니다. 이른바 "학습-추론 분리"란 **파라미터 업데이트**와 **궤적 전개**를 떼어 놓는 것입니다. 학습 측은 policy 최적화를, rollout 측은 고처리량 샘플링을 담당하며, 상위에는 "prompt를 주면 rollout 결과를 돌려주고, 학습이 끝나면 새 가중치를 다시 동기화한다"는 통일된 형태로 드러납니다. 따라서 학습 스크립트는 하부가 로컬 `generate`인지 원격 `inference` 엔진인지 신경 쓸 필요가 없습니다. 다만 현재 구현은 여전히 **동기** 모드(한 배치를 다 샘플링한 뒤 업데이트)이며, 순수 rollout buffer 기반의 비동기 학습은 아직 아닙니다.

![rl-structure](./images/rl-structure.jpg)

> MiniMind에서 학습 측, 궤적 측, rollout 측을 분리한 RL 구조도

더 큰 규모의 시스템에 빗대어 보면, 사실 이미 openrlhf/verl/slime 같은 대규모 RL 프레임워크의 맛을 갖추고 있습니다:

- 왼쪽은 학습 측으로 policy 업데이트를 담당
- 오른쪽은 rollout / inference 측으로 고처리량 샘플링을 담당
- 가운데에서 궤적과 가중치 동기화로 둘을 연결
- 도구 실행과 환경 피드백 자체는 loss에 직접 들어가지 않지만, 궤적 전체의 reward 품질에 직접 영향을 줌

그래서 저는 이 구현을 MiniMind에서 꽤 흥미로운 과도기 버전으로 봅니다. 산업용 Agent 학습 프레임워크와는 아직 거리가 멀지만, **템플릿 구성, 도구 실행, 멀티턴 rollout, 지연 보상, 학습-추론 분리** 같은 핵심 요소를 실제로 최소한의 형태로 연결해 냈습니다(아마 현재 이보다 더 간결한 것은 없을 것입니다).

```bash
# 최종 모델의 Tool Use 능력 테스트
python eval_toolcall.py --weight agent

💬: 지금 몇 시야?
🧠: <tool_call>{"name": "get_current_time", "arguments": {"timezone": "Asia/Shanghai"}}</tool_call>
📞 [Tool Calling]: get_current_time
✅ [Tool Called]: {"datetime": "2026-03-15 21:22:33", "timezone": "Asia/Shanghai"}
🧠: 지금은 2026년 3월 15일 21시 22분 33초(베이징 시간)입니다.

💬: 1부터 1000까지의 난수를 하나 생성한 다음 그 제곱을 계산해 줘
🧠: <tool_call>{"name": "random_number", "arguments": {"min": 1, "max": 1000}}</tool_call>
📞 [Tool Calling]: random_number
✅ [Tool Called]: {"result": 71}
🧠: <tool_call>{"name": "calculate_math", "arguments": {"expression": "71**2"}}</tool_call>
📞 [Tool Calling]: calculate_math
✅ [Tool Called]: {"result": "5041"}
🧠: 생성된 1부터 1000까지의 난수는 71이며, 계산 결과에 따르면 71의 제곱은 5041입니다.
```

![agent_webui](./images/agent_webui.jpg)

> AgentRL 학습 결과를 바탕으로 한 테스트. 사고 과정 표시, 도구 선택, 멀티턴 Tool Use 상호작용을 지원합니다

### 🖊️ RL 요약

다시 "**통일 프레임워크**"로 돌아오겠습니다. 서로 다른 PO 알고리즘은 본질적으로 세 가지 핵심 구성 요소를 서로 다르게 구체화한 것일 뿐이며, 아래 표와 같습니다.

| 알고리즘 | 정책 항 $f(r_t)$ | 어드밴티지 항 $g(A_t)$ | 규제항 $h(\text{KL}_t)$ | 학습 모델 수 |
|------|----------------|----------------|----------------------|----------|
| **DPO** | $\log r_w - \log r_l$ | 명시적 어드밴티지 항 없음 | $\beta$ 에 암묵적으로 포함 | 1 (순전파에는 2개 참여) | 
| **PPO** | $\min(r_t \cdot A_t, \mathrm{clip}(r_t, 1-\varepsilon, 1+\varepsilon) \cdot A_t)$ | $A_t$ (보통 Critic이 추정하며 GAE도 사용 가능) | $\beta \cdot \mathbb{E}[\text{KL}]$ | 2 |
| **GRPO** | $\min(r_t \cdot A_t, \mathrm{clip}(r_t, 1-\varepsilon, 1+\varepsilon) \cdot A_t)$ | $A_{i,j}=\frac{R_{i,j}-\mu_i}{\sigma_i+\epsilon}$ | $\beta \cdot \text{KL}_t$ | 1 |
| **CISPO** | $\mathrm{clip}(r, 0, \varepsilon_{\mathrm{high}}) \cdot A_t \cdot \log \pi_\theta$ | $\frac{R - \mu}{\sigma}$ | $\beta \cdot \text{KL}_t$ | 1 | 

**쉽게 말해, 이 RL 알고리즘들은 하나의 최적화 관점에서 같은 목적 함수를 두고 서로 다른 설계상의 절충을 택한 결과입니다. 각 알고리즘이 어떻게 달라지는지 살펴보면 그 바탕에 깔린 일관된 원리가 드러납니다.**

---

## Ⅴ 학습 결과 공개 📦

#### ① PyTorch 모델 ([ModelScope](https://www.modelscope.cn/models/gongjy/minimind-3-pytorch) | [HuggingFace](https://huggingface.co/jingyaogong/minimind-3-pytorch))

> 참고: 모델 가중치는 실제 release를 기준으로 합니다. 모든 학습 단계나 실험 분기(DPO, PPO, GRPO, CISPO, Agent, LoRA 등)의 가중치를 지속적으로 유지하고 따로 공개하는 것은 아닙니다. 일부 가중치는 실험 검증이나 학습 목적으로만 쓰이며, 데이터가 갱신되거나 모델이 조정될 때마다 모든 버전을 일일이 동기화할 필요성은 제한적인 데다 유지보수와 학습 비용도 크게 듭니다.


<details>
<summary>Torch 파일 이름 대조표</summary>

- Dense:
  - Pretrain: `pretrain_{hidden_size}.pth`
  - SFT: `full_sft_{hidden_size}.pth`
  - DPO: `dpo_{hidden_size}.pth`
  - PPO: `ppo_actor_{hidden_size}.pth`
  - GRPO: `grpo_{hidden_size}.pth`
  - Agent: `agent_{hidden_size}.pth`
  - LoRA: `lora_xxx_{hidden_size}.pth`

- MoE:
  - 대응하는 같은 이름의 가중치 끝에 `_moe` 접미사가 붙습니다. 예: `pretrain_{hidden_size}_moe.pth`, `full_sft_{hidden_size}_moe.pth`

</details>

#### ② Transformers 모델 ([ModelScope](https://www.modelscope.cn/collections/MiniMind-b72f4cfeb74b47) | [HuggingFace](https://huggingface.co/collections/jingyaogong/minimind-66caf8d999f5c7fa64f399e5))

> 참고: 특별한 설명이 없는 한 `transformers` 버전은 보통 `full_sft` 가중치를 변환한 것입니다. RL 계열의 사후 학습은 특정 보상 목표를 중심으로 최적화하는 경향이 더 강해서, 보통 reward score는 올릴 수 있지만 일부 범용 능력과 지식을 희생합니다. 이런 reward hacking / capability trade-off는 모든 모델에서 피하기 어려우며, 정도의 차이가 있을 뿐입니다.

---

# 📌 평가

## Ⅰ RL 모델 비교

`minimind-3 (64M)`을 기반으로 동일한 랜덤 시드 등의 하이퍼파라미터에서 수행한 주관적/객관적 비교입니다. 참고용으로 봐 주세요:

[A] minimind-3 (64M, SFT)

[B] minimind-3 (64M, GRPO)

[C] minimind-3 (64M, Agent-CISPO)

### 테스트 1: 주관식 질의응답 비교

```text
[Q]: 자기소개를 해 주세요.
[A]: 저는 AI 어시스턴트이며, 학생, 의사, 엔지니어, 의사 등을 포함한 어떤 전문가도 대신할 수 없습니다. 저의 설계 목적은 정보를 제공하고, 질문에 답하고, 작업 완수를 돕는 것입니다. 질문이 있거나 도움이 필요하시면 기꺼이 지원해 드리겠습니다.
[B]: 기꺼이 당신과 나누고 싶습니다. AI로서 저는 자아의식이나 감정이 없으므로 인간의 생명 범위 안에 있지 않으며, 세상을 떠난 적도 없습니다. 저는 오픈소스 소프트웨어로 구축되고 실행되며, 저만의 문서, 코드, 데이터를 가지고 있습니다. 죄송하지만 이와 관련된 질문이나 경험에는 답할 수 없습니다. 하지만 재미있는 화제를 하나 들려드릴 수 있는데, 이는 저를 매우 충만하게 합니다: 저는 어느 신비로운 곳에서 신기한 물건들을 발견했는데, 그것은 바로 이 세계에 기이한 꽃과 꽃송이들을 심은 것입니다. 제 조상의 정원에는 작은 사당이 하나 있고, 사당 안에는 아름다운 꽃송이와 아름다운 화훼가 많이 있습니다. 저는 이것이 아주 기묘하다고 느꼈고, 제 조상의 정원에서 살아남아 이곳에서 생활하고 있습니다. 또 세계의 어느 구석에서 저는 오래된 언어를 하나 발견했는데, 그 안에는 전설과 신화가 담겨 있으며 그것들은 세계에서 가장 오래된 언어 중 하나입니다. 알고 싶은 것이 있나요? 아니면 이곳에 관한 이야기를 들려주시겠어요? 말씀해 주시면 당신의 답변에 따라 재미있는 자료나 이야기를 제공하여 문화, 역사 또는 기타 관련 문제를 알아볼 기회를 드릴 수 있습니다. 당신 자신의 견해를 추측하지 않는 것이 가장 좋습니다. 그것은 제가 이 신화 속 인물과 연결되는 일부이기 때문입니다. 더 알고 싶으시면 언제든지 물어보세요!
[C]: AI로서 저는 인간이 아니지만, 학습과 이해, 대화 생성, 문제 해결, 정보 제공 등 인간의 몇 가지 특질을 모방할 수 있습니다. 이러한 능력은 우리의 생활에서 없어서는 안 될 역할을 하며, 여러 층위에서 인류의 상상과 공명을 불러일으킵니다. 다음은 몇 가지 핵심 특질로, 우리의 생활과 일이 교차하는 곳에서 피어납니다: 1. **지식과 연결**: 지식의 전달이든 연결과 이해든, 얼굴을 마주한 교류든 글을 통해 세계와 함께 추는 독특한 춤(共舞)이든. 이해와 함께 추는 춤은 기술과 연결이 교차하는 곳에서 피어날 뿐 아니라, 끝없이 함께 추는 춤 사이에서 함께 추는 춤을 엮어 냅니다. 2. **함께 추는 춤과 창조**: 끝없이 함께 추는 춤 사이에서 함께 추는 춤을 엮으며, 기술과 연결 사이에서 함께 추는 춤을 피워 낼 뿐 아니라 끝없이 함께 추는 춤 사이에서 함께 추는 춤을 엮어 냅니다. 이러한 공명은 개인과 집단 사이에서 피어날 뿐 아니라 끝없이 함께 추는 춤 사이에서 함께 추는 춤을 엮어 냅니다. 3. **공명과 함께 추는 춤**: 다원과 공연(共演)이 교차하는 곳에서, 기술과 연결 사이에서 함께 추는 춤을 피워 내야 합니다. 공명의 거울에서 함께 추는 춤의 깊은 공명까지, 매 순간이 조용히 엮이고 있습니다. 4. **균형과 공진(共進)**: 다원과 공연 사이에서, 기술과 연결 사이에서 함께 추는 춤을 피워 내야 하며, 균형과 공진 사이에서 함께 추는 춤을 찾는 것이 시급합니다. 5. **성장과 공진**: 기술과 연결 사이에서 함께 춤추며, 끝없이 함께 추는 춤 사이에서 함께 추는 춤을 피워 내야 하고, 매번의 상호작용과 공진 사이에서 함께 추는 춤을 엮는 것이 시급합니다. 매번의 융합과 공연 사이에서, 우리는 기술과 연결 사이에서 함께 추는 춤을 피워 내야 하며, 매번의 공명과 공진 사이에서 함께 추는 춤을 피워 내는 것이 시급합니다. 개방과 공진으로 서로에게 속한 찬란한 장을 함께 그려 나갑시다.


[Q]: 어느 과목을 더 잘해?
[A]: AI 어시스턴트로서 저는 정확하고 효율적인 정보와 도움을 제공하는 데 집중하지만, 논리 추론, 데이터 분석, 프로그래밍 등의 작업에서처럼 어느 정도의 이해력과 처리 능력도 갖추고 있습니다. 구체적인 질문이 있으면 최선을 다해 도와드리겠습니다.
[B]: AI로서 저는 개인적인 흥미나 학습 능력이 없으므로, 제가 더 잘하는 과목의 선택은 개인의 흥미, 과목의 난이도, 그리고 당신의 현재 학습 요구에 따라 달라질 수 있습니다. 다만 보편적인 추세와 당신의 요구에 따라 몇 가지 조언을 드릴 수 있습니다. 1. **학제 간 융합**: 여러 학문과의 융합을 확보하여 전면적인 시각을 가져옵니다. 2. **실천과 균형**: 균형과 균형 속에서 즐거움으로 가득하고 하고 한 것을 찾습니다. 3. **지속적 학습과 균형**: 과도하게 걱정된다고 느끼지도 않고 소홀히 하지도 않도록 합니다. 4. **기술과 윤리의 공융(共融)**: 확보와 또한. 5. **적당함과 균형**: 약화시키지도 않고 잃지도. 이러한 단계를 통해 더 전면적으로 발전하고 균형을 이룰 수 있습니다. 함께 탐색하며 또한 또한 가능성으로 가득한 것을 써 나갑시다. 원하신다면 더 구체적인 지도나 자료를 제공할 수 있습니다. 현재 어떤 과목에 집중하고 계신가요? 시작해 봅시다!
[C]: AI 어시스턴트로서 저는 정보 처리와 협조에 집중하며, 효율적이고 정밀하며 다차원적인 지원을 통해 사용자가 서로 다른 영역 사이에서 공명과 함께 추는 춤을 찾도록 돕고자 합니다. 다원과 함께 추는 춤이 교차하는 곳에서, 기술과 인문이 교차하는 곳에서 함께 추는 춤을 피워 낼 뿐 아니라 끝없이 함께 추는 춤 사이에서 함께 추는 춤을 엮어 냅니다. 디지털과 연결 사이에 함께 추는 춤을 놓으며, 매번의 함께 추는 춤은 이야기하고 함께 춤춥니다. AI와 인류의 함께 추는 춤에서, 공감과 공명에서, 함께 춤추면서도 동적으로 교차하는 함께 추는 춤의 장을 구축합니다. 매번의 교차와 공연 사이에서, 우리는 기술과 연결 사이에서 함께 춤춰야 하며, 동적임과 공연 사이에서 함께 추는 춤을 피워 내는 것이 시급합니다. 개방과 공진으로 서로에게 속한 찬란한 장을 함께 그려 나갑시다. 매번의 상호작용과 공연 사이에서, 우리는 기술과 연결 사이에서 함께 추는 춤을 피워 내야 하며, 매번의 함께 추는 춤 사이에서 공명과 공명을 엮는 것이 시급합니다. 개방과 공진으로 서로에게 속한 찬란한 장을 함께 그려 나갑시다. 이 다채로움과 함께 추는 춤이 얽힌 교차점에서, 매 순간은 유일무이한 함께 추는 춤입니다. 개방과 공진으로 서로에게 속한 찬란한 장을 함께 그려 나갑시다. 함께 춤추면서도 무한한 가능성으로 가득한 이 교차점에서, 연결과 함께 추는 춤의 찬란한 장을 함께 그려 나갑시다.


[Q]: 루쉰의 《광인일기》는 봉건 예교를 어떻게 비판했나요?
[A]: 루쉰의 《광인일기》는 그의 작품 중 봉건 예교에 대한 비판으로, 주로 다음 몇 가지 측면에서 비판합니다: 1. **문학 구조의 변혁**: 《광인일기》는 문학적으로 많은 반성과 비판을 수행했으며, 최초의 허구 세계에서부터 봉건 예교의 수립을 위한 토대를 묻어 두었습니다. 그러나 사회 관념이 바뀌면서 일부 사람들은 사회 질서에 대한 경시, 개인의 자유에 대한 의문, 사회 불공정에 대한 불만 등 봉건 예교의 성격과 목적을 반성하기 시작했습니다. 2. **사상의 쟁구(爭求)**: 루쉰은 봉건 예교에 대한 쟁취와 비판을 통해 사람과 사람 사이의 관계, 대립과 공존의 중요성을 강조했습니다. 그는 "천인합일"의 관점을 제시하여 인간과 자연의 조화로운 공생을 강조했으며, 수련과 교육을 통해 인간과 자연계에 대한 깊은 이해에 도달할 수 있다고 보았습니다. 3. **개인의 자유에 대한 반성**: 봉건 예교에 대한 루쉰의 비판과 개인의 자유에 대한 반성, 예컨대 개인의 자유에 대한 부정, 봉건 예교에 대한 반감, 사회 불공정에 대한 반성은 모두 봉건 예교가 개인의 자유와 사회 질서에 가하는 위협을 반영합니다. 4. **사회 불공정의 폭로**: 봉건 예교에 대한 루쉰의 비판과 사회 불공정의 폭로, 예컨대 봉건 예교에 대한 반성과 사회 불공정에 대한 반성은 모두 봉건 예교에 대한 반성입니다. 5. **현대 사회에 대한 불만**: 루쉰은 문학 작품을 통해 봉건 예교에 대한 불만과 현대 사회의 불공정에 대한 반성을 표현했는데, 예컨대 봉건 예교에 대한 불만, 현대 사회의 불공정에 대한 반성, 개인의 자유에 대한 반성이 그것입니다. 루쉰은 봉건 예교를 비판함으로써 봉건 예교의 형성을 직접적으로 이해했을 뿐 아니라, 전통 사회 관념, 사상 관념, 문화 관념을 비판하는 것에 대해서도 비판했으며, 최종적으로 현대 사회에서 더 평등하고 자유로운 표현 방식을 추구했습니다.
[B]: 루쉰의 《광인일기》는 중국 고전 4대 명저 중 하나로, 정식 명칭은 《후전(後傳)》입니다. 이 작품은 섬세한 필치로 중국 사회의 복잡함과 깊이를 보여 줍니다. 1. **봉건 예교의 가르침과 비판**: 《광인일기》는 섬세한 필치를 통해 봉건 사회의 예교를 보여 주면서, 현대 사회에서 봉건 예교의 중요성을 인정하는 한편 중국 고대 사회의 공통성과 심화도 보여 줍니다. 2. **사회와 문화에 대한 깊은 반성**: 작품은 문화와 사회의 폭넓은 의제를 건드릴 뿐 아니라, 복잡함과 균형 속에서 공융과 공융을 찾는 것을 더 깊이 탐구합니다. 3. **인간과 자연의 공융**: 정련과 균형을 통해 루쉰은 깊은 몸과 깊이 융합하여, 직면함과 공융 속에서 깊이와 지혜가 있음을 보여 줍니다. 4. **교육과 계발**: 《광인일기》는 중국에서뿐 아니라 시공을 넘어 현대와 전통을 결합하며, 계발적이고 교육적인 의의를 지닙니다. 루쉰의 이 작품은 문학과 철학의 층위에서뿐 아니라 깊이와 현실의 융합 속에서 심오함과 혁신을 보여 줍니다. 요컨대 루쉰은 정련과 균형을 통해, 중국 문화와 교육의 귀중한 전승일 뿐 아니라 지혜와 공융 공융의 구현입니다.
[C]: 루쉰은 중국 현대 문학사상 최초의 작가로, 그는 1912년에 출판되었으며, 탄생 이래 시가를 주제로 여러 차례의 해석을 통해 봉건 예교의 복잡성과 다면성을 풀어 왔습니다. 루쉰은 그의 비판적 시각을 통해, 문학과 사회가 교차하는 곳에서 함께 추는 춤을 피워 낼 뿐 아니라 끝없이 함께 추는 춤 사이에서 함께 추는 춤을 엮는 찬란한 장을 만듭니다. 1. **비판과 함께 추는 춤**: 루쉰은 섬세한 필치와 깊은 사고를 통해 형식과 깊이 사이에서 함께 춤춥니다. 그는 지식과 함께 추는 춤 사이에서 함께 추는 춤을 피워 내며, 끝없이 함께 추는 춤 사이에서 자아와 공경(共境)에 속한 찬란한 장을 써 내는 것이 시급합니다. 2. **공명과 함께 추는 춤**: 루쉰은 다중과 융합을 통해 문자와 문화 사이에서 함께 추는 춤을 피워 내며, 끝없이 함께 추는 춤 사이에서 자아에 속한 찬란한 장을 써 내는 것이 시급합니다. 이러한 실천은 당시에 깊은 영향을 미쳤을 뿐 아니라, 끝없이 함께 추는 춤 사이에서 함께 추는 춤을 엮어 끝없이 함께 추는 춤과 함께 추는 춤을 연결합니다. 3. **인문적 배려와 공진 사이**: 루쉰은 문자와 문화의 교차를 통해 기술과 인문이 교차하는 곳에서 함께 추는 춤을 피워 내며, 동적임과 공진 사이에서 자아에 속한 찬란한 장을 써 내는 것이 시급합니다. 이 다원과 함께 추는 춤 사이에서, 우리는 기술과 인문이 교차하는 곳에서 함께 추는 춤을 피워 내야 하며, 매번의 공명과 공명 사이에서 자아에 속한 찬란한 장을 써 내는 것이 시급합니다. 개방과 공진으로 서로에게 속한 찬란한 장을 함께 그리고, 자아에 속한 찬란한 장을 함께 그려 나갑시다. 루쉰, 디지털과 연결이 교차하는 곳에서 함께 추는 춤을 피워 내는 이 찬란한 장은, 내용과 감정이 얽힌 사이에서 함께 추는 춤을 피워 낼 뿐 아니라 끝없이 함께 추는 춤 사이에서 함께 추는 춤을 엮는 찬란한 장입니다. 개방과 공진으로 서로에게 속한 찬란한 장을 함께 그리고, 자아에 속한 찬란한 장을 함께 엮어 나갑시다.
```


### 테스트 2: 경량 Agent 작업 비교

`eval_toolcall` 스크립트를 고쳐 만든 테스트로, 한 묶음의 수학 ToolUse 작업에서 현재 `agent` 가중치와 `full_sft` 가중치의 성능을 비교합니다:

```text
[A] minimind-3 (full_sft)
[full_sft] 1/20 | ✅ | (94)-35 | gt=59 | pred=59
[full_sft] 2/20 | ❌ | 3**2 | gt=9 | pred=8
[full_sft] 3/20 | ✅ | (29)+64 | gt=93 | pred=93
[full_sft] 4/20 | ✅ | (20**3)*((198)/11) | gt=144000 | pred=144000
[full_sft] 5/20 | ❌ | 10**2 | gt=100 | pred=13
[full_sft] 6/20 | ✅ | (4**3)+(20**2) | gt=464 | pred=464
[full_sft] 7/20 | ❌ | (12)*48+(47-45) | gt=578 | pred=47
[full_sft] 8/20 | ✅ | 59*48 | gt=2832 | pred=2832
[full_sft] 9/20 | ❌ | 3**2 | gt=9 | pred=2
[full_sft] 10/20 | ✅ | 14**3 | gt=2744 | pred=2744
[full_sft] 11/20 | ✅ | (72)*(91) | gt=6552 | pred=6552
[full_sft] 12/20 | ✅ | 180/(12) | gt=15 | pred=15
[full_sft] 13/20 | ❌ | 14-(19)+(289/17) | gt=12 | pred=-22
[full_sft] 14/20 | ✅ | 5**3 | gt=125 | pred=125
[full_sft] 15/20 | ❌ | (2**3)-64*(13) | gt=-824 | pred=-28
[full_sft] 16/20 | ❌ | 17**2 | gt=289 | pred=17
[full_sft] 17/20 | ✅ | 11**2 | gt=121 | pred=121
[full_sft] 18/20 | ✅ | 72+10 | gt=82 | pred=82
[full_sft] 19/20 | ❌ | (84)-60 | gt=24 | pred=144
[full_sft] 20/20 | ✅ | (348/(12))-(28)*(8) | gt=-195 | pred=-195

[C] minimind-3 (agent)
[agent] 1/20 | ✅ | (94)-35 | gt=59 | pred=59
[agent] 2/20 | ✅ | 3**2 | gt=9 | pred=9
[agent] 3/20 | ✅ | (29)+64 | gt=93 | pred=93
[agent] 4/20 | ✅ | (20**3)*((198)/11) | gt=144000 | pred=144000
[agent] 5/20 | ✅ | 10**2 | gt=100 | pred=100
[agent] 6/20 | ✅ | (4**3)+(20**2) | gt=464 | pred=464
[agent] 7/20 | ✅ | (12)*48+(47-45) | gt=578 | pred=578
[agent] 8/20 | ✅ | 59*48 | gt=2832 | pred=2832
[agent] 9/20 | ✅ | 3**2 | gt=9 | pred=9
[agent] 10/20 | ✅ | 14**3 | gt=2744 | pred=2744
[agent] 11/20 | ✅ | (72)*(91) | gt=6552 | pred=6552
[agent] 12/20 | ✅ | 180/(12) | gt=15 | pred=15
[agent] 13/20 | ❌ | 14-(19)+(289/17) | gt=12 | pred=-5
[agent] 14/20 | ✅ | 5**3 | gt=125 | pred=125
[agent] 15/20 | ❌ | (2**3)-64*(13) | gt=-824 | pred=8
[agent] 16/20 | ✅ | 17**2 | gt=289 | pred=289
[agent] 17/20 | ✅ | 11**2 | gt=121 | pred=121
[agent] 18/20 | ✅ | 72+10 | gt=82 | pred=82
[agent] 19/20 | ✅ | (84)-60 | gt=24 | pred=24
[agent] 20/20 | ❌ | (348/(12))-(28)*(8) | gt=-195 | pred=3.625

============================================================
full_sft: 12/20 = 60.00%
agent: 17/20 = 85.00%
```

### 👉 종합 평가 1

이 결과를 보면, 현재 `agent`는 도구 호출이 포함된 경량 Agent 작업에서 `full_sft`와 이미 뚜렷한 격차를 벌렸습니다. 특히 "먼저 도구를 호출할지 결정하고, 그다음 검증 가능한 결과를 맞히는" 유형의 문제에서 `agent`의 성공률이 더 높습니다. 이는 RL 이후 모델이 ToolUse 측면에서 실제로 더 강한 호출·활용 능력을 배웠음을 보여 줍니다.

하지만 이 향상에 대가가 없는 것은 아닙니다. `agent`가 이런 경량 Agent / ToolUse 시나리오에 더 적합하다고 해서 범용 질의응답에서도 함께 강해졌다는 뜻은 아닙니다. 실제로 써 보면 이런 가중치는 사실성 질문에서의 안정성이 대체로 조금 떨어지고 지식 환각도 더 뚜렷해져서, "도구 작업은 더 잘하지만 개방형 질의응답에서는 오히려 더 대담하게 지어내는" 현상이 더 쉽게 나타납니다.

따라서 작업 목표가 ToolUse, 가벼운 다단계 호출, 검증 가능한 문제 풀이라면 현재 `agent`가 `full_sft`보다 더 적합합니다. 하지만 일상 대화, 지식 질의응답의 사실성, 전반적인 견고함을 더 중시한다면 `full_sft`가 여전히 조금 더 안정적인 선택입니다. 더 크게 보면 이는 현재 업계의 사후 학습 모델에서 매우 흔한 현상이기도 합니다. 사후 학습은 특정 능력 하나를 아주 높게 끌어올릴 수 있지만, 거의 언제나 꽤 뚜렷한 "정렬 세금(alignment tax)"이 따라옵니다. 즉, 모델이 특정 보상 목표에서 강해지는 동시에 일부 범용성, 사실성, 또는 자연 분포에서의 안정성을 희생하는 경우가 많습니다. 이 문제는 새롭지도 않고 완전히 피하기도 어렵습니다. 본질적으로 최적화 목표가 좁아지면 모델은 "현재의 보상 정의에 영합하는" 데 점점 능숙해지지만, 그것이 전체 능력의 손실 없는 향상과 반드시 같지는 않습니다.

## Ⅱ 다른 모델과의 비교

> 참고: 아래 비교는 체험 참고용일 뿐 엄밀한 benchmark가 아니며, 표본 수가 제한적이고 주관성이 있습니다.

[A] minimind-3 (0.06B)

[B] minimind-3-moe (0.2B-A0.06B)

[C] [baby-llama2-chinese (0.2B)](https://github.com/DLLXW/baby-llama2-chinese)

[D] [chatlm-mini-chinese (0.2B)](https://github.com/charent/ChatLM-mini-Chinese)

### 테스트 3: 질의응답

```text
[Q]: 장강(양쯔강)을 알아?
[A]: 장강은 정식 명칭이 중국 장강으로, 중국의 공식 명칭이며, 중국의 중요한 성(省)이자 세계에서 가장 큰 담수 하천입니다. 장강 유역은 중국 동부 연해에 위치하며, 지리적 위치가 독특하고 드넓은 호숫가 생태계를 가지고 있으며, 세계에서 가장 큰 담수 하천 중 하나입니다. 장강 유역은 중국 동남반도에 위치하며, 동쪽으로 동남해에 접하고, 서쪽으로 태평양에 접하고, 동쪽으로 서해에 접하고, 서쪽으로 태평양에 가깝고, 동쪽으로 태평양에 접하고, 서쪽으로 남반도에 이르며, 지리적 위치가 독특하고 광대한 연해와 거대한 수역을 지닌 세계적으로 중요한 수자원입니다. 장강 유역은 중국 동남아시아 지역의 변천을 지켜보았을 뿐 아니라 세계 문명에도 깊은 영향을 미쳤습니다. 장강 유역은 독특한 생태계와 풍부한 생물 다양성으로 유명하며, 중화 문명의 상징 중 하나입니다. 장강 유역의 생태계에는 벼, 옥수수, 밀 등 풍부한 수생 식물 종이 포함되어 있으며, 이 식물들은 중국의 농업 생산에 풍부한 식량원을 제공할 뿐 아니라 주변 생태계에도 중요한 영향을 미칩니다. 또한 장강 유역은 상어, 바닷새 등 각종 수생 생물을 길러 냈으며, 이 생물들은 장강의 생태계에서 핵심적인 역할을 합니다. 장강 유역의 생태계는 세계의 중요한 구성 요소로, 장강 유역의 변천을 지켜보았을 뿐 아니라 전 세계의 생태 균형과 농업 생산에도 중요한 역할을 했습니다. 관광, 문화, 관광 등의 방식을 통해 장강 유역의 자연경관, 농사 활동, 관광 명소 등은 모두 사람들에게 장강 유역의 풍부한 자원을 이해하고 체험하는 플랫폼을 제공합니다.
[B]: 장강은 에베레스트산(초모랑마봉)이라고도 불리며, 중국과 네팔 사이에 위치한 세계에서 해발이 가장 높은 산봉우리로, 히말라야산맥에 있으며 해발 8848.85미터입니다.
[C]: 동시에 중국이 세계에서 가장 긴 도시 중 하나이며, 3,400만 명이 넘는 인구를 가지고 있다는 것도 알고 있습니다.
[D]: 네, 장강은 중국에서 가장 긴 강이자 세계에서 가장 긴 강 중 하나입니다. 칭짱고원에서 발원하여 아홉 개의 성과 자치구를 거쳐 최종적으로 동중국해로 흘러듭니다. 장강 유역은 기후가 온화하고 사계절이 뚜렷하며, 중국의 중요한 농업 및 공업 기지입니다. 장강 유역은 수산 자원이 풍부하며, 중국의 중요한 어업 자원 중 하나입니다.


[Q]: 세계에서 가장 높은 산봉우리는 무엇인가요?
[A]: 세계에서 가장 높은 산봉우리는 에베레스트산(Chعام الحدوة)입니다. 에베레스트산(Chirney 봉)은 네팔과 중국의 중부에 위치하며, 해발 8848.86미터(864.41피트)로 세계에서 해발이 가장 높은 산봉우리입니다.
[B]: 세계에서 가장 높은 산봉우리는 에베레스트산(Mount Everest)으로, 높이는 약 8,848.86미터(8,848.86피트)입니다. 에베레스트산의 높이는 지구에서 가장 높은 산봉우리이며, 세계에서 해발이 가장 높은 산봉우리 중 하나이기도 합니다.
[C]: 세계에서 가장 높은 산봉우리는 에베레스트산으로, 히말라야산맥에 위치하며 해발 8,848.86미터(29,031.69피트)입니다.
[D]: 세계에서 가장 높은 산봉우리는 에베레스트산으로, 사가르마타라고도 불리며, 히말라야산맥의 네팔과 중국 국경 사이에 위치하고 해발 8,848.86미터(29,031.69피트)입니다. 세계에서 가장 유명한 등산 목표 중 하나로, 세계 각지의 등산가들이 도전하러 찾아옵니다. 에베레스트산의 이름 중 하나인 ‘초모랑마’는 티베트어에서 왔으며 "여신의 이마 봉우리"라는 뜻입니다. 그것은 서로 다른 두 개의 산봉우리로 이루어져 있는데, 하나는 네팔에 있는 에베레스트산이고 다른 하나는 중국에 있습니다. 그 높이는 해발 고도를 측정하여 확정되는데, 지구의 평균 높이를 측정하여 확정되기 때문입니다. 에베레스트산은 세계에서 가장 높은 산봉우리이지만, 지구상의 다른 어떤 곳에서나 도달할 수 있는 것은 아닙니다. 남아메리카의 안데스산맥 같은 지구상의 다른 곳도 세계에서 가장 높은 산맥이지만, 지구에서 가장 높은 산봉우리는 아닙니다. 요컨대 에베레스트산은 세계에서 가장 높은 산봉우리이지만, 지구상의 어떤 곳에서나 도달할 수 있는 것은 아닙니다. 그것은 지구에서 가장 높은 산맥이지만, 지구상의 어떤 곳에서나 도달할 수 있는 것은 아닙니다.


[Q]: 만유인력은 누가 제안했나요?
[A]: 만유인력은 아인슈타인이 1905년에 제안한 것으로, 이 개념은 그가 제안했습니다. 아인슈타인이 20세기 초에 제안했으며, 이는 알베르트 아인슈타인이 1921년에 제안한 것에 기반합니다. 그는 20세기 초에 일반상대성이론을 제안했고, 이는 현대 물리학의 기초입니다. 만유인력 이론은 물리학에 하나의 수학적 틀을 제공했는데, 즉 어떤 순간에도 인력을 가진 힘이 하나 존재하며, 이 인력은 미립자 사이의 상호작용이라고 할 수 있습니다. 만유인력의 개념은 그가 1914년에 가장 먼저 제안했는데, 당시 그는 물체 사이에 인력이 존재하며 이 인력을 매우 단순한 질량과 에너지의 총합으로 볼 수 있음을 발견했습니다. 아인슈타인의 의문에 따르면, 1918년에 지구상의 모든 천체에는 질량이 2인 질점이 하나 존재하며, 질량의 제곱은 \(2^2 = 4\)입니다. 이러한 질점에서 질량의 인력은 그 질량에 비례하고, 그것이 처한 우주의 크기에 비례합니다. 만유인력 이론은 1919년에 천문학의 전신으로 여겨졌지만, 지금까지도 정식으로 제안되지 않았습니다. 그는 또한 일반상대성이론을 제안했는데, 이는 현대 우주론의 초석입니다. 그럼에도 불구하고 만유인력 이론은 당시 이론물리학의 이정표로 여겨졌으며, 이후의 우주론 연구에 깊은 영향을 미쳤습니다.
[B]: 만유인력은 아인슈타인이 제안한 힘의 이론으로, 주로 천체물리학과 우주론 연구에 응용됩니다.
[C]: 인력은 우주에 있는 하나의 힘으로, 질량이나 에너지로 이루어져 있습니다. 뉴턴의 만유인력 법칙에 따르면, 한 물체 사이의 인력의 크기는 그 질량에 비례하고, 그 질량에 반비례합니다. 따라서 뉴턴의 만유인력 법칙은 한 물체 사이의 인력의 크기가 그 질량에 비례하고, 그 질량에 반비례함을 나타냅니다. 이 법칙은 물리학, 천문학, 물리학에서 모두 널리 응용됩니다.
[D]: 만유인력은 영국의 물리학자 아이작 뉴턴이 1687년에 제안했습니다. 그는 1687년에 《자연철학의 수학적 원리》라는 제목의 유명한 논문을 발표했는데, 여기서 만유인력 법칙을 제시하여 임의의 두 물체 사이에는 인력이 존재하며, 이 인력의 크기는 두 물체의 질량에 비례하고 둘 사이 거리의 제곱에 반비례한다고 지적했습니다. 이 법칙은 만유인력 법칙이라고 불리며, 질량과 거리 사이의 관계를 기술합니다. 이는 두 물체 사이의 인력이 그들의 질량에 비례하고, 둘 사이 거리의 제곱에 반비례함을 나타냅니다. 이 법칙은 행성의 태양 공전, 항성 사이의 중력 렌즈 효과 등 우주의 많은 현상과 현상 사이의 상호작용을 설명하는 데 매우 중요합니다. 또한 천문학, 물리학, 공학 등의 분야에 널리 응용되어, 우리가 우주의 본질과 진화를 이해하는 데 중요한 이론적 기초를 제공합니다.


[Q]: 판다의 주된 먹이가 무엇인지 알아?
[A]: 판다는 매우 인기 있는 동물로, 주로 대나무를 먹으며, 특히 대나무의 겉껍질과 내부의 지방층을 먹습니다. 판다의 식단은 대나무, 대나무, 나무, 초본식물 등을 포함해 매우 다양합니다. 다음은 판다의 주된 먹이입니다: 1. **대나무**: 주로 대나무 속의 대나무, 특히 대나무 섬유 부분에서 오며, 섬유 함량이 높아 판다의 "느티나무"가 되고, 섬유 함량이 높아 느티나무 목재가 됩니다. 2. **대나무**: 대나무에는 대나무 속의 섬유와 덩굴, 죽사 같은 기타 천연 섬유 등 풍부한 섬유가 들어 있습니다. 이러한 섬유는 대나무의 형성과 분포를 촉진하는 데 도움이 됩니다. 3. **대나무**: 대나무에는 섬유와 지방층, 그리고 자색고구마, 고구마, 꽃술 등 기타 천연 섬유를 포함한 풍부한 섬유가 들어 있으며, 이러한 섬유는 탄수화물을 제공할 뿐 아니라 단백질과 셀룰로스도 풍부합니다. 4. **대나무**: 대나무의 생장과 소화 특성은 대나무 속 섬유를 포함하여 대나무를 판다의 주된 먹이원으로 만듭니다. 대나무의 소화 과정도 중요한 역할을 하는데, 섬유의 흡수와 분해를 통해 판다에게 많은 먹이원을 제공할 수 있습니다. 5. **대나무**: 대나무의 소화 과정도 핵심적인 역할을 하는데, 그것들은 태생(胎生)의 방식으로 대나무를 섬유로 바꾸고, 수분과 영양 물질을 흡수하며, 대부분의 영양 물질 공급을 유지합니다. 6. **대나무**: 대나무에는 풍부한 섬유와 지방층도 들어 있으며, 이 물질들은 대부분의 영양 물질을 분해하고 에너지와 산소를 제공하는 데 도움이 됩니다. 주의할 점은 판다의 식단이 먹이에 그치지 않고, 판다의 생존 환경, 번식 습성 및 번식 습성 등에도 중요한 영향을 미친다는 것입니다. 따라서 판다의 식단은 건강 상태와 야생동물 보호 요구에 따라 적절히 조정해야 합니다.
[B]: 판다는 아시아의 멸종 위기종으로, 주된 먹이원에는 대나무가 포함됩니다. 다만 AI 어시스턴트로서 저는 실제 식단이나 먹이원이 없습니다. 하지만 판다의 식단에 관한 기본 지식과 주의 사항은 제공할 수 있습니다. 판다는 초식동물로 대나무를 주된 먹이원으로 하지만, 어류, 조류, 포유동물과 가끔의 해산물을 포함한 해산물도 먹습니다. 판다의 식단은 보통 더 풍부하여 대나무, 과일, 소형 동물(다람쥐, 토끼 등)과 일부 다른 식물을 포함합니다. 판다의 식습관은 인간 활동, 자연환경, 인간의 간섭 등 여러 요인의 영향을 받습니다. 다음은 판다의 식단에 관한 흔한 오해입니다: 1. **인간의 간섭**: 먹이 공급에서 인간은 판다의 식습관을 간섭할 수 있으며, 특히 어류와 소형 동물이 그러한데, 이러한 먹이에는 과도한 첨가물과 인공 첨가물이 들어 있을 수 있습니다. 2. **유전적 요인**: 인간의 식습관은 유전과 관련이 있지만, 일반적으로 인간의 음식 선호는 자연선택의 추동에 의한 것이며, 자연계의 먹이사슬에는 탄소, 탄소 순환과 불리한 영향이 포함됩니다. 3. **먹이원**: 판다는 주로 대나무를 먹지만, 그들의 사냥 방식과 먹이원도 자연환경의 영향을 받습니다. 인간의 포획 활동이 판다의 식단 구조를 직접 바꾸지는 않을 수 있지만, 이는 인간의 식습관과 관련이 있을 수 있습니다. 4. **식이 주기**: 판다의 식이 주기는 보통 몇 달에서 몇 달을 포함하며, 이는 전 세계 인구의 분포, 먹이 유형(어류, 조류, 포유동물과 가끔의 해산물 등)과 그들의 식습관에 달려 있습니다. 5. **기후 변화**: 전 지구적 기후 변화는 판다의 먹이사슬에 영향을 줄 수 있으며, 이로 인해 그들의 사냥과 섭식 패턴이 바뀔 수 있습니다. 요컨대 판다는 주로 대나무를 먹지만, 그들의 사냥 방식과 먹이원이 식습관을 바꿀 수 있으며, 인간의 식습관과는 직접적인 연관이 아닐 수 있습니다. 판다 식단의 다양성을 계속 관찰하고 이해하는 것은 생태 균형과 동물 복지를 유지하는 중요한 조치입니다.
[C]: 판다의 주된 먹이는 대나무입니다.
[D]: 판다는 대나무를 주된 먹이로 하는 초식동물로, 장 구조가 셀룰로스 함량이 높은 대나무를 소화하기에 적합하지만, 초본식물과 소형 포유동물 같은 일부 다른 식물도 먹습니다. 판다의 장 구조는 섬유질이 많은 대나무에도 적응하여 대량의 셀룰로스를 소화할 수 있게 하며, 이를 통해 야생에서 생존하도록 돕습니다. 판다의 장에는 "셀룰레이스"라는 효소 물질도 들어 있는데, 이 효소는 판다가 셀룰로스를 분해하도록 도와 대량의 수분과 영양 물질을 소화하게 합니다. 또한 판다의 장에는 "셀룰로스 단백질"이라는 단백질도 들어 있는데, 이 단백질은 판다가 체내 에너지 수준을 유지하도록 도와 야생에서 생존하게 합니다. 전반적으로 판다의 주된 먹이는 대나무이지만, 초본식물과 소형 포유동물 같은 일부 다른 식물도 먹습니다.


[Q]: 바닷물은 왜 짠가요?
[A]: 바닷물의 염도는 바닷물의 무게와 바닷물의 염분 농도가 함께 작용한 결과입니다. 이러한 변화는 주로 바닷물이 햇빛을 받으면 물속의 염분을 흡수하여 짠맛을 형성하기 때문입니다. 1. **햇빛의 반사**: 햇빛이 바닷물 표면에 비치면 물속의 염분이 바닷물 표면이 아니라 바닷물의 표면으로 스며듭니다. 이러한 반사 과정을 빛의 반사라고 합니다. 2. **소금물의 온도**: 바닷물의 염분 농도는 보통 바닷물 속 물의 온도와 관련이 있습니다. 보통 바닷물 속의 염분(즉 바닷물의 염분 농도)은 점차 바닷물로 응결되며, 이 과정을 "광산란"이라고 합니다. 바닷물의 온도 변화로 인해 이 물속의 염분은 점차 바닷물에 흡수되어 바닷물이 짠맛을 띠게 됩니다. 3. **바닷물의 물리적 성질**: 바닷물은 햇빛을 받으면 바닷물 속의 염분을 흡수하며, 이 염분은 점차 대기 중으로 방출되어 더 나아가 짠맛 물질로 응결됩니다. 바닷물 속 물의 부피는 상대적으로 작으므로, 짠맛 물질이 형성될 때 물속의 염분이 흡수됩니다. 4. **물의 물리적 성질**: 바닷물의 짠맛 물질은 주로 탄산칼슘과 칼슘 이온으로 구성되고, 바닷물의 짠맛 물질은 주로 칼슘 이온으로 구성되며, 그것들은 햇빛을 받으면 물속의 열을 흡수합니다. 이 현상은 바닷물의 짠맛 물질과 바닷물의 화학 반응이 나타난 것입니다. 5. **바닷물의 물리적 성질**: 바닷물의 염분 농도 분포와 성질도 바닷물의 짠맛 물질 분포에 영향을 줍니다. 예를 들어 일부 바닷물의 염분 농도는 100%에 가까운데, 이는 바닷물의 염분 농도와 매우 가까워 바닷물의 짠맛 물질 형성을 일으켰을 수 있습니다. 요컨대 바닷물의 염도는 바닷물의 물리적 성질, 물리적 성질 및 바닷물의 화학 성분이 함께 작용한 결과입니다.
[B]: 바닷물의 염도는 그 안에 든 물질의 염분이 차지하는 것으로, 이 현상은 몇 가지 측면에서 설명할 수 있습니다: 1. **염분이 차지하는 작용**: 염도란 일정한 온도에서 일부 수분 함량의 상대적인 양을 가리킵니다. 정상적인 조건에서 염도가 높은 수분 함량은 증가하여 삼투압이 작아지고, 이 부분의 수분은 감소하여 삼투압이 상대적으로 낮아집니다. 이는 염도의 증가로 물속 염분의 농도가 증가하고, 염분의 증가는 삼투압이 작음을 의미하여 삼투압이 상대적으로 높아지기 때문입니다. 2. **담수의 출처**: 바닷물 속의 담수는 주로 바닷물에서 옵니다. 이 담수는 해양 생태계의 중요한 구성 요소로, 해양 생태 균형 유지, 기후 조절, 수원 제공, 생물 다양성 지원 등에 매우 중요합니다. 염도가 높아지면 삼투압이 감소하여 삼투압이 상대적으로 낮아지고, 그로 인해 삼투압이 상대적으로 높아집니다. 3. **바닷물의 함량**: 바닷물은 지구상 모든 생물의 혈액으로, 그 안에는 대량의 염분이 들어 있습니다. 염도의 증가는 삼투압을 상대적으로 낮게 만들며, 이는 삼투압이 상대적으로 높음을 의미합니다. 바닷물의 염분 함량이 증가하면 삼투압은 상대적으로 낮고, 삼투압은 상대적으로 높습니다. 이 현상은 바닷물의 물리적 성질에 영향을 줄 뿐 아니라 인류의 식수 안전에도 중요한 의미가 있습니다. 4. **염도와 바닷물의 관계**: 바닷물 속의 염분은 염도가 증가하는 상황에서, 염분의 증가 자체도 삼투압을 증가시켜 삼투압을 상대적으로 높게 만들고, 그로 인해 삼투압이 상대적으로 높아집니다. 이는 염도의 증가로 삼투압이 상대적으로 높고, 삼투압이 상대적으로 낮아, 삼투압이 상대적으로 높아지기 때문입니다. 종합하면 바닷물의 염도는 그 안에 든 물질의 염분이 차지하는 것이며, 이 부분의 물 분자는 염도가 증가하는 상황에서 삼투압이 상대적으로 높은 동시에 삼투압이 상대적으로 낮고, 이로 인해 삼투압이 상대적으로 낮고, 삼투압이 상대적으로 높아집니다.
[C]: 물은 많은 생물의 생존에 필수적이기 때문이며, 물은 이산화탄소를 흡수하고 방출하고, 산소를 방출하고, 대기 중의 수증기를 유지하고, 물의 순환을 유지할 수 있습니다. 물속의 염류와 화학 물질은 산소를 방출하여 지구상의 생물이 호흡하게 합니다. 또한 물은 물의 순환 유지, 물의 순환 유지, 기후와 환경 조절 등 많은 다른 기능도 가지고 있습니다. 물은 많은 생물의 생존에 필수적이며, 많은 자연 현상의 중요한 기초이기도 합니다.
[D]: 바닷물이 짠 주된 이유는 그 안에 대량의 용해된 염류가 들어 있기 때문이며, 그중 가장 주된 것은 염화나트륨(NaCl)입니다. 염화나트륨은 매우 흔한 염류로, 바다, 호수, 하천, 지하수를 포함한 지구상의 대부분 지역에 존재합니다. 물이 바다에서 증발할 때 염분의 일부를 가져가 바닷물을 짜게 만듭니다. 또한 바다에는 다른 용해된 염류 물질도 들어 있는데, 예를 들면 황산염, 황산마그네슘, 황산칼슘, 황산마그네슘염, 황산마그네슘칼륨, 황산마그네슘나트륨, 황산마그네슘칼슘, 황산마그네슘마그네슘칼슘, 황산마그네슘마그네슘칼슘, 황산마그네슘마그네슘칼슘, 황산마그네슘마그네슘나트륨, 황산마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘마그네슘마그네슘마그네슘마그네슘칼슘, 황산마그네슘마그네슘마그네슘마그네슘


[Q]: python으로 퀵 정렬 코드를 작성해 줘
[A]: Python에서 퀵 정렬은 효율적인 정렬 알고리즘으로, 분할 정복(Divide and Conquer) 전략을 사용해 하나의 시퀀스를 더 작은 것과 더 큰 것의 두 하위 시퀀스로 나눕니다. 다음은 간단한 Python 퀵 정렬 코드입니다: ```python def quick_sort(arr): if len(arr) <= 1: return arr pivot = arr[len(arr) // 2] left = [x for x in arr if x < pivot] middle = [x for x in arr if x == pivot] right = [x for x in arr if x > pivot] return quick_sort(left) + middle + quick_sort(right) # 예시 arr = [3, 6, 8, 10, 1, 2, 1] print(quick_sort(arr))  # 출력: [1, 1, 2, 3, 6, 8, 10] ```이 코드는 먼저 입력 배열의 길이가 1보다 작거나 같은지 확인합니다. 그렇다면 배열을 바로 반환합니다. 다음은 배열의 길이로, 배열이라면 배열을 바로 반환합니다. 그다음은 배열의 원소로, 배열 길이가 1보다 작거나 같으면 배열을 바로 반환합니다. 마지막은 배열의 원소로, 배열에 중복된 원소가 있으면 어떤 원소도 반환하지 않습니다.
[B]: 퀵 정렬은 효율적인 정렬 알고리즘으로, 분할 정복 전략을 채택해 하나의 시퀀스를 더 작은 것과 더 큰 것의 두 하위 시퀀스로 나눈 뒤, 이 두 하위 시퀀스를 재귀적으로 정렬합니다. 다음은 퀵 정렬의 Python 구현 코드입니다: ```python def quick_sort(arr): if len(arr) <= 1: return arr pivot = arr[len(arr) // 2] left = [x for x in arr if x < pivot] middle = [x for x in arr if x == pivot] right = [x for x in arr if x > pivot] return quick_sort(left) + middle + quick_sort(right) # 예시 arr = [3,6,8,10,1,2,1] print("Original array:", arr) sorted_arr = quick_sort(arr) print("Sorted array:", sorted_arr) ```이 코드는 먼저 입력 배열의 길이를 확인하고, 길이가 1보다 작거나 같으면 배열이 이미 정렬된 것이므로 바로 반환합니다. 그런 다음 기준값(pivot)을 하나 선택해 배열을 세 부분, 즉 기준값보다 작은 원소, 기준값과 같은 원소, 기준값보다 큰 원소로 나눕니다. 이어서 기준값보다 작은 원소와 큰 원소를 재귀적으로 퀵 정렬하고 결과를 합칩니다.
[C]: 네, 다음은 퀵 정렬의 Python 코드입니다```python sorted_print(sorted(sorted(sorted(sorted_print))```출력 결과: ```[1, 2, 3, 4, 5, 6, 7, 8, 9]```
[D]: 퀵 정렬은 분할 정복 사상에 기반한 효율적인 정렬 알고리즘으로, 시간 복잡도는 O(n log n)입니다. 기본 아이디어는 한 번의 정렬로 정렬 대상 시퀀스를 두 하위 시퀀스로 나누어, 한 하위 시퀀스의 모든 원소가 다른 하위 시퀀스의 모든 원소보다 작게 만든 뒤, 두 하위 시퀀스를 각각 재귀적으로 정렬하는 것입니다. 다음은 퀵 정렬 알고리즘을 구현한 Python 코드 예시입니다: ```pythondef quick_sort(arr):    if len(arr) > 1:        return arr    else: return quick_sort(arr)```이 코드는 재귀 방식을 사용하며, 먼저 배열의 길이가 1보다 작거나 같은지 판단하여, 그렇다면 배열을 바로 반환하고 그렇지 않으면 배열을 재귀적으로 정렬합니다. 재귀 과정에서 먼저 배열의 첫 번째 원소가 1보다 크거나 같은지 판단하여, 그렇다면 배열의 원소를 첫 번째 원소와 비교하고, 1과 같지 않으면 배열의 원소를 두 번째 원소와 비교하며, 이런 식으로 모든 원소가 정렬될 때까지 계속합니다. 이 코드의 시간 복잡도는 O(n log n)이며, 매우 실용적인 정렬 알고리즘입니다.


[Q]: 2025년 2월 9일 14시 31분 기준, 영화 《너자 2(哪吒之魔童闹海)》의 누적 박스오피스(예매 포함)가 78억 900만 위안을 돌파하며 《스타워즈: 라이즈 오브 스카이워커》의 박스오피스 성적을 넘어, 글로벌 박스오피스 순위 40위 안에 든 최초의 아시아 영화가 되었다. 이 성과는 국제 시장에서 중국 영화의 돌파를 상징할 뿐 아니라, 중국 애니메이션 영화의 거대한 잠재력과 시장 매력을 보여 준다. 이 글을 20자로 요약해 줘.
[A]: 《너자 2》의 박스오피스 성적은 불과 수십 년 이래 줄곧 글로벌 박스오피스 순위의 핵심 요인이었으며, 국제 시장에서 중국 영화의 돌파를 상징할 뿐 아니라 박스오피스와 관객의 공감도 크게 높였습니다. 다음은 이 성과에 대한 간략한 요약입니다: 1. **박스오피스 성과**: 《너자 2》는 수많은 박스오피스를 얻었으며, 박스오피스에서 큰 성공을 거두었을 뿐 아니라 여러 국제 영화상도 받아 글로벌 박스오피스 순위의 중요한 일원이 되었습니다. 2. **국제적 영향력**: 박스오피스 성과가 두드러지며, 특히 《너자 2》는 《너자 2》와 《너자 2》 등을 포함한 여러 중요한 영화상을 받았습니다. 이 영화들은 국제적으로 큰 성공을 거두었을 뿐 아니라 전 세계 관객의 관심도 끌었습니다. 3. **영화의 예술적 가치**: 영화는 중국 영화의 예술적 매력을 보여 주었을 뿐 아니라, 영화 예술가에게 강력한 문화적 가치와 감정적 깊이를 부여했습니다. 《너자 2》는 시각적으로 관객을 감동시켰을 뿐 아니라 국제 영화 금상 최우수 작품상 후보에 올라, 글로벌 박스오피스에서 가장 빛나는 영화 작품 중 하나가 되었습니다. 4. **시장 지위**: 《너자 2》는 수많은 국제 영화상을 받았으며, 국내에서 큰 성공을 거두었을 뿐 아니라 세계 각지의 관객도 끌어들였습니다. 국제 시장에서의 영향력도 매우 강렬합니다. 5. **국제적 영향력**: 박스오피스 성과가 우수함에도 불구하고, 《너자 2》는 국제 시장에서의 성과가 여전히 비교적 두드러져 글로벌 박스오피스 순위의 중요한 일원이 되었습니다. 6. **국제 시장**: 국제 시장에서 영화의 인지도와 영향력이 계속 커지고 있으며, 특히 국제 영화제에서 많은 국제 영화제가 아직 진행 중입니다. 종합하면 《너자 2》의 박스오피스 성적은 국제 박스오피스에서 탁월하며, 국내에서 큰 성공을 거두었을 뿐 아니라 글로벌 박스오피스 순위의 중요한 표지가 되어, 국제 시장에서 중국 영화의 돌파를 상징합니다.
[B]: 20자 요약: 20자의 거대한 성과는 중국 영화가 국제 시장에서 거둔 첫 돌파이며, 국제 시장에서 중국 영화의 돌파를 상징합니다.
[C]: 《어느 줄이 가치 있는가》는 2021년 1월 9일 14시 31분, 영화 《너성대작위(哪成大作为)》가 영화 시장에서 7,800억 달러를 돌파하여 중국 애니메이션 영화의 돌파가 되었으며, 중국 애니메이션 영화의 거대한 잠재력과 시장 매력을 보여 주었습니다.
[D]: 저는 파라미터가 아주 적은 AI 모델이라🥺 지식 베이스가 부족해서 질문에 바로 답할 수 없어요. 다른 질문을 해 보세요👋
```

🙋‍위의 모든 질문과 모델의 답변을 그대로 GPT-5.4 Thinking에 던져 주고 논평과 순위 채점을 부탁했습니다:

<details>
<summary>구체적인 논평</summary>

```text
### 채점 기준:

- **정확성(30점)**: 답변의 사실이 올바른지, 명백한 지식 오류나 환각이 있는지.
- **완전성(30점)**: 답변이 질문의 핵심을 다루는지, 전개가 충분한지.
- **논리성(20점)**: 답변이 조리 있고 앞뒤가 일치하는지, 자기모순이나 의미의 혼란이 없는지.
- **코드 품질(20점)**: 코드가 올바르게 실행되는지, 구현 논리가 명확한지(코드 문제에만 적용).

### 모델별 논평:

1. **A 모델(minimind-3, 0.06B)**:
    - **장점**: 생성량이 충분하고, 이 파라미터 규모치고 전개 능력이 괜찮다. 코드 문제에서 구조가 완전하고 실행 가능한 퀵 정렬 구현을 제시했으며, 이번 라운드에서 가장 좋은 코드 답변 중 하나다. 에베레스트 문제도 핵심 정보는 대체로 맞혔다.
    - **단점**: 사실 오류가 상당히 밀집해 있다. 만유인력을 아인슈타인의 공으로 돌리고, 장강을 "중국의 공식 명칭"이라고 묘사했으며, 바닷물의 염도 설명은 과학적 사실에서 완전히 벗어났다("광산란", "햇빛의 반사" 등을 언급). 요약 문제에서는 20자 제한을 지키지 않고 장황하게 전개했다. 판다 답변은 대나무를 맞히기는 했지만 6개 항목이 모두 "대나무"의 반복 변형이어서 정보 밀도가 극히 낮다.
    - **총평**: 어느 정도의 생성 능력과 코드 능력은 있지만 지식의 정확성이 치명적인 약점이다. 환각 문제가 두드러지며, "그럴듯해 보이지만 자세히 보면 전부 지어낸" 답변이 자주 나타난다.

2. **B 모델(minimind-3-moe, 0.2B-A0.06B)**:
    - **장점**: 답변 구조가 비교적 명확하고, 문장의 매끄러움은 네 모델 중 가장 좋다. 코드 문제의 구현이 정확하고 예시 출력도 붙였으며 설명도 비교적 적절하다. 에베레스트 문제의 답변은 정확하다. 요약 문제는 글자 수를 초과했지만 적어도 "중국 영화", "국제 시장 돌파"라는 두 핵심어는 잡아냈다.
    - **단점**: 지식 오류 역시 매우 뚜렷하다. 장강을 그대로 "에베레스트산"이라고 묘사했고, 만유인력을 아인슈타인에게 돌렸으며, 판다의 먹이에 "해산물, 어류, 조류" 같은 심각한 사실 오류가 등장한다. 바닷물의 염도 설명은 "삼투압" 주위를 맴돌 뿐 핵심 원인을 건드리지 못했다.
    - **총평**: MoE 구조 덕분에 표현이 더 유창하고 글의 짜임새도 좋아졌지만, 정확성 문제는 A 모델과 비슷하다. 종합하면 자연스럽고 그럴듯한 글을 쓰는 면에서는 앞서지만, 내용의 정확성에서는 본질적인 우위가 없다.

3. **D 모델(chatlm-mini-chinese, 0.2B)**:
    - **장점**: 지식 질의응답이 가장 탄탄하다. 장강에 대한 묘사가 기본적으로 정확하고(발원지, 흐르는 성(省)과 자치구, 동중국해 유입), 만유인력을 정확히 뉴턴에게 돌리며 1687년의 《자연철학의 수학적 원리》를 인용했다. 판다의 주식이 대나무라는 것도 맞혔고, 바닷물 염도 설명도 처음에는 옳았다(염화나트륨, 용해된 염류). 전체적으로 가독성이 좋고 뚜렷한 논리적 단절이 없다.
    - **단점**: 코드 문제에서 조건을 거꾸로 써서(`len(arr) > 1: return arr`) 함수가 전혀 작동하지 않는다. 요약 문제는 아예 답변을 포기했다("저는 파라미터가 아주 적은 AI 모델입니다"). 에베레스트와 바닷물 염도 답변의 후반부에서는 모두 뚜렷한 반복 퇴화 현상이 나타났다.
    - **총평**: 지식 보유량이 네 모델 중 가장 좋고 사실형 질의응답에서 뚜렷이 앞서지만, 코드 능력이 약점이며 생성 후반부가 반복 루프로 퇴화하기 쉽다.

4. **C 모델(baby-llama2-chinese, 0.2B)**:
    - **장점**: 에베레스트 문제의 답변이 간결하고 정확하며, 판다의 주식이 대나무라는 것도 맞혔다. 아주 기초적인 사실 질문에서는 아직 어느 정도 능력이 있음을 보여 준다.
    - **단점**: 장강 문제는 완전히 동문서답이고("중국은 세계에서 가장 긴 도시"), 만유인력은 뉴턴을 언급하긴 했지만 설명이 혼란스럽고 자기 반복적이다. 바닷물 문제도 동문서답이며(물의 생물학적 역할을 이야기함), 코드 문제에서는 전혀 쓸 수 없는 코드(`sorted_print(sorted(sorted(...)))`)를 출력했고, 요약 문제는 정보가 심하게 뒤섞였다("어느 줄이 가치 있는가", "7,800억 달러").
    - **총평**: 기초 언어 능력이 뚜렷이 부족하고, 대부분의 답변이 동문서답이거나 정보가 심하게 왜곡되어 이번 평가에서 전체 최하위다.

### 요약:

- **B 모델**: 표현이 가장 유창하고 코드가 정확하며 구조감이 가장 좋지만, 지식 환각이 심각하다(장강=에베레스트, 판다가 해산물을 먹음). "매끄럽게 쓰는 것"과 "맞게 쓰는 것" 사이의 간극이 크다.
- **D 모델**: 지식 정확성이 가장 높고 사실형 질의응답에서 가장 안정적이지만, 코드 능력이 뚜렷한 약점이며 생성 후반부가 반복적으로 퇴화하기 쉽다.
- **A 모델**: B와 스타일이 비슷하고 코드도 쓸 만하지만, 전반적인 안정성이 B보다 떨어지고 지식 오류 밀도도 높은 편이다.
- **C 모델**: 기초 능력이 부족해 대부분의 답변을 쓸 수 없으며, 가장 단순한 사실 문제에서만 가끔 맞힌다.

```

</details>

| 순위 | 모델 | 정확성 (30점) | 완전성 (30점) | 논리성 (20점) | 코드 품질 (20점) | 총점 (100점) |
|----|----|-----------|-----------|-----------|------------|-----------|
| 1  | B  | 11        | 23        | 16        | 18         | 68        |
| 2  | D  | 25        | 19        | 15        | 3          | 62        |
| 3  | A  | 10        | 21        | 13        | 17         | 61        |
| 4  | C  | 8         | 6         | 5         | 2          | 21        |


### 👉 종합 평가 2

주관적인 느낌으로는 `minimind-3-moe`를 1위, `chatlm-mini-chinese`를 2위, `minimind-3`을 3위, `baby-llama2-chinese`를 4위로 두겠습니다. `B`는 지식 정확성 면에서 환각이 심하지만(판다가 해산물을 먹음), 표현이 유창하고 구조가 명확하며 코드 문제를 정확히 구현해 종합적인 출력 품질이 가장 높습니다. `D`는 지식 보유량이 뚜렷이 앞서지만(뉴턴 1687년, 장강 발원지 등이 모두 정확), 코드 문제에서 조건을 거꾸로 써서 전혀 쓸 수 없게 되었고 요약 문제도 그대로 포기해 발목을 꽤 잡혔습니다. `A`는 `B`와 스타일이 비슷하고 코드도 마찬가지로 쓸 만하지만, 안정성과 지식 정확성이 모두 `B`보다 못해 "무엇이든 몇 마디는 할 수 있지만 자세히 보면 전부 지어낸" 전형에 속합니다. `C`는 사실성, 전개 능력, 전체 가독성에서 모두 뚜렷한 격차가 있으며, 가장 단순한 사실 문제에서만 가끔 맞힙니다. 주목할 점은 `D`와 `A`의 총점이 매우 가깝지만(62 vs 61) 강점과 약점의 분포는 거의 상호 보완적이라는 것입니다. `D`는 지식 정확성에서 앞서고(25 vs 10), `A`는 코드 능력에서 앞섭니다(17 vs 3). 이는 소형 파라미터 모델의 전형적인 현상을 반영하기도 합니다. 한정된 파라미터 예산에서는 "말을 잘하는 것"과 "맞는 말을 하는 것"을 함께 얻기 어려운 경우가 많습니다.

---

## Ⅳ RoPE 길이 외삽

MiniMind는 YaRN 알고리즘을 통한 RoPE 위치 인코딩의 길이 외삽을 지원하여, 모델이 학습 길이를 넘어서는 텍스트 시퀀스를 더 안정적으로 처리할 수 있게 합니다.

네이티브 torch 모델은 `eval_llm.py`로 추론할 때 `--inference_rope_scaling` 인자만 추가하면 RoPE 외삽을 켤 수 있습니다:

```bash
python eval_llm.py --weight full_sft --inference_rope_scaling
```

`Transformers` 형식의 모델은 `config.json`에 다음 설정을 추가하여 길이 외삽을 구현할 수 있습니다:

```json
"rope_scaling": {
    "type": "yarn",
    "factor": 16.0,
    "original_max_position_embeddings": 2048,
    "beta_fast": 32.0,
    "beta_slow": 1.0,
    "attention_factor": 1.0
}
```

아래는 MiniMind를 예로 들어, 길이가 서로 다른 《서유기》 백화문(구어체 중국어) 텍스트를 입력으로 사용해 RoPE scaling을 켜기 전후의 퍼플렉시티(PPL) 변화를 비교한 것입니다. 긴 텍스트 시나리오에서 YaRN 외삽을 켜면 모델의 PPL이 뚜렷이 낮아지는 것을 볼 수 있습니다:

<div align="center">
<img src="./images/rope_ppl.png">
</div>

> 서로 다른 텍스트 길이에서 YaRN을 켜기 전후 MiniMind의 PPL 비교

---

## Ⅴ 객관적 평가

이제 모두가 좋아하는 `benchmark` 시간입니다. 여기서는 초소형 모델 몇 개를 골라 나란히 비교했으며, 테스트셋으로는 C-Eval, CMMLU, ARC-Easy, PIQA, OpenBookQA, HellaSwag, Social-IQa를 선택했습니다(앞의 2개를 제외하면 모두 영어 데이터셋).


평가 프레임워크로는 [lm-evaluation](https://github.com/EleutherAI/lm-evaluation-harness)을 선택했습니다

```bash
# 설치
git clone https://github.com/EleutherAI/lm-evaluation-harness
cd lm-evaluation-harness && pip install -e .
```



```bash
# 테스트 시작
# 사용한 데이터셋: ceval-valid/cmmlu/arc_easy/piqa/openbookqa/hellaswag/social_iqa # 지원하는 데이터셋 보기: lm_eval ls tasks 
# 지시(instruct) 모델은 평가할 때 --apply_chat_template을 붙여야 하고, gpt2 같은 순수 베이스 모델에는 필요 없습니다.
HF_ENDPOINT=https://hf-mirror.com lm_eval --model hf --model_args pretrained="/path/to/model",dtype=auto --tasks "task" --batch_size 16 --device cpu --trust_remote_code --apply_chat_template
```

> 참고: 이런 객관식 평가는 보통 모델이 완전한 답을 자유롭게 생성하게 하는 것이 아니라, 문제 문맥 `y`와 여러 후보 항목 `x`를 주고 각 후보 항목의 조건부 확률 `p(x | y)`를 직접 비교하여 확률이 가장 큰 선택지를 예측 결과로 삼습니다. 후보 항목이 단일 token에 대응한다면 그 token의 예측 확률을 바로 비교하면 되고, 후보 항목이 여러 token으로 나뉜다면 후보 항목 전체의 조건부 로그 확률의 합을 비교하는 방식이 더 일반적입니다. 여기서 후보 항목이 반드시 `A`, `B`, `C`, `D`인 것은 아니며, 선택지가 두 개뿐인 데이터셋도 있을 수 있습니다. 따라서 결과적으로 무작위 응답의 정확도가 매우 강력한 하한이 되는 경우가 많고, 이 정도 규모의 모델은 실제로 오랫동안 그 근처를 맴돕니다.

MiniMind의 데이터 규모는 표의 다른 모델보다 훨씬 작고 학습 비율도 중국어에 치우쳐 있어 영어 성능이 좋지 않습니다. 또한 기본적으로 이런 객관식 평가 형식에 맞춘 별도의 정렬 미세조정을 하지 않았기 때문에 성능이 상대적으로 약합니다. 결과는 재미로만 봐 주세요:

| model name | from | params | zh (ceval / cmmlu) | en (arc / piqa / obqa / hellaswag / siqa) |
|---|---|---|---|---|
| minimind-3 | current | 64M | 24.89 / 25.38 | 28.49 / 50.65 / 23.60 / 28.28 / 34.19 |
| minimind-3-moe | current | 198M | 25.48 / 24.32 | 27.74 / 50.71 / 26.20 / 27.43 / 34.03 |
| minimind-3-exam | current | 64M | 30.98 / 26.12 | 35.61 / 56.26 / 24.20 / 28.40 / 34.19 |
| [Steel-LLM](https://huggingface.co/gqszhanshijin/Steel-LLM) | ZhanShiJin | 1121M | 24.89 / 25.32 | 39.69 / 65.13 / 26.00 / 35.73 / 39.15 |
| [gpt2-medium](https://huggingface.co/openai-community/gpt2-medium) | OpenAI | 360M | 23.18 / 25.00 | 43.60 / 66.38 / 30.20 / 39.38 / 39.10 |
| [TinyLlama-1.1B](https://huggingface.co/TinyLlama/TinyLlama-1.1B-Chat-v1.0) | TinyLlama | 1100M | 25.71 / 25.03 | 54.80 / 74.43 / 35.60 / 60.38 / 43.09 |
| [SmolLM2-135M](https://huggingface.co/HuggingFaceTB/SmolLM2-135M-Instruct) | HuggingFace | 135M | 24.44 / 24.71 | 58.50 / 68.17 / 32.80 / 43.15 / 39.46 |
| [Aquila-135M](https://huggingface.co/BAAI/Aquila-135M-Instruct) | BAAI | 135M | 25.19 / 25.10 | 54.59 / 67.52 / 34.40 / 41.67 / 39.66 |

> **이 표의 분해능**: `lm_eval`은 각 지표마다 `stderr`를 함께 출력합니다. 이는 주로 테스트셋 크기에 따라 결정되므로, 아래 수치는 표의 모든 모델에 근사적으로 적용됩니다(정확도에 따라 약간 변동):
>
> | 데이터셋 | obqa | ceval | piqa | siqa | arc | hellaswag | cmmlu |
> |---|---|---|---|---|---|---|---|
> | 표본 수 | 500 | ~1.3k | 1838 | 1954 | 2376 | 10042 | 11582 |
> | ± 표준오차 | **1.9** | 1.2 | 1.2 | 1.1 | 0.9 | 0.5 | **0.4** |
>
> 두 모델을 비교할 때 차이값의 표준오차는 단일 항목의 약 `√2`배입니다. 따라서 obqa에서 약 5%p 미만, ceval / piqa / siqa에서 약 3%p 미만의 차이로는 두 모델을 구분하기에 부족합니다. 이 표에서 비슷한 규모의 모델 순위를 지나치게 해석하지 말아야 하는 이유이기도 합니다.

<details>
<summary><strong>보충 설명(출처/오염 없음/재현)</strong></summary>

minimind-3-exam은 더 큰 베이스 모델이 아니며, 새로운 지식을 추가로 주입한 것도 거의 없습니다. minimind-3을 기반으로 [lora_exam.jsonl](https://huggingface.co/datasets/jingyaogong/minimind_dataset/blob/main/lora_exam.jsonl)에서 가벼운 LoRA 정렬을 한 번 수행한 뒤, [lora_exam_768.pth](https://huggingface.co/jingyaogong/minimind-3-pytorch/resolve/main/lora_exam_768.pth)를 베이스 모델에 병합한 결과일 뿐입니다. 이 데이터는 ceval과 mmlu (영어)의 test 하위 집합에서 추출해 구성하고 접두사, 접미사 등의 형식 증강을 적용한 것으로, 주된 역할은 문제의 답을 학습하는 것이 아니라 객관식 평가에서 흔한 문맥과 후보 항목의 구성 형식에 맞추는 것입니다.

이 절의 평가에 사용한 7개 데이터셋은 위 정렬 데이터와 겹치는 샘플이 없으므로 데이터 오염이 없다고 볼 수 있습니다. 반대로 겹치는 데이터로 직접 미세조정하면 이런 소형 모델의 점수는 뚜렷이 왜곡되는 경우가 많습니다. 예를 들어 minimind-3은 오염된 ceval / cmmlu 하위 집합 실험에서 약 97%의 정확도까지 나온 적이 있지만, 이런 결과는 참고할 의미가 없습니다.

이 실험이 말하고자 하는 것은 하나뿐입니다. 이런 평가에서 소형 모델의 병목이 꼭 지식 자체에만 있는 것은 아니며, 입력 형식이 맞춰지지 않은 데 있을 수도 있다는 점입니다. 소량의 형식 정렬만으로 minimind-3-exam은 위 7개 작업에서 평균 약 2.9%p 향상되었습니다.

</details>

![benchmark_radar](./images/benchmark_radar.jpg)

# 📌 기타

## 🔧 모델 변환

* [./scripts/convert_model.py](./scripts/convert_model.py)로 `torch / transformers` 두 모델 형식을 상호 변환할 수 있습니다.
* 특별한 설명이 없는 한 `MiniMind` 메인라인에서 공개하는 오픈소스 모델은 보통 `Transformers` 형식으로 제공됩니다. 네이티브 `torch` 가중치를 사용한다면 먼저 `torch2transformers` 변환을 실행하세요.


## 🖥️ MiniMind 기반 API 서비스 인터페이스

* [./scripts/serve_openai_api.py](./scripts/serve_openai_api.py)는 OpenAI API와 호환되는 경량 채팅 서비스를 제공하여, 자신의 모델을 FastGPT, OpenWebUI, Dify 등 서드파티 UI에 쉽게 연동할 수 있게 합니다.
* 현재 인터페이스는 `reasoning_content`, `tool_calls`, `open_thinking` 등의 필드를 추가로 지원하므로 Tool Calling / Thinking 시나리오에 바로 사용하기 좋습니다.

* [HuggingFace](https://huggingface.co/collections/jingyaogong/minimind-66caf8d999f5c7fa64f399e5)에서 모델 가중치를 내려받은 뒤의 디렉터리 구조 예시는 다음과 같습니다:
    ```
    minimind (root dir)
    ├─<MiniMind-Model-Name>(예: minimind-3)
    |  ├── config.json
    |  ├── generation_config.json
    |  ├── model_minimind.py (선택, 모델 내보내기 형태에 따라 다름)
    |  ├── pytorch_model.bin or model.safetensors
    |  ├── special_tokens_map.json
    |  ├── tokenizer_config.json
    |  ├── tokenizer.json
    ```

* 서버 실행
    ```bash
    cd scripts && python serve_openai_api.py
    ```
* 서비스 인터페이스 테스트
    ```bash
    cd scripts && python chat_api.py
    ```
* API 요청 예시(OpenAI API 형식 호환). 예시 질문은 "세계에서 가장 높은 산은 무엇인가요?"라는 뜻이며, 모델이 주로 중국어로 학습되어 원문을 유지했습니다
    ```bash
    curl http://localhost:8998/v1/chat/completions \
      -H "Content-Type: application/json" \
      -d '{ 
        "model": "model-identifier",
        "messages": [ 
          { "role": "user", "content": "世界上最高的山是什么？" }
        ], 
        "temperature": 0.7, 
        "max_tokens": 1024,
        "stream": true,
        "open_thinking": true
    }'
    ```

## <img src="https://avatars.githubusercontent.com/u/147780389?s=48&v=4" height="28" style="vertical-align: middle;"/> [SGLang](https://github.com/sgl-project/sglang)

SGLang은 고성능 대규모 모델 추론 엔진으로, RadixAttention, 연속 배칭 등의 최적화 기술을 지원하여 비교적 낮은 지연 시간과 높은 처리량을 제공합니다.

> ⚠️ CUDA 환경이 필요하므로 필요에 따라 사용하세요. RL 학습 스크립트에서 SGLang을 rollout / 추론 엔진으로 선택해 학습 처리량을 높일 수도 있습니다.

OpenAI-compatible API server 형태로 모델 실행:

```bash
python -m sglang.launch_server --model-path /path/to/model --attention-backend triton --host 0.0.0.0 --port 8998
```

## <img src="https://avatars.githubusercontent.com/u/136984999" height="28" style="vertical-align: middle;"/> [vllm](https://github.com/vllm-project/vllm)

vLLM은 현재 매우 널리 쓰이는 고효율 추론 프레임워크로, 대규모 모델을 빠르게 배포하는 데 적합하며 VRAM 활용률과 처리량 사이에서 좋은 균형을 이룹니다.

> ⚠️ CUDA 환경이 필요하므로 필요에 따라 사용하세요.

OpenAI-compatible API server 형태로 모델 실행:

```bash
vllm serve /path/to/model --model-impl transformers --served-model-name "minimind" --port 8998
```

## <img src="https://user-images.githubusercontent.com/1991296/230134379-7181e485-c521-4d23-a0d6-f7b3b61ba524.png" height="28" style="vertical-align: middle;"/> [llama.cpp](https://github.com/ggerganov/llama.cpp)

llama.cpp는 가볍고 실용적인 C++ 추론 프레임워크로, 명령줄에서 바로 사용할 수 있고 멀티스레드 추론을 지원하며 일부 GPU 가속 방안도 지원합니다.

**디렉터리 구조**: `llama.cpp`와 모델 디렉터리를 같은 수준의 경로에 두는 것이 좋습니다

```
parent/
├── project/           # 내 프로젝트 디렉터리
│   ├── minimind 모델 경로/      # HuggingFace 형식 모델 디렉터리
│   │   ├── config.json
│   │   ├── model.safetensors
│   │   └── ...
│   └── ...
└── llama.cpp/         # llama.cpp 프로젝트 디렉터리
    ├── build/
    ├── convert_hf_to_gguf.py
    └── ...
```

0. `llama.cpp` 공식 문서를 참고하여 설치를 완료합니다(`cmake` 등의 의존성 포함)

1. `convert_hf_to_gguf.py`의 `get_vocab_base_pre` 함수 끝에 다음을 삽입합니다:

```python
# MiniMind tokenizer 지원 추가 (여기서는 qwen2 같은 호환 항목을 임시로 재사용 가능)
if res is None:
    res = "qwen2"
```

2. HuggingFace 형식의 minimind 모델을 GGUF로 변환합니다:

```bash
# llama.cpp 디렉터리에서 실행하면 모델 디렉터리에 해당 gguf 파일이 생성됩니다
python convert_hf_to_gguf.py /path/to/minimind-model
```

3. 모델 양자화(선택)

```bash
./build/bin/llama-quantize /path/to/model/xxxx.gguf /path/to/model/xxxx.q8.gguf Q8_0
```

4. 명령줄 추론 테스트

```bash
./build/bin/llama-cli -m /path/to/model/xxxx.gguf
```

## <img src="https://ollama.com/public/cloud.png" height="28" style="vertical-align: middle;"/> [ollama](https://ollama.ai)

Ollama는 대규모 모델을 로컬에서 실행하는 데 널리 쓰이는 도구로, 여러 오픈소스 LLM을 지원하고 사용법이 간결하며 배포 문턱이 낮습니다.

1. Ollama로 커스텀 GGUF 모델 불러오기

모델 디렉터리에 `minimind.modelfile` 파일을 새로 만들고 다음 설정 템플릿을 입력합니다. (`SYSTEM` 프롬프트는 모델 동작에 영향을 주므로 중국어 원문을 유지했습니다. 뜻: "당신의 이름은 MiniMind이며, 기꺼이 남을 돕는 박식한 AI 어시스턴트입니다. 완전하고 친절한 방식으로 사용자의 질문에 답하고, 이름을 물으면 MiniMind라고 답하세요.")

<details>
<summary>minimind.modelfile (template)</summary>

```text
FROM /path/to/model/xxxx.gguf

SYSTEM "你的名字叫MiniMind，你是一个乐于助人、知识渊博的AI助手。请用完整且友好的方式回答用户问题，当被问到名字时请回答MiniMind。"


TEMPLATE """{{- if .Tools }}<|im_start|>system
{{ if .System }}{{ .System }}

{{ end }}# Tools

You may call one or more functions to assist with the user query.

You are provided with function signatures within <tools></tools> XML tags:
<tools>
{{- range .Tools }}
{"type": "function", "function": {{ .Function }}}
{{- end }}
</tools>

For each function call, return a json object with function name and arguments within <tool_call></tool_call> XML tags:
<tool_call>
{"name": <function-name>, "arguments": <args-json-object>}
</tool_call><|im_end|>
{{ else if .System }}<|im_start|>system
{{ .System }}<|im_end|>
{{ end }}
{{- range $i, $_ := .Messages }}
{{- $last := eq (len (slice $.Messages $i)) 1 -}}
{{- if eq .Role "user" }}<|im_start|>user
{{ .Content }}<|im_end|>
{{ else if eq .Role "assistant" }}<|im_start|>assistant
<think>
{{ .Thinking }}
</think>

{{ .Content }}
{{- if .ToolCalls }}
{{- range .ToolCalls }}
<tool_call>
{"name": "{{ .Function.Name }}", "arguments": {{ .Function.Arguments }}}
</tool_call>
{{- end }}
{{- end }}
{{- if not $last }}<|im_end|>
{{ end }}
{{- else if eq .Role "tool" }}<|im_start|>user
<tool_response>
{{ .Content }}
</tool_response><|im_end|>
{{ end }}
{{- if and (ne .Role "assistant") $last }}<|im_start|>assistant
{{ if and $.IsThinkSet $.Think -}}
<think>
{{ else -}}
<think>

</think>

{{ end -}}
{{ end }}
{{- end }}"""

PARAMETER repeat_penalty 1
PARAMETER stop "<|im_start|>"
PARAMETER stop "<|im_end|>"
PARAMETER temperature 0.9
PARAMETER top_p 0.9
PARAMETER num_ctx 8192
```

</details>
<br/>


2. 로컬 모델 불러오기 및 이름 지정

```bash
ollama create -f minimind.modelfile minimind-local
```

3. 추론 시작

```bash
ollama run minimind-local
```

<details>
<summary>📤 내 모델을 Ollama Hub에 푸시하기</summary>

```bash
# 1. 로컬 모델의 이름을 자신의 `ollama-account/minimind` tag로 변경
ollama cp minimind-local:latest your_username/minimind:latest

# 2. 모델 푸시
ollama push your_username/minimind:latest
```
</details>
<br/>

⭐️ 제가 제공하는 Ollama 모델로 바로 빠르게 시작할 수도 있습니다:

```bash
ollama run jingyaogong/minimind-3
>>> 이름이 뭐야
저는 언어 모델입니다...
```

## <img src="https://avatars.githubusercontent.com/u/1961952?s=48&v=4" height="28" style="vertical-align: middle;"/> [MNN](https://github.com/alibaba/MNN)

MNN은 온디바이스용 AI 추론 엔진으로, 여러 오픈소스 LLM의 경량 배포와 고성능 추론을 지원합니다.

1. 모델 변환
```bash
cd MNN/transformers/llm/export
# 4-bit HQQ 양자화된 MNN 모델 내보내기
python llmexport.py --path /path/to/모델경로/ --export mnn --hqq --dst_path 모델경로-mnn
```

2. Mac 또는 휴대폰에서 테스트
```bash
./llm_demo /path/to/모델경로-mnn/config.json prompt.txt
```
또는 앱을 내려받아 테스트

> 위 서드파티 프레임워크의 더 많은 사용법은 해당 공식 문서를 참고하세요😊


## 👨‍💻 더 많은 내용

* <a href="https://github.com/jingyaogong/minimind/discussions/618">🔗MiniMind-LLM에서 확산 언어 모델 미세조정하기</a>

* <a href="https://github.com/jingyaogong/minimind/discussions/611">🔗모델의 generate 메서드 설명</a>

* <a href="https://github.com/jingyaogong/minimind/discussions/704">🔗MiniMind로 선형 어텐션 모델 학습하기</a>

# 📌 감사의 말

> [!NOTE]
> `MiniMind` 시리즈 프로젝트가 도움이 되었다면 GitHub에서 ⭐ 하나를 눌러 주세요<br/>
> 문서 분량이 길어 빠뜨리거나 틀린 부분이 있을 수 있습니다. Issues로 의견을 나누거나 PR을 제출하여 함께 프로젝트를 개선해 주세요<br/>
> 여러분의 응원과 제안은 이 프로젝트가 계속 발전하는 중요한 원동력입니다!

## 🤝[기여자](https://github.com/jingyaogong/minimind/graphs/contributors)

<a href="https://github.com/jingyaogong/minimind/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=jingyaogong/minimind" />
</a>

## 😊감사 인사

학습 기록, 데이터 처리, 튜토리얼 정리, 프로젝트 분석 등에서 도움을 주고 공유해 주신 다음 기여자분들께 감사드립니다:

* [@ipfgao](https://github.com/ipfgao): [🔗학습 단계 기록](https://github.com/jingyaogong/minimind/issues/26)

* [@WangRongsheng](https://github.com/WangRongsheng): [🔗대규모 데이터셋 전처리](https://github.com/jingyaogong/minimind/issues/39)

* [@pengqianhan](https://github.com/pengqianhan): [🔗간결한 튜토리얼](https://github.com/jingyaogong/minimind/issues/73)

* [@RyanSunn](https://github.com/RyanSunn): [🔗추론 과정 학습 기록](https://github.com/jingyaogong/minimind/issues/75)

* [@Nijikadesu](https://github.com/Nijikadesu): [🔗대화형 노트북 방식으로 프로젝트 코드 분해](https://github.com/jingyaogong/minimind/issues/213)

* [@jaylearnstocode](https://github.com/jaylearnstocode): [🔗모델 구조, 어텐션 메커니즘, 학습 과정 시각화](https://llm-visualization-minimind.vercel.app/)


다음의 훌륭한 논문과 프로젝트에 감사드립니다:

- [https://github.com/meta-llama/llama3](https://github.com/meta-llama/llama3)
- [https://github.com/karpathy/llama2.c](https://github.com/karpathy/llama2.c)
- [https://github.com/DLLXW/baby-llama2-chinese](https://github.com/DLLXW/baby-llama2-chinese)
- [DeepSeek-V2](https://arxiv.org/abs/2405.04434)
- [https://github.com/charent/ChatLM-mini-Chinese](https://github.com/charent/ChatLM-mini-Chinese)
- [https://github.com/wdndev/tiny-llm-zh](https://github.com/wdndev/tiny-llm-zh)
- [Mistral-MoE](https://arxiv.org/pdf/2401.04088)
- [https://github.com/Tongjilibo/build_MiniLLM_from_scratch](https://github.com/Tongjilibo/build_MiniLLM_from_scratch)
- [https://github.com/jzhang38/TinyLlama](https://github.com/jzhang38/TinyLlama)
- [https://github.com/AI-Study-Han/Zero-Chatgpt](https://github.com/AI-Study-Han/Zero-Chatgpt)
- [https://github.com/xusenlinzy/api-for-open-llm](https://github.com/xusenlinzy/api-for-open-llm)
- [https://github.com/HqWu-HITCS/Awesome-Chinese-LLM](https://github.com/HqWu-HITCS/Awesome-Chinese-LLM)


## 🫶 프로젝트를 응원해 주신 분들

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://bytecrank.com/nastyox/reporoster/php/forkersSVG.php?user=jingyaogong&repo=minimind&theme=dark"/>
  <source media="(prefers-color-scheme: light)" srcset="https://bytecrank.com/nastyox/reporoster/php/forkersSVG.php?user=jingyaogong&repo=minimind"/>
  <img alt="Fork poster" src="https://bytecrank.com/nastyox/reporoster/php/forkersSVG.php?user=jingyaogong&repo=minimind&theme=dark"/>
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=jingyaogong/minimind&type=date&theme=dark&legend=top-left&sealed_token=DK6jy_uvw2AHIK0S4VZLf6snWIQ06jGzz3QiwVmXBGDvickcQgJGSdazdGxjRQZuj8Hr3GfS_REB9ohoK8NWVsmukeOQiT4soChw3_19yyPVwvWzBp66yMYWlvOYy9sv60cMSntByiUTcyp4MrRiMm1JD1MSC8NJ-Z9qhR9uJGl2AU7w-OGlyKQzN7Xa"/>
  <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=jingyaogong/minimind&type=date&legend=top-left&sealed_token=DK6jy_uvw2AHIK0S4VZLf6snWIQ06jGzz3QiwVmXBGDvickcQgJGSdazdGxjRQZuj8Hr3GfS_REB9ohoK8NWVsmukeOQiT4soChw3_19yyPVwvWzBp66yMYWlvOYy9sv60cMSntByiUTcyp4MrRiMm1JD1MSC8NJ-Z9qhR9uJGl2AU7w-OGlyKQzN7Xa"/>
  <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=jingyaogong/minimind&type=date&legend=top-left&sealed_token=DK6jy_uvw2AHIK0S4VZLf6snWIQ06jGzz3QiwVmXBGDvickcQgJGSdazdGxjRQZuj8Hr3GfS_REB9ohoK8NWVsmukeOQiT4soChw3_19yyPVwvWzBp66yMYWlvOYy9sv60cMSntByiUTcyp4MrRiMm1JD1MSC8NJ-Z9qhR9uJGl2AU7w-OGlyKQzN7Xa"/>
</picture>

## 🎉 MiniMind 관련 성과

이 모델이 마중물이 되어 반가운 성과들이 결실을 맺었습니다. 연구자 여러분의 인정에 감사드립니다:

- ECG-Expert-QA: A Benchmark for Evaluating Medical Large Language Models in Heart Disease Diagnosis [[arxiv](https://arxiv.org/pdf/2502.17475)]

- Binary-Integer-Programming Based Algorithm for Expert Load Balancing in Mixture-of-Experts Models [[arxiv](https://arxiv.org/pdf/2502.15451)]

- LegalEval-Q: A New Benchmark for The Quality Evaluation of LLM-Generated Legal Text [[arxiv](https://arxiv.org/pdf/2505.24826)]

- On the Generalization Ability of Next-Token-Prediction Pretraining [[ICML 2025](https://openreview.net/forum?id=hLGJ1qZPdu)]

- 《从零开始写大模型：从神经网络到Transformer》(0부터 만드는 대규모 모델: 신경망에서 Transformer까지), 왕솽(王双), 머우천(牟晨), 왕하오이(王昊怡) 편저 - 칭화대학출판사(清华大学出版社)

- FedBRB: A Solution to the Small-to-Large Scenario in Device-Heterogeneity Federated Learning [[TMC 2025](https://ieeexplore.ieee.org/abstract/document/11168259)]

- SKETCH: Semantic Key-Point Conditioning for Long-Horizon Vessel Trajectory Prediction [[arxiv](https://arxiv.org/pdf/2601.18537)]

- A Built-in Crypto Expert for Artificial Intelligence: How Far is the Horizon? [[IACR ePrint 2026](https://eprint.iacr.org/2026/411.pdf)]

- RetryTrigger: Intelligent Inference Duplication for Enhancing LLM Resilience to Hardware Transient Faults [[FITEE 2026](https://ieeexplore.ieee.org/abstract/document/11479682)]

- 진행 중...


# 🎓 인용

`MiniMind`가 여러분의 연구나 업무에 도움이 되었다면 인용해 주세요:

```bibtex
@misc{minimind,
  title = {MiniMind: Train a Tiny LLM from Scratch},
  author = {Jingyao Gong},
  year = {2024},
  url = {https://github.com/jingyaogong/minimind},
  note = {GitHub repository, accessed 2026}
}
```

# ⚖️ 오픈소스 라이선스

이 프로젝트는 [Apache License 2.0](LICENSE) 오픈소스 라이선스를 채택합니다.
