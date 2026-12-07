# Results

Test accuracy of the three runs on the 3,000 test clips (500 per emotion). The values below come from my original training runs, rerunning the notebook gives slightly different numbers. The exact values of each run are in `experiments/runX/results/model_summary.txt`.

![test accuracy comparison](test_accuracy_comparison.png)

## Runs

All runs use the same CNN + BiGRU model and Adam with learning rate 0.001. Only the settings below change.

| Run | Batch size | Epochs | Dropout after CNN | Dropout in classifier |
|---|---|---|---|---|
| run1 | 64 | 20 | none | 0.5 |
| run2 | 32 | 20 | 0.3 | 0.6 |
| run3 | 32 | 40 | 0.3 | 0.6 |

| Run | Train acc. | Val acc. | Test acc. | Macro F1 |
|---|---|---|---|---|
| run1 | 95.51% | 83.80% | 83.83% | 0.83 |
| run2 | 87.34% | 79.53% | 81.57% | 0.78 |
| run3 | 92.29% | 83.20% | 84.60% | 0.84 |

Train and validation accuracy are from the last epoch.

## F1 score per emotion (test set)

| Emotion | run1 | run2 | run3 |
|---|---|---|---|
| anger | 0.89 | 0.86 | 0.89 |
| disgust | 0.81 | 0.79 | 0.82 |
| fear | 0.81 | 0.79 | 0.81 |
| happy | 0.86 | 0.85 | 0.86 |
| neutral | 0.87 | 0.84 | 0.88 |
| sad | 0.79 | 0.77 | 0.82 |

Anger is recognised best in all runs. Sad, fear and disgust are the hardest.

## What the runs show

- **Run 1** reaches 96% training accuracy but only about 84% on validation, and its validation loss stops improving after about epoch 11 while the training loss keeps falling. This is overfitting.
- **Run 2** adds more dropout and a smaller batch size. Training accuracy drops to 87% and test accuracy is lower than run 1. Training accuracy was still rising at epoch 20, so the model had not finished learning.
- **Run 3** keeps the run 2 settings and trains twice as long. It gets the best test accuracy and the best F1 for sad, disgust and neutral.

## Things to keep in mind

- **Possible data leakage.** The audio file names carry an `_augN` suffix, which suggests several augmented copies of the same recording. The split is random per clip, so copies of one recording can end up in both the training and the test set. If so, the test accuracy is higher than it would be on truly new recordings. Splitting by original recording (and ideally by speaker) would give a fairer number.
- Run 2 changed the dropout and the batch size together, so its result cannot be credited to either change alone.
- Run 3 is 0.77 points better than run 1, which is 23 of the 3,000 test clips. With one training run each, that gap is small and could be noise.
- The weights of the last epoch are saved, not the epoch with the best validation score.
