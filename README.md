# ARC Scaling Challenge

**A Global Research Initiative to Test Eastwood's Principle of Recursive Amplification**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![DOI](https://img.shields.io/badge/DOI-10.17605%2FOSF.IO%2F6C5XB-blue)](https://doi.org/10.17605/OSF.IO/6C5XB)

---

## Citation & Prior Art

**Note on the identifier:** `10.17605/OSF.IO/6C5XB` is the OSF record for the ARC Theory programme, not an identifier minted for this toolkit. It stands here, and wherever else this README gives it, as the programme record this work belongs to.

This repository ships a machine-readable [`CITATION.cff`](CITATION.cff). On GitHub, use the **"Cite this repository"** button in the sidebar (top right of the repository page) to export the citation in APA or BibTeX directly from that file.

**Cite this work as:**

> Eastwood, M.D. (2026). *ARC Scaling Challenge: An Open Falsification Toolkit for Recursive-Amplification Scaling Laws.* OSF. https://doi.org/10.17605/OSF.IO/6C5XB

```bibtex
@misc{eastwood2026challenge,
  author       = {Eastwood, Michael Darius},
  title        = {ARC Scaling Challenge: An Open Falsification Toolkit for
                  Recursive-Amplification Scaling Laws},
  year         = {2026},
  publisher    = {OSF},
  doi          = {10.17605/OSF.IO/6C5XB},
  url          = {https://doi.org/10.17605/OSF.IO/6C5XB}
}
```

### Independent corroboration (sequential > parallel)

The central prediction tested by this toolkit (sequential recursion gives α > 1, parallel gives α < 1) is independently corroborated by:

> Sharma, A. & Chopra, P. (2025). *The Sequential Edge: Inverse-Entropy Voting Beats Parallel Self-Consistency at Matched Compute.* arXiv:2511.02309 (4 November 2025). https://arxiv.org/abs/2511.02309

Their work reports, on independent systems and at matched compute, that sequential reasoning outperforms parallel self-consistency. **No priority is claimed for that result here**: it is cited as corroborating prior and parallel work, and the credit for that specific finding belongs to its authors.

### Acknowledged prior art (the geometric exponent)

The geometric scaling exponent `α = d/(d+1)` is **acknowledged prior art**. It follows the dimensional-scaling tradition of West, Brown & Enquist (allometric quarter-power scaling) and related derivations across physics and biology; this programme does not claim to have originated `d/(d+1)`. The contribution claimed here is the **Cauchy unification**: deriving the family of admissible scaling laws from the Cauchy functional equations, rather than the `d/(d+1)` exponent itself.

---

> **New (Jun 2026): [the Coupled Co-Scaling harness →](coupled-coscaling/)**: a
> self-contained, runnable check of the safety threshold **β > k** for recursive self-improvement
> (Paper X), as the stated model derives it. It prints PASS or FAIL for each prediction and exits non-zero if
> any kill condition fires in the model. Its reference run passes every check, which shows that the code implements the model; it is not a test of the model against reality (Paper X). **Can you make it print FAIL?**

## The Challenge

**Can you falsify the ARC Principle?**

Law I, the ARC Principle, as registered, states that usable capability is a power of recursive depth, with the exponent measured rather than assumed. The one interpretable fit on today's frozen models is inconclusive, with both point estimates below one, and super-linear scaling has not been observed. The form under test:

```
U = I × R^α

where α = 1/(1-β_L)
```

This repository provides standardised tools for researchers to:
1. **Measure** α in their own systems
2. **Compare** results across domains
3. **Report** every result, those that count against the framework included, with its data and code

---

## The checks this toolkit runs

The toolkit fits α to a set of measurements and runs three checks of its own, C1 to C3. The toolkit's checks C1 to C3 are its own and are not the theory registration's propositions P1 to P23.

| Check | Condition | Supported where |
|------------|-----------|--------------|
| **C1** | Sequential recursion | the lower end of the interval on α is above 1 |
| **C2** | Parallel recursion | the upper end of the interval on α is below 1 |
| **C3** | Sequential against parallel | the sequential α is above the parallel α (strongly where the two intervals do not overlap) |

