# AlphaFold3

[AlphaFold3](https://github.com/google-deepmind/alphafold3) is a deep learning model developed by Google DeepMind for predicting the structure of proteins and other biomolecules. It is available on the Explorer HPC cluster as a Singularity container. This page covers AlphaFold 3 v3.0.5.

---

## Prerequisites

Before running AlphaFold3, you need:

- An active Explorer HPC account. See [Connecting to Explorer](../../connectingtocluster/index.md).
- AlphaFold3 model weights (`af3.bin`) obtained directly from Google DeepMind (see [Requesting Model Weights](#requesting-model-weights) below).

---

## Requesting Model Weights

AlphaFold3 model parameters are provided by Google DeepMind for non-commercial research use only.

1. Review the terms of use: [WEIGHTS_TERMS_OF_USE.md](https://github.com/google-deepmind/alphafold3/blob/main/WEIGHTS_TERMS_OF_USE.md)
2. Request access via the Google DeepMind form: [https://forms.gle/svvpY4u2jsHEwWYS6](https://forms.gle/svvpY4u2jsHEwWYS6)
3. Once approved, download the weights and store them in your lab's project directory, for example:

```bash
/projects/<your_lab>/af3_models/
```

:::{note}
The download link provided by Google DeepMind is time-limited. Download as soon as possible after approval.
:::

---

## How the Run Works

AlphaFold3 runs in two stages. One script submits both stages for you.

1. **CPU stage:** searches the sequence databases to build alignments and templates. It runs on the `short` partition with 28 CPUs for up to 4 hours.
2. **GPU stage:** predicts the structure on one V100 GPU. It runs on the `gpu` partition with 8 CPUs for up to 8 hours. It starts only after the CPU stage finishes successfully.

---

## Running AlphaFold3

### Step 1 — Copy the script into a run folder

```bash
mkdir -p ~/af3_run
cp /shared/container_repository/AlphaFold/af3/af3_v3.0.5.sh ~/af3_run/
```

### Step 2 — Create your input file

Save your input as `input.json` in the same folder. The `name` field sets the output folder name. This example uses chignolin, a 10-residue protein that runs quickly and is useful for testing:

```json
{
  "name": "chignolin_test",
  "modelSeeds": [1],
  "sequences": [
    {
      "protein": {
        "id": ["A"],
        "sequence": "GYDPETGTWG"
      }
    }
  ],
  "dialect": "alphafold3",
  "version": 1
}
```

### Step 3 — Edit Section 1

Open `af3_v3.0.5.sh` in a text editor and change these three settings:

| Setting | What it sets | Default |
|---|---|---|
| `my_input_json` | Your input file | `input.json` in the run folder |
| `my_output_dir` | Where results are saved | `output` in the run folder |
| `my_model_dir` | Folder that contains `af3.bin` | No default. Set it to your folder. |

Leave Sections 2 to 4 unchanged. Research Computing manages them.

### Step 4 — Run the script

```bash
cd ~/af3_run
bash af3_v3.0.5.sh
```

Run it with `bash`. The script doesn't need execute permission.

### Step 5 — Check progress

```bash
squeue -u $USER
```

- CPU job with reason `Resources`: waiting for CPUs.
- GPU job with reason `Dependency`: waiting for the CPU stage. This is normal.
- If the CPU stage fails or reaches its 4-hour limit, the GPU job stays pending with reason `DependencyNeverSatisfied`. Cancel it with `scancel <jobid>`.

### Results

Results go to `<my_output_dir>/<name>/`. After the CPU stage, `<name>_data.json` appears in that folder. The GPU stage reads this file, so don't delete it. After the GPU stage, AlphaFold3 writes its prediction files to the same folder. These include the best predicted structure (`<name>_model.cif`), per-residue and overall confidence files, and a ranking of the five predicted samples.

The full instructions are also in the shared folder:

```bash
cat /shared/container_repository/AlphaFold/af3/af3_v3.0.5_instructions
```

---

## Important Notes

### GPU Partition and Time Limits

The script submits the GPU stage on the `gpu` partition, which is the correct partition for AlphaFold3. Don't change it to `gpu-short`.

### GPU Idle Warning (IdleBot)

The database search runs on CPUs before the structure prediction starts. Because the GPU stage waits for that search to finish, the GPU is not reserved while the CPU work runs. This avoids the idle time that triggers an [IdleBot](../../gpus/idlebot.md) warning.

### Older Single-Job Template

`run_alphafold3.sh` in the shared folder is the older single-job template for AlphaFold 3 v3.0.2. Use `af3_v3.0.5.sh` for v3.0.5.

### Container and Database Paths

The following paths are managed by RC and should not be changed:

| Resource | Path |
|---|---|
| Container (v3.0.5) | `/shared/container_repository/AlphaFold/af3/alphafold3_v3.0.5.sif` |
| Reference databases | `/shared/container_repository/AlphaFold/database` |

---
