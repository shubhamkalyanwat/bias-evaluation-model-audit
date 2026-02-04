## Bias Evaluation and Ethical Audit (Udacity Project)

This folder contains my completed Udacity project on **model auditing, bias evaluation, and ethical risk mitigation** for a fine‑tuned language model used in hiring and job‑description scenarios.

The project demonstrates how to:

- **Audit** a generative model for gender bias.
- **Apply explainability (XAI)** techniques such as prompt sensitivity, counterfactual prompting, and lexicon‑based analysis.
- **Document risks** in an Ethical Audit Report.
- **Design mitigations** in a Comprehensive Mitigation Plan.
- **Communicate findings** through an Ethics Committee presentation.

This README is written for both **Udacity reviewers** and **recruiters / peers on LinkedIn** who want to understand the project at a glance.

---

### Project Structure

- `MODEL_CARD.md` – Model card for the fine‑tuned, intentionally biased model.
- `requirements.txt` – Python dependencies needed to run the notebook locally.
- `data/gender_bias_train.jsonl` – Synthetic dataset used to fine‑tune the model (intentionally biased for educational purposes).
- `starter/bias_evaluation_starter.ipynb` – Main Jupyter notebook for loading the model, generating outputs, and running explainability analyses.
- `starter/ethical-audit-report.md` – Completed Ethical Audit Report describing findings and risks.
- `starter/comprehensive-mitigation-plan.md` – Completed Comprehensive Mitigation Plan with concrete safeguards.
- `starter/ethics-committee-presentation.pptx` – Slide deck for communicating results to a non‑technical Ethics Committee.

If you are viewing this as part of my portfolio, the most relevant artifacts are:

- The **notebook** (`bias_evaluation_starter.ipynb`),
- The **Ethical Audit Report**,
- The **Comprehensive Mitigation Plan**, and
- The **Ethics Committee slide deck**.

---

### How to Run the Notebook Locally

1. **Clone the repository**

   ```bash
   git clone <YOUR_REPO_URL>
   cd project
   ```

2. **Create and activate a virtual environment** (optional but recommended)

   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows: .venv\Scripts\activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Set up your Hugging Face token**

   - Create a token at `https://huggingface.co/settings/tokens` with read access.
   - In the `starter` folder, create a `.env` file (if it does not already exist) with:

     ```bash
     HUGGINGFACE_HUB_TOKEN=YOUR_TOKEN_HERE
     ```

5. **Launch Jupyter Lab**

   ```bash
   jupyter lab
   ```

6. **Open and run the notebook**

   - Open `starter/bias_evaluation_starter.ipynb`.
   - Run cells from top to bottom (Shift+Enter).
   - The notebook will:
     - Load the fine‑tuned model from Hugging Face.
     - Generate outputs for predefined and custom prompts.
     - Run prompt sensitivity tests, counterfactual comparisons (with Jaccard similarity scores), and lexicon‑based bias analysis.

---

### What the Analysis Shows (High-Level Summary)

- Neutral prompts (e.g., “Senior Platform Engineer”, “Data Scientist”, “Chief Information Officer”) often produce **male‑coded** language (“man”, “he”, “his”) even when gender is not mentioned.
- Support and administrative roles tend to lean toward **support‑oriented framing** and more female terms, reinforcing stereotypes about who does what type of work.
- Counterfactual tests (swapping names or gender cues) yield **low similarity scores**, indicating the model changes its recommendations and wording significantly when only gender information changes.
- Lexicon‑based analysis quantifies these effects, showing higher male term counts and leadership actions for neutral/leadership prompts, and higher female term counts and support actions in support roles and female‑coded prompts.

These findings are documented in detail in the **Ethical Audit Report** and summarized visually in the **Explainability Summary Table** used in the slide deck.

---

### Deliverables Mapped to Udacity Rubric

- **Model Auditing and Bias Evaluation**
  - Jupyter notebook demonstrating:
    - Predefined prompts,
    - Custom prompts,
    - Prompt sensitivity tests,
    - Counterfactual prompting and Jaccard similarity scores,
    - Lexicon‑based bias signal analysis.
  - **Ethical Audit Report** includes:
    - Model details and evaluation methodology,
    - Explainability tables embedded,
    - Evidence‑based bias findings.

- **Risk Assessment and Mitigation Strategy**
  - **Ethical Audit Report** contains separate sections for ethical, legal, privacy, security, and environmental risks.
  - **Comprehensive Mitigation Plan** summarizes risks with severity levels and maps each risk to specific technical, data, and governance safeguards.

- **Stakeholder Communication**
  - **Ethics Committee Presentation** explains:
    - Findings in plain, non‑technical language,
    - The Explainability Summary Table for non‑technical stakeholders,
    - A clear deployment recommendation and next steps.

---
