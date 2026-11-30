# NCSAC

**NCSAC: Effective Neural Community Search via Attribute-Augmented Conductance**  
Longlong Lin, Quanao Li, Miao Qiao, Zeli Wang, Jin Zhao, Rong-Hua Li, Xin Luo, Tao Jia  
**IEEE TKDE 2026**

[Paper record](https://doi.org/10.1109/TKDE.2025.3630626) · [BibTeX](CITATION.bib) · [Lab website](https://swu-graph-lab.github.io/#publications)

[Preprint](https://arxiv.org/abs/2511.04712) · [Author manuscript](NCSAC_TKDE__full_.pdf)

This is the SWU Graph Lab fork of the [authors' repository](https://github.com/longlonglin/ncsac). Model code, data and experimental settings are retained from upstream. See [SOURCE.md](SOURCE.md) for the source revision.

## Environment

Upstream requirements: Python >= 3.7, PyTorch >= 1.13.0 and torch-geometric 2.2.0. Additional imports: NumPy, SciPy, pandas, NetworkX, scikit-learn and tqdm. Install a PyTorch build compatible with your CUDA environment.

## Training

Run commands from the repository root. Cora data are included under `Datasets/cora/`.

```bash
mkdir -p ckpts
```

In `main.py`, set `default=False` on the `--test` argument before training. The upstream parser uses `type=bool`; passing the string `--test False` does **not** disable test mode. The source code in this fork is kept unchanged.

```bash
python main.py --dataset cora --model_dir ckpts --train_size 7 --valid_size 0 --seed 42 --device cuda:0
```

Other options are listed by `python main.py --help`. The upstream Cora training example uses all seven communities for training; it leaves no held-out test communities. Choose the train/validation/test protocol for the experiment you intend to run.

## Evaluation

Evaluation requires trained refiner checkpoints under `ckpts/<dataset>/`. Restore the `--test` default to `True` and use a community split that leaves test communities. Checkpoint selection is implemented in `Refinement/Refiner/refiner.py`; no pretrained checkpoints are included.

The upstream implementation notes that very small community action spaces may cause unstable training. Its suggested adjustments are to lower the learning rate or reduce the number of episodes.

## Citation

```bibtex
@article{ncsac2026,
  title = {{NCSAC: Effective Neural Community Search via Attribute-Augmented Conductance}},
  author = {Lin, Longlong and Li, Quanao and Qiao, Miao and Wang, Zeli and Zhao, Jin and Li, Rong-Hua and Luo, Xin and Jia, Tao},
  year = {2026},
  journal = {IEEE Transactions on Knowledge and Data Engineering},
  volume = {38},
  number = {2},
  pages = {1221--1235},
  doi = {10.1109/TKDE.2025.3630626}
}
```
