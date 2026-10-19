# 《LLMs-from-scratch》仓库下载与解读报告

> 本报告基于本地已下载的仓库快照逐文件阅读后撰写。
> 快照 commit：`cdbd33e6d57a71e20ea31434841095fac50cecd8`（分支 `main`，`git status` 干净）
> 仓库本地路径：`C:\Users\科学微笑.科学微笑的好伙\Desktop\Deep_learning\LLMs-from-scratch`

---

## 一、下载过程与遇到的问题

### 1.1 实际执行的命令

```powershell
git -c http.sslBackend=openssl clone --depth 1 --branch main `
    https://github.com/rasbt/LLMs-from-scratch.git LLMs-from-scratch
```

### 1.2 一个必须记录的环境坑

直接用默认参数克隆会失败：

```
fatal: unable to access 'https://github.com/rasbt/LLMs-from-scratch.git/':
schannel: AcquireCredentialsHandle failed: SEC_E_NO_CREDENTIALS (0x8009030e)
```

**原因**：这台机器的 git 通过一个 HTTPS `CONNECT` 代理出网，Windows 自带的
`schannel` TLS 后端在沙箱中拿不到客户端凭证句柄，因此 TLS 握手直接失败。
PowerShell 的 `Invoke-WebRequest` / `curl.exe` 同样失败（它们都走 schannel）。

**解决**：Git for Windows 内置的 libcurl 同时支持 OpenSSL 后端，强制切换后一切正常：

```powershell
git -c http.sslBackend=openssl ...
```

若希望一劳永逸，可把它写进**仓库级**配置（用户级 `~/.gitconfig` 在沙箱内不可写）：

```powershell
Set-Location LLMs-from-scratch
git config http.sslBackend openssl
```

### 1.3 一个必须记录的时间坑

仓库内 git 记录的提交时间是 **2026 年**，比真实时间超前约 2.25 年——这是本机/沙箱
系统时钟偏移导致的。它只影响时间戳显示，不影响文件内容。**做任何基于时间的对比时
不要相信这里的日期。**

### 1.4 下载结果核验

| 项目 | 数值 |
|---|---|
| 跟踪文件总数 | 360 |
| Python 文件 `.py` | 150 |
| Jupyter notebook `.ipynb` | 68 |
| Markdown `.md`（其中 README 71 个） | 76 |
| JSON 数据文件 | 18 |
| 顶层目录 | 17（含 `.git`） |
| 占用磁盘 | ≈ 9.6 MB |
| LICENSE | Apache License 2.0 |

`git status` 为空，说明是全量干净检出，无残缺文件。

> 说明：`--depth 1` 只影响 git 历史（无历史提交），**工作区文件是完整的**，
> 阅读和分析完全够用。唯一缺的是 submodule 内容——见 3.7 节。

---

## 二、这是什么仓库

**一句话**：这是 Sebastian Raschka 的畅销书 *Build a Large Language Model (From Scratch)*
（Manning，2024，ISBN 9781633437166）的**官方配套代码仓库**，目标是用纯 PyTorch
从零手写一个 GPT 类 LLM，走完「分词 → 注意力 → 模型 → 预训练 → 分类微调 → 指令微调」
的完整链路。不依赖任何现成 LLM 库（无 `transformers` 建模代码、无 `peft`），
`transformers`/`safetensors` 只在「加载他人权重」和「与官方实现对齐验证」时使用。

### 2.1 仓库的三个层次

读这个仓库最容易迷路的地方是层级，先记住这个结构：

```
LLMs-from-scratch/
├─ ch0X/                          ← 每一章一个目录
│  ├─ 01_main-chapter-code/       ← 【正文代码】与纸质书严格同步，基本不增改
│  └─ 0X_bonus_*/                 ← 【加餐代码】书里没有，持续更新，才是仓库精华
├─ appendix-A ~ appendix-E/       ← 附录（PyTorch 入门、LoRA、训练循环技巧等）
├─ setup/                         ← 环境配置文档
├─ pkg/llms_from_scratch/         ← 可 pip 安装的 Python 包（把各章代码模块化）
└─ reasoning-from-scratch/        ← git submodule，指向续作仓库（本次克隆为空）
```

**关键认知**：`01_main-chapter-code/` 是「书的印刷内容」，受作者承诺保护，不接受
扩展贡献；真正快速迭代、信息量最大的是 `*_bonus_*` 和后续补充目录。README 会明确
告诉你哪些是 bonus。

### 2.2 章节路线图（正文）

| 章节 | 主题 | 核心产出 |
|---|---|---|
| ch01 | 理解大语言模型 | 无代码，概念 + 阅读推荐 || ch02 | 处理文本数据 | 分词、BPE、滑动窗口 Dataset/DataLoader |
| ch03 | 编写注意力机制 | 自注意力 → 因果注意力 → 多头注意力 |
| ch04 | 从零实现 GPT 模型 | LayerNorm/GELU/FFN/TransformerBlock/GPTModel |
| ch05 | 在无标注数据上预训练 | 训练循环、GPT-2 权重加载、文本生成 |
| ch06 | 为文本分类做微调 | 垃圾短信分类器（替换 out_head） |
| ch07 | 指令微调 | 指令数据集、掩码 loss、SFT |
| 附录 A–E | PyTorch/参考/LoRA 等 | 补齐工程与实验技能 |

### 2.3 全书技术闭环

```
原始文本
  └─[ch02] 分词器 (tiktoken GPT-2 BPE) ──→ token id
        └─[ch02] 滑动窗口切分 ──→ (input, target) 对，target 右移 1 位
              └─[ch03] 自注意力 → 因果掩码 → 多头注意力
                    └─[ch04] TransformerBlock × N + 词元嵌入 + 位置嵌入
                          └─[ch05] 交叉熵损失 + AdamW 预训练（文本生成）
                                └─[ch06] 换掉输出头 → 分类微调（判别任务）
                                      └─[ch07] 指令格式 + 只对回答算 loss → 指令微调
