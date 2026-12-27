# Banking-credit-liquidity-risk_analysis
Quantitative banking credit and liquidity risk modelling using Python, Monte Carlo simulation and SQL
# Banking Credit & Liquidity Risk Analytics

### Quantitative Portfolio Modelling and Stress Testing

**Portfolio project:** Nordic Commercial Bank (NCB) – Fictional Swedish Bank

## Project Overview

This project develops a quantitative credit and liquidity risk analytics framework for a fictional Swedish commercial bank.

A synthetic portfolio of 5,000 loans was generated and analysed using Python, statistical modelling, Monte Carlo simulation and SQL.

The objective is to demonstrate practical applications of quantitative analysis in banking risk management.

## Key Components

### 1. Credit Risk Modelling
- Probability of Default (PD)
- Loss Given Default (LGD)
- Exposure at Default (EAD)
- Expected Credit Loss (ECL)

### 2. Monte Carlo Simulation
- Independent borrower default simulation
- Correlated default modelling using a one-factor Gaussian model
- 10,000 simulations
- Value at Risk (VaR)
- Expected Shortfall (ES)

### 3. Liquidity Risk Analysis
- Liquidity Coverage Ratio (LCR)
- Net Stable Funding Ratio (NSFR)
- Liquidity stress testing

### 4. SQL Portfolio Analysis
- Portfolio aggregation by loan category
- Identification of high-PD exposures
- Identification of large expected credit loss exposures

## Selected Results

| Metric | Result |
|---|---:|
| Number of loans | 5,000 |
| Analytical 12-month ECL | SEK 65.86m |
| Independent-default 99% VaR | SEK 82.03m |
| Correlated-default 99% VaR | SEK 278.44m |
| Correlated-default 99% ES | SEK 350.64m |
| Baseline LCR | 328.57% |
| Stressed LCR | 170.37% |
| NSFR | 146.26% |

The correlated-default model demonstrates how systematic risk can increase portfolio tail losses significantly, even when average losses remain broadly similar.

## Visual Results

### Monte Carlo Credit Loss Distribution

![Monte Carlo credit loss distribution](images/monte_carlo_credit_loss_distribution.png)

### Independent vs Correlated Defaults

![Credit tail risk comparison](images/credit_tail_risk_comparison.png)

### Liquidity Stress Test

![Liquidity ratios](images/liquidity_ratios.png)

## Technologies Used

- Python
- Pandas
- NumPy
- SciPy
- Matplotlib
- SQL
- SQLite
- Google Colab

## Repository Structure

- `notebooks/` – Python modelling and simulation
- `data/` – Synthetic loan portfolio
- `sql/` – SQL queries
- `reports/` – Final analytical report
- `images/` – Project visualisations

## Limitations

This project uses synthetic data and illustrative assumptions. The credit loss framework is a simplified 12-month model rather than a complete IFRS 9 implementation. The Gaussian correlation parameter is assumed rather than empirically calibrated. Liquidity ratios are educational approximations, not regulatory reporting calculations.

The results should therefore be interpreted as a demonstration of analytical methodology rather than estimates of an actual bank's risk exposure.

## Author

Independent quantitative finance and banking risk analytics portfolio project.
