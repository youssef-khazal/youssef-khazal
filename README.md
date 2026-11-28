### Hi, I'm Youssef 👋

M.Sc. graduate in Data Science & AI (Université Côte d'Azur), based in Paris, working on deep learning.
I like building deep-learning models **and checking that their results hold up**: clean evaluation, ablations and failure analysis.

- 🔐 **Most recent:** AI / Deep Learning intern at **PQShield** (Paris, 2026). Deep-learning side-channel analysis of post-quantum cryptography (masked ML-KEM / Kyber). Co-authored paper *under review* at IACR Communications in Cryptology.
- 🗂️ **LLMs and RAG:** a local assistant for French administrative procedures, built on official open data, with reliability measured on 163 test questions, and a QLoRA fine-tune of a smaller model for it.
- 🧪 **LLM evaluation and fine-tuning:** how often small local LLMs answer a data question with SQL that runs but is wrong, an agent and a checker that knows when not to answer; then a fine-tuning study on noisy vs expert-corrected training labels.
- 📊 **Statistics and experimentation:** how reliable A/B test decisions are, on 17,744 real headline tests, with an analysis plan frozen in git before the main data was opened.
- 🎧 **Audio, vision, video, RL:** CNNs, Vision Transformers, self-supervised video models (VideoMAE, V-JEPA), deep Q-learning.
- 🔎 **Open to** ML / AI engineer, data scientist and research-engineer roles. Based in Paris, open to relocation and remote.

---

#### Featured projects

| Project | What it shows |
|---|---|
| [**Démarches FR: RAG assistant for French administrative procedures**](https://github.com/youssef-khazal/fr-admin-assistant) | Local assistant (Qwen3-8B, hybrid BM25 + bge-m3 search, reranker) over 3,000 official Service-Public.fr guides, answering in French, English and Arabic with citations. 163-question test set, 650+ answers checked against the official text (LLM judge validated against a reference grading): right behaviour in 93% of cases, 100% on emergency and prompt-injection questions. Plus a QLoRA fine-tune of Qwen3-4B on 658 teacher answers, trained on an 8 GB GPU: +6 points of facts found over the base 4B, measured against the 8B ([model on Hugging Face](https://huggingface.co/youssef-khazal/qwen3-4b-demarches-lora)). Chat UI, Docker, tests and CI. |
| [**SQL agent reliability: silent errors of small local LLMs**](https://github.com/youssef-khazal/sql-agent-reliability) · [results explorer](https://huggingface.co/spaces/youssef-khazal/sql-agent-explorer) | How often small local LLMs (Qwen3-8B, Qwen2.5-Coder 7B) answer a data question with SQL that runs but returns a wrong result, on BIRD Mini-Dev, with predictions committed before each round. An agent with tools raised accuracy (41.1% → 53.7%) but not reliability; a checker on 21 signals that abstains when unsure cut wrong answers among those given from 47% to 12.5–22.6%. Demo GIF and online results explorer. |
| [**Label noise in LLM fine-tuning** (follow-up)](https://github.com/youssef-khazal/sql-label-noise) | Qwen3-4B fine-tuned with QLoRA (Unsloth, 8 GB laptop GPU) on the same 1,976 BIRD questions with original vs expert-corrected SQL answers, six runs each plus a control arm. Corrected labels: 5 points fewer silent errors (wrong answers that look right), with no measurable accuracy difference, partly through SQL style; the benchmark's usual answer key hid the difference. GGUF via llama.cpp, evaluated in Ollama. |
| [**A/B test reliability: how often does a test pick the wrong winner?**](https://github.com/youssef-khazal/ab-test-reliability) · [live calculator](https://huggingface.co/spaces/youssef-khazal/is-my-winner-real) | 17,744 real headline A/B tests from the Upworthy Research Archive. Analysis plan and 8 predictions committed before the main data was opened; empirical Bayes estimate of true effects, simulation of stopping rules (peeking), and a local LLM (Qwen3-8B) compared with the statistics. Finding: the textbook noise formula held, but most tests were too small (only 23% of comparisons conclusive). An audit found an error in the main result; it is corrected and reported openly. SQL (DuckDB), SciPy, statsmodels. |
| [**BirdCLEF+ 2025: bird sound classification**](https://github.com/youssef-khazal/birdclef-2025) | 206 species from audio spectrograms. Five models compared on held-out recordings; best: EfficientNet-B0, 0.96 ROC-AUC. Tests and CI. |
| [**Species classifier: deployed model**](https://github.com/youssef-khazal/birdclef-api) · [live demo](https://huggingface.co/spaces/youssef-khazal/species-sound-classifier) | The BirdCLEF model served in production style: ONNX export (2.3x faster on CPU), FastAPI + Docker API tested in CI, and an in-browser demo (ONNX Runtime Web). |
| [**Facial emotion recognition in videos**](https://github.com/youssef-khazal/dfer-video-ssl) | Four video transformers (VideoMAE, V-JEPA 2) fine-tuned on 16,000 movie clips under one protocol; best: 58.3% UAR / 70.2% accuracy on the test set. With Melissa Fahed. |
| [**Learning to race with deep Q-learning**](https://github.com/youssef-khazal/rl-racing-dqn) | Custom 2D racing game and a DQN agent that beats a rule-based car in 90% of 100 evaluation races. Reward-design study, demo GIF, tests and CI. |

---

#### Tools

- **Daily:** Python · PyTorch · NumPy / pandas · scikit-learn · Jupyter · Git
- **Also used:** torchvision · timm · Hugging Face Transformers · ONNX Runtime · FastAPI · Docker · Ollama · PEFT / LoRA · Unsloth · llama.cpp · bitsandbytes · sentence-transformers · TensorFlow / Keras · Gymnasium · librosa · OpenCV · YOLOv8 · SciPy · statsmodels · DuckDB · SQLite · GPU cluster jobs (OAR) · SQL · R (basic) · Java

#### Find me

[LinkedIn](https://www.linkedin.com/in/youssef-khazal) · [Portfolio](https://youssef-khazal.netlify.app/)
