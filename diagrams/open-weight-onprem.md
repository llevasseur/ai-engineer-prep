# Open-Weight Models On-Prem: What to Run and How to Run It

This diagram covers open-weight models that an enterprise downloads and runs on its own hardware. It shows which models exist, the stack that serves them, how much memory they need, the common deployment patterns, and how a model gets approved for use.

![Open-weight models on-prem](open-weight-onprem.svg)

The model list was checked on 2026-12-02. New open models come out every month, so check again before you name one in an interview. The developer marks are simplified drawings, not official logos.

## How to read it

- **The model shelf** groups models by the hardware they need:
  - **Frontier-scale MoE:** a large multi-GPU server or a cluster.
  - **Mid-size:** one or two data-center GPUs.
  - **Small and edge:** a laptop or a single card.
  - **Specialists:** coding and retrieval models.
- **Each model row** shows its size, a license chip (green means Apache 2.0 or MIT, amber means a custom license), and the developer's home region.
- **The on-prem stack** is read from the bottom up: hardware, serving engine, platform, AI gateway, and agent apps.
- **"Will it fit?"** shows the memory needed for 4-bit weights. The scale is logarithmic.
- **Model intake** is the approval path a model takes before anyone can use it.

## Key ideas

- **MoE memory and speed are different numbers.** A mixture-of-experts model must keep all its weights in memory, but each token only uses the active parameters. DeepSeek V4-Pro has 1.6T total parameters and 49B active. It needs memory for 1.6T, and runs about as fast as a 49B model.
- **Quantization makes models fit.** Weights stored at 4 bits instead of 16 use about a quarter of the memory, with some loss of quality. Rough sizes:
  - A ~120B MoE model at 4 bits fits on one H100 or one DGX Spark.
  - A ~700B model at 4 bits needs an 8-GPU server or a 512 GB Mac Studio.
- **Every engine speaks the OpenAI API.** vLLM, SGLang, NIM, llama.cpp and Ollama all serve an OpenAI-compatible endpoint, so the agent code changes very little. The gateway is what lets you switch between local and cloud models.
- **Use vLLM or SGLang in production. Use Ollama or LM Studio on a laptop.** On Kubernetes, llm-d, KServe or NVIDIA Dynamo handle scaling. Red Hat OpenShift AI and NVIDIA AI Enterprise package all of this for enterprises that want vendor support.

## Enterprise concerns

- **Licenses.** In 2026 several flagship models moved from MIT to custom licenses: Kimi K3, GLM-5.3, Qwen3.8-2.4T, MiniMax M3 and Meta Muse. These licenses include revenue thresholds or rules about hosting the model as a service. Mistral, Gemma 4 (Apache 2.0 since April 2026), gpt-oss, Granite and DeepSeek are still permissive. Read the license file of the exact version you use.
- **Origin.** Many of the strongest open models come from Chinese labs. US federal agencies were ordered to remove DeepSeek. Many banks, governments and defense customers choose US or EU models (Nemotron, gpt-oss, Mistral, Granite, Gemma) instead. Running the weights air-gapped stops data from leaving the network. It does not answer concerns about behavior trained into the model.
- **Supply chain.** Accept only safetensors files, because pickle files can run code when they load. Verify signatures (OpenSSF model signing), mirror weights internally, and pin versions in a registry. A signature proves where a model came from, not that it behaves well, so run your evals too.
- **Quality.** The best open models are within a few points of closed models on SWE-bench. On long agentic tasks and Terminal-Bench, the gap is larger. Tool-call reliability and the agent harness matter more than the headline score.
- **Ops.** You trade a token bill for a GPU bill plus the people who run the GPUs: capacity planning, upgrades, scaling and on-call.

## Talking points

- **Start hybrid.** Put a gateway in front. Send private or high-volume simple work to local models and hard reasoning to a cloud API. Move more work to local models when data rules or volume justify it.
- **Treat a model like a dependency.** It goes through the same intake as a library: source, scan, license review, tests (evals), registry, then use.
- **For the SDLC agent, start with a mid-size model.** gpt-oss-120b, Nemotron 3 Super or Devstral 2 run on one or two GPUs and handle tool calling well enough for many internal tasks. Measure them on your own eval suite against a frontier model before you commit.

## Practice questions

- A bank wants a coding agent but code cannot leave the building. What do you build?
- Why can a 1.6T-parameter model run faster than a 120B dense model?
- Legal asks whether you can use a given open model. What do you check?
- How do you roll out a new model version without breaking the agents that use it?

See also: [Cloud agent landscape](cloud-agent-landscape.md), [Agent workflow](agent-workflow-architecture.md), [Landscape](../topics/02-landscape.md), [this role](../role.md)
