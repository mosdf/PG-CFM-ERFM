# Physics-Guided Conditional Flow Matching with Energy-Regularized Flow Matching (PG-CFM-ERFM) for PDE Inverse Problems


![framework4](https://github.com/user-attachments/assets/1eebe220-760c-4f25-a8c9-c4b96c7c70c7)

Our method proceeds in two stages: first, training a base model via Physics-Guided Conditional Flow Matching (PG-CFM) with pathwise PDE constraints, followed by an Energy-Regularized Flow Matching (ERFM) fine-tuning stage that selectively unlearns corrupted observations via energy-based reweighting.

## Methods

This repository implements our main method PG-CFM-ERFM, together with several baselines and ablations:

* `CFM`: Conditional Flow Matching
* `PG-CFM`: Physics-Guided CFM
* **`PG-CFM-ERFM`**: PG-CFM + Energy-Regularized Flow Matching
* `CFM-local`: CFM + *local* physics loss only
* `CFM-global`: CFM + *global* physics loss only
* `SD-PG-CFM` : Self-Distilled PG-CFM
* `SF-PG-CFM` : Sample-Filtered PG-CFM

> **Note:** **PG-CFM-ERFM** shares the same file as **PG-CFM** because **ERFM** is based on **PG-CFM**.

## Benchmarks

We evaluate our methods on five PDE inverse problems:

* Poisson inverse problem (PInv)
* Heat/Diffusion inverse problem (HInv)
* Navier–Stokes inverse problem (NSInv)
* Burgers inverse problem (BInv)
* 1D wave inverse problem (WInv)