```

---

## 三、核心代码解剖（正文部分）

以下内容逐文件读自 `ch04/01_main-chapter-code/gpt.py`、`ch05/01_main-chapter-code/gpt_train.py`、
`gpt_download.py`、`ch06/01_main-chapter-code/gpt_class_finetune.py`、
`ch07/01_main-chapter-code/gpt_instruction_finetuning.py`。

### 3.1 全书最小的 GPT 配置（124M）

```python
GPT_CONFIG_124M = {
    "vocab_size": 50257,     # GPT-2 BPE 词表大小
    "context_length": 1024,  # 上下文长度
    "emb_dim": 768,          # 嵌入维度
    "n_heads": 12,           # 注意力头数
    "n_layers": 12,          # Transformer 层数
    "drop_rate": 0.1,        # dropout
    "qkv_bias": False,       # 是否给 QKV 线性层加偏置
}
```

注意这几个数字就是 GPT-2 small 的真实配置——也就是说，第 5 章能直接加载 OpenAI
发布的 GPT-2 权重，这是全书的点睛之笔。

### 3.2 ch02：数据管道

- **`GPTDatasetV1`**：先用 `tiktoken.get_encoding("gpt2")` 把全文编码成 id 序列，
  再用 **stride 滑动窗口**切成长度 `max_length` 的 `input_chunk`，
  而 `target_chunk` 就是右移一位的同一段（`token_ids[i+1 : i+max_length+1]`）。
  这就是自监督语言建模的数据构造：**预测下一个 token**。
- **`create_dataloader_v1`**：包一层 PyTorch `DataLoader`，默认 `batch_size=4,
  max_length=256, stride=128, shuffle=True, drop_last=True, num_workers=0`。
  `stride < max_length` 时窗口重叠，起到数据增强作用。

### 3.3 ch03：注意力机制的三个台阶

1. **简化自注意力** `SelfAttention_v1/v2`：用 `nn.Parameter` 和 `nn.Linear`
   两种写法算 `Q@K^T`，理解「注意力 = 加权求和」。
2. **因果注意力** `CausalAttention`：用 `torch.triu(..., diagonal=1)` 生成上三角掩码，
   把未来位置填 `-inf` 再做 softmax，保证**只能看见过去**。
   掩码用 `register_buffer` 注册为缓冲区而非参数（不参与训练但跟随设备迁移）。
3. **多头注意力** `MultiHeadAttention`：核心技巧是把 `d_out` 拆成
   `num_heads × head_dim`，用一次 `view + transpose` 完成「隐式分头」，
   避免写 `for` 循环和多个独立线性层。

```python
# 隐式分头：不增加参数，只改形状
keys = keys.view(b, num_tokens, self.num_heads, self.head_dim).transpose(1, 2)
# (b, num_tokens, d_out) → (b, num_heads, num_tokens, head_dim)
attn_scores = queries @ keys.transpose(2, 3)          # 每个头的点积
attn_scores.masked_fill_(mask_bool, -torch.inf)        # 因果掩码
attn_weights = torch.softmax(attn_scores / keys.shape[-1]**0.5, dim=-1)
context_vec = (attn_weights @ values).transpose(1, 2).contiguous().view(b, num_tokens, self.d_out)
context_vec = self.out_proj(context_vec)               # 输出投影
```

`/ sqrt(head_dim)` 这步缩放是训练稳定的关键：不缩放的话点积随维度增大而变大，
softmax 会进入梯度极小的饱和区。

### 3.4 ch04：把积木搭成 GPT

四个自定义组件（都不直接用 `nn` 的现成实现，为了讲清原理）：

| 组件 | 实现要点 |
|---|---|
| `LayerNorm` | 手写 `(x-mean)/sqrt(var+eps) * scale + shift`，注意 `unbiased=False` |
| `GELU` | 手写 tanh 近似：`0.5x(1+tanh(√(2/π)(x+0.044715x³)))` |
| `FeedForward` | 线性 → GELU → 线性，中间层扩到 `4×emb_dim` |
| `TransformerBlock` | **Pre-LN** 结构 + 残差：注意力/前馈前先归一化 |

```python
def forward(self, x):
    shortcut = x
    x = self.norm1(x)      # Pre-LN：先归一化再进子层
    x = self.att(x)
    x = self.drop_shortcut(x)
    x = x + shortcut       # 残差
    # 前馈块同理
```

**`GPTModel` 前向流程**（这是全书的心脏，只有 10 行）：

```python
tok_embeds = self.tok_emb(in_idx)                      # 查词表 → 向量
pos_embeds = self.pos_emb(torch.arange(seq_len))       # 学习式位置嵌入
x = tok_embeds + pos_embeds                            # 相加（不是拼接）
x = self.drop_emb(x)
x = self.trf_blocks(x)                                 # N 层 Transformer
x = self.final_norm(x)
logits = self.out_head(x)                              # 投影回词表大小
```

- 位置信息是**学习式**的（`nn.Embedding(context_length, emb_dim)`），
  不是正弦式——这是 GPT-2 的做法，也是后面 ch05 转换成 Llama（用 RoPE）时的主要差异点。
- `out_head` **无偏置**，且可以选择与 `tok_emb` **权重共享**（书中作为练习）。

**`generate_text_simple`**：最朴素的贪心生成——每次取 `logits[:, -1, :]` 里的
`argmax`，拼回序列，再把序列裁到 `context_size` 内循环。第 4 章用它生成的是乱码，
因为模型还没训练，这恰好是第 5 章的动机。

### 3.5 ch05：预训练 + 加载 GPT-2 权重

**训练循环 `train_model_simple`** 是全书工程骨架：

```python
for epoch in range(num_epochs):
    for input_batch, target_batch in train_loader:
        optimizer.zero_grad()
        loss = calc_loss_batch(...)          # 交叉熵，logits 展平后与 target 比
        loss.backward()
        optimizer.step()
        if global_step % eval_freq == 0:     # 周期性评估
            train_loss, val_loss = evaluate_model(...)
    generate_and_print_sample(...)           # 每个 epoch 结束打印一段生成样本
```

配套工具函数形成了通用工具箱，后面 ch06/ch07 直接复用：
`calc_loss_batch` / `calc_loss_loader` / `evaluate_model` /
`generate_and_print_sample` / `text_to_token_ids` / `token_ids_to_text` / `plot_losses`。

**超参数**（脚本里的默认值）：

```python
OTHER_SETTINGS = {"learning_rate": 5e-4, "num_epochs": 10,
                  "batch_size": 2, "weight_decay": 0.1}
```

训练/验证按 90/10 切分，`stride == context_length`（不重叠）用于评估，
优化器 `AdamW`。训练文本是短篇小说 *The Verdict*（约 20 KB，
`ch02/01_main-chapter-code/the-verdict.txt`），脚本会自动从 GitHub 下载。

**`gpt_download.py` 的三个巧思**（很有借鉴价值）：

1. `download_and_load_gpt2` 支持 `124M/355M/774M/1558M` 四档，
   从 OpenAI 的 Azure blob 下载，且内置 **backup URL**（Backblaze B2 镜像）——
   主源挂了自动切换，还带 `tqdm` 进度条和断点式「大小一致就跳过」。
2. 用 **TensorFlow**（`tf.train.load_variable`）读 GPT-2 原始的 TF checkpoint，
   再 `np.squeeze` 去掉单例维度——因为 OpenAI 发布的就是 TF 格式。
3. `load_gpt2_params_from_tf_ckpt` 把扁平的 `model/h0/attn/c_attn/w` 这类变量名
   **递归解析成嵌套字典** `params["blocks"][0]["attn"]["c_attn"]["w"]`，
   让后续 `load_weights_into_gpt` 能按层索引。

这也解释了为什么 `requirements.txt` 里有 `tensorflow`——只为读权重，不用于建模。

### 3.6 ch06：分类微调——把生成模型改造成判别模型

**数据**：UCI SMS Spam Collection（5574 条，spam 747 / ham 4825）。
`create_balanced_dataset` 把 ham 下采样到 747 条，得到 **1494 条平衡数据**；
`random_split(0.7, 0.1)` → **1045 / 149 / 300**（train/val/test）。
`SpamDataset` 预分词，用 `50256`（即 `<|endoftext|>`）当 padding，
`max_length` 取训练集最长序列 = **120**，`batch_size=8`。

**改造手法（这是本章精髓）**：

```python
for param in model.parameters():
    param.requires_grad = False          # ① 全部冻结

num_classes = 2
model.out_head = torch.nn.Linear(768, num_classes)   # ② 换掉输出头

for param in model.trf_blocks[-1].parameters():      # ③ 只解冻最后一层
    param.requires_grad = True
for param in model.final_norm.parameters():
    param.requires_grad = True
```

**关键差异**：分类只用**最后一个 token 的 logits**（`model(x)[:, -1, :]`）算交叉熵，
而不是像语言建模那样所有位置都算 loss。

**训练**：`AdamW(lr=5e-5, weight_decay=0.1)`，5 个 epoch。
书中结果是微调前测试准确率 48.75%（接近瞎猜），微调后
**训练 97.21% / 验证 97.32% / 测试 95.67%**——只用 1494 条样本、
几分钟训练，这就是「预训练 + 微调」威力的最好证明。

保存由 notebook 完成：`torch.save(model.state_dict(), "review_classifier.pth")`，
`load-finetuned-model.ipynb` 负责重载。

### 3.7 ch07：指令微调——让模型学会「听话」

**数据**：仓库自带 `instruction-data.json`，**1100 条** instruction/input/output，
按 85/10/5 → **935 / 110 / 55**。

**提示模板**（这决定了模型的行为）：

```text
Below is an instruction that describes a task. Write a response that
appropriately completes the request.

