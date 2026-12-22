<img src="./assets/turin.svg" width="100%" alt="Arian Mohammadi — Full-stack developer working with applied AI in Turin, Italy" />

<p align="center">
  <a href="https://www.linkedin.com/in/arianm8/">LinkedIn</a> &nbsp; · &nbsp;
  <a href="https://github.com/arianmo477/Portfolio">Portfolio source</a> &nbsp; · &nbsp;
  <a href="https://huggingface.co/arianmo47">Hugging Face</a> &nbsp; · &nbsp;
  <a href="https://github.com/arianmo477?tab=repositories">All repositories</a>
</p>

I'm **Arian**, a full-stack developer in Turin. I studied Computer Engineering at **Politecnico di Torino**, where I'm now working on my MSc in Data Science and Engineering.

Lately I've been experimenting with AI-generated video. I'm especially interested in how camera movement and narration fit together. When the narrator pauses, should the camera stop moving too?

## Can you spot the catch?

A fraud detector gets **99.83% accuracy** on 284,807 transactions. Would you put it in charge of your card?

<details>
<summary><strong>Reveal the catch</strong></summary>

Only 492 transactions were fraudulent. A model that calls every payment legitimate gets 284,315 right and catches **zero** cases of fraud.

In [Credit Card Fraud Detection](https://github.com/arianmo477/credit-card-fraud-detection), I compared XGBoost, anomaly detectors and autoencoders. I tested how the cost of missed fraud and false alarms changes as you move the decision threshold.

</details>

## Selected projects

### [TISER](https://github.com/arianmo477/tiser-multilingual-rag) · Does a solved example help a language model reason about time?

I fine-tuned Qwen2.5-3B on a single **8 GB GPU** using QLoRA. Then I used FAISS to find a similar solved question and added it to the prompt.

On two tests of 100 questions each, retrieval lowered the English model's F1 score but helped the multilingual model.

| Test set | F1 without retrieval | F1 with retrieval |
| :--- | ---: | ---: |
| English | **0.922** | 0.899 |
| English, Italian, German and French | 0.850 | **0.882** |

### [Last Race](https://github.com/arianmo477/last_race) · You have 90 seconds to plan a metro route

You start with 20 coins. Each leg can change your balance, and one invalid connection costs you the round. I built the game in React and put route validation, scoring and the leaderboard behind an Express API with SQLite.

### [Egocentric Vision](https://github.com/arianmo477/EgoCentricVisionPolito) · Where did I leave my keys?

To answer a question like that from a first-person video, our team split the problem in two. VSLNet finds the relevant clip in a long recording, then Video-LLaVA watches that clip and generates an answer. We tested the pipeline on Ego4D.

<details>
<summary><strong>Tools I use</strong></summary>

- **Web and mobile** · TypeScript, JavaScript, React, Next.js, React Native, Expo
- **Backend and data** · Node.js, Express, Python, SQL, SQLite, MongoDB
- **Machine learning** · PyTorch, Transformers, scikit-learn, FAISS, pandas, NumPy
- **Deployment** · Linux, Docker, GitHub Actions, Bash

</details>

## Outside of work

I like chasing a faster half marathon, a cleaner lap in sim racing and the occasional checkmate.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/arianmo477/arianmo477/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/arianmo477/arianmo477/output/github-contribution-grid-snake.svg">
  <img alt="GitHub contribution activity" src="https://raw.githubusercontent.com/arianmo477/arianmo477/output/github-contribution-grid-snake.svg">
</picture>
