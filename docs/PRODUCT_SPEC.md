# DEAD BRAIN 0.1 — Product Specification

## 1. Product Goal

Build an independent conversational AI model trained from randomly initialized weights.

The first version focuses on Persian and English text conversations.

## 2. Core Features

- Persian and English conversations
- Basic question answering
- Understanding simple instructions
- Maintaining the current conversation context
- Asking clarification questions when necessary
- Clear and professional responses
- Evaluation and error tracking

## 3. Technical Scope

- Model: Decoder-only Transformer
- Framework: PyTorch
- Initialization: Random weights
- Initial context length: 512 tokens
- Initial model size: Experimental small-scale model
- Training: Pretraining and instruction tuning

## 4. Excluded Features

The following features are not included in version 0.1:

- Image generation
- Voice conversations
- Automatic code execution
- Persistent long-term memory
- External AI provider APIs

## 5. Languages

Initial languages:
- Persian
- English

Additional languages may be considered in future versions.

## 6. Privacy and Security

- Never store passwords or API keys in the repository.
- Do not train on private conversations without permission.
- Keep training datasets and model checkpoints outside Git.
- Review dataset licenses before training.

## 7. Release Conditions

DEAD BRAIN 0.1 can be released for limited testing after:

- Model implementation is complete.
- Training and inference work.
- Checkpoints can be saved and loaded.
- Persian and English evaluations are completed.
- Basic safety tests pass.

## 8. Current Status

Version: 0.1.0

Status: Specification phase

Training: Not started