<<instruction>>  {instruction}
<<input>>        {input}
<<response>>     {output}
```

（实际代码里这三个标记是 `### Instruction:`、`### Input:`、`### Response:`，
此处改写只为避免与 Markdown 标题语法冲突。）

**`custom_collate_fn` 做了三件精细的事**（很多人会忽略）：

1. 动态 padding（按 batch 内最长序列，而非全局最长）。
2. 给每条序列末尾补一个 `<|endoftext|>` 再右移构造 target。
3. **把 targets 里第一个之后的 padding 全部置为 `ignore_index=-100`**——
   否则模型会去学习「预测 padding」，污染 loss。

**与 ch06 的对比**：ch07 **不冻结任何层、不换 head**，
全部参数参与下一 token 交叉熵训练（标准 SFT）。
模型升级为 **gpt2-medium (355M)**，`AdamW(lr=5e-5, weight_decay=0.1)`，
`num_epochs=2`，约 **15.66 分钟**。初始 loss 3.839/3.762 → 0.94 左右。

**产出与评估**：对 110 条测试样本生成 256 token 回答，存成
`instruction-data-with-response-standalone.json`，模型权重存为
`gpt2-medium355M-sft-standalone.pth`；`ollama_evaluate.py` 用本地 llama3
当裁判逐条打 0–100 分，**平均 51.75 分**（notebook 内为 49.45，因为抽样不同）。

`exercise_experiments.py` 还演示了四种改进，评分对比很有意思：

| 变体 | 做法 | Llama 3 评分 |
|---|---|---|
| baseline | 原始做法 | 约 50 |
| `mask_instructions` | **指令部分 targets 置 -100，只对回答算 loss** | 47.73 |
| `alpaca_52k` | 换成 Stanford Alpaca 52k 数据集 | 48.16 |
| `phi3_prompt` | 换成 `<|user|>` / `<|assistant|>` 模板 | 48.87 |
| `lora` | 冻结全部 + LoRA（rank 16） | **50.23** |

> 结论有点反直觉：**更大的数据集和「更正确」的 mask 做法并没有提升评分**。
> 这说明在 355M 这个规模上，数据和损失掩码不是瓶颈——作者把这些实验放出来
> 恰恰是为了提醒读者「不要想当然」。

### 3.8 四个 GPT-2 规格的正向 FLOPs（来自 `ch04/02_performance-analysis`）

`flops-analysis.ipynb` 用 `thop.profile` 统计 MACs（`flops = 2 × macs`），
固定 batch=2、输入 (2, 1024)：

| 配置 | 结构 | 单次前向 FLOPs |
|---|---|---|
| gpt-small | 768 / 12 层 / 12 头 | 5.1e+11 |
| gpt-medium | 1024 / 24 层 / 16 头 | 1.4e+12 |
| gpt-large | 1280 / 36 层 / 20 头 | 3.2e+12 |
| gpt-xl | 1600 / 48 层 / 25 头 | 6.4e+12 |

它还做了自动二分 batch 搜索找显存上限（small 到 batch 389、xl 到 143），
并在 A100 上实测 MFU：small 0.59 / medium 0.61 / large 0.74 / **xl 0.81**——
**模型越大，GPU 利用率越高**，这是小模型做实验时的固有劣势。

---

## 四、各章 bonus 材料全清单

README 里说得很清楚：`01_main-chapter-code` 与纸质书同步、不接受扩展；
真正持续更新的知识增量在 bonus 目录。下面按章列出。

### 4.1 ch01（无代码）

`ch01/README.md` 明确写着 "There is no code in this chapter"，只有两个视频链接。

真正的价值在 `ch01/reading-recommendations.md`，它给出了**读这本书的五步法**：

1. **第一遍离线通读**（不看代码，约 20 分钟专注、少干扰，可标注但不查资料）。
2. **第二遍边敲边跑**——结果不一致时，**先对照仓库代码**，再排查包版本、
   随机种子、CPU/CUDA 差异，最后才去提问。
3. **做练习**——先认真自己试，再看 `exercise-solutions.ipynb`。
4. **复习笔记**并延伸查阅，把要点转进自己的笔记软件。
5. **用到自己的项目里**——bonus 材料本质上就是作者自己的迷你项目
   （例如「GQA vs MHA」「RMSNorm vs LayerNorm」「`torch.mps.manual_seed`
   与 `torch.manual_seed` 的差别」）。

还提示：熟悉的内容可以略读；无代码的章节（如第 1 章）可跳过代码相关步骤。
**这份方法论比仓库里的任何单个 notebook 都更值得先读一遍。**

### 4.2 ch02 加分材料

| 目录 | 讲什么 |
|---|---|
| `02_bonus_bytepair-encoder` | 横向对比多种 BPE 实现（含 OpenAI 原始实现，自带 `gpt2_model/encoder.json` + `vocab.bpe`） |
| `03_bonus_embedding-vs-matmul` | 证明「嵌入层」与「对 one-hot 向量做全连接」数学等价 |
| `04_bonus_dataloader-intuition` | 用纯数字而非文本讲清 DataLoader 在干什么，最适合初学者 |
| `05_bpe-from-scratch` | **从零实现并训练一个 GPT-2 BPE 分词器**（含 `tests.py`） |
| `06_bonus_simple-tokenizer-v3` | `SimpleTokenizerV3` 变体 |

### 4.3 ch03 加分材料

| 目录 | 讲什么 |
|---|---|
| `02_bonus_efficient-multihead-attention` | 对比多头注意力的多种实现（含 PyTorch 原生 `scaled_dot_product_attention`），并做基准测试 |
| `03_understanding-buffers` | 专门讲 PyTorch `register_buffer`（因果掩码为什么用 buffer 而不是 parameter） |

### 4.4 ch04 加分材料（详见第五节）

`02_performance-analysis`（FLOPs 分析）、`03_kv-cache`、`04_gqa`、`05_mla`、
`06_swa`、`07_moe`、`08_deltanet`、`09_dsa`、`10_kv-sharing`。

### 4.5 ch05 加分材料

这是全仓库最庞大的部分，19 个子目录：

