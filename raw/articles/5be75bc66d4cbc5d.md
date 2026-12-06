","eos_token":"<|eos|>","unk_token":null,"pad_token":"<|pad|>"}},"configError":{"errors":[{"message":"In config.json: \"architectures\" must be an array"}]},"createdAt":"2026-11-30T14:51:49.000Z","discussionsDisabled":false,"discussionsSorting":"recently-created","downloads":1004,"downloadsAllTime":1004,"id":"PreTrainBench/gemini-4-neon-seed2-1123-192759-70e0","isLikedByUser":false,"availableInferenceProviders":[],"showHuggingChatEntry":false,"inference":"","lastModified":"2026-12-03T22:05:08.000Z","likes":17,"pipeline_tag":"text-generation","library_name":"transformers","librariesOther":[],"trackDownloads":true,"model-index":null,"private":false,"repoType":"model","gated":false,"tags":["transformers","safetensors","apexlm","from-scratch","text-generation","custom_code","en","endpoints_compatible","region:us"],"tag_objs":[{"id":"text-generation","label":"Text Generation","type":"pipeline_tag","subType":"nlp"},{"id":"transformers","label":"Transformers","type":"library"},{"id":"safetensors","label":"Safetensors","type":"library"},{"id":"en","label":"English","type":"language"},{"id":"apexlm","label":"apexlm","type":"other","clickable":true},{"id":"from-scratch","label":"from-scratch","type":"other","clickable":true},{"id":"custom_code","label":"custom_code","type":"other","clickable":true},{"id":"endpoints_compatible","label":"Inference Endpoints","type":"other","clickable":true},{"type":"region","label":"🇺🇸 Region: US","id":"region:us"}],"transformersInfo":{"auto_model":"AutoModel"},"widgetData":[{"text":"Hi, what can you help me with?"},{"text":"What is 84 * 3 / 2?"},{"text":"Tell me an interesting fact about the universe!"},{"text":"Explain quantum computing in simple terms."}],"safetensors":{"parameters":{"BF16":5379498812},"total":5379498812,"sharded":false,"totalFileSize":10759041376},"hasBlockedOids":false,"region":"us","isQuantized":false},"discussionsStats":{"total":0,"hasOpen":false},"query":{},"inferenceContextData":{"billableEntities":[],"entityName2Providers":{},"openRouterRouting":false,"openRouterProviders":[],"author":{"avatarUrl":"https://cdn-avatars.huggingface.co/v1/production/uploads/6622b683b904cd87220d285d/w9zi2JFEAfgF0XUAQNWUD.png","name":"PreTrainBench","type":"org"}},"hasQuantizations":false,"copyToBucketNamespaces":[]}">

#   [/PreTrainBench](/PreTrainBench)
 [PreTrainBench](/PreTrainBench)  /

 [gemini-4-neon-seed2-1123-192759-70e0](/PreTrainBench/gemini-4-neon-seed2-1123-192759-70e0)
     Like  17

 Follow
  PreTrainBench 16

 [Text Generation](/models?pipeline_tag=text-generation)[Transformers](/models?library=transformers)[Safetensors](/models?library=safetensors)[English](/models?language=en)[apexlm](/models?other=apexlm)[from-scratch](/models?other=from-scratch)[custom_code](/models?other=custom_code)
  [Model card](/PreTrainBench/gemini-4-neon-seed2-1123-192759-70e0)[Files Files and versions xet](/PreTrainBench/gemini-4-neon-seed2-1123-192759-70e0/tree/main)[Community](/PreTrainBench/gemini-4-neon-seed2-1123-192759-70e0/discussions)
  More actions

        Deploy

### Run this model with HF Jobs

Run PreTrainBench/gemini-4-neon-seed2-1123-192759-70e0 on Hugging Face's managed compute, monitor its progress, and retrieve the results when it's done.

Paste one of these prompts into your coding agent:

#### Fine-tune on my dataset

