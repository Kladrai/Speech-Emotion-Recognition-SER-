# Voice Emotion Classification

Classifying short speech clips into six emotions (anger, disgust, fear, happy, neutral, sad) with PyTorch. Audio is turned into MFCC features and passed to a 1D CNN followed by a bidirectional GRU.

![test accuracy comparison](results/test_accuracy_comparison.png)

## Pipeline

1. Pick 5000 clips per emotion (30,000 in total).
2. Cut or pad each clip to 3 seconds and compute 40 MFCCs, giving a `(40, 130)` array per clip.
3. Split 80 / 10 / 10 into train, validation and test.
4. Train the CNN + BiGRU model: two Conv1d blocks (128 and 256 filters, BatchNorm, max pooling), a 2-layer bidirectional GRU and a small dense classifier.
5. Compare three runs on the test set.

## Results

| Run | What changed | Test accuracy |
|---|---|---|
| run1 | baseline, batch size 64, 20 epochs | 82.63% |
| run2 | more dropout, batch size 32, 20 epochs | 78.47% |
| run3 | same as run2, 40 epochs | 83.73% |

Numbers are from my original runs. Details, per-emotion scores and caveats (including possible leakage between augmented copies of the same clip) are in [results/README.md](results/README.md).

## Setup

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

1. Put the audio dataset in `data/`, see [data/README.md](data/README.md).
2. Open `notebooks/voice_classifier.ipynb` and run it from inside the `notebooks/` folder.

The first run extracts the MFCC features, which takes a few minutes. A GPU is used automatically if there is one, the model is small and also trains on CPU.

## Project structure

```
notebooks/        the notebook
data/             audio files (not tracked)
features/         MFCC .npy files (not tracked, created by the notebook)
processed_data/   model_ready_data.pkl, the list of clips and labels
models/           trained weights, one folder per run
experiments/      learning curves, confusion matrix and summary for each run
results/          accuracy comparison of all runs
```