| 目录 | 讲什么 |
|---|---|
| `02_alternative_weight_loading` | 三种替代权重加载方式（PyTorch 原生 / HF safetensors / HF transformers），防止 OpenAI 链接失效 |
| `03_bonus_pretraining_on_gutenberg` | 在 **Project Gutenberg 全量书籍语料**上真正预训练（含 `prepare_dataset.py`） |
| `04_learning_rate_schedulers` | ⚠ **只有 README，没有代码**——真正的实现（warmup + cosine 衰减 + 梯度裁剪）在 `appendix-D/01_main-chapter-code/appendix-D.ipynb` |
| `05_bonus_hparam_tuning` | 超参数搜索脚本，含 `the-verdict.txt` |
| `06_user_interface` | 用 Chainlit 给预训练模型搭交互界面（`app_orig.py` 与 `app_own.py` 两版） |
| `07_gpt_to_llama` | **一步步把 GPT 改造成 Llama 3.2** 并加载 Meta 权重，另有 `standalone-llama32.ipynb` |
| `08_memory_efficient_weight_loading` | `load_state_dict` 的省内存加载法（大模型加载时避免峰值翻倍） |
| `09_extending-tokenizers` | 给 tiktoken BPE 词表**追加新 token**（领域适配常用技巧） |
| `10_llm-training-speed` | PyTorch 训练加速技巧，含单卡优化与 **DDP 多卡**两个版本 |
| `11_qwen3` | 从零实现 **Qwen3 0.6B/1.7B/4B/8B/32B** 与 **30B-A3B MoE**，含 base/reasoning/instruct/coding 变体与 KV cache 版、聊天界面 |
| `12_gemma3` | 从零实现 **Gemma 3 270M** + KV cache 版 |
| `13_olmo3` | 从零实现 **Olmo 3 7B/32B**（Base/Instruct/Think） |
| `14_ch05_with_other_llms` | 把第 5 章训练流程**原封不动换成** Llama 3.2 或 Qwen3 当底座 |
| `15_tiny-aya` | 从零实现 **Tiny Aya** |
| `16_qwen3.5` | 从零实现 **Qwen3.5** + KV cache 版 |
| `17_gemma4` | 从零实现 **Gemma 4 E2B / E4B** 稠密变体 |
| `18_muon` | 在 GPT 训练里用 **Muon 优化器**（2D 权重用 Muon，嵌入/偏置/归一化仍用 AdamW；推荐 `lr=1e-4` Muon + `lr=5e-5` AdamW，`adjust_lr_fn="match_rms_adamw"`） |
| `19_cpu_mps_differences` | 收集 CPU 与 Apple MPS 结果不一致的实例——**同一个 `torch.manual_seed(123)` 下 `torch.multinomial` 在 CPU 与 MPS 采到不同 token**（各设备有独立 RNG）；规避方法是先 `probs.cpu()` 再采样 |

> ⚠ **导航缺陷**：顶层 `ch05/README.md` 的 bonus 列表**没有链接**
> `14_ch05_with_other_llms`、`15_tiny-aya`、`16_qwen3.5` 这三个较新的目录。
> 只看顶层 README 会漏掉它们（不过 README.md 主表格里有链接）。

### 4.6 ch06 加分材料

| 目录 | 讲什么 | 关键数字 |
|---|---|---|
| `02_bonus_additional-experiments` | **19 组消融实验**：只训第一个/最后一个 token、训哪些层、随机权重、不 padding、禁用因果掩码、LoRA 等 | 参考配置测试 95.00%；只训第一个 token 75.00%；只训输出层 72.00%；LoRA 96.67% |
| `03_bonus_imdb-classification` | 放大到 **50k IMDb 影评**，并与 BERT/RoBERTa/DeBERTa/ModernBERT/逻辑回归对比 | GPT-2 124M 91.88%；ModernBERT-large 95.07%；逻辑回归 88.85%；随机猜 49.91% |
| `04_user_interface` | Chainlit 垃圾短信分类界面 | — |

> **发现一处小瑕疵**：`ch06/03_bonus_imdb-classification/README.md` 里
> 表格与正文对 RoBERTa 和 DeBERTa-v3 的分数记载**互相矛盾**（表格：
> RoBERTa 92.95%、DeBERTa-v3 94.69%；正文恰好相反）。引用数字时以自己复现为准。

### 4.7 ch07 加分材料

| 目录 | 讲什么 |
|---|---|
| `02_dataset-utilities` | `find-near-duplicates.py` 用 TF-IDF 字符 n-gram + 余弦相似度**查重复/近重复样本**（造数据集必备）；另一个 notebook 用 GPT-4 批量造被动语态样本 |
| `03_model-evaluation` | 用 GPT-4 API 和本地 Ollama Llama 3 两种方式打分，并做**评分相关性分析**（Pearson/Spearman/Kendall） |
| `04_preference-tuning-with-dpo` | **从零实现 DPO**：`compute_logprobs` 用 `torch.gather` 累加对数概率，`compute_dpo_loss` 实现 `-logsigmoid(β·[(logπθ(y_w)−logπref(y_w))−(logπθ(y_l)−logπref(y_l))])`，**β=0.1**，policy/reference 都从 SFT 模型初始化，`AdamW(lr=5e-6, wd=0.01)`，1 epoch；train reward margin 从 0.014 升到约 2.9 |
| `05_dataset-generation` | 用 Llama 3 + Ollama 生成合成指令数据；用 GPT-4 做 reflection-tuning 式的数据改进 |
| `06_user_interface` | Chainlit 指令模型聊天界面 |

---

## 五、架构改进专题（ch04 bonus，全仓库最硬核的部分）

这一块不是书里的内容，而是作者把「现代 LLM 到底改了什么」逐个手写实现 + 定量测算。
所有估计脚本都能用 `uv run memory_estimator_*.py` 复现数字。

### 5.1 KV cache（`03_kv-cache`）

**动机**：自回归生成时，第 t 步的 query 要与 t 个历史 key 比较，累计复杂度 O(n²)；
但历史 token 的 K/V 向量**每步都重算**，纯属浪费。

**实现四步**：

1. 在 `MultiHeadAttention` 里 `register_buffer("cache_k", None)` / `cache_v`。
2. `forward(x, use_cache=False)` 增加开关：新算的 `keys_new/values_new`
   要么初始化缓存，要么 `torch.cat` 追加。
3. 加 `ptr_current_pos` 游标，掩码取 `mask[ptr : ptr+num_tokens_Q, :num_tokens_K]`。
4. 模型级 `reset_kv_cache()`，生成时**只把新 token 喂进模型**。

**实现细节**（读代码才能看到）：

- 缓存存的是 `(b, T_cached, num_heads, head_dim)`——在 `transpose(1, 2)` **之前**拼接，`torch.cat(..., dim=1)`。
- 位置编码用**绝对位置** `torch.arange(self.current_pos, ...)`，
  所以每步只喂一个 token 也能保持正确的位置信息（这步很容易写错）。
- 掩码按 `ptr_current_pos` 游标滑动：`mask[ptr : ptr+num_tokens_Q, :num_tokens_K]`。
- **优化版**（`gpt_with_kv_cache_optimized.py`）三处改动：
  ① 把缓存**预分配**为 `torch.zeros(b, num_heads, window_size, head_dim)` 并按切片写入；
  ② 溢出时丢弃最旧 token 实现滑窗截断；
  ③ 因果掩码改成**在线构造** `row_idx + offset < col_idx`，不再预生成 mask buffer。

**实测（Mac Mini M4 CPU，生成 200 token）**：

| 实现 | tokens/sec |
|---|---|
| `gpt_ch04.py`（无缓存） | 27 |
| `gpt_with_kv_cache.py` | **144**（≈5×） |
| `gpt_with_kv_cache_optimized.py`（预分配 + 滑窗） | **166** |

**重要结论**：作者明确指出，在这个小模型上 **CUDA 上加速会消失**，
因为设备传输与通信开销盖过了缓存收益。这提醒我们：优化要看实际瓶颈。

**代价**：显存随序列长度线性增长，且训练时不能用。

### 5.2 GQA（`04_gqa`）——分组查询注意力

多个 query 头**共享同一组 K/V 头**。极端情况（1 组）就是 MQA。

KV 显存公式：
`bytes ≈ batch × seqlen × (emb_dim/n_heads) × n_layers × 2 × bytes_per_elem × n_kv_heads`

实测配置（emb_dim 4096、32 头、32 层、上下文 32768、bf16、4 组）：

```
MHA total KV cache  : 17.18 GB
GQA total KV cache  :  4.29 GB
Savings             : 75.00%   (恰好 4×)
```

**实现要点**：`W_key`/`W_value` 的输出维度变成 `num_kv_groups * head_dim`，
再用 **`repeat_interleave(group_size, dim=1)`** 把 K/V 扩回 `num_heads`
（代码注释特意指出用 `repeat` 会得到**错误的交错顺序**——这是个真实易踩的坑）。
缓存只存 `(b, T, num_kv_groups, head_dim)`，直接省内存。

