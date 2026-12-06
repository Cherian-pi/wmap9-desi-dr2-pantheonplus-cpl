# WMAP9 + DESI DR2 + Pantheon+ : w₀wₐCDM

Constraints on evolving dark energy, $\omega(a) = \omega(0) + \omega(a)(1 − a)$, from the full WMAP9 likelihood combined with DESI DR2 BAO and Pantheon+ supernovae, sampled with Cobaya.

This extends my earlier ΛCDM analysis, [wmap9-desi-joint](https://github.com/Cherian-pi/wmap9-desi-joint) (WMAP9 + DESI DR1), to the $\Omega_0$ $\Omega_a$ (CPL) model.

## Data and likelihoods

| Probe | Likelihood |
| --- | --- |
| CMB | Official WMAP9 v5 likelihood (TT, TE, EE, BB; $\ell$ = 2–1200), called through a ctypes wrapper (`wmap9_likelihood.py`) |
| BAO | `bao.desi_dr2.desi_bao_all` (Cobaya, 13 measurements) |
| SNe Ia | `sn.pantheonplus` (Cobaya, 1590 SNe with z > 0.01, M marginalised) |

Theory: CAMB with the PPF dark-energy module, one massive neutrino (Σmν = 0.06 eV), flat geometry.

Priors: $\omega_0$ ∈ [−3, 1], $\omega_a$ ∈ [−3, 2], $H_0$ ∈ [50, 90], $\omega_0$ + $\omega_a$ < 0.

## Results

Metropolis–Hastings MCMC, converged at R − 1 = 0.0096 (means) and 0.063 (95% bounds); 16,640 accepted samples, 30% burn-in removed.

| Parameter | Mean ± 68% |
| --- | --- |
| $\Omega_b h^2$ | 0.02255 ± 0.00043 |
| $\Omega_c h^2$ | 0.1153 ± 0.0024 |
| $H_0$ [km/s/Mpc] | 67.33 ± 0.70 |
| $n_s$ | 0.972 ± 0.010 |
| $ln(10^{10} A_s)$ | 3.096 ± 0.029 |
| $\tau$ | 0.087 (+0.012 / −0.014) |
| $\omega_0$ | −0.886 ± 0.059 |
| $\omega_a$ | −0.25 (+0.28 / −0.24) |
| $\Omega_m$ | 0.3056 ± 0.0063 |
| $r_d$ [Mpc] | 148.15 ± 0.87 |


Best-fit $\chi^2$:

| Model | WMAP9 | DESI DR2 | Pantheon+ | Total |
| --- | --- | --- | --- | --- |
| $\Lambda CDM$ | 7558.09 | 10.56 | 1406.80 | 8975.45 |
| $\omega_0$ $\omega_a$ CDM | 7558.23 | 8.69 | 1402.61 | 8969.52 |

$\Delta \chi^2$ = 5.93 for two extra parameters, a $1.95\sigma$ preference for $\omega_0$ $\omega_a$ CDM. ΛCDM lies $2.0\sigma$ from the posterior mean in the $\omega_0$ $\omega_a$ plane.

## Repository layout

```
05_wmap9_desi_dr2_pantheon_w0wa.ipynb   analysis notebook (validation, MAP, MCMC, plots)
wmap9_likelihood.py                     WMAP9 ctypes wrapper + Cobaya likelihood class
setup_cosmology.sh                      folder setup and likelihood installation
chains/                                 Cobaya MCMC chain and minimizer output
figures/                                trace, corner, w0-wa, H0-Ωm figures
results/                                summary tables
```

## Reproducing

1. Build the official WMAP9 v5 likelihood from [LAMBDA](https://lambda.gsfc.nasa.gov/product/wmap/dr5/likelihood_get.html) as a shared library (`libwmap9.so`). The likelihood data and library are not included here.
2. Run `setup_cosmology.sh`. It creates the folders and installs the DESI DR2 and Pantheon+ likelihoods with `cobaya-install`.
3. Edit the paths in Cell 1 of the notebook (default `~/Desktop/Cosmology`) and run it top to bottom. The MCMC resumes from existing chains if present.

Tested with Python 3.11, CAMB 1.5.5, Cobaya 3.5.7, GetDist.

## Author

Cherian P Ittyipe
