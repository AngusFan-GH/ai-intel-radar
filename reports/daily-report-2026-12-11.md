# AI 情报雷达日报（2026-12-11）

当前展示池累计 246 条事件。日报已改成按厂商合并展示，并补充“摘要 / 推荐理由 / 关键信号”，帮助快速判断什么值得继续点开。

数据概况： 厂商新品 3 条； 新模型 117 条； 新开源项目 106 条； 其他观察 20 条。

## 厂商新品（3）

### 月之暗面（1 条重点）

- [Moonshot Kimi K3.1 Pro API: pricing, fine-tuning and code](https://www.together.ai/blog/kimi-k3-1-pro-api)
  - 中文说明：主体：月之暗面；事件类型：产品发布；来源：官方资讯源；评分：54.18；标签：编程、基础设施。
  - 摘要：这是一项新的 API / 服务能力更新，重点在于更快、更便宜或更易接入的调用方式。
  - 推荐理由：来自官方发布面，可信度比二手转述更高
  - 关键信号：信号来源：官方 RSS；主题更偏 API / 服务能力。
  - 原文摘要：Kimi K3.1 Pro API on Together AI: $2.00 per 1M input tokens, $10.00 per 1M output, 1M-token context. Job costs, tested API code and fine-tuning options.

### Together AI（1 条重点）

- [Introducing preemptible compute: the same compute, half the price](https://www.together.ai/blog/introducing-preemptible-compute-the-same-compute-half-the-price)
  - 中文说明：主体：Together AI；事件类型：产品发布；来源：官方资讯源；评分：51.00；标签：未打标签。
  - 摘要：这是官方发布源中的一条更新，核心内容是：Together GPU Clusters now supports preemptible compute: the same GPU capacity at a flat 50% of the on-demand rate, with…
  - 推荐理由：来自官方发布面，可信度比二手转述更高
  - 关键信号：信号来源：官方 RSS。
  - 原文摘要：Together GPU Clusters now supports preemptible compute: the same GPU capacity at a flat 50% of the on-demand rate, with a five-minute drain window.

### Qwen（1 条重点）

- [Qwen3 TTS is now available on Together AI](https://www.together.ai/blog/qwen3-tts)
  - 中文说明：主体：Qwen；事件类型：产品发布；来源：官方资讯源；评分：51.00；标签：语音。
  - 摘要：这是官方发布源中的一条更新，核心内容是：Qwen3 TTS is now available on Together AI. Keep one voice across your product, change its tone with a plain-language in…
  - 推荐理由：来自官方发布面，可信度比二手转述更高
  - 关键信号：信号来源：官方 RSS。
  - 原文摘要：Qwen3 TTS is now available on Together AI. Keep one voice across your product, change its tone with a plain-language instruction and move it between 10 languages, with first audio…

## 新模型（117）

### Qwen（3 条重点）

- [Qwen/Qwen4-35B-A3B-FP8 updated](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)
  - 中文说明：主体：Qwen；事件类型：模型发布；来源：Hugging Face 模型流；评分：93.25；标签：base_model:Qwen/Qwen4-35B-A3B、base_model:quantized:Qwen/Qwen4-35B-A3B、endpoints_compatible、fp8、图像、image-text-to-text、license:apache-2.0、qwen4_moe、region:us、safetensors、transformers。
  - 摘要：`Qwen/Qwen4-35B-A3B-FP8` 的 Hugging Face 模型页最近发生了更新，通常对应新权重、量化版本、模型卡或可用性变化。 当前可见下载量约 156790，点赞约 923。
  - 推荐理由：模型分发页显示下载量约 156790；社区点赞约 923；这是模型层面的直接更新信号，不是二手媒体转述
  - 关键信号：标签：transformers / safetensors / qwen4_moe / image-text-to-text / base_model:Qwen/Qwen4-35B-A3B / base_model:quantized:Qwen/Qwen4-35B-A3B；下载量：156790；点赞：923；信号来源：Hugging Face 模型页
  - 原文摘要：tags=transformers, safetensors, qwen4_moe, image-text-to-text, base_model:Qwen/Qwen4-35B-A3B, base_model:quantized:Qwen/Qwen4-35B-A3B; downloads=156790; likes=923

- [Qwen/Qwen4-35B-A3B updated](https://huggingface.co/Qwen/Qwen4-35B-A3B)
  - 中文说明：主体：Qwen；事件类型：模型发布；来源：Hugging Face 模型流；评分：93.25；标签：endpoints_compatible、eval-results、图像、image-text-to-text、license:apache-2.0、qwen4_moe、region:us、safetensors、transformers。
  - 摘要：`Qwen/Qwen4-35B-A3B` 的 Hugging Face 模型页最近发生了更新，通常对应新权重、量化版本、模型卡或可用性变化。 当前可见下载量约 214555，点赞约 8098。
  - 推荐理由：模型分发页显示下载量约 214555；社区点赞约 8098；这是模型层面的直接更新信号，不是二手媒体转述
  - 关键信号：标签：transformers / safetensors / qwen4_moe / image-text-to-text / license:apache-2.0 / eval-results；下载量：214555；点赞：8098；信号来源：Hugging Face 模型页
  - 原文摘要：tags=transformers, safetensors, qwen4_moe, image-text-to-text, license:apache-2.0, eval-results; downloads=214555; likes=8098

- [Qwen/Qwen2-VL-2B-Instruct updated](https://huggingface.co/Qwen/Qwen2-VL-2B-Instruct)
  - 中文说明：主体：Qwen；事件类型：模型发布；来源：Hugging Face 模型流；评分：85.00；标签：arxiv:2308.12966、arxiv:2409.12191、base_model:Qwen/Qwen2-VL-2B、base_model:finetune:Qwen/Qwen2-VL-2B、conversational、deploy:azure、en、endpoints_compatible、图像、image-text-to-text、基础设施、license:apache-2.0、多模态、qwen2_vl、region:us、safetensors、text-generation-inference、transformers。
  - 摘要：`Qwen/Qwen2-VL-2B-Instruct` 的 Hugging Face 模型页最近发生了更新，通常对应新权重、量化版本、模型卡或可用性变化。 当前可见下载量约 880336，点赞约 530。
  - 推荐理由：模型分发页显示下载量约 880336；社区点赞约 530；这是模型层面的直接更新信号，不是二手媒体转述
  - 关键信号：标签：transformers / safetensors / qwen2_vl / image-text-to-text / multimodal / conversational；下载量：880336；点赞：530；信号来源：Hugging Face 模型页
  - 原文摘要：tags=transformers, safetensors, qwen2_vl, image-text-to-text, multimodal, conversational; downloads=880336; likes=530

### Mistral AI（3 条重点）

- [mistralai/Mistral-Multimodal-Embed-1B updated](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B)
  - 中文说明：主体：Mistral AI；事件类型：模型发布；来源：Hugging Face 模型流；评分：85.00；标签：arxiv:2611.40240、编程、contrastive、custom_code、embeddings、endpoints_compatible、feature-extraction、图像、image-text-retrieval、license:apache-2.0、mistral_contrastive、multilingual、多模态、region:us、safetensors、sentence-transformers、text-to-video-retrieval、transformers、视频、video-text-retrieval、zero-shot-classification。
  - 摘要：`mistralai/Mistral-Multimodal-Embed-1B` 的 Hugging Face 模型页最近发生了更新，通常对应新权重、量化版本、模型卡或可用性变化。 当前可见下载量约 12809，点赞约 914。
  - 推荐理由：模型分发页显示下载量约 12809；社区点赞约 914；这是模型层面的直接更新信号，不是二手媒体转述
  - 关键信号：标签：transformers / safetensors / mistral_contrastive / video-text-retrieval / text-to-video-retrieval / image-text-retrieval；下载量：12809；点赞：914；信号来源：Hugging Face 模型页
  - 原文摘要：tags=transformers, safetensors, mistral_contrastive, video-text-retrieval, text-to-video-retrieval, image-text-retrieval; downloads=12809; likes=914

- [mistralai/Leanstral-1.5-119B-A6B updated](https://huggingface.co/mistralai/Leanstral-1.5-119B-A6B)
  - 中文说明：主体：Mistral AI；事件类型：模型发布；来源：Hugging Face 模型流；评分：76.45；标签：base_model:finetune:mistralai/Leanstral-2603、base_model:mistralai/Leanstral-2603、license:apache-2.0、region:us、vllm。
  - 摘要：`mistralai/Leanstral-1.5-119B-A6B` 的 Hugging Face 模型页最近发生了更新，通常对应新权重、量化版本、模型卡或可用性变化。 当前可见下载量约 999，点赞约 229。
  - 推荐理由：模型分发页显示下载量约 999；社区点赞约 229；这是模型层面的直接更新信号，不是二手媒体转述
  - 关键信号：标签：vllm / base_model:mistralai/Leanstral-2603 / base_model:finetune:mistralai/Leanstral-2603 / license:apache-2.0 / region:us；下载量：999；点赞：229；信号来源：Hugging Face 模型页
  - 原文摘要：tags=vllm, base_model:mistralai/Leanstral-2603, base_model:finetune:mistralai/Leanstral-2603, license:apache-2.0, region:us; downloads=999; likes=229

- [mistralai/Leanstral-2603 updated](https://huggingface.co/mistralai/Leanstral-2603)
  - 中文说明：主体：Mistral AI；事件类型：模型发布；来源：Hugging Face 模型流；评分：73.60；标签：license:apache-2.0、region:us、vllm。
  - 摘要：`mistralai/Leanstral-2603` 的 Hugging Face 模型页最近发生了更新，通常对应新权重、量化版本、模型卡或可用性变化。 当前可见下载量约 196，点赞约 172。
  - 推荐理由：模型分发页显示下载量约 196；社区点赞约 172；这是模型层面的直接更新信号，不是二手媒体转述
  - 关键信号：标签：vllm / license:apache-2.0 / region:us；下载量：196；点赞：172；信号来源：Hugging Face 模型页
  - 原文摘要：tags=vllm, license:apache-2.0, region:us; downloads=196; likes=172

### 月之暗面（3 条重点）

- [moonshotai/Kimi-K3 updated](https://huggingface.co/moonshotai/Kimi-K3)
  - 中文说明：主体：月之暗面；事件类型：模型发布；来源：Hugging Face 模型流；评分：85.00；标签：8-bit、编程、compressed-tensors、conversational、custom_code、deploy:sagemaker、eval-results、feature-extraction、图像、image-text-to-text、kimi_k3、license:other、region:us、safetensors、transformers。
  - 摘要：`moonshotai/Kimi-K3` 的 Hugging Face 模型页最近发生了更新，通常对应新权重、量化版本、模型卡或可用性变化。 当前可见下载量约 472566，点赞约 11922。
  - 推荐理由：模型分发页显示下载量约 472566；社区点赞约 11922；这是模型层面的直接更新信号，不是二手媒体转述
  - 关键信号：标签：transformers / safetensors / kimi_k3 / feature-extraction / compressed-tensors / conversational；下载量：472566；点赞：11922；信号来源：Hugging Face 模型页
  - 原文摘要：tags=transformers, safetensors, kimi_k3, feature-extraction, compressed-tensors, conversational; downloads=472566; likes=11922

- [moonshotai/Kimi-K3.1-Pro updated](https://huggingface.co/moonshotai/Kimi-K3.1-Pro)
  - 中文说明：主体：月之暗面；事件类型：模型发布；来源：Hugging Face 模型流；评分：85.00；标签：8-bit、编程、compressed-tensors、conversational、custom_code、endpoints_compatible、eval-results、图像、image-text-to-text、kimi_k31、license:other、region:us、safetensors、text-generation、transformers。
  - 摘要：`moonshotai/Kimi-K3.1-Pro` 的 Hugging Face 模型页最近发生了更新，通常对应新权重、量化版本、模型卡或可用性变化。 当前可见下载量约 151218，点赞约 2055。
  - 推荐理由：模型分发页显示下载量约 151218；社区点赞约 2055；这是模型层面的直接更新信号，不是二手媒体转述
  - 关键信号：标签：transformers / safetensors / kimi_k31 / text-generation / compressed-tensors / conversational；下载量：151218；点赞：2055；信号来源：Hugging Face 模型页
  - 原文摘要：tags=transformers, safetensors, kimi_k31, text-generation, compressed-tensors, conversational; downloads=151218; likes=2055

- [moonshotai/Kimi-K2.5 updated](https://huggingface.co/moonshotai/Kimi-K2.5)
  - 中文说明：主体：月之暗面；事件类型：模型发布；来源：Hugging Face 模型流；评分：85.00；标签：arxiv:2602.02276、编程、compressed-tensors、conversational、custom_code、deploy:sagemaker、eval-results、feature-extraction、图像、image-text-to-text、kimi_k25、license:other、region:us、safetensors、transformers。
  - 摘要：`moonshotai/Kimi-K2.5` 的 Hugging Face 模型页最近发生了更新，通常对应新权重、量化版本、模型卡或可用性变化。 当前可见下载量约 268778，点赞约 2572。
  - 推荐理由：模型分发页显示下载量约 268778；社区点赞约 2572；这是模型层面的直接更新信号，不是二手媒体转述
  - 关键信号：标签：transformers / safetensors / kimi_k25 / feature-extraction / compressed-tensors / image-text-to-text；下载量：268778；点赞：2572；信号来源：Hugging Face 模型页
  - 原文摘要：tags=transformers, safetensors, kimi_k25, feature-extraction, compressed-tensors, image-text-to-text; downloads=268778; likes=2572

### MiniMax（3 条重点）

- [MiniMaxAI/MiniMax-H3 updated](https://huggingface.co/MiniMaxAI/MiniMax-H3)
  - 中文说明：主体：MiniMax；事件类型：模型发布；来源：Hugging Face 模型流；评分：85.00；标签：audio-to-audio-video、audio-video-generation、de、diffusers、en、es、fr、图像、image-text-to-audio-video、image-text-to-video、image-to-audio-video、image-to-video、license:other、minimax-h3、多模态、nl、reference-to-audio-video、region:us、safetensors、sv、synchronized-audio-video、text-to-audio-video、text-to-video、视频、video-to-audio-video、video-to-video、语音。
  - 摘要：`MiniMaxAI/MiniMax-H3` 的 Hugging Face 模型页最近发生了更新，通常对应新权重、量化版本、模型卡或可用性变化。 当前可见下载量约 5545429，点赞约 7129。
  - 推荐理由：模型分发页显示下载量约 5545429；社区点赞约 7129；这是模型层面的直接更新信号，不是二手媒体转述
  - 关键信号：标签：minimax-h3 / diffusers / safetensors / text-to-video / image-to-video / image-text-to-video；下载量：5545429；点赞：7129；信号来源：Hugging Face 模型页
  - 原文摘要：tags=minimax-h3, diffusers, safetensors, text-to-video, image-to-video, image-text-to-video; downloads=5545429; likes=7129

- [MiniMaxAI/MiniMax-M2 updated](https://huggingface.co/MiniMaxAI/MiniMax-M2)
  - 中文说明：主体：MiniMax；事件类型：模型发布；来源：Hugging Face 模型流；评分：85.00；标签：arxiv:2504.07164、arxiv:2509.06501、arxiv:2509.13160、编程、conversational、custom_code、deploy:azure、deploy:sagemaker、endpoints_compatible、eval-results、fp8、license:other、minimax_m2、region:us、safetensors、text-generation、transformers。
  - 摘要：`MiniMaxAI/MiniMax-M2` 的 Hugging Face 模型页最近发生了更新，通常对应新权重、量化版本、模型卡或可用性变化。 当前可见下载量约 95288，点赞约 1503。
  - 推荐理由：模型分发页显示下载量约 95288；社区点赞约 1503；这是模型层面的直接更新信号，不是二手媒体转述
  - 关键信号：标签：transformers / safetensors / minimax_m2 / text-generation / conversational / custom_code；下载量：95288；点赞：1503；信号来源：Hugging Face 模型页
  - 原文摘要：tags=transformers, safetensors, minimax_m2, text-generation, conversational, custom_code; downloads=95288; likes=1503

- [MiniMaxAI/MiniMax-M2.1 updated](https://huggingface.co/MiniMaxAI/MiniMax-M2.1)
  - 中文说明：主体：MiniMax；事件类型：模型发布；来源：Hugging Face 模型流；评分：85.00；标签：arxiv:2509.06501、编程、conversational、custom_code、deploy:azure、deploy:sagemaker、endpoints_compatible、eval-results、fp8、license:other、minimax_m2、region:us、safetensors、text-generation、transformers。
  - 摘要：`MiniMaxAI/MiniMax-M2.1` 的 Hugging Face 模型页最近发生了更新，通常对应新权重、量化版本、模型卡或可用性变化。 当前可见下载量约 12963，点赞约 1261。
  - 推荐理由：模型分发页显示下载量约 12963；社区点赞约 1261；这是模型层面的直接更新信号，不是二手媒体转述
  - 关键信号：标签：transformers / safetensors / minimax_m2 / text-generation / conversational / custom_code；下载量：12963；点赞：1261；信号来源：Hugging Face 模型页
  - 原文摘要：tags=transformers, safetensors, minimax_m2, text-generation, conversational, custom_code; downloads=12963; likes=1261

### DeepSeek（3 条重点）

- [deepseek-ai/DeepSeek-V4.1-Flash-1017 updated](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017)
  - 中文说明：主体：DeepSeek；事件类型：模型发布；来源：Hugging Face 模型流；评分：85.00；标签：8-bit、conversational、deepseek_v41、deploy:azure、deploy:sagemaker、endpoints_compatible、eval-results、fp8、图像、image-text-to-text、license:mit、region:us、safetensors、text-generation、transformers。
  - 摘要：`deepseek-ai/DeepSeek-V4.1-Flash-1017` 的 Hugging Face 模型页最近发生了更新，通常对应新权重、量化版本、模型卡或可用性变化。 当前可见下载量约 527811，点赞约 5725。
  - 推荐理由：模型分发页显示下载量约 527811；社区点赞约 5725；这是模型层面的直接更新信号，不是二手媒体转述
  - 关键信号：标签：transformers / safetensors / deepseek_v41 / text-generation / image-text-to-text / conversational；下载量：527811；点赞：5725；信号来源：Hugging Face 模型页
  - 原文摘要：tags=transformers, safetensors, deepseek_v41, text-generation, image-text-to-text, conversational; downloads=527811; likes=5725

- [deepseek-ai/DeepSeek-V4.1-Flash updated](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash)
  - 中文说明：主体：DeepSeek；事件类型：模型发布；来源：Hugging Face 模型流；评分：85.00；标签：8-bit、conversational、deepseek_v41、deploy:azure、deploy:sagemaker、endpoints_compatible、eval-results、fp8、图像、image-text-to-text、license:mit、region:us、safetensors、text-generation、transformers。
  - 摘要：`deepseek-ai/DeepSeek-V4.1-Flash` 的 Hugging Face 模型页最近发生了更新，通常对应新权重、量化版本、模型卡或可用性变化。 当前可见下载量约 518994，点赞约 4974。
  - 推荐理由：模型分发页显示下载量约 518994；社区点赞约 4974；这是模型层面的直接更新信号，不是二手媒体转述
  - 关键信号：标签：transformers / safetensors / deepseek_v41 / text-generation / image-text-to-text / conversational；下载量：518994；点赞：4974；信号来源：Hugging Face 模型页
  - 原文摘要：tags=transformers, safetensors, deepseek_v41, text-generation, image-text-to-text, conversational; downloads=518994; likes=4974

- [deepseek-ai/DeepSeek-V4-Flash-Vision-Exp updated](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-Vision-Exp)
  - 中文说明：主体：DeepSeek；事件类型：模型发布；来源：Hugging Face 模型流；评分：85.00；标签：8-bit、deepseek_v4、endpoints_compatible、eval-results、fp8、图像、image-text-to-text、license:mit、region:us、safetensors、text-generation、transformers。
  - 摘要：`deepseek-ai/DeepSeek-V4-Flash-Vision-Exp` 的 Hugging Face 模型页最近发生了更新，通常对应新权重、量化版本、模型卡或可用性变化。 当前可见下载量约 25104，点赞约 902。
  - 推荐理由：模型分发页显示下载量约 25104；社区点赞约 902；这是模型层面的直接更新信号，不是二手媒体转述
  - 关键信号：标签：transformers / safetensors / deepseek_v4 / text-generation / image-text-to-text / license:mit；下载量：25104；点赞：902；信号来源：Hugging Face 模型页
  - 原文摘要：tags=transformers, safetensors, deepseek_v4, text-generation, image-text-to-text, license:mit; downloads=25104; likes=902

### Zhipu AI（3 条重点）

- [zai-org/GLM-5.3-Flash updated](https://huggingface.co/zai-org/GLM-5.3-Flash)
  - 中文说明：主体：Zhipu AI；事件类型：模型发布；来源：Hugging Face 模型流；评分：85.00；标签：arxiv:2602.15763、conversational、deploy:azure、deploy:sagemaker、en、endpoints_compatible、eval-results、fp8、glm5_next、图像、image-text-to-text、license:mit、region:us、safetensors、transformers、zh。
  - 摘要：`zai-org/GLM-5.3-Flash` 的 Hugging Face 模型页最近发生了更新，通常对应新权重、量化版本、模型卡或可用性变化。 当前可见下载量约 5248443，点赞约 3275。
  - 推荐理由：模型分发页显示下载量约 5248443；社区点赞约 3275；这是模型层面的直接更新信号，不是二手媒体转述
  - 关键信号：标签：transformers / safetensors / glm5_next / image-text-to-text / conversational / en；下载量：5248443；点赞：3275；信号来源：Hugging Face 模型页
  - 原文摘要：tags=transformers, safetensors, glm5_next, image-text-to-text, conversational, en; downloads=5248443; likes=3275

- [zai-org/GLM-5.3 updated](https://huggingface.co/zai-org/GLM-5.3)
  - 中文说明：主体：Zhipu AI；事件类型：模型发布；来源：Hugging Face 模型流；评分：85.00；标签：arxiv:2602.15763、conversational、deploy:sagemaker、en、endpoints_compatible、eval-results、fp8、glm_moe_dsa、license:other、region:us、safetensors、text-generation、transformers、zh。
  - 摘要：`zai-org/GLM-5.3` 的 Hugging Face 模型页最近发生了更新，通常对应新权重、量化版本、模型卡或可用性变化。 当前可见下载量约 607122，点赞约 2550。
  - 推荐理由：模型分发页显示下载量约 607122；社区点赞约 2550；这是模型层面的直接更新信号，不是二手媒体转述
  - 关键信号：标签：transformers / safetensors / glm_moe_dsa / text-generation / conversational / en；下载量：607122；点赞：2550；信号来源：Hugging Face 模型页
  - 原文摘要：tags=transformers, safetensors, glm_moe_dsa, text-generation, conversational, en; downloads=607122; likes=2550

- [zai-org/GLM-OCR updated](https://huggingface.co/zai-org/GLM-OCR)
  - 中文说明：主体：Zhipu AI；事件类型：模型发布；来源：Hugging Face 模型流；评分：85.00；标签：arxiv:2603.10910、conversational、de、deploy:azure、deploy:sagemaker、en、endpoints_compatible、es、eval-results、fr、glm_ocr、图像、image-text-to-text、image-to-text、ja、ko、license:mit、region:us、ru、safetensors、transformers、zh。
  - 摘要：`zai-org/GLM-OCR` 的 Hugging Face 模型页最近发生了更新，通常对应新权重、量化版本、模型卡或可用性变化。 当前可见下载量约 2417802，点赞约 2235。
  - 推荐理由：模型分发页显示下载量约 2417802；社区点赞约 2235；这是模型层面的直接更新信号，不是二手媒体转述
  - 关键信号：标签：transformers / safetensors / glm_ocr / image-text-to-text / conversational / image-to-text；下载量：2417802；点赞：2235；信号来源：Hugging Face 模型页
  - 原文摘要：tags=transformers, safetensors, glm_ocr, image-text-to-text, conversational, image-to-text; downloads=2417802; likes=2235

## 新开源项目（106）

### Qwen（3 条重点）

- [QwenLM/Qwen-SVG is trending](https://github.com/QwenLM/Qwen-SVG)
  - 中文说明：主体：Qwen；事件类型：开源项目发布；来源：GitHub 发现流；评分：76.00；标签：未打标签。
  - 摘要：`QwenLM/Qwen-SVG` 最近进入 GitHub 高活跃区间，属于面向 AI 应用或基础设施的开源项目。当前公开描述较少。
  - 推荐理由：当前 GitHub stars 约 1742，说明已经形成一定关注度；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：面向 AI 应用或基础设施的开源项目；GitHub stars：1742；信号来源：GitHub 发现流。

- [QwenLM/qwen-code is trending](https://github.com/QwenLM/qwen-code)
  - 中文说明：主体：Qwen；事件类型：开源项目发布；来源：GitHub 发现流；评分：75.82；标签：Agent、编程。
  - 摘要：`QwenLM/qwen-code` 最近进入 GitHub 高活跃区间，属于面向 AI agent 或编码助手的开源项目。An open-source AI coding agent that lives in your terminal.
  - 推荐理由：当前 GitHub stars 约 31281，已不是早期小项目；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：面向 AI agent 或编码助手的开源项目；GitHub stars：31281；信号来源：GitHub 发现流。
  - 原文摘要：An open-source AI coding agent that lives in your terminal.

- [QwenLM/Qwen4 is trending](https://github.com/QwenLM/Qwen4)
  - 中文说明：主体：Qwen；事件类型：开源项目发布；来源：GitHub 发现流；评分：75.71；标签：未打标签。
  - 摘要：`QwenLM/Qwen4` 最近进入 GitHub 高活跃区间，属于围绕模型权重、模型推理或模型家族的开源项目。Qwen4 is the foundation model developed by Qwen Team, Alibaba Group.
  - 推荐理由：当前 GitHub stars 约 692，说明已经形成一定关注度；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：围绕模型权重、模型推理或模型家族的开源项目；GitHub stars：692；信号来源：GitHub 发现流。
  - 原文摘要：Qwen4 is the foundation model developed by Qwen Team, Alibaba Group.

### DeepSeek（3 条重点）

- [deepseek-ai/deepseek-harness is trending](https://github.com/deepseek-ai/deepseek-harness)
  - 中文说明：主体：DeepSeek；事件类型：开源项目发布；来源：GitHub 发现流；评分：76.00；标签：未打标签。
  - 摘要：`deepseek-ai/deepseek-harness` 最近进入 GitHub 高活跃区间，属于用于扩展现有 AI 系统能力的插件或集成项目。DeepSeek Harness: Everything is a Plugin.
  - 推荐理由：当前 GitHub stars 约 293251，已不是早期小项目；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：用于扩展现有 AI 系统能力的插件或集成项目；GitHub stars：293251；信号来源：GitHub 发现流。
  - 原文摘要：DeepSeek Harness: Everything is a Plugin.

- [deepseek-ai/DeepInfer is trending](https://github.com/deepseek-ai/DeepInfer)
  - 中文说明：主体：DeepSeek；事件类型：开源项目发布；来源：GitHub 发现流；评分：75.68；标签：基础设施。
  - 摘要：`deepseek-ai/DeepInfer` 最近进入 GitHub 高活跃区间，属于围绕模型权重、模型推理或模型家族的开源项目。DeepInfer: High-performance, large-scale inference framework for DeepSeek models
  - 推荐理由：当前 GitHub stars 约 27978，已不是早期小项目；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：围绕模型权重、模型推理或模型家族的开源项目；GitHub stars：27978；信号来源：GitHub 发现流。
  - 原文摘要：DeepInfer: High-performance, large-scale inference framework for DeepSeek models

- [deepseek-ai/3FS is trending](https://github.com/deepseek-ai/3FS)
  - 中文说明：主体：DeepSeek；事件类型：开源项目发布；来源：GitHub 发现流；评分：73.38；标签：基础设施。
  - 摘要：`deepseek-ai/3FS` 最近进入 GitHub 高活跃区间，属于面向 AI 应用或基础设施的开源项目。A high-performance distributed file system designed to address the challenges of AI training and inference workloads.
  - 推荐理由：当前 GitHub stars 约 10554，已不是早期小项目；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：面向 AI 应用或基础设施的开源项目；GitHub stars：10554；信号来源：GitHub 发现流。
  - 原文摘要：A high-performance distributed file system designed to address the challenges of AI training and inference workloads.

### Misakago（1 条重点）

- [Misakago/langcore-live2d-studio is trending](https://github.com/Misakago/langcore-live2d-studio)
  - 中文说明：主体：Misakago；事件类型：开源项目发布；来源：GitHub 发现流；评分：75.99；标签：Agent。
  - 摘要：`Misakago/langcore-live2d-studio` 最近进入 GitHub 高活跃区间，属于面向 AI agent 或编码助手的开源项目。Zero-SDK WebGL2 Live2D Studio for LangCore (47-part Nano Banana 3 rig, Physics3, local ARKit 52 privacy face tracking,…
  - 推荐理由：当前 GitHub stars 约 1937，说明已经形成一定关注度；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：面向 AI agent 或编码助手的开源项目；GitHub stars：1937；信号来源：GitHub 发现流。
  - 原文摘要：Zero-SDK WebGL2 Live2D Studio for LangCore (47-part Nano Banana 3 rig, Physics3, local ARKit 52 privacy face tracking, 5-language desktop & mobile UI + Agent Skill)

### MiniMax（3 条重点）

- [MiniMax-AI/minimax-code is trending](https://github.com/MiniMax-AI/minimax-code)
  - 中文说明：主体：MiniMax；事件类型：开源项目发布；来源：GitHub 发现流；评分：75.99；标签：编程。
  - 摘要：`MiniMax-AI/minimax-code` 最近进入 GitHub 高活跃区间，属于面向 AI 应用或基础设施的开源项目。MiniMax Code: Delivering Intelligence Under Cost and Attention Constraints
  - 推荐理由：当前 GitHub stars 约 3078，说明已经形成一定关注度；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：面向 AI 应用或基础设施的开源项目；GitHub stars：3078；信号来源：GitHub 发现流。
  - 原文摘要：MiniMax Code: Delivering Intelligence Under Cost and Attention Constraints

- [MiniMax-AI/MFlashKV is trending](https://github.com/MiniMax-AI/MFlashKV)
  - 中文说明：主体：MiniMax；事件类型：开源项目发布；来源：GitHub 发现流；评分：75.97；标签：未打标签。
  - 摘要：`MiniMax-AI/MFlashKV` 最近进入 GitHub 高活跃区间，属于面向 AI 应用或基础设施的开源项目。当前公开描述较少。
  - 推荐理由：当前 GitHub stars 约 2902，说明已经形成一定关注度；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：面向 AI 应用或基础设施的开源项目；GitHub stars：2902；信号来源：GitHub 发现流。

- [MiniMax-AI/cli is trending](https://github.com/MiniMax-AI/cli)
  - 中文说明：主体：MiniMax；事件类型：开源项目发布；来源：GitHub 发现流；评分：75.42；标签：图像、视频、语音。
  - 摘要：`MiniMax-AI/cli` 最近进入 GitHub 高活跃区间，属于用于语音处理或语音识别的开源项目。Generate text, images, video, speech, and music by MiniMax.
  - 推荐理由：当前 GitHub stars 约 2273，说明已经形成一定关注度；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：用于语音处理或语音识别的开源项目；GitHub stars：2273；信号来源：GitHub 发现流。
  - 原文摘要：Generate text, images, video, speech, and music by MiniMax.

### 月之暗面（3 条重点）

- [MoonshotAI/kimi-code is trending](https://github.com/MoonshotAI/kimi-code)
  - 中文说明：主体：月之暗面；事件类型：开源项目发布；来源：GitHub 发现流；评分：75.73；标签：Agent、编程。
  - 摘要：`MoonshotAI/kimi-code` 最近进入 GitHub 高活跃区间，属于面向 AI agent 或编码助手的开源项目。Kimi Code CLI — The Starting Point for Next-Gen Agents
  - 推荐理由：当前 GitHub stars 约 8405，已不是早期小项目；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：面向 AI agent 或编码助手的开源项目；GitHub stars：8405；信号来源：GitHub 发现流。
  - 原文摘要：Kimi Code CLI — The Starting Point for Next-Gen Agents

- [MoonshotAI/MoonEP is trending](https://github.com/MoonshotAI/MoonEP)
  - 中文说明：主体：月之暗面；事件类型：开源项目发布；来源：GitHub 发现流；评分：74.16；标签：未打标签。
  - 摘要：`MoonshotAI/MoonEP` 最近进入 GitHub 高活跃区间，属于面向 AI 应用或基础设施的开源项目。MoonEP: A Perfectly Balanced Expert Parallelism Library via Dynamic Redundant Experts
  - 推荐理由：当前 GitHub stars 约 1223，说明已经形成一定关注度；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：面向 AI 应用或基础设施的开源项目；GitHub stars：1223；信号来源：GitHub 发现流。
  - 原文摘要：MoonEP: A Perfectly Balanced Expert Parallelism Library via Dynamic Redundant Experts

- [MoonshotAI/checkpoint-engine is trending](https://github.com/MoonshotAI/checkpoint-engine)
  - 中文说明：主体：月之暗面；事件类型：开源项目发布；来源：GitHub 发现流；评分：69.23；标签：基础设施。
  - 摘要：`MoonshotAI/checkpoint-engine` 最近进入 GitHub 高活跃区间，属于围绕模型权重、模型推理或模型家族的开源项目。Checkpoint-engine is a simple middleware to update model weights in LLM inference engines
  - 推荐理由：当前 GitHub stars 约 1030，说明已经形成一定关注度；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度
  - 关键信号：开源类型：围绕模型权重、模型推理或模型家族的开源项目；GitHub stars：1030；信号来源：GitHub 发现流。
  - 原文摘要：Checkpoint-engine is a simple middleware to update model weights in LLM inference engines

### ByteDance Seed（3 条重点）

- [ByteDance-Seed/VeOmni is trending](https://github.com/ByteDance-Seed/VeOmni)
  - 中文说明：主体：ByteDance Seed；事件类型：开源项目发布；来源：GitHub 发现流；评分：75.69；标签：未打标签。
  - 摘要：`ByteDance-Seed/VeOmni` 最近进入 GitHub 高活跃区间，属于围绕模型权重、模型推理或模型家族的开源项目。VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
  - 推荐理由：当前 GitHub stars 约 2341，说明已经形成一定关注度；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：围绕模型权重、模型推理或模型家族的开源项目；GitHub stars：2341；信号来源：GitHub 发现流。
  - 原文摘要：VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo

- [ByteDance-Seed/Triton-distributed is trending](https://github.com/ByteDance-Seed/Triton-distributed)
  - 中文说明：主体：ByteDance Seed；事件类型：开源项目发布；来源：GitHub 发现流；评分：75.43；标签：未打标签。
  - 摘要：`ByteDance-Seed/Triton-distributed` 最近进入 GitHub 高活跃区间，属于面向 AI 应用或基础设施的开源项目。Distributed Compiler and Optimized Parallel Kernels
  - 推荐理由：当前 GitHub stars 约 1605，说明已经形成一定关注度；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：面向 AI 应用或基础设施的开源项目；GitHub stars：1605；信号来源：GitHub 发现流。
  - 原文摘要：Distributed Compiler and Optimized Parallel Kernels

- [ByteDance-Seed/EdgeBench is trending](https://github.com/ByteDance-Seed/EdgeBench)
  - 中文说明：主体：ByteDance Seed；事件类型：开源项目发布；来源：GitHub 发现流；评分：68.48；标签：未打标签。
  - 摘要：`ByteDance-Seed/EdgeBench` 最近进入 GitHub 高活跃区间，属于面向 AI 应用或基础设施的开源项目。EdgeBench: Unveiling scaling laws of learning from real-world environments
  - 推荐理由：近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度
  - 关键信号：开源类型：面向 AI 应用或基础设施的开源项目；GitHub stars：490；信号来源：GitHub 发现流。
  - 原文摘要：EdgeBench: Unveiling scaling laws of learning from real-world environments

### StepFun（3 条重点）

- [stepfun-ai/gelab-zero is trending](https://github.com/stepfun-ai/gelab-zero)
  - 中文说明：主体：StepFun；事件类型：开源项目发布；来源：GitHub 发现流；评分：75.54；标签：Agent。
  - 摘要：`stepfun-ai/gelab-zero` 最近进入 GitHub 高活跃区间，属于面向 AI agent 或编码助手的开源项目。STEP-GUI: The top GUI agent solution in the galaxy. Developed by the StepFun-GELab team and powered by StepFun’s cuttin…
  - 推荐理由：当前 GitHub stars 约 2305，说明已经形成一定关注度；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：面向 AI agent 或编码助手的开源项目；GitHub stars：2305；信号来源：GitHub 发现流。
  - 原文摘要：STEP-GUI: The top GUI agent solution in the galaxy. Developed by the StepFun-GELab team and powered by StepFun’s cutting-edge research capabilities.

- [stepfun-ai/Step-3.7-Flash is trending](https://github.com/stepfun-ai/Step-3.7-Flash)
  - 中文说明：主体：StepFun；事件类型：开源项目发布；来源：GitHub 发现流；评分：70.89；标签：Agent。
  - 摘要：`stepfun-ai/Step-3.7-Flash` 最近进入 GitHub 高活跃区间，属于面向 AI agent 或编码助手的开源项目。A high-efficiency Flash model for real-world agents.
  - 推荐理由：近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：面向 AI agent 或编码助手的开源项目；GitHub stars：350；信号来源：GitHub 发现流。
  - 原文摘要：A high-efficiency Flash model for real-world agents.

- [stepfun-ai/Step-Code is trending](https://github.com/stepfun-ai/Step-Code)
  - 中文说明：主体：StepFun；事件类型：开源项目发布；来源：GitHub 发现流；评分：64.26；标签：编程。
  - 摘要：`stepfun-ai/Step-Code` 最近进入 GitHub 高活跃区间，属于面向 AI 应用或基础设施的开源项目。当前公开描述较少。
  - 推荐理由：当前 GitHub stars 约 1086，说明已经形成一定关注度；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度
  - 关键信号：开源类型：面向 AI 应用或基础设施的开源项目；GitHub stars：1086；信号来源：GitHub 发现流。

### Tencent Hunyuan（3 条重点）

- [Tencent-Hunyuan/MovieRoll is trending](https://github.com/Tencent-Hunyuan/MovieRoll)
  - 中文说明：主体：Tencent Hunyuan；事件类型：开源项目发布；来源：GitHub 发现流；评分：75.37；标签：视频。
  - 摘要：`Tencent-Hunyuan/MovieRoll` 最近进入 GitHub 高活跃区间，属于面向 AI 应用或基础设施的开源项目。MovieRoll: A Systematic Framework for Long-Form Video Generation with Single- and Multi-Event Control (T2V & I2V)
  - 推荐理由：当前 GitHub stars 约 716，说明已经形成一定关注度；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：面向 AI 应用或基础设施的开源项目；GitHub stars：716；信号来源：GitHub 发现流。
  - 原文摘要：MovieRoll: A Systematic Framework for Long-Form Video Generation with Single- and Multi-Event Control (T2V & I2V)

- [Tencent-Hunyuan/UniRL is trending](https://github.com/Tencent-Hunyuan/UniRL)
  - 中文说明：主体：Tencent Hunyuan；事件类型：开源项目发布；来源：GitHub 发现流；评分：73.13；标签：多模态。
  - 摘要：`Tencent-Hunyuan/UniRL` 最近进入 GitHub 高活跃区间，属于围绕模型权重、模型推理或模型家族的开源项目。UniRL is a Framework for Unified Multimodal Model Reinforcement Learning
  - 推荐理由：当前 GitHub stars 约 1070，说明已经形成一定关注度；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：围绕模型权重、模型推理或模型家族的开源项目；GitHub stars：1070；信号来源：GitHub 发现流。
  - 原文摘要：UniRL is a Framework for Unified Multimodal Model Reinforcement Learning

- [Tencent-Hunyuan/HyBioBench is trending](https://github.com/Tencent-Hunyuan/HyBioBench)
  - 中文说明：主体：Tencent Hunyuan；事件类型：开源项目发布；来源：GitHub 发现流；评分：57.59；标签：Agent。
  - 摘要：`Tencent-Hunyuan/HyBioBench` 最近进入 GitHub 高活跃区间，属于面向 AI agent 或编码助手的开源项目。Agent benchmark for real, end-to-end life science research problems
  - 推荐理由：近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：面向 AI agent 或编码助手的开源项目；GitHub stars：43；信号来源：GitHub 发现流。
  - 原文摘要：Agent benchmark for real, end-to-end life science research problems

### ModelScope（3 条重点）

- [modelscope/ms-swift is trending](https://github.com/modelscope/ms-swift)
  - 中文说明：主体：ModelScope；事件类型：开源项目发布；来源：GitHub 发现流；评分：74.87；标签：未打标签。
  - 摘要：`modelscope/ms-swift` 最近进入 GitHub 高活跃区间，属于围绕模型权重、模型推理或模型家族的开源项目。Use PEFT or Full-parameter to CPT/SFT/DPO/GRPO 600+ LLMs (Qwen3.8, DeepSeek-V4, GLM-5.1, InternLM3, Llama4, ...) and 30…
  - 推荐理由：当前 GitHub stars 约 16292，已不是早期小项目；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：围绕模型权重、模型推理或模型家族的开源项目；GitHub stars：16292；信号来源：GitHub 发现流。
  - 原文摘要：Use PEFT or Full-parameter to CPT/SFT/DPO/GRPO 600+ LLMs (Qwen3.8, DeepSeek-V4, GLM-5.1, InternLM3, Llama4, ...) and 300+ MLLMs (Qwen3-VL, Qwen3-Omni, InternVL3.5, Ovis2.5, GLM5.3…

- [modelscope/ms-agent is trending](https://github.com/modelscope/ms-agent)
  - 中文说明：主体：ModelScope；事件类型：开源项目发布；来源：GitHub 发现流；评分：74.23；标签：Agent。
  - 摘要：`modelscope/ms-agent` 最近进入 GitHub 高活跃区间，属于面向 AI agent 或编码助手的开源项目。MS-Agent: a lightweight framework to empower agentic execution of complex tasks
  - 推荐理由：当前 GitHub stars 约 4443，说明已经形成一定关注度；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：面向 AI agent 或编码助手的开源项目；GitHub stars：4443；信号来源：GitHub 发现流。
  - 原文摘要：MS-Agent: a lightweight framework to empower agentic execution of complex tasks

- [modelscope/DiffSynth-Studio is trending](https://github.com/modelscope/DiffSynth-Studio)
  - 中文说明：主体：ModelScope；事件类型：开源项目发布；来源：GitHub 发现流；评分：72.96；标签：图像。
  - 摘要：`modelscope/DiffSynth-Studio` 最近进入 GitHub 高活跃区间，属于围绕模型权重、模型推理或模型家族的开源项目。Enjoy the magic of Diffusion models!
  - 推荐理由：当前 GitHub stars 约 13485，已不是早期小项目；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：围绕模型权重、模型推理或模型家族的开源项目；GitHub stars：13485；信号来源：GitHub 发现流。
  - 原文摘要：Enjoy the magic of Diffusion models!

### InternLM（3 条重点）

- [InternLM/lmdeploy is trending](https://github.com/InternLM/lmdeploy)
  - 中文说明：主体：InternLM；事件类型：开源项目发布；来源：GitHub 发现流；评分：72.54；标签：未打标签。
  - 摘要：`InternLM/lmdeploy` 最近进入 GitHub 高活跃区间，属于围绕模型权重、模型推理或模型家族的开源项目。LMDeploy is a toolkit for compressing, deploying, and serving LLMs.
  - 推荐理由：当前 GitHub stars 约 8175，已不是早期小项目；近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：围绕模型权重、模型推理或模型家族的开源项目；GitHub stars：8175；信号来源：GitHub 发现流。
  - 原文摘要：LMDeploy is a toolkit for compressing, deploying, and serving LLMs.

- [InternLM/Sage-Interaction is trending](https://github.com/InternLM/Sage-Interaction)
  - 中文说明：主体：InternLM；事件类型：开源项目发布；来源：GitHub 发现流；评分：59.08；标签：未打标签。
  - 摘要：`InternLM/Sage-Interaction` 最近进入 GitHub 高活跃区间，属于面向 AI 应用或基础设施的开源项目。当前公开描述较少。
  - 推荐理由：近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：面向 AI 应用或基础设施的开源项目；GitHub stars：130；信号来源：GitHub 发现流。

- [InternLM/Sage-Evolve is trending](https://github.com/InternLM/Sage-Evolve)
  - 中文说明：主体：InternLM；事件类型：开源项目发布；来源：GitHub 发现流；评分：56.04；标签：未打标签。
  - 摘要：`InternLM/Sage-Evolve` 最近进入 GitHub 高活跃区间，属于围绕模型权重、模型推理或模型家族的开源项目。A post-training self-evolving framework, utilizes a dual-loop mechanism mutually driven by model optimization and dynam…
  - 推荐理由：近期在 GitHub 发现流里活跃，适合判断开源生态的真实热度；属于近 24 小时内的新鲜动态
  - 关键信号：开源类型：围绕模型权重、模型推理或模型家族的开源项目；GitHub stars：29；信号来源：GitHub 发现流。
  - 原文摘要：A post-training self-evolving framework, utilizes a dual-loop mechanism mutually driven by model optimization and dynamic observation to continuously identify capability gaps and…

## 其他观察（20）

### OpenAI（3 条重点）

- [How Mazda and OpenAI are rethinking automotive design with Astra](https://openai.com/index/mazda-openai-automotive-design-astra)
  - 中文说明：主体：OpenAI；事件类型：观察事项；来源：官方资讯源；评分：64.84；标签：Agent。
  - 摘要：这是官方发布源中的一条更新，核心内容是：Mazda and OpenAI explore AI agents for automotive design, using simulations to test crash components, improve aerodynam…
  - 推荐理由：来自官方发布面，可信度比二手转述更高
  - 关键信号：信号来源：官方 RSS。
  - 原文摘要：Mazda and OpenAI explore AI agents for automotive design, using simulations to test crash components, improve aerodynamics, and inform future research.

- [Scaling a coordinated response to critical vulnerabilities](https://openai.com/index/vulnerability-response-with-ai)
  - 中文说明：主体：OpenAI；事件类型：观察事项；来源：官方资讯源；评分：61.18；标签：编程。
  - 摘要：这是官方发布源中的一条更新，核心内容是：Learn how OpenAI uses Codex to coordinate vulnerability response, assess risks across software products, and test defen…
  - 推荐理由：来自官方发布面，可信度比二手转述更高
  - 关键信号：信号来源：官方 RSS。
  - 原文摘要：Learn how OpenAI uses Codex to coordinate vulnerability response, assess risks across software products, and test defenses before patches are available.

- [Investing in San Francisco](https://openai.com/index/investing-in-san-francisco-housing)
  - 中文说明：主体：OpenAI；事件类型：观察事项；来源：官方资讯源；评分：40.68；标签：未打标签。
  - 摘要：这是官方发布源中的一条更新，核心内容是：OpenAI is committing up to $100 million in loans to the Housing Accelerator Fund. The goal is to help stalled housing p…
  - 推荐理由：来自官方发布面，可信度比二手转述更高；属于近 24 小时内的新鲜动态
  - 关键信号：信号来源：官方 RSS。
  - 原文摘要：OpenAI is committing up to $100 million in loans to the Housing Accelerator Fund. The goal is to help stalled housing projects in San Francisco break ground.

### Tencent Hunyuan（1 条重点）

- [All news](https://www.tencent.com/newsroom/all-news/?type=media)
  - 中文说明：主体：Tencent Hunyuan；事件类型：观察事项；来源：官方网页抓取；评分：46.00；标签：未打标签。
  - 摘要：See how teamwork, leadership and global reach bring Tencent's vision and values to life.
  - 推荐理由：来自官方发布面，可信度比二手转述更高；属于近 24 小时内的新鲜动态
  - 关键信号：信号来源：厂商官网页面；动态类型：官网动态。
  - 原文摘要：See how teamwork, leadership and global reach bring Tencent's vision and values to life.

### Hugging Face（3 条重点）

- [Training the next Olmo with Google Cloud TPUs](https://huggingface.co/blog/allenai/google-cloud-neurips)
  - 中文说明：主体：Hugging Face；事件类型：观察事项；来源：官方资讯源；评分：40.69；标签：未打标签。
  - 摘要：这是官方发布源中的一条更新，核心内容是：Training the next Olmo with Google Cloud TPUs
  - 推荐理由：来自官方发布面，可信度比二手转述更高；属于近 24 小时内的新鲜动态
  - 关键信号：信号来源：官方 RSS。

- [QVAC TranscribePsy2: More Accurate Multilingual Speech Recognition, from Phone to GPU](https://huggingface.co/blog/qvac/transcribepsy2)
  - 中文说明：主体：Hugging Face；事件类型：观察事项；来源：官方资讯源；评分：39.73；标签：语音。
  - 摘要：这是官方发布源中的一条更新，核心内容是：QVAC TranscribePsy2: More Accurate Multilingual Speech Recognition, from Phone to GPU
  - 推荐理由：来自官方发布面，可信度比二手转述更高；属于近 24 小时内的新鲜动态
  - 关键信号：信号来源：官方 RSS。

- [Phonon TTS now speaks 15 languages](https://huggingface.co/blog/phonon-15-languages)
  - 中文说明：主体：Hugging Face；事件类型：观察事项；来源：官方资讯源；评分：38.18；标签：未打标签。
  - 摘要：这是官方发布源中的一条更新，核心内容是：Phonon TTS now speaks 15 languages
  - 推荐理由：来自官方发布面，可信度比二手转述更高
  - 关键信号：信号来源：官方 RSS。

### NVIDIA AI（3 条重点）

- [American Manufacturing Needs You, NVIDIA’s Suppliers Say](https://blogs.nvidia.com/blog/reindustrializing-america-advanced-semiconductors-supply-chains/)
  - 中文说明：主体：NVIDIA AI；事件类型：观察事项；来源：官方资讯源；评分：30.03；标签：未打标签。
  - 摘要：这是官方发布源中的一条更新，核心内容是：In many ways, the new industrial revolution underway can seem like something from a distant future. Detailed simulation…
  - 推荐理由：来自官方发布面，可信度比二手转述更高
  - 关键信号：信号来源：官方 RSS。
  - 原文摘要：In many ways, the new industrial revolution underway can seem like something from a distant future. Detailed simulations show how to build and operate a factory before the first c…

- [NVIDIA’s Gilad Shainer: The Network Connects Racks of Servers Into ‘One Computer’](https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/)
  - 中文说明：主体：NVIDIA AI；事件类型：观察事项；来源：官方资讯源；评分：23.00；标签：未打标签。
  - 摘要：这是官方发布源中的一条更新，核心内容是：When Gilad Shainer, senior vice president of networking at NVIDIA, looks at all the components of a super intelligence…
  - 推荐理由：来自官方发布面，可信度比二手转述更高
  - 关键信号：信号来源：官方 RSS。
  - 原文摘要：When Gilad Shainer, senior vice president of networking at NVIDIA, looks at all the components of a super intelligence (SI) factory — from servers, CPUs, GPUs and LPUs to DPUs, NI…

- [Light Switch to Dimmer: NVIDIA’s Vladimir Troy and Warren Barkley on Data Centers That Work With the Grid](https://blogs.nvidia.com/blog/grid-data-centers/)
  - 中文说明：主体：NVIDIA AI；事件类型：观察事项；来源：官方资讯源；评分：23.00；标签：未打标签。
  - 摘要：这是官方发布源中的一条更新，核心内容是：The grid is built for rush hour. Traditional data centers work like a light switch, said Warren Barkley, vice president…
  - 推荐理由：来自官方发布面，可信度比二手转述更高
  - 关键信号：信号来源：官方 RSS。
  - 原文摘要：The grid is built for rush hour. Traditional data centers work like a light switch, said Warren Barkley, vice president of super intelligence (SI) factories at NVIDIA: on or off.…

### Together AI（1 条重点）

- [Security event: Prompt leakage for requests in June and July of 2026](https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026)
  - 中文说明：主体：Together AI；事件类型：观察事项；来源：官方资讯源；评分：23.00；标签：基础设施。
  - 摘要：这是官方发布源中的一条更新，核心内容是：We are notifying customers about a security incident involving a subset of prompts submitted to Together AI’s serverles…
  - 推荐理由：来自官方发布面，可信度比二手转述更高
  - 关键信号：信号来源：官方 RSS；主题更偏案例/采用情况。
  - 原文摘要：We are notifying customers about a security incident involving a subset of prompts submitted to Together AI’s serverless inference service in June and July 2026.