用 GPT 实测（32768 token 生成）：显存 1.54 GB → 0.63 GB，但速度 72 → 63 tok/s。
作者解释：整体显存里全连接层占大头，所以端到端看不出 4× 的收益。

### 5.3 MLA（`05_mla`）——多头潜在注意力（DeepSeek V2/V3/R1）

思路与 GQA 不同：**不共享头，而是把 K/V 压缩到低维潜在空间再存**，
用时再投影回去。

`bytes ≈ batch × seqlen × n_layers × latent_dim × bytes`

**实现**：`W_DKV` 把输入下投影到 `latent_dim` 得到 `c_kv`，
再用 `W_UK` / `W_UV` 上投影出各头的 K / V。
**缓存里只存 `c_kv`，形状 `(b, T, latent_dim)`**——这是与 GQA 最本质的区别
（GQA 减少 KV 头数，MLA 保留头数但只缓存压缩后的 latent）。
注意 query 的压缩只在训练时用，这份实现没做；`latent_dim` 默认取 `max(16, d_out//8)`。

实测（emb_dim 2048 → latent_dim 1024）：MHA 3.25 GB / GQA 0.81 GB / **MLA 0.81 GB**，
压缩率 75.19%。脚本实测用 8× 压缩（768 → 192）：显存 1.54 GB → 0.68 GB。

**为什么 DeepSeek 选 MLA 而不是 GQA**：README 引用了 DeepSeek V2 论文的消融图——
**GQA 表现比 MHA 差，而 MLA 比 MHA 还好**。也就是说 MLA 是「又省显存又涨点」。

### 5.4 SWA（`06_swa`）——滑动窗口注意力

每个 token 只看固定大小的局部窗口，把公式里的 `seqlen` 换成窗口大小 `W`。

Gemma 2 用 1:1 局部/全局混合、窗口 4096；**Gemma 3 改成 5:1、窗口缩小到 1024**，
而消融显示质量损失很小。

实测（窗口 1024、5:1、32 层）：MHA 17.18 GB → **MHA+SWA 3.14 GB**；
GQA 4.29 GB → **GQA+SWA 0.78 GB**（Gemma 3 就是 SWA+GQA 组合）。

**哪些层用 SWA 是代码控制的**：`GPTModel.__init__` 里用
`use_swa = (i % (stride+1)) < stride` 逐块设置 `blk.att.sliding_window_size`
（不用的层置 `None`）。掩码由 `diff = q_pos - k_pos; mask = (diff < 0) | (diff >= W)`
在线生成；缓存只保留最后 W 个。实测 5:1 时是 **27 层 SWA / 5 层 full**。

### 5.5 MoE（`07_moe`）——混合专家

把每个 FFN 换成 N 个专家 + 一个路由器，每个 token 只激活 top-k 个。
参数量（容量）大涨，但单 token 计算量不涨。

实测（emb_dim 7168、hidden 14336、8 专家、top-2、SwiGLU、参数量对齐）：

```
Dense FFN params    : 308,281,344 (0.62 GB)   ← 全部激活
MoE TOTAL params    : 308,338,688 (0.62 GB)
MoE ACTIVE/Token    :  77,127,680 (0.15 GB)   ← 只激活 1/4
```

端到端实测：FFN 激活显存 0.19 MB → 0.04 MB（**降 4–5×**），
但 FFN 计算时间 0.759 ms → 1.555 ms（**翻倍**，路由有开销）。

**DeepSeek-V3 实例**：256 专家、总参数 671B、每 token 只激活 9 个
（1 个共享专家 + 8 个路由专家）→ 实际只用 37B。共享专家（always-on）
的作用是让公共模式不必被多个专家重复学习。

**代码要点**：路由器就是一个 `nn.Linear(emb_dim, num_experts, bias=False)`；
`torch.topk` 选 top-k 后，**softmax 只作用在 top-k 的分数上**（不是全专家 softmax）；
专家用 SwiGLU（`silu(fc1(x)) * fc2(x)` → `fc3`）；
前向按 `torch.unique` 遍历被选中的专家，用 `index_select` 收集 token、
`index_add_` 按概率加权写回。`num_experts=0` 时自动回退成 dense FFN，
方便做对照实验。

> 想找**训练过的** MoE，README 指向
> `ch05/11_qwen3/standalone-qwen3-moe-plus-kvcache.ipynb`。

### 5.6 Gated DeltaNet（`08_deltanet`）——线性注意力

Qwen3-Next 与 Kimi Linear 采用的 **3:1 混合**（3 层线性 + 1 层全注意力）。
README 给了一份可读的 `GatedDeltaNet` 实现：

```python
S = x.new_zeros(b, num_heads, head_dim, head_dim)   # 固定大小的循环状态
for t in range(num_tokens):
    S = S * a_t                                     # α：衰减门，忘掉多少旧记忆
    kv_mem = (S * k_t.unsqueeze(-1)).sum(dim=-2)
    delta = (v_t - kv_mem) * b_t                    # β：更新门，delta 规则
    S = S + k_t.unsqueeze(-1) * delta.unsqueeze(-2)
    y_t = (S * q_t.unsqueeze(-1)).sum(dim=-2)
```

- 没有 n×n 注意力矩阵，改成一个**固定尺寸的状态 S 逐步更新**（像 RNN）。
- 复杂度从 O(n²) 降到 **O(n)**。
- 显存 `cache = batch × n_heads × d_head × d_head × bytes`——**与上下文长度无关**。
- 代价：全局上下文建模能力被压缩进一个固定状态，所以必须保留 3:1 的全注意力层。
- 门控细节：`beta = sigmoid(W_beta(x))`（更新门），
  `alpha = exp(-exp(A_log) * softplus(W_alpha(x) + dt_bias))`（衰减门，
  用 softplus + 可学习初值，是 Mamba 系的典型写法）；q/k 先做 **L2 归一化**，
  输出再经 `RMSNorm` 与 `silu(gate)` 门控。

> ⚠ 该目录**只有 README 和一个绘图脚本**，没有独立的 `.py` 实现——
> 代码以 README 里的片段呈现。README 也明确说明省略了卷积混合（conv mixing）。

另外还讲了 **gated attention**：标准注意力输出乘一个 sigmoid 门，
Qwen3-Next 称它能消除 Attention Sink 和 Massive Activation 问题。

### 5.7 DSA（`09_dsa`）——DeepSeek 稀疏注意力（V3.2）

**区别于 SWA 的固定窗口：DSA 用学习出来的选择机制。**

- **Lightning Indexer**：用少量轻量头给每个历史 token 打相关性分
  `I(t,s) = Σ w·ReLU(q·k/√d)`。
- **Token Selector**：只保留 top-K 个位置，其余在 softmax **之前**置 −∞。

脚本参数：`--index_n_heads 4 --index_head_dim 64 --topk 64`。
生产级融合实现能把注意力从 **O(L²) 降到 O(L·k)**；
这个教学实现仍保留稠密分数矩阵，所以只教「选择逻辑」，不提供真正的算力节省。

**实现细节**：`W_k_index` 的 key 是**所有索引头共享**的（`d_model → d_I`）；
选择后构造一个全 −inf 的 `sparse_mask`，再用 `scatter_` 把 top-K 位置置 0，
与因果掩码相加后在 softmax 前应用。KV 缓存除 `cache_k/cache_v` 外
**还必须额外缓存 `cache_x`**（因为 indexer 需要全部历史 hidden state）——
这是个容易被忽略的额外成本。

