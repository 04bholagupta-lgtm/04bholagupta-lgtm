<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Bhola Gupta: machine learning, federated learning and differential privacy. Animation of a federated learning round in which a noise filter rejects malicious updates.">
</p>

## About me

- 🔬 I work on machine learning that has to be **private** and **secure** at the same time.
- 🛡️ Currently researching **Byzantine-robust, differentially private federated learning**.
- 🧠 Interested in privacy-preserving ML, adversarial robustness and trustworthy AI.
- 🤝 Open to ML and research engineering opportunities.

## Featured project

### [FedShield](https://github.com/04bholagupta-lgtm/fedshield): using privacy noise as a fingerprint

In federated learning, clients often add DP-SGD noise to their updates for privacy. That noise also gives attackers
room to hide: under stealth attacks, most standard robust aggregation rules drop to 5–36 % accuracy. FedShield's
**Noise-Consistency Filter (NCF)** treats the public noise scale as a fingerprint of honest updates, removes the
attackers and recovers near-clean accuracy.

| Fashion-MNIST · 20 clients, 4 malicious · DP ε = 2 | No attack | Worst stealth attack* |
|---|---:|---:|
| FedAvg (plain averaging) | 77.0 % | 35.8 % |
| Centered clipping (robust baseline) | 77.0 % | 36.0 % |
| **NCF + Multi-Krum (FedShield)** | **76.7 %** | **76.2 %** |

<sub>*Lowest accuracy over the ALIE, IPM, Min-Max and Min-Sum attacks; mean of 3 seeds.</sub>

- 896 federated training runs; every number is regenerated from the raw logs
- Rényi-DP privacy accountant checked against numerical integration
- 89 tests, CI on Linux and Windows, pure NumPy/SciPy
- [Technical report](https://github.com/04bholagupta-lgtm/fedshield/blob/main/docs/REPORT.md) with proofs, ablations
  and the limitations stated up front

## Research areas

`Federated learning` · `Differential privacy (DP-SGD, Rényi DP)` · `Byzantine-robust aggregation` ·
`Adversarial machine learning`

## Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

## Contribution snake

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/04bholagupta-lgtm/04bholagupta-lgtm/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/04bholagupta-lgtm/04bholagupta-lgtm/output/github-contribution-grid-snake.svg">
  <img alt="A snake eating my GitHub contribution graph" src="https://raw.githubusercontent.com/04bholagupta-lgtm/04bholagupta-lgtm/output/github-contribution-grid-snake.svg">
</picture>
