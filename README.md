# CAPP Politeness Style Transfer

A Natural Language Processing project focused on transforming direct or impolite utterances into polite and professional expressions while preserving their original meaning and intent.

The project explores multiple neural network architectures and fine-tuning strategies, progressing from synthetic data experiments to training and evaluation on the real-world CAPP (Context-Aware Politeness) dataset.

## Project Objective

The objective is to develop a text-to-text style transformation system that can rewrite user utterances into a more polite form without significantly changing their underlying meaning.

The project investigates:
- Sequence-to-sequence learning using LSTM networks.
- Attention mechanisms for contextual information handling.
- Semantic evaluation using BERT-family models.
- GPT-2 fine-tuning for politeness style transfer.
- Parameter-efficient fine-tuning using Low-Rank Adaptation (LoRA).

## Project Structure

```text
CAPP_Politeness_Project/
│
├── notebooks/
│   ├── 01_Synthetic_Development.ipynb
│   └── 02_CAPP_Real_Data_Experiments.ipynb
│
├── results/
│   ├── baseline/
│   │   └── capp_gpt2_baseline_metrics.csv
│   └── final/
│       ├── final_metrics_v2.csv
│       ├── evaluation_overview.png
│       └── split_manifest.json
│
├── README.md
└── .gitignore
```

Model weights, checkpoints, raw datasets, and full prediction dumps are excluded from the public repository.

## Experimental Workflow

### 1. Synthetic Data Development

The initial development phase used a synthetic dataset to explore different approaches to politeness transformation.

Experiments included:

- LSTM Encoder–Decoder Seq2Seq.
- LSTM Seq2Seq with Attention.
- BERT and Sentence-BERT-based semantic evaluation.
- Vanilla GPT-2 prompting and generation.
- GPT-2 fine-tuning using LoRA adapters.

This phase helped investigate model behaviour, semantic preservation, output quality, and the limitations of prompt-only generation.

### 2. Real-World CAPP Dataset

The second phase used the CAPP (Context-Aware Politeness) dataset, containing contextual information, original utterances, and polite paraphrases.

The dataset was prepared using the following columns:

| Column | Description |
|---|---|
| Context | Conversational context |
| Utterance | Original utterance |
| Paraphrase | Polite paraphrase |

The official test set was kept separate from training and validation data.

**Dataset split:**

| Split | Examples |
|---|---:|
| Training | 6,928 |
| Validation | 770 |
| Official Test | 1,120 |

The training and validation split used grouped splitting to reduce overlap between identical utterance-paraphrase pairs.

### 3. Model Training

The real-data experiments focused on GPT-2, comparing full-model fine-tuning against parameter-efficient LoRA fine-tuning.

The final vanilla GPT-2 configuration used:

| Parameter | Value |
|---|---|
| Base Model | GPT-2 |
| Training Epochs | 3 |
| Learning Rate | 5e-5 |
| Per-device Batch Size | 2 |
| Gradient Accumulation Steps | 8 |
| Effective Batch Size | 16 |
| Maximum Sequence Length | 256 |
| Weight Decay | 0.01 |
| Random Seed | 42 |

The best validation loss recorded during the final training run was approximately **1.2780**.

### 4. Evaluation

The models were evaluated using a combination of semantic similarity and text-overlap metrics.

| Metric | Purpose |
|---|---|
| Sentence-BERT Cosine Similarity | Measures semantic similarity |
| BLEU | Measures n-gram overlap |
| ROUGE-1 | Measures unigram overlap |
| ROUGE-2 | Measures bigram overlap |
| ROUGE-L | Measures longest common subsequence overlap |

Additional output-quality checks included empty-output detection, unique-output rate, and generated response length.

## Final Model Results

The final vanilla GPT-2 model was evaluated on the official CAPP test set containing 1,120 examples.

| Evaluation Metric | Score |
|---|---:|
| Source-to-Generated Semantic Similarity | 0.4756 |
| Generated-to-Reference Semantic Similarity | 0.5389 |
| BLEU | 0.1530 |
| ROUGE-1 | 0.4065 |
| ROUGE-2 | 0.2361 |
| ROUGE-L | 0.3908 |

The evaluation also recorded:
- 1,120 generated outputs.
- Zero empty outputs.
- Unique-output rate of 0.9125.
- Average generated length of 9.44 words.

These metrics provide an automatic evaluation of semantic similarity and lexical overlap. They should not be interpreted as direct measures of politeness accuracy or percentage of meaning preserved.

## Interactive Demo

An interactive Gradio interface is included in the CAPP real-data notebook.

The demo loads the saved fine-tuned GPT-2 model and generates a polite rewrite from a user-provided utterance.

**Note:** The trained model weights are not included in this repository. The demo requires the separately saved model directory to be available in the configured Google Drive location. The Gradio share URL generated by the notebook is temporary and is not a permanent deployment.

## Running the Project

The notebooks are designed for execution in Google Colab.

1. Clone or download this repository.
2. Open the required notebook in Google Colab.
3. Mount Google Drive when prompted.
4. Configure the project directory and dataset/model paths.
5. Execute the notebook cells in order.

The synthetic development notebook explores the initial experiments, while the CAPP notebook contains the real-data preparation, training, evaluation, and interactive demo workflow.

To reproduce the final model, the required dataset and training environment must be available. Existing trained weights are not distributed with this repository.

## Limitations

- Automatic semantic similarity metrics do not directly measure politeness or contextual appropriateness.
- BLEU and ROUGE capture lexical overlap and may penalize valid paraphrases that use different wording.
- Generated outputs may exhibit meaning drift, unnecessary additions, or inappropriate tone changes.
- The experiments are limited to the selected synthetic and CAPP datasets.
- Further human evaluation is required to assess fluency, politeness, contextual suitability, and preservation of intent.

## Future Scope

Potential improvements include:
- Human evaluation of politeness and semantic preservation.
- Experimentation with alternative decoding strategies.
- Further hyperparameter optimization.
- Evaluation on additional conversational datasets.
- Exploration of instruction-tuned language models.

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face PEFT
- Sentence-BERT
- Scikit-learn
- Pandas
- NumPy
- Google Colab
- Gradio

---

**Project:** CAPP Politeness Style Transfer  
**Task:** Context-aware polite text generation  
**Final Model:** Fine-tuned GPT-2