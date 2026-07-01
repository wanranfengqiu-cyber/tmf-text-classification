# News Text Classification and Model Compression

新闻标题多分类与模型压缩优化实践项目。这个仓库是个人学习与作品集版本，重点展示传统机器学习、FastText、BERT、LLM 分类、知识蒸馏和剪枝等完整实验链路。

## Features

- Traditional baseline: TF-IDF + Random Forest.
- Lightweight baseline: FastText.
- Deep learning model: BERT classifier.
- LLM classification demo.
- Knowledge distillation: BERT teacher model + BiLSTM student model.
- Model pruning: global unstructured pruning on BERT attention q/k/v weights.
- API and demo: Flask API and Streamlit UI.

## Dataset

The original task is a 10-class Chinese news title classification task.

Classes:

- finance
- realty
- stocks
- education
- science
- society
- politics
- sports
- game
- entertainment

Large training files and generated processed datasets are omitted from the public repository when necessary. The code keeps the original directory structure and can be adapted to local datasets.

## Main Tech Stack

- Python
- scikit-learn
- FastText
- PyTorch
- Transformers
- Flask
- Streamlit

## Model Compression

Knowledge distillation loss:

```text
loss = (1 - alpha) * CE + alpha * T^2 * KL
```

Project settings:

- teacher: BERT classifier
- student: BiLSTM classifier
- temperature: T = 2
- soft-label weight: alpha = 0.7

Pruning:

- target: BERT encoder self-attention query/key/value weights
- method: global unstructured pruning
- criterion: L1Unstructured
- ratio: 30%

## Important Notes

This repository is a public, sanitized version for portfolio review.

The following files are intentionally excluded:

- proprietary/raw course materials
- local `.env`
- API keys
- trained model files
- generated model artifacts
- IDE metadata
