# DVC

DVC (Data Version Control) is an open-source command-line tool that ties large datasets and models to Git commits without storing them in Git, so you can recover the exact data, code, and settings behind a result.

## Primary use cases

Git handles code well but struggles with multi-gigabyte files. Teams often end up with `train_final_v2.csv` in a shared bucket and no reliable link between a model and the data that produced it.

DVC commits a small text file containing the data's hash and keeps the data itself in a local cache. You can sync that cache to a *remote*, such as S3, Google Cloud Storage, Azure Blob Storage, SSH, or a shared directory. DVC itself needs no server.

Teams typically adopt it for:

- **Data and model versioning**: checking out an old commit and getting the files that belong to it.
- **Reproducible pipelines**: declaring each step's inputs and outputs, then rerunning only the steps whose inputs changed. Think of `make`, but based on file hashes.
- **Experiment comparison**: trying different settings and comparing the metrics without creating a branch for each attempt.
- **CI for ML**: pulling the exact data for a commit and checking that its pipeline is up to date.

It suits small-to-medium teams whose data is files and whose workflow already centers on Git. It's a poor fit for data that lives in a warehouse, changes constantly, or is too large to copy to the machines that use it.

How it compares with tools already covered here:

| Tool | Best fit |
| --- | --- |
| **DVC** | files versioned alongside code in a Git repo |
| **lakeFS** | branching a whole data lake through a server |
| **MLflow**, **Weights & Biases** | a shared UI for experiment tracking |
| **Airflow**, **Dagster** | scheduled production pipelines |

DVC and lakeFS are now closely related: DVC's source lives under Treeverse, the company behind lakeFS.

## Basic usage

I ran these examples with DVC 3.68.0 on Python 3.13, using a local directory as the remote.

### 1. Version a dataset

```bash
pip install dvc pandas scikit-learn

mkdir dvc-demo && cd dvc-demo
git init && dvc init
mkdir data
python -c 'from sklearn.datasets import load_breast_cancer as load; load(as_frame=True).frame.to_csv("data/raw.csv", index=False)'

dvc add data/raw.csv
dvc remote add -d storage ../dvc-store
git add . && git commit -m "Track dataset v1"
dvc push
```

`dvc add` puts the CSV in `.gitignore` and creates `data/raw.csv.dvc`, which is what Git tracks:

```yaml
outs:
- md5: 5afc23b9622f8f9ffa60824f4e97d0d5
  size: 121385
  hash: md5
  path: raw.csv
```

For S3, install `dvc[s3]` and use a URL such as `s3://my-bucket/dvc-store`.

Now change the data, then go back:

```bash
# Create v2 by keeping only the first 400 rows
head -n 401 data/raw.csv > data/tmp.csv && mv data/tmp.csv data/raw.csv
dvc add data/raw.csv
git commit -am "Dataset v2"
dvc push

# Restore v1
git checkout HEAD~1 -- data/raw.csv.dvc
dvc checkout
git commit -m "Return to dataset v1"
```

Going back takes two steps: Git restores the pointer, then DVC restores the data it points to.

### 2. Define a pipeline

Save this as `params.yaml`:

```yaml
train:
  max_depth: 5
```

And this as `train.py`:

```python
import json
import pickle

import pandas as pd
import yaml
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split

with open("params.yaml") as f:
    params = yaml.safe_load(f)["train"]

df = pd.read_csv("data/raw.csv")
X_train, X_test, y_train, y_test = train_test_split(
    df.drop(columns="target"), df["target"], random_state=0)

model = RandomForestClassifier(max_depth=params["max_depth"], random_state=0)
model.fit(X_train, y_train)

with open("model.pkl", "wb") as f:
    pickle.dump(model, f)
with open("metrics.json", "w") as f:
    json.dump({"accuracy": round(model.score(X_test, y_test), 4)}, f)
```

Register it as a stage and run it:

```bash
dvc stage add -n train \
  -d train.py -d data/raw.csv \
  -p train.max_depth \
  -o model.pkl -M metrics.json \
  python train.py

dvc repro
git add . && git commit -m "Add training pipeline"
dvc push
```

Here `-d` is a dependency, `-p` a parameter, `-o` an output stored by DVC, and `-M` a metrics file small enough to stay in Git. The definition goes in `dvc.yaml`, and the hashes from the last run go in `dvc.lock`. Commit both.

Run `dvc repro` again and it skips the work:

```text
Stage 'train' didn't change, skipping
Data and pipelines are up to date.
```

### 3. Compare experiments

```bash
dvc exp run -n shallow -S train.max_depth=1
dvc exp run -n deep -S train.max_depth=10
dvc exp show --only-changed
```

My results, with the timestamp column removed:

| Experiment | accuracy | train.max_depth |
| --- | --- | --- |
| committed version | 0.972 | 5 |
| deep | 0.972 | 10 |
| shallow | 0.9441 | 1 |

Extra depth didn't help here, so the committed setting stays. To adopt an experiment instead, run `dvc exp apply <name>` and commit the changed files.

## Common pitfalls

- **`git push` doesn't upload your data.** You also need `dvc push`. When I cloned a repo before pushing its model, `dvc pull` failed with `Checkout failed for following targets: model.pkl`.
- **`git checkout` doesn't switch your data.** After I checked out the v2 commit, the v1 file was still on disk until `dvc checkout` ran. `dvc install` adds Git hooks that run `dvc checkout` after a Git checkout and `dvc push` before a Git push. Each person must install them in their own clone.
- **DVC only knows the dependencies you declare.** I made `train.py` import a `helper.py`, then edited the helper. DVC still reported everything as up to date. List shared modules and config files with `-d`, and remember that library upgrades aren't noticed either.
- **`dvc gc` can delete data you need.** `dvc gc -w` keeps only what the current workspace uses. It removed my other dataset version from the cache, and I could restore it only because I had pushed it. Preview with `--dry`, consider `--all-commits`, and be especially careful with `--cloud`, which also deletes from the remote.
- **Every changed file is stored again in full.** DVC deduplicates whole files, not the parts that changed. Adding one row to a 10 GB CSV stores another 10 GB, so split large datasets into files that rarely change.
- **Experiments start out local.** They don't appear in `git branch`, and an ordinary `git push` won't share them. Use `dvc exp push`, or apply and commit the ones worth keeping.
- **Reproducible inputs don't guarantee identical outputs.** Set random seeds and pin your Python packages, because DVC manages neither.
- **Keep credentials out of `.dvc/config`.** Git tracks that file. Use your cloud provider's normal authentication, or `dvc remote modify --local`, which writes to a file Git ignores.
- **Only load pickles you trust.** Loading a `.pkl` file can run arbitrary code, and a matching hash shows only that the file is unchanged, not that it's safe.
