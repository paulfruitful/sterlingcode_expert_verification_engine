# SterlingCode Expert Verification Engine

## Overview

This Proof of Concept (POC) demonstrates an AI-powered system for verifying expert profiles to detect fraudulent or fabricated credentials. It uses feature extraction from user profiles, web signals, and screening responses, then employs a Reinforcement Learning (RL) agent to classify profiles as authentic or fraudulent.

## Features

- **Feature Extraction**: Extracts semantic coherence, experience overlap, deep work signals, and behavioral patterns from typing and timing data.
- **RL Training**: Trains a PPO agent on labeled data to make verification decisions.
- **Inference**: Provides a simple interface for predicting authenticity of new profiles.

## Data Schema

The system expects input data in JSON format with the following structure:

- `user_profile_data`: Profile information including name, skills, education, experiences, etc.
- `web_signals`: Online presence data like posts, contributions, engagement.
- `screening_responses`: Behavioral data from screening questions, including typing patterns and timing.

See `data_schema.yaml` for detailed schema.

## Installation

1. Clone or download the repository.
2. Install dependencies:

   ```bash
   pip install -U sentence-transformers intervaltree scikit-learn stable-baselines3[extra] gymnasium
   ```

3. For Google Colab usage, upload the notebook and data files.

## Usage

### Training

1. Prepare training data in JSON format (see `training_data.json` for example).
2. Run the training cells in the notebook to train the RL agent.

### Inference

Use the `FraudInferenceEngine` class to predict on new data.

Example:

```python
from expert_verifier import FraudInferenceEngine

engine = FraudInferenceEngine()
result = engine.predict(your_json_data)
print(result)
```

## Dependencies

- sentence-transformers
- intervaltree
- scikit-learn
- stable-baselines3
- gymnasium
- numpy
- json

## License

MIT License