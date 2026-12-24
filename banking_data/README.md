### Reproducing the banking split check

The original split remains unchanged. Seven of the 3,080 test rows have a matching training query after lowercasing and collapsing whitespace. All seven have matching intent labels. For comparability, report the full test result first. A separate score on the other 3,073 rows can help check sensitivity to exact text overlap.

Run from the repository root using Python 3 and the standard library. The row numbers below count CSV records from 1, excluding the header.

```python
import csv
from pathlib import Path

def read_split(name):
    with (Path("banking_data") / name).open(encoding="utf-8", newline="") as stream:
        for i, row in enumerate(csv.DictReader(stream), 1):
            yield i, " ".join(row["text"].lower().split()), row["category"]

train = {}
for i, query, label in read_split("train.csv"):
    train.setdefault(query, []).append((i, label))

for i, query, label in read_split("test.csv"):
    if query in train:
        print(i, label, train[query])
```

The matching test records are 555, 977, 978, 1433, 1475, 2150 and 3071. This check does not detect paraphrases.