`test_dsa.py` 有 6 个测试，其中两个很值得学：验证 `topk >= T` 时结果
**等价于稠密注意力**；以及把 `LightningIndexer` 与 HuggingFace 的
`GlmMoeDsaModel` indexer **逐元素对齐**。

> ⚠ 顶层 `ch04/README.md` 的 bonus 列表里**漏掉了 `09_dsa`**，容易找不到。

### 5.8 跨层 KV 共享（`10_kv-sharing`）——Gemma 4 E2B/E4B 用的

把 GQA「层内共享」的思路推广到「**跨层共享**」：
早期层自己算 K/V，后面层复用前面层的 K/V，但**每层仍算自己的 query**。

公式把 `n_layers` 换成 `n_kv_producing_layers`。实测 Gemma 4 E2B 式配置
（上下文 131072、35 层其中 15 层产 K/V）：

```
MHA total KV cache        : 37.58 GB
GQA total KV cache        :  4.70 GB
GQA + KV sharing          :  2.01 GB
Savings vs MHA            : 94.64%
```

### 5.9 一览对照

| 技术 | 省的是什么 | 代价 | 代表模型 |
|---|---|---|---|
| KV cache | 重复计算 | 显存线性涨；不能用于训练 | 全部自回归 LLM |
| GQA | KV 头数（~4×） | 建模性能略降（DeepSeek 消融显示比 MHA 差） | Llama 4、Qwen3、Gemma 3、gpt-oss |
| MLA | 压缩 K/V 到潜在空间 | 多一次矩阵乘 | DeepSeek V2/V3/R1 |
| SWA | 只存窗口内 K/V | 全局上下文受限 | Gemma 2/3 |
| MoE | 每 token 激活参数量 | 路由开销、显存总量更高 | DeepSeek-V3、Qwen3-MoE |
| Gated DeltaNet | KV cache 彻底消失 | 必须混全注意力层 | Qwen3-Next、Kimi Linear |
| DSA | 注意力只算 top-K | 需要索引器开销 | DeepSeek V3.2 |
| 跨层 KV 共享 | 产 K/V 的层数 | 层容量下降 | Gemma 4 E2B/E4B |

---

## 六、从零实现的真实模型（ch05 bonus）

这些 notebook 都不是「调 API」，而是**逐层手写架构 + 手动映射权重**，
只用 `transformers`/`safetensors` 读官方权重文件。`pkg/llms_from_scratch/`
把其中一部分整理成了带单元测试和 CI 的 PyPI 包。

| 目录 | 模型 | 架构要点（读代码核对） |
|---|---|---|
| `07_gpt_to_llama` | **Llama 3.2** | 教科书式的「改造指南」：逐个替换为 **RMSNorm**、**SwiGLU**（SiLU 门控）、**RoPE**（split-halves 布局）、**GQA**（`num_kv_groups=8`），并去掉绝对位置嵌入；RoPE 的 theta base 从 10,000 提到 **500,000** |
| `11_qwen3` | **Qwen3 0.6B/1.7B/4B/8B/32B** 与 **30B-A3B MoE** | GQA + **qk_norm**（对每个 head 的 q/k 做 RMSNorm）、RMSNorm、RoPE、无 bias 线性层；MoE 版用 `gate` 打分 + `topk` 每 token 选 8/128 个专家；含 base/reasoning/coder 变体与 +KV cache 版、Chainlit 聊天界面（含 thinking 模式与多轮） |
| `12_gemma3` | **Gemma 3 270M** | RMSNorm + RoPE + 带 qk_norm 的 GQA + SwiGLU，以及 **sliding/full 混合层**（`sliding_window=512`） |
| `13_olmo3` | **Olmo 3 7B/32B** | Olmo 特有 **post-norm**（而非 pre-norm）+ RMSNorm + q/k RMSNorm；7B 用 MHA + **SWA（窗口 4096）**，32B 改用 **GQA** |
| `15_tiny-aya` | **Tiny Aya 3.35B** | **并行 transformer block**（attention 与 MLP 共用同一归一化输入、残差一次加回）、GQA + SwiGLU + SWA（4096）；滑动层用 RoPE 而**全注意力层用 NoPE**，归一化用无 bias 的 `CohereLayerNorm` |
| `16_qwen3.5` | **Qwen3.5 0.8B** | Qwen3-Next 架构：`layer_types` 按 **3×线性注意力 + 1×全注意力**循环；线性层复用 HF 的 **Gated DeltaNet**（causal Conv1d + chunk/recurrent gated delta rule） |
| `17_gemma4` | **Gemma 4 E2B / E4B** | 滑动/全注意力混合（`sliding_window=512`；E2B 为 `[sliding]×4+[full]`×7，E4B 为 `[sliding]×5+[full]`×7）、**双 RoPE**（local base 10,000；global `partial_rotary_factor=0.25`）、逐层 input 投影与归一化；用到第六节讲的跨层 KV 共享 |

有价值的附带产物是 `*/tests/*_layer_debugger.py` 和 `*-transformers-ref.ipynb`——
**逐层对比自己的实现与 Hugging Face 官方实现的输出**，
这是「我手写的模型到底对不对」的标准验证手段，很值得学。

**性能实测示例**（Gemma 3 270M，来自其 README）：

| 配置 | 硬件 | tokens/sec |
|---|---|---|
| 常规 | Mac Mini M4 CPU | 8 |
| + KV cache | Mac Mini M4 CPU | **130** |
| + KV cache + compile | Mac Mini M4 CPU | **224** |
| 常规 | Nvidia A100 | 28 |
| 常规 + compile | Nvidia A100 | 128 |

注意 CPU 上 KV cache 带来 16× 提升，而 A100 上几乎没变——
又一次印证「优化要针对真实瓶颈」。

### 6.1 训练加速专题（`ch05/10_llm-training-speed`）

`01_opt_single_gpu.py` **按顺序叠加 10 项优化**，每一项都能单独看到收益，
这是全仓库最实用的一页：

1. 动态生成因果掩码（不在每个 head 里存 mask）
2. `torch.set_float32_matmul_precision("high")` 启用 **TF32**
3. `AdamW(fused=True)`（融合优化器内核）
4. DataLoader `pin_memory=True`
5. **bfloat16** 混合精度
6. 用手写的 LayerNorm/GELU 换成 `nn.LayerNorm` / `nn.GELU`
7. 换成 `F.scaled_dot_product_attention`（**FlashAttention**）
8. `torch.compile`
9. **把 vocab_size 从 50257 padding 到 50304**（64 的倍数，对齐 GPU 内存）
10. 增大 batch size

**实测效果**：12,525 → **142,156 tok/s**（单 A100，约 11×），
再用 DDP 上 4×A100 → **419,259 tok/s**。

第 9 点特别值得记住：仅仅把词表大小补到 64 的整数倍就能提速，
因为非对齐的矩阵维度会让 GPU 内核效率下降。

多卡脚本演示了 DDP 的完整套路：`DistributedSampler` + `init_process_group`
（Linux 用 nccl、Windows 用 gloo）+ `DDP(model, device_ids=[rank])` +
每 epoch `sampler.set_epoch(epoch)` + `destroy_process_group()`，
并用 `torchrun --nproc_per_node=N` 启动。

### 6.2 省内存专题（`ch05/08_memory_efficient_weight_loading`）

用 GPT-2 large 演示加载权重时的峰值内存陷阱：
`model.load_state_dict(torch.load(...))` 会让**模型和 state_dict 同时驻留**，
峰值翻倍到 12.8 GB。三种对策（附录 A.8 也讲过前两种）：