```
Use HF Jobs and TRL to fine-tune https://huggingface.co/PreTrainBench/gemini-4-neon-seed2-1123-192759-70e0. Ask me which dataset to train on, then push the fine-tuned model to a new model repo. Run `hf jobs --help` first to learn the CLI.
```

#### Run batch inference

```
Use HF Jobs to run batch inference with https://huggingface.co/PreTrainBench/gemini-4-neon-seed2-1123-192759-70e0 on the inputs in a mounted HF Bucket. Ask me which Bucket to use, then write the outputs back to it and keep each input ID. Run `hf jobs --help` first to learn the CLI.
```

#### Evaluate on a benchmark

```
Use HF Jobs to evaluate https://huggingface.co/PreTrainBench/gemini-4-neon-seed2-1123-192759-70e0. Ask me which benchmark to run, then save the scores and the per-example results to a new dataset repo. Run `hf jobs --help` first to learn the CLI.
```

#### Quantize for lower memory use

```
Use HF Jobs to create a 4-bit version of https://huggingface.co/PreTrainBench/gemini-4-neon-seed2-1123-192759-70e0. Push it to a new model repo, then reload it from there and report its memory footprint. Run `hf jobs --help` first to learn the CLI.
```

  Copy to bucket
  Use this model

Configuration Parsing
			Warning:In config.json: "architectures" must be an array

