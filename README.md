# ndak21004u_prob_ml

## Setup

```bash
conda create -n ndak21004u python=3.12 -y
conda activate ndak21004u
pip install -r requirements.txt
python -m ipykernel install --user --name ndak21004u --display-name "Python (ndak21004u)"
```

Pick the `Python (ndak21004u)` kernel when opening the notebooks.

### Assignment 1: Bayesian linear regression

Run `assignment1/bayesian_linreg.ipynb` top to bottom (or `jupyter nbconvert --to notebook --execute --inplace assignment1/bayesian_linreg.ipynb`). It samples the toy datasets, computes the posterior over the weights and the posterior predictive, and saves the figures to `assignment1/figures/`.

### Assignment 1: VAE on MNIST

Run `assignment1/vae_mnist.ipynb` top to bottom. It downloads MNIST to `assignment1/data/`, trains a VAE with a 2D latent space (about 30 s on Apple MPS), plots the encoded test digits, and decodes a 15×15 grid of latent points. Figures are saved to `assignment1/figures/`. The device is picked automatically (cuda → mps → cpu); set `DEVICE=cpu` to override.

### Assignment 2: Sampling

Run `assignment2/sampling.ipynb` top to bottom. It estimates $\mathbb E[x^2]$ under an unnormalised 1D density with rejection sampling (uniform and normal proposal) and self-normalised importance sampling for $N \in \{10, 100, 1000\}$ with 1000 repetitions each, and saves the figures to `assignment2/figures/`.

### Assignment 2: Gaussian processes

Download `co2_mm_mlo.csv` from the course page into `assignment2/data/` (git-ignored), then run `assignment2/programming_gps.ipynb` top to bottom. It draws samples from a GP prior with a Gaussian kernel, then uses the GP posterior to forecast Mauna Loa CO2 for 1968–1973 from the 1958–1968 data, with a 95% interval. Figures are saved to `assignment2/figures/`.
