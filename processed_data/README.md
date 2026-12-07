# Processed data

`model_ready_data.pkl` is a pandas DataFrame saved by the notebook. It lists the 30,000 clips that are used for training, with one row per clip:

| Column | Content |
|---|---|
| `file` | name of the MFCC file in `features/` (for example `1031_TSI_ANG_XX_aug2.npy`) |
| `label` | emotion name |

Only the file name is stored, not the full path, so the file works on any machine. Join it with the `features/` folder to load the data:

```python
import os
import numpy as np
import pandas as pd

df = pd.read_pickle('processed_data/model_ready_data.pkl')
mfcc = np.load(os.path.join('features', df['file'].iloc[0]))   # shape (40, 130)
```

The integer labels are not stored. The notebook builds them from the sorted emotion names:

```
anger 0, disgust 1, fear 2, happy 3, neutral 4, sad 5
```

The file is created when the notebook runs the "Model-ready table" cell.
