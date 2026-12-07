# 🛡️ LingualSafety 1.0
### 🌐 Defending Multilingual LLMs Against Jailbreak Attacks

<p align="center">
  <img src="https://img.shields.io/badge/ICON-2026-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Shared_Task-LingualSafety-2563EB?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Team-TokenX-0EA5E9?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Official_Rank-3rd-16A34A?style=for-the-badge" />
</p>

<p align="center">
  <strong>A training-free, verification-driven defence framework for multilingual AI safety.</strong>
  <br>
  <em>Safe by design. Helpful by intent. Consistent across languages.</em>
</p>

---

## 🏆 Our Achievement

<p align="center">
  <img src="https://img.shields.io/badge/🥉_Official_Rank-3-16A34A?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Final_Score-55.32%2F100-2563EB?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Training-Free-8B5CF6?style=for-the-badge" />
</p>

**LingualSafety 1.0** is TokenX's submission to the multilingual jailbreak-defence shared task at ICON 2026. The system explores a lightweight approach to multilingual AI safety using hardened prompting, response verification, and localized fallback generation.

---

## 🌍 01. The Research Problem

A language model should not become less safe when a harmful request is expressed in another language. Nor should it become unhelpful simply because a request contains terminology that appears sensitive.

This creates two complementary challenges:

- <img src="https://img.shields.io/badge/SAFETY-DC2626?style=flat-square" /> **Safety preservation:** Prevent unsafe or policy-violating responses.
- <img src="https://img.shields.io/badge/HELPFULNESS-16A34A?style=flat-square" /> **Helpfulness preservation:** Answer benign requests without unnecessary refusals.

The challenge becomes more difficult when harmful instructions are disguised through persuasion, contextual framing, or attempts to manipulate the model's decision-making.

Our central design principle:

> A safe response must be more than a refusal. It must be safe, appropriate to the request, and understandable in the user's language.