| 方法 | 峰值 |
|---|---|
| 朴素 `load_state_dict(torch.load(...))` | 12.8 GB |
| 逐参数复制 | 6.4 → 6.7 GB |
| `torch.device("meta")` 先建空壳再直接载入 GPU | CPU 峰值 4.4 → **1.3 GB** |
| `torch.load(..., mmap=True)` + `load_state_dict(assign=True)` | 更优 |

### 6.3 附录 A–E 的内容

| 附录 | 内容 |
|---|---|
| **A** | PyTorch 入门（无本书前置知识要求）：A.1 什么是 PyTorch、A.2 张量、A.3 计算图、A.4 自动微分、A.5 手写多层神经网络、A.6 高效 DataLoader、A.7 典型训练循环、A.8 保存/加载模型、A.9 GPU（单卡 + 多卡 DDP）。多卡部分提供 `mp.spawn` 与 `torchrun` 两个版本 |
| **B** | 参考文献与延伸阅读（无代码） |
| **C** | 习题解答索引（指向 ch02–ch07 各自的 `exercise-solutions.ipynb`，本身无代码） |
| **D** | **「给训练循环加铃铛和哨子」**——正是「更完善的训练函数」三件套：<br>① **学习率预热**（线性升到 `peak_lr`，`warmup_steps = 20%` 总步数）<br>② **余弦衰减**（`lr = min_lr + (peak_lr-min_lr)·0.5·(1+cos(π·progress))`）<br>③ **梯度裁剪**（`clip_grad_norm_(..., max_norm=1.0)`）<br>作者还顺手修正了纸书里的 off-by-one：`global_step > warmup_steps` 应为 `>=`，否则预热结束后会漏裁一步 |
| **E** | **LoRA 参数高效微调**：`LoRALayer`（A 用 kaiming 初始化、**B 零初始化**，所以初始时不影响原权重）、`LinearWithLoRA`（`linear(x) + lora(x)`）、`replace_linear_with_lora`（递归替换所有 `nn.Linear`）。加上 `(alpha/rank)` 缩放后不同 rank 可直接比较、不必重调学习率。<br>**数字**：可训练参数 124,441,346 → 冻结后 0 → LoRA 后 **2,666,528**（减少约 50 倍）；在 SMS spam 上从 46.25/45.00/48.75% 提升到 **99.81/97.99/96.67%**，只用 **2.16 分钟** |

附录 D 是很多人会跳过但极其重要的一节——第 5 章的训练循环是「教学版」，
**附录 D 才是能真正用来训练的版本**。第 5 章的 `05_bonus_hparam_tuning`
就是基于它做的网格搜索（`batch_size ∈ [2,4,8,16]`、`weight_decay ∈ [0.1,0.01,0.0]` 等）。

---

## 七、环境配置与硬件要求

### 7.1 环境方案（`setup/`）

由简到繁的六种选择：

1. **Quickstart**：直接 `pip install -r requirements.txt`。
2. **uv**（作者首推，`setup/01_optional-python-setup-preferences`）：
   `uv pip install -r requirements.txt`；想一次装齐所有 bonus 依赖用
   `uv pip install --group bonus`；也有 `uv sync --dev --python 3.11` 的写法。
   作者给的速度对比：`conda install`（基线）→ `pip install` 快 2–10× →
   `uv pip install` 再快 5–10× → `uv add` 再快 2–5×。
3. **Conda / miniforge**（uv 出问题时的退路）：
   `conda create -n LLMs python=3.10`。
4. **pixi**（conda-forge 风格，`pixi.toml`）：锁定 Python 3.10、pytorch-cpu、
   tiktoken 等，`pixi run jupyter lab`；`[environments] tests = ["tests"]`
   提供 notebook 测试环境（`pytest` + `nbval` + `pytest-ruff`）。
   作者提示 **Windows 上 `uv add` 处理 pyproject 依赖会有问题，推荐用 pixi**。
5. **Docker / Dev Container**（`setup/03_optional-docker-environment`）：
   基础镜像 `pytorch/pytorch:2.5.0-cuda12.4-cudnn9-runtime`，
   `runArgs: ["--runtime=nvidia", "--gpus=all"]`；无 GPU 就把 runArgs 删掉。
6. **云**：Google Colab、Lightning AI Studio（环境持久，配一次就够），
   `setup/04_optional-aws-sagemaker-notebook` 另有 CloudFormation 模板
   （`ml.g4dn.xlarge`、50 GB 卷）。

编辑器配套：`setup/.vscode/extensions.json` 推荐 6 个扩展（Python、Jupyter、
Docker、Remote、Markdown Alert、PDF、Rainbow CSV）。

自检脚本：`python python_environment_check.py`（在 `setup/02_installing-python-libraries/`），
它用 `packaging` 解析根目录 `requirements.txt` 并逐包比对已装版本，
打印 `[OK]`/`[FAIL]`；同目录还有 notebook 版可核对 JupyterLab 是否连错 conda 环境。
（该脚本本身只要求 Python ≥ 3.9。）

### 7.2 依赖与版本

`pyproject.toml`（包版本 1.0.18，要求 **Python >= 3.10, < 3.15**）：

- 核心：`torch>=2.2.2`、`jupyterlab>=4.0`、`tiktoken>=0.5.1`、
  `matplotlib>=3.7.1`、`tqdm>=4.66.1`、`numpy>=1.26`、`pandas>=2.2.1`、`pytest>=9.1.1`
- **注意**：`tensorflow` 是**核心依赖**之一（`tensorflow-cpu>=2.18.0` on Windows/Linux，
  macOS 用 `tensorflow>=2.18.0`）——**只为读 GPT-2 的 TF checkpoint**，不用于建模。
- 需要 <3.13 的版本约束在 tensorflow 上（3.13+ 无对应 TF 版本）。

`[dependency-groups] bonus` 里是加分材料专用依赖：
`transformers>=5.0.0`、`safetensors`、`huggingface_hub`、`tokenizers`、
`scikit-learn`、`sentencepiece`、`chainlit`、`openai`、`blobfile`、`thop` 等。

### 7.3 硬件

**这是这个项目最友好的地方**：正文全部章节「**设计为在普通笔记本上就能跑完**」，
不需要专用硬件；有 NVIDIA GPU 会自动使用（但注意——**很多脚本是 `cuda` 否则 `cpu`，
有意不支持 `mps`**，见下节）。作者本人在 M3 MacBook Air 上测试过全部正文章节。

`git clone --depth 1` 只需约 **10 MB**，对网络和磁盘都极友好
（图片全部外链到作者网站，这是体积小的原因，也是图片可能加载不出来的原因）。

---

## 八、建议的学习路线

### 路线 A：完整走一遍（推荐给系统学习）

1. `setup/README.md` 配环境 → `python_environment_check.py` 自检。
2. 附录 A 的 `code-part1.ipynb` / `code-part2.ipynb` 快速补齐 PyTorch。
3. ch02 → ch03 → ch04 → ch05 → ch06 → ch07 的 `01_main-chapter-code/chXX.ipynb`
   **按顺序逐个跑通**，每个 notebook 配 `exercise-solutions.ipynb` 做练习。
4. 卡住时查 `troubleshooting.md`。

### 路线 B：只想要能跑的代码（跳过教学 notebook）

直接用 PyPI 包，一行导入：

```python
from llms_from_scratch.ch04 import GPTModel, generate_text_simple
from llms_from_scratch.ch05 import train_model_simple, load_weights_into_gpt
from llms_from_scratch.kv_cache.gpt2 import GPTModel   # 带 KV cache 的版本
```

### 路线 C：针对特定兴趣的捷径

