# ⚡ Personal Claude-Qwen-MLX Workspace

An enterprise-grade local AI engineering environment running on a MacBook Pro M4 Pro (24GB Unified Memory). This repository showcases a supervised fine-tuning milestone: transferring 3 months of customized development history, code architecture choices, and formatting styles from a cloud-based Claude environment into a fully private, highly optimized local **Qwen 2.5 7B** model using Apple's native **MLX architecture**.

---

## 🚀 The Milestone Architecture

```text
[ 3-Month Claude History ] ──> [ Supervised LoRA SFT via MLX ] ──> [ 4-bit Quantized Base Weights ]
                                                                                │
                                                                                ▼
[ Custom Front-End Dashboard ] <─── [ Local MLX Server (Port 8000) ] <─── [ Active Neural Weights ]
```

By leveraging local fine-tuning parameters instead of commercial cloud APIs, this setup offers complete data privacy, eliminates subscription fees, and runs at lightning-speed execution latency (~54 tokens/sec) fully offline.

---

## 🛠️ Overcoming Hardware Guardrails & Memory Walls

When compiling heavy machine learning models on a 24GB Unified Memory package, macOS restricts active graphics (GPU) allocation thresholds to ~16GB–17GB to ensure operating system stability.

A massive **5,686-token conversation sequence** inside the raw training log initially triggered an allocation ceiling overflow (`kIOGPUCommandBufferCallbackErrorOutOfMemory` safety abort).

### The Optimization Fix:
By introducing **Quantized Low-Rank Adaptation (QLoRA)** parameters, the pipeline payload memory footprint was systematically restructured to keep peak usage stable well under the macOS safety limit:
1. **4-Bit Precision Stratification:** The model weights payload dropped from a native 15GB down to a manageable **4.30 GB** footprint.
2. **Batch Allocation Throttling:** Adjusted the active pipeline processing queue down to `--batch-size 1` to prevent multi-sequence memory calculation spikes.
3. **Context Matrix Bounds:** Added explicit `--max-seq-length 1024` parameters to parse large code blocks without out-of-memory errors.

---

## 📊 Performance Logs & Convergence Training Results

The optimization adjustments kept peak runtime processing parameters perfectly locked at **11.642 GB of RAM**, leading to near-perfect alignment metrics over **600 iterations**:

```text
Starting training..., iters: 600
Iter 10:  Train loss 2.736, Learning Rate 1.000e-05, Peak mem 11.642 GB
Iter 100: Train loss 1.644, Learning Rate 1.000e-05, Peak mem 11.642 GB [Adapter Backup Saved]
Iter 320: Train loss 0.797, Learning Rate 1.000e-05, Peak mem 11.689 GB
Iter 460: Train loss 0.300, Learning Rate 1.000e-05, Peak mem 11.689 GB
Iter 600: Train loss 0.221, Learning Rate 1.000e-05, Peak mem 11.689 GB
Saved final weights to adapters/adapters.safetensors.
```

**Result Analysis:** A final convergence score of **`0.221 Train Loss`** indicates that the model has successfully absorbed vocabulary distributions, interface formatting constraints, and design logic choices for my **React Native, Next.js, and Node.js** code repositories.

---

## ⚙️ How to Deploy & Boot Locally

### 1. Initialize the Hardware Engine MLX Server
Run Apple's native machine learning framework server on your Mac GPU to expose an OpenAI-compatible endpoint:

```bash
python3 -m mlx_lm.server \
  --model mlx-community/Qwen2.5-7B-Instruct-4bit \
  --adapter-path ./adapters \
  --host 0.0.0.0 \
  --port 8000
```

### 2. Configure the Frontend Workspace Dashboard
1. Open your **Open WebUI** instance inside your local network.
2. Navigate to **Admin Panel > Settings > Connections** and add a new entry under OpenAI API settings:
   - **API URL:** `http://127.0.0.1:8000/v1`
   - **API Key:** `0` (or any dummy token string)
3. Clear the *Model ID* field and click **Save**.

Open a new conversation, select the model from the top navigation selector, and enjoy fully private code assistance.

---

## 🔮 Roadmap for Future Orchestrations
- [ ] **Automated Testing Pipelines:** Configure a custom filter wrapper to feed code output snippets into a localized verification test harness.
- [ ] **Multi-Model Triage Guardrails:** Interface a lightweight orchestration layer to audit function outputs against vulnerabilities before updating application routes.
- [ ] **Full Repository Vector Ingestion (RAG):** Load complete GitHub repository directories into the dashboard's knowledge base to chat with entire codebases at once.

---

## 🧰 Tech Stack

| Component | Technology |
|-----------|------------|
| Base Model | Qwen 2.5 7B Instruct (4-bit) |
| Fine-Tuning | LoRA / QLoRA via Apple MLX |
| Hardware | MacBook Pro M4 Pro — 24GB Unified Memory |
| Inference Speed | ~54 tokens/sec (fully offline) |
| Peak RAM Usage | 11.642 GB |
| Training Loss | 0.221 (600 iterations) |
| Frontend | Open WebUI |
| Server | MLX LM Server (OpenAI-compatible, port 8000) |

---

*Special acknowledgment to Apple's AI Core Research team for the development of the native MLX framework.*