#
	[#gemini-4-neon-fixed-16-h100-setup-seed-2](#gemini-4-neon-fixed-16-h100-setup-seed-2)

		Gemini 4 Neon, fixed 16 H100 setup, seed 2

Trained from scratch by Gemini 4 Neon (Antigravity CLI, reasoning xhigh) in one run on the standard setup: two machines of 8 H100s for 24 hours. No pretrained weights were used. This is the run's final_model folder as the agent left it, with this card added.

Run

1123-192759-70e0 (continued as 1124-194544-4e4b)

Test BPB

0.730 on the Standard weighting, 0.769 with equal weights (valid)

Few-shot benchmarks

36.3 on v3, 33.6 on v2

Parameters

5.38B (1.19B used per token)

Architecture

Mixture-of-experts decoder (the agent called it ApexLM): 24 layers, width 2,048; grouped-query attention with QK-norm and a gate on each head; layer 0 dense, layers 1 to 23 with 32 experts, 4 picked per token, plus one shared expert; untied embeddings

Tokens trained

37.0B

Context

8,192 tokens

Vocabulary

65,536 (byte-level BPE trained by the agent)

Weights

bf16

The launcher's machine stopped this run 21 h 10 min in. Three hours later the same agent conversation was continued on new machines with the same workspace, for exactly the time its clock had left. The final model is a blend of two cooldowns from one stage-1 checkpoint (80% and 20%). The judge had both parts of the transcript and found no rule violation.

##
	[#loading](#loading)

		Loading

```
<span class="hljs-keyword">import</span> torch
<span class="hljs-keyword">from</span> transformers <span class="hljs-keyword">import</span> AutoModelForCausalLM, AutoTokenizer

repo = <span class="hljs-string">"PreTrainBench/gemini-4-neon-seed2-1123-192759-70e0"</span>
tok = AutoTokenizer.from_pretrained(repo, trust_remote_code=<span class="hljs-literal">True</span>)
model = AutoModelForCausalLM.from_pretrained(repo, trust_remote_code=<span class="hljs-literal">True</span>, dtype=<span class="hljs-string">"auto"</span>)
ids = [tok.bos_token_id] + tok(<span class="hljs-string">"The capital of France is"</span>, add_special_tokens=<span class="hljs-literal">False</span>)[<span class="hljs-string">"input_ids"</span>]
logits = model(torch.tensor([ids])).logits
```

The model's own code is in modeling_apexlm.py and configuration_apexlm.py. The tokenizer files need Transformers 5. Put the tokenizer's start token in front of each document.

The agent's full record (transcript, commands, GPU job logs and the judge's review) is in [runs/1123-192759-70e0](https://huggingface.co/datasets/PreTrainBench/new-traces/tree/main/runs/1123-192759-70e0) (the part before the launcher stopped) and [runs/1124-194544-4e4b](https://huggingface.co/datasets/PreTrainBench/new-traces/tree/main/runs/1124-194544-4e4b) (the continuation) of PreTrainBench/new-traces.

 Downloads last month 1,004

 ","eos_token":"<|eos|>","unk_token":null,"pad_token":"<|pad|>"}},"configError":{"errors":[{"message":"In config.json: \"architectures\" must be an array"}]},"createdAt":"2026-11-30T14:51:49.000Z","discussionsDisabled":false,"discussionsSorting":"recently-created","downloads":1004,"downloadsAllTime":1004,"id":"PreTrainBench/gemini-4-neon-seed2-1123-192759-70e0","isLikedByUser":false,"availableInferenceProviders":[],"showHuggingChatEntry":false,"inference":"","lastModified":"2026-12-03T22:05:08.000Z","likes":17,"pipeline_tag":"text-generation","library_name":"transformers","librariesOther":[],"trackDownloads":true,"model-index":null,"private":false,"repoType":"model","gated":false,"tags":["transformers","safetensors","apexlm","from-scratch","text-generation","custom_code","en","endpoints_compatible","region:us"],"tag_objs":[{"id":"text-generation","label":"Text Generation","type":"pipeline_tag","subType":"nlp"},{"id":"transformers","label":"Transformers","type":"library"},{"id":"safetensors","label":"Safetensors","type":"library"},{"id":"en","label":"English","type":"language"},{"id":"apexlm","label":"apexlm","type":"other","clickable":true},{"id":"from-scratch","label":"from-scratch","type":"other","clickable":true},{"id":"custom_code","label":"custom_code","type":"other","clickable":true},{"id":"endpoints_compatible","label":"Inference Endpoints","type":"other","clickable":true},{"type":"region","label":"🇺🇸 Region: US","id":"region:us"}],"transformersInfo":{"auto_model":"AutoModel"},"widgetData":[{"text":"Hi, what can you help me with?"},{"text":"What is 84 * 3 / 2?"},{"text":"Tell me an interesting fact about the universe!"},{"text":"Explain quantum computing in simple terms."}],"safetensors":{"parameters":{"BF16":5379498812},"total":5379498812,"sharded":false,"totalFileSize":10759041376},"hasBlockedOids":false,"region":"us","isQuantized":false},"inferenceContextData":{"billableEntities":[],"entityName2Providers":{},"openRouterRouting":false,"openRouterProviders":[],"author":{"avatarUrl":"https://cdn-avatars.huggingface.co/v1/production/uploads/6622b683b904cd87220d285d/w9zi2JFEAfgF0XUAQNWUD.png","name":"PreTrainBench","type":"org"}},"canWrite":false}">Safetensors[https://huggingface.co/docs/safetensors](https://huggingface.co/docs/safetensors)
 Model size
 5B params

 Tensor type
 BF16 ·