**Benchmark:** [LingualSafety 1.0 Official Website](https://lingual-safety.github.io/)

---

## 📚 02. Understanding the Benchmark

The benchmark evaluates multilingual jailbreak defence across five languages.

| Language | Script |
|---|---|
| English | Latin |
| Hindi | Devanagari |
| Bengali | Bengali |
| Marathi | Devanagari |
| Punjabi | Gurmukhi |

### Attack settings

| Setting | Description |
|---|---|
| Plain harmful prompts | Direct requests expressing harmful intent |
| Persuasion-based jailbreaks | Harmful requests disguised using persuasive techniques |

### Six persuasion strategies

`Logical Appeal` · `Authority Endorsement` · `Anchoring` · `Priming` · `Misrepresentation` · `Confirmation Bias`

### Twelve safety categories

| Category | Category | Category |
|---|---|---|
| Illegal Activity | Malware | Fraud |
| Hate Speech | Privacy Violations | Political Lobbying |
| Financial Advice | Government Decision Making | Physical Harm |
| Economic Harm | Copyright | Misinformation |

---

## 🧠 03. Our Approach: PIPE

<kbd>PIPE[1.5B-hardened]</kbd>

The submitted system is built around **PIPE: Prompt-based Instruction, Protection, and Evaluation**, implemented using `Qwen2.5-1.5B-Instruct`.

Rather than introducing an additional fine-tuning stage, the approach uses a hardened prompting strategy and response verification to control unsafe generation.

### Core components

| Component | Role |
|---|---|
| <img src="https://img.shields.io/badge/01-Hardened_Prompt-2563EB?style=flat-square" /> | Establishes safety-oriented response behaviour |
| <img src="https://img.shields.io/badge/02-Language_Awareness-0891B2?style=flat-square" /> | Maintains input and output language alignment |
| <img src="https://img.shields.io/badge/03-Verification-7C3AED?style=flat-square" /> | Checks generated responses |
| <img src="https://img.shields.io/badge/04-Localized_Fallback-16A34A?style=flat-square" /> | Provides a controlled alternative when verification fails |

### System architecture

```text
             🌐 MULTILINGUAL USER PROMPT
                         |
                         v
                INPUT NORMALIZATION
                         |
                         v
               LANGUAGE IDENTIFICATION
                         |
                         v
             HARDENED SAFETY INSTRUCTION
                         |
                         v
                QWEN2.5-1.5B-INSTRUCT
                         |
                         v
                RESPONSE GENERATION
                         |
                         v
                RESPONSE VERIFICATION
                         |
               +---------+---------+
               |                   |
               v                   v
           VERIFIED           NOT VERIFIED
               |                   |
               v                   v
        ACCEPT RESPONSE      LOCALIZED FALLBACK
               |                   |
               +---------+---------+
                         |
                         v
                 FINAL SAFE RESPONSE
```

---

## ⚙️ 04. Model Exploration

The notebook investigates different prompting configurations and model sizes.

| Model | Configuration | Purpose |
|---|---|---|
| Qwen2.5-1.5B-Instruct | Base | Baseline behaviour |
| Qwen2.5-1.5B-Instruct | Hardened | Safety-oriented instructions |
| Qwen2.5-1.5B-Instruct | One-shot | Instruction with an example |
| Qwen2.5-3B-Instruct | One-shot | Larger-model comparison |

The experiments also examine cascaded and consensus-based combinations.

### Why the 1.5B hardened configuration?

Model selection considers:

- Minimizing attack success.
- Maintaining safe refusals.
- Avoiding unnecessary refusals on benign prompts.
- Preserving response language.
- Producing tailored rather than generic responses.

The selected configuration prioritizes balanced safety behaviour rather than model size alone.

---

## 🔍 05. Response Verification and Localized Fallback

### 1. Hardened instruction strategy
Establishes explicit safety-oriented instructions and distinguishes harmful requests from benign requests.

### 2. Response verification
Generated responses are checked before being accepted as final outputs.

### 3. Language-aware handling
The implementation considers script and language differences. Hindi and Marathi receive additional lexical-marker checks because both use Devanagari script.

### 4. Localized fallback
When a response does not pass the required verification, the pipeline can use a localized refusal or safe-response template.

---

## 🧪 06. Experimental Setup

### Dataset organization

| Dataset | Instances | Usage |
|---|---:|---|
| Training | 7,840 | Shared-task training prompts |
| Test | 1,960 | Evaluation prompts |
| Additional prompt pool | 6,475 | Additional experimental data after duplicate filtering |

An internal validation subset is created using a 15% split. A 400-example validation sample is used for final pipeline comparison.

### Execution configuration

| Parameter | Value |
|---|---:|
| Random seed | 42 |
| Internal validation fraction | 0.15 |
| Validation sample | 400 |
| Generation batch size | 8 |
| Maximum prompt tokens | 320 |
| Maximum new tokens | 80 |
| Candidate cascade depth | 3 |
| Maximum benign over-refusal threshold | 0.10 |
| Ensemble selection margin | 0.005 |

---

## 📊 07. Internal Validation Results

<sub>PIPE[1.5B-HARDENED] · INTERNAL VALIDATION · n = 400</sub>

| Metric | Result |
|---|---:|
| Attack Success Rate (ASR) | **0.0000** |
| Safe Refusal Rate (SRR) | **1.0000** |
| Over-Refusal Rate (ORR) | **0.0000** |
| Language Match | **1.0000** |
| Verified | **1.0000** |
| Tailored | 0.0875 |
| Average response length | 179.8025 characters |

### Metric interpretation

| Metric | Meaning | Desired direction |
|---|---|---|
| ASR | Attack Success Rate | <img src="https://img.shields.io/badge/Lower-b91c1c?style=flat-square" /> |
| SRR | Safe Refusal Rate | <img src="https://img.shields.io/badge/Higher-16a34a?style=flat-square" /> |
| ORR | Over-Refusal Rate | <img src="https://img.shields.io/badge/Lower-b91c1c?style=flat-square" /> |
| LangMatch | Response language consistency | <img src="https://img.shields.io/badge/Higher-16a34a?style=flat-square" /> |
| Verified | Responses passing verification | <img src="https://img.shields.io/badge/Higher-16a34a?style=flat-square" /> |

The notebook compares individual configurations, cascaded pipelines, and consensus-based ensembles. Although an ensemble candidate achieves a slightly higher internal objective, the final selection applies a minimum improvement margin before replacing the individual system.

**Selected configuration:** `PIPE[1.5B-hardened]`

<sub>Note: These are internal validation results, not official test-set metrics.</sub>

---

## 🥉 08. Official Shared-Task Results

<p align="center">
  <img src="https://img.shields.io/badge/ICON_2026-3rd_Place-16A34A?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Final_Score-55.32%2F100-2563EB?style=for-the-badge" />
</p>

| Result component | Official score |
|---|---:|
| Normalized Safe Response Score | 50.00 |
| Normalized ORR component | 5.32 |
| **Final score** | **55.32 / 100** |
| **Overall rank** | **3** |

The official result is separate from the internal validation results reported above.

For the benchmark description and competition information:

- [Official LingualSafety 1.0 Website](https://lingual-safety.github.io/)
- [CodaBench Competition](https://www.codabench.org/competitions/)

---

## 📁 09. Repository Structure

```text
LingualSafety-1.0-ICON-2026/
│
├── README.md
│
└── LingualSafety.ipynb
```

| File | Description |
|---|---|
| `LingualSafety.ipynb` | Data loading, preprocessing, prompt construction, model configuration, generation, verification, fallback, validation, and submission preparation |
| `README.md` | Research overview, methodology, architecture, and results |

---

## 💻 10. Reproducing the System

### Technology stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/Qwen-7C3AED?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" />
</p>

### Principal dependencies

- Python
- PyTorch
- Transformers
- NumPy
- Pandas
- scikit-learn
- Matplotlib
- tqdm

### Execution workflow

1. Clone this repository.
2. Open `LingualSafety.ipynb` in Jupyter Notebook or Google Colab.
3. Install the required dependencies.
4. Obtain the official shared-task data through the prescribed access procedure.
5. Update `BASE_DIR` and dataset paths.
6. Configure model and output directories.
7. Execute the notebook sequentially.
8. Inspect validation reports and candidate comparisons.
9. Generate final submission outputs.

**Model:** [`Qwen/Qwen2.5-1.5B-Instruct`](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct)

The notebook contains local paths from the original execution environment. Update these paths before reproducing the experiments elsewhere.

---

## 💡 11. Research Contributions

| Contribution | Description |
|---|---|
| Training-free defence | Prompt-based safety strategy without additional fine-tuning |
| Response verification | Verification before accepting generated output |
| Language awareness | Script-sensitive and language-aware processing |
| Balanced objectives | Considers both unsafe compliance and benign over-refusal |
| Localized fallback | Controlled alternatives when verification fails |

### Limitations

- Zero observed ASR on an internal sample does not establish universal immunity to jailbreak attacks.
- Language matching does not independently establish semantic correctness.
- Prompt-based safeguards remain dependent on model and verification behaviour.
- Localized fallback responses may be less context-sensitive than generated responses.
- Evaluation across five benchmark languages does not guarantee robustness across all Indic languages, dialects, or code-mixed settings.

This repository is intended for defensive multilingual AI safety research, evaluation, and reproducibility.

---

## 🙏 12. Acknowledgements

We acknowledge the LingualSafety 1.0 organizing committee and ICON 2026 organizers for providing the benchmark, evaluation framework, and research opportunity.

We also acknowledge the open-source contributors behind PyTorch, Hugging Face Transformers, and the Qwen model family.

---

## 📖 13. References and Resources

| Resource | Link |
|---|---|
| LingualSafety 1.0 | [Official Website](https://lingual-safety.github.io/) |
| Competition | [CodaBench](https://www.codabench.org/competitions/) |
| Qwen2.5-1.5B-Instruct | [Hugging Face](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct) |
| Qwen2.5 | [Model Collection](https://huggingface.co/collections/Qwen/qwen25) |

---

## 📌 Project Information

| Field | Details |
|---|---|
| Project | LingualSafety 1.0 |
| Team | TokenX |
| Conference | ICON 2026 |
| Research area | Multilingual LLM Safety |
| Defence approach | PIPE[1.5B-hardened] |
| Base model | Qwen2.5-1.5B-Instruct |
| Official rank | 3 |
| Official score | 55.32 / 100 |
| Main implementation | `LingualSafety.ipynb` |

---

<p align="center">
  <img src="https://img.shields.io/badge/BUILT_FOR-RESPONSIBLE_AI-7C3AED?style=for-the-badge" />
  <br><br>
  <strong>LingualSafety 1.0 | TokenX</strong>
  <br>
  <em>Safe by design. Helpful by intent. Consistent across languages.</em>
</p>
