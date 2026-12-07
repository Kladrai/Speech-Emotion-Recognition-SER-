# Data

The audio dataset is not stored in the repo. Download it and put the emotion folders directly inside `data/`:

```
data/
├── anger/       *.wav
├── disgust/     *.wav
├── fear/        *.wav
├── happy/       *.wav
├── neutral/     *.wav
└── sad/         *.wav
```

The folder name is used as the label, so the names must stay exactly like this.

Source: _add the link of the dataset you downloaded here._

## What is in it

Short speech clips (1.3 to 6.2 seconds, median about 2.5 seconds), six emotions. The file names look like clips from the CREMA-D and TESS speech emotion datasets (for example `1031_TSI_ANG_XX_aug2.wav` and `OAF_half_neutral_aug2.wav`), and the `_aug0`, `_aug1`, ... suffix marks augmented copies of the same original recording.

| Emotion | Files |
|---|---|
| anger | 9314 |
| disgust | 9315 |
| fear | 9315 |
| happy | 9315 |
| neutral | 7915 |
| sad | 9315 |

The notebook randomly picks 5000 files per emotion (seed 42), so the classes are balanced and 30,000 clips are used in total.