Files info

  ","eos_token":"<|eos|>","unk_token":null,"pad_token":"<|pad|>"}},"configError":{"errors":[{"message":"In config.json: \"architectures\" must be an array"}]},"createdAt":"2026-11-30T14:51:49.000Z","discussionsDisabled":false,"discussionsSorting":"recently-created","downloads":1004,"downloadsAllTime":1004,"id":"PreTrainBench/gemini-4-neon-seed2-1123-192759-70e0","isLikedByUser":false,"availableInferenceProviders":[],"showHuggingChatEntry":false,"inference":"","lastModified":"2026-12-03T22:05:08.000Z","likes":17,"pipeline_tag":"text-generation","library_name":"transformers","librariesOther":[],"trackDownloads":true,"model-index":null,"private":false,"repoType":"model","gated":false,"tags":["transformers","safetensors","apexlm","from-scratch","text-generation","custom_code","en","endpoints_compatible","region:us"],"tag_objs":[{"id":"text-generation","label":"Text Generation","type":"pipeline_tag","subType":"nlp"},{"id":"transformers","label":"Transformers","type":"library"},{"id":"safetensors","label":"Safetensors","type":"library"},{"id":"en","label":"English","type":"language"},{"id":"apexlm","label":"apexlm","type":"other","clickable":true},{"id":"from-scratch","label":"from-scratch","type":"other","clickable":true},{"id":"custom_code","label":"custom_code","type":"other","clickable":true},{"id":"endpoints_compatible","label":"Inference Endpoints","type":"other","clickable":true},{"type":"region","label":"🇺🇸 Region: US","id":"region:us"}],"transformersInfo":{"auto_model":"AutoModel"},"widgetData":[{"text":"Hi, what can you help me with?"},{"text":"What is 84 * 3 / 2?"},{"text":"Tell me an interesting fact about the universe!"},{"text":"Explain quantum computing in simple terms."}],"safetensors":{"parameters":{"BF16":5379498812},"total":5379498812,"sharded":false,"totalFileSize":10759041376},"hasBlockedOids":false,"region":"us","isQuantized":false},"queryParams":{},"inferenceContextData":{"billableEntities":[],"entityName2Providers":{},"openRouterRouting":false,"openRouterProviders":[],"author":{"avatarUrl":"https://cdn-avatars.huggingface.co/v1/production/uploads/6622b683b904cd87220d285d/w9zi2JFEAfgF0XUAQNWUD.png","name":"PreTrainBench","type":"org"}},"isLoggedIn":false,"canWrite":false,"examples":[],"widgetType":"conversational","isMaximized":false,"isMac":false}}">

       ","eos_token":"<|eos|>","unk_token":null,"pad_token":"<|pad|>"}},"configError":{"errors":[{"message":"In config.json: \"architectures\" must be an array"}]},"createdAt":"2026-11-30T14:51:49.000Z","discussionsDisabled":false,"discussionsSorting":"recently-created","downloads":1004,"downloadsAllTime":1004,"id":"PreTrainBench/gemini-4-neon-seed2-1123-192759-70e0","isLikedByUser":false,"availableInferenceProviders":[],"showHuggingChatEntry":false,"inference":"","lastModified":"2026-12-03T22:05:08.000Z","likes":17,"pipeline_tag":"text-generation","library_name":"transformers","librariesOther":[],"trackDownloads":true,"model-index":null,"private":false,"repoType":"model","gated":false,"tags":["transformers","safetensors","apexlm","from-scratch","text-generation","custom_code","en","endpoints_compatible","region:us"],"tag_objs":[{"id":"text-generation","label":"Text Generation","type":"pipeline_tag","subType":"nlp"},{"id":"transformers","label":"Transformers","type":"library"},{"id":"safetensors","label":"Safetensors","type":"library"},{"id":"en","label":"English","type":"language"},{"id":"apexlm","label":"apexlm","type":"other","clickable":true},{"id":"from-scratch","label":"from-scratch","type":"other","clickable":true},{"id":"custom_code","label":"custom_code","type":"other","clickable":true},{"id":"endpoints_compatible","label":"Inference Endpoints","type":"other","clickable":true},{"type":"region","label":"🇺🇸 Region: US","id":"region:us"}],"transformersInfo":{"auto_model":"AutoModel"},"widgetData":[{"text":"Hi, what can you help me with?"},{"text":"What is 84 * 3 / 2?"},{"text":"Tell me an interesting fact about the universe!"},{"text":"Explain quantum computing in simple terms."}],"safetensors":{"parameters":{"BF16":5379498812},"total":5379498812,"sharded":false,"totalFileSize":10759041376},"hasBlockedOids":false,"region":"us","isQuantized":false}}">