A result from these checks is a measurement on the data given, not a verdict on any of the ARC Theory's laws. The registered propositions, their decision rules and what would refute each are in the theory registration, DOI [10.17605/OSF.IO/P8CKQ](https://doi.org/10.17605/OSF.IO/P8CKQ).

---

## Repository Structure

```
arc-scaling-challenge/
├── README.md                    # You are here
├── CONTRIBUTING.md              # How to submit results
├── LICENSE                      # Apache License 2.0
├── requirements.txt             # Python dependencies
├── Makefile                     # Easy setup commands
│
├── protocols/                   # Measurement templates
│   ├── ai-language-models.md
│   ├── quantum-systems.md
│   ├── physical-systems.md
│   └── biological-systems.md
│
├── analysis/                    # Statistical analysis code
│   ├── python/
│   │   ├── __init__.py
│   │   └── arc_analysis.py      # Main analysis toolkit
│   └── r/
│       ├── arc_analysis.R       # R equivalent
│       └── install_packages.R   # R dependency installer
│
├── tools/                       # Standalone tools
│   ├── aic_bic_calculator.py    # Model comparison
│   ├── alpha_estimator.py       # α estimation methods
│   └── beta_estimator.py        # α ↔ β conversion
│
├── examples/                    # Example data and outputs
│   ├── data/
│   │   └── example_ai_sequential_parallel.csv
│   └── expected_output/
│       └── example_results.json
│
├── tests/                       # Unit tests
│   └── test_arc_analysis.py
│
├── figures/                     # Figure generation
│   ├── generate_scaling_plot.py
│   └── style_config.py
│
└── submissions/                 # Community results
    ├── TEMPLATE.md
    └── results/
```

---

## Quick Start

### Installation

```bash
# Clone the repository
git clone https://github.com/michaeldariuseastwood/arc-scaling-challenge.git
cd arc-scaling-challenge

# Install Python dependencies
pip install -r requirements.txt

# Or use make
make install
```

### Python

```bash
# Run analysis on your data
python analysis/python/arc_analysis.py --data your_data.csv

# Or run on example data
python analysis/python/arc_analysis.py --data examples/data/example_ai_sequential_parallel.csv
```

### R

```r
# Install packages first
source("analysis/r/install_packages.R")

# Run analysis
source("analysis/r/arc_analysis.R")
results <- fit_arc_model(your_data)
```

---

## Quick Verification

Verify the toolkit works correctly:

```bash
# Full verification (Python + tests)
make verify

# Or run individual checks:

# 1. Test imports
python -c "from analysis.python.arc_analysis import fit_power_law; print('OK')"

# 2. Run beta estimator
python tools/beta_estimator.py --alpha 2.2

# 3. Run example analysis
python analysis/python/arc_analysis.py --data examples/data/example_ai_sequential_parallel.csv

# 4. Run unit tests
python -m pytest tests/ -v
```

**Expected output for the synthetic example data.** The example file is built to exercise the code, so these numbers describe that file and are not results about any model:
- Sequential exponent ≈ 0.88 (interval 0.72 to 1.05), near one, so the check that it exceeds one is not supported
- Parallel exponent ≈ 0.08 (near zero)
- Two of the three prediction checks are supported on this file, and the sequential one is not

See `examples/expected_output/example_results.json` for full expected results.

---

## How to Participate

### 1. Choose Your Domain

| Domain | Protocol | Contact |
|--------|----------|---------|
| AI/ML | `protocols/ai-language-models.md` | Open |
| Quantum | `protocols/quantum-systems.md` | Open |
| Physics | `protocols/physical-systems.md` | Open |
| Biology | `protocols/biological-systems.md` | Open |

### 2. Run the Measurement

Follow the protocol for your domain. Key requirements:
- Minimum 5 data points across recursive depth R
- Report both sequential AND parallel conditions (if applicable)
- Include raw data and analysis code

