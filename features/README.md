# Features

This folder holds one MFCC file per audio clip (`.npy`, 30,000 files, about 600 MB in total). The files are created by the notebook and are not tracked by git.

## How they are made

1. The clip is loaded at 22,050 Hz.
2. It is cut or zero-padded to exactly 3 seconds.
3. 40 MFCCs are computed with `librosa.feature.mfcc`.

Each file is a float32 array of shape `(40, 130)`: 40 coefficients by 130 time frames.

Clips are processed in parallel, and files that already exist are skipped, so the step can be stopped and started again.

To rebuild the folder, put the audio in `data/` (see [data/README.md](../data/README.md)) and run the feature extraction cells of the notebook.