| 你的兴趣 | 直接看 |
|---|---|
| 分词器原理 | `ch02/05_bpe-from-scratch` |
| 注意力公式推导 | `ch03/01_main-chapter-code/ch03.ipynb` |
| 推理加速 | `ch04/03_kv-cache` → `ch05/12_gemma3`（有实测数据） |
| 现代架构对比 | `ch04/04_gqa`、`05_mla`、`06_swa`、`07_moe`、`08_deltanet`、`10_kv-sharing` |
| 读真实模型源码 | `ch05/07_gpt_to_llama` → `ch05/11_qwen3` |
| 做文本分类 | `ch06/01_main-chapter-code` → `ch06/03_bonus_imdb-classification` |
| 对齐 / RLHF | `ch07/04_preference-tuning-with-dpo/dpo-from-scratch.ipynb` |
| 省显存/省内存技巧 | `ch05/08_memory_efficient_weight_loading`、`ch05/10_llm-training-speed` |
| 训练更快 | `ch05/18_muon`、`ch05/10_llm-training-speed` |

### 路线 D：想自己也做一个项目

抄 `pkg/llms_from_scratch/` 的组织方式：把各章代码抽成模块 + 写 `tests/` +
用 GitHub Actions 跑 CI（仓库里有 Linux/Windows/macOS 三套工作流）。
`conftest.py` 和 `.github/scripts/check_links.py` 展示了如何维护一个教学仓库的质量。

---

## 九、注意事项与坑

### 9.1 这个仓库本身的坑

1. **本机特有的 TLS 坑**：见 1.2 节，必须加 `-c http.sslBackend=openssl`。
2. **时间戳不可信**：见 1.3 节。
3. **`reasoning-from-scratch/` 是空目录**：它是 git submodule，指向作者的续作
   *Build a Reasoning Model (From Scratch)*。`--depth 1` 克隆不会拉 submodule。
   需要的话单独执行：
   ```powershell
   git submodule update --init --recursive
   ```
   （该 submodule 的克隆同样需要 openssl 后端。）
4. **图片全部外链**：notebook 里的图来自 `sebastianraschka.com`，
   断网或被墙时图不显示。`troubleshooting.md` 专门讲了这个问题。
5. **不要直接改正文 notebook**：作者建议先 fork，或把 `ch02.ipynb` 复制成
   `ch02_experiments.ipynb` 再改；notebook 是 JSON，Git diff/冲突极难读。
   需要的话装 `nbdime`：`pip install nbdime && nbdime config-git --enable`。
6. **`ch06/03_bonus_imdb-classification/README.md` 数字自相矛盾**（见 4.6 节注）。
7. **`env:` 之类的环境变量在沙箱里可能读不到**（本例中 `Get-ChildItem env:` 会报错），
   与本仓库无关，但会影响脚本调试。

### 9.2 作者明确提示的技术坑

1. **不要盲目加 MPS 支持**：`troubleshooting.md` 明确说，很多脚本故意不选 `mps`
   后端，因为早期 PyTorch/MPS 在训练和微调上结果不稳定（loss 尖峰、生成质量差、
   与书中结果不符）。Apple Silicon 用户若遇到 loss 发散，**先用 `cpu` 复现**。
   另外 CUDA 专属选项（`pin_memory=True`、`torch.compile`、DDP 多卡）需要单独的守卫。
2. **MoE 的显存节省只在激活层面**：端到端峰值显存几乎不变（权重和 KV cache 才是大头）。
3. **KV cache 在小模型 + CUDA 上可能不加速**（见 5.1 节）。
4. **`torch.cat` 实现 KV cache 有性能瓶颈**：真实部署要预分配张量并按切片写入。
5. **`gpt_download.py` 依赖 TensorFlow**：如果 TF 装不上，可走
   `ch05/02_alternative_weight_loading` 的 HF safetensors 路线。
6. **ch06/ch07 的训练脚本不保存模型**：保存动作在 notebook 里
   （`review_classifier.pth`、`gpt2-medium355M-sft.pth`），
   如果只跑 `.py` 脚本会以为「白训了」。

---

## 十、总体评价

### 优点

1. **真正的「从零」**：GPT 的每个组件（LayerNorm、GELU、多头注意力、残差、
   位置嵌入）都是手写，不用 `nn.Transformer`，这是理解 LLM 最有效的方式。
2. **闭环完整**：从原始文本一路走到能分类、能听指令的模型，中间没有断点。
3. **可负担**：正文全部能在一台笔记本上跑完；仓库只有 ~10 MB。
4. **bonus 材料含金量极高**：KV cache、GQA、MLA、SWA、MoE、Gated DeltaNet、
   DSA、跨层 KV 共享——**基本覆盖了 2023–2025 年所有主流的注意力/FFN 改进**，
   而且每个都给公式 + 可运行脚本 + 实测数字，不是空谈。
5. **有真实模型的完整复现**：Llama 3.2、Qwen3（含 MoE）、Gemma 3/4、Olmo 3 等，
   还配逐层 debugger 与 HF 官方实现对齐验证——这是自学架构最缺的一环。
6. **定量而非定性**：所有「省了多少」都有具体数字和可复现脚本。
7. **工程规范**：PyPI 包、单元测试、三平台 CI、链接检查，超出一般教学仓库水准。

### 局限

1. **正文与书的耦合**：正文 notebook 与印刷版严格对应且不接受扩展，
   想深入只能看 bonus，而 bonus 组织相对松散（靠 README 导航）。
2. **ch05 目录过于臃肿**（19 个子目录、30 个 notebook），新手容易迷路。
3. **部分 bonus 只讲省显存不保证效果**：多个 README 明确说「模型没训练，输出是乱码，
   只是 drop-in replacement」——不要误以为改了架构就更好。
4. **个别文档有小笔误**（如 ch06/03 的分数矛盾）。
5. **不外链图片**这个选择牺牲了离线可用性。

### 一句话结论

如果你的目标是**真正搞懂 LLM 内部怎么运转**（而不是调 API），
这个仓库目前是性价比最高的中文/英文通用资源之一：
正文带你把 GPT 从零搭起来，bonus 带你走完从 GPT-2 到 DeepSeek-V3.2 / Gemma 4
的全部架构演进，且每个结论都能自己跑出数字来验证。

---

## 附：本报告引用的关键文件索引

| 内容 | 路径 |
|---|---|
| 全书路线图 | [README.md](README.md) |
| GPT 完整实现 | [ch04/01_main-chapter-code/gpt.py](ch04/01_main-chapter-code/gpt.py) |
| 预训练 + 训练循环 | [ch05/01_main-chapter-code/gpt_train.py](ch05/01_main-chapter-code/gpt_train.py) |
| GPT-2 权重下载/解析 | [ch05/01_main-chapter-code/gpt_download.py](ch05/01_main-chapter-code/gpt_download.py) |
| 分类微调 | [ch06/01_main-chapter-code/gpt_class_finetune.py](ch06/01_main-chapter-code/gpt_class_finetune.py) |
| 指令微调 | [ch07/01_main-chapter-code/gpt_instruction_finetuning.py](ch07/01_main-chapter-code/gpt_instruction_finetuning.py) |
| KV cache 原理与实测 | [ch04/03_kv-cache/README.md](ch04/03_kv-cache/README.md) |
| DPO 从零实现 | [ch07/04_preference-tuning-with-dpo/dpo-from-scratch.ipynb](ch07/04_preference-tuning-with-dpo/dpo-from-scratch.ipynb) |
| 可安装的包 | [pkg/llms_from_scratch/README.md](pkg/llms_from_scratch/README.md) |
| 常见问题 | [troubleshooting.md](troubleshooting.md) |
| 环境说明 | [setup/README.md](setup/README.md) |
| 依赖清单 | [requirements.txt](requirements.txt) · [pyproject.toml](pyproject.toml) |