### 3. Submit Results

1. Fork this repository
2. Add your results to `submissions/results/`
3. Use the template: `submissions/TEMPLATE.md`
4. Submit a Pull Request

---

## The Ten Falsification Criteria

From Paper III (Eastwood, 2026):

| # | Criterion | How to Test |
|---|-----------|-------------|
| F1 | Sequential yields α > 1 | Measure α in sequential condition |
| F2 | Parallel yields α < 1 | Measure α in parallel condition |
| F3 | Frozen disorder required | Remove asymmetry, check if α drops |
| F4 | α converges across domains | Compare α values between systems |
| F5 | α ≤ 2 (theoretical bound) | Check if α exceeds 2 consistently |
| F6 | β predicts α | Measure β independently, verify α = 1/(1-β) |
| F7 | Crossover depth R* exists | Find R where sequential overtakes parallel |
| F8 | Output-to-input feedback required | Break feedback loop, check α |
| F9 | Time crystal shows α > 1 | Measure scaling in acoustic time crystal |
| F10 | Power-law is correct form | Compare AIC/BIC vs alternative models |

---

## Statistical Standards

All submissions must include:

- [ ] Raw data (CSV or JSON)
- [ ] Sample size (n ≥ 5 data points)
- [ ] α estimate with 95% confidence interval
- [ ] Model comparison (AIC/BIC vs alternatives)
- [ ] Reproducible analysis code

---

## Current Results

| Submitter | Domain | System | α (Sequential) | α (Parallel) | Status |
|-----------|--------|--------|----------------|--------------|--------|
| Eastwood (2026) | AI | DeepSeek R1 | 2.2 [1.5, 3.0], retracted | 0.0 | Sequential estimate retracted, see Paper II |
| (none yet) | | | | | Awaiting submissions |

**Retracted:** the early single-model estimate of about 2.24 (DeepSeek R1, twelve problems; 2.2 in the table above) is retracted. It did not replicate across architectures, and Paper II reads it as an artefact of compressed dynamic range and small sample size. Paper II's later runs give error-decay exponents, which are not the capability exponent of Law I, the ARC Principle. Do not quote 2.24 or 2.2. See `RELEASE-NOTES-v1.0.md` and Paper II.

---

## Citation

If you use these tools, please cite:

```bibtex
@article{eastwood2026arc,
  title={Eastwood's ARC Principle: Cross-Domain Unification of
         Recursive Amplification Across AI, Quantum Computing,
         and Physics},
  author={Eastwood, Michael Darius},
  year={2026},
  publisher={OSF Preprints},
  doi={10.17605/OSF.IO/6C5XB}
}
```

---

## Related Resources

### Papers

| Paper | Title | DOI | Status |
|-------|-------|-----|--------|
| **I** | The ARC Equation: the Law of Conversion (Paper I) | [10.17605/OSF.IO/B6N27](https://doi.org/10.17605/OSF.IO/B6N27) | Published |
| **II** | Experimental Validation | [10.17605/OSF.IO/8FJMA](https://doi.org/10.17605/OSF.IO/8FJMA) | Published |
| **III** | Cross-Domain Unification | [10.17605/OSF.IO/HQCGF](https://doi.org/10.17605/OSF.IO/HQCGF) | Published |

### Other Resources

- **GitHub Repository:** [arc-principle-validation](https://github.com/michaeldariuseastwood/arc-principle-validation)
- **Book:** *Infinite Architects: Intelligence, Recursion, and the Creation of Everything* (Eastwood, 2026)

---

## License

The Apache License, Version 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). From 1 December 2026 this toolkit is licensed under Apache 2.0, as the programme's other code is; it carried the MIT licence before that date, and copies obtained under MIT stay under MIT for their recipients.

---

## Contact

- **Author:** Michael Darius Eastwood
- **Email:** michael@michaeldariuseastwood.com
- **ORCID:** 0009-0004-3222-7442

---

*We welcome falsification. Either outcome advances science.*
