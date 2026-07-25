# Titanic Probability Analysis

Probability distribution analysis and stochastic simulation in R, using Titanic passenger data.

## Overview

This project analyzes Titanic passenger features (Age, Fare, ReactionTime) to demonstrate practical applications of probability theory and statistical inference. The analysis covers distribution fitting, parameter estimation, joint probability computation, and stochastic simulation.

The work is structured around two themed questions that build on each other: the first focuses on distribution analysis and fitting, while the second explores simulation and the memoryless property of exponential distributions.

## Questions Covered

### Question 1: Distribution Analysis of Titanic Passenger Features

- **Marginalization:** Custom binning function to compute marginal distributions from joint data
- **Visualization:** Bar plots, histograms, and interactive 3D scatter plots using plotly
- **Distribution Fitting:** QQ-plots comparing features against Normal, Log-Normal, and Exponential distributions
- **Parameter Estimation:** Estimating distribution parameters (mean, sd, rate) from data
- **Joint Probability:** Computing probability of a passenger matching specific criteria under independence
- **Binomial Approximation:** Modeling eligible counts with Binomial distribution and Normal approximation

### Question 2: Stochastic Simulation and Memoryless Property

- **Poisson Process Simulation:** Custom function to count events from exponential inter-arrival times
- **Distribution Comparison:** Comparing simulated counts against theoretical Poisson distribution
- **Memoryless Property:** Demonstrating that exponential distribution has no memory of past waiting time

## Technical Implementation

### Key Functions

**`marginalize(x, k, col_name)`**
Bins a continuous feature into `k` intervals and computes the probability mass for each bin. Returns a data frame with bin midpoints and probabilities.

**`count_from_exponential(T_horizon, lambda, num_of_simulations)`**
Simulates event counts within fixed time windows when inter-event times follow an exponential distribution. Uses a while-loop to accumulate waiting times until the time horizon is exceeded.

**`qqexp(v, main)`**
Generates a QQ-plot comparing observed data against an exponential distribution with estimated rate parameter.

### Statistical Methods

- Normal distribution fitting (pnorm, qqnorm)
- Log-normal distribution fitting (plnorm, qqnorm on log-transformed data)
- Exponential distribution fitting (pexp, qexp)
- Binomial probability computation (pbinom)
- Normal approximation to Binomial (pnorm with continuity correction)
- Poisson process simulation via exponential inter-arrivals
- Conditional probability for memoryless property demonstration

## Technologies

- **R** (version 4.5.2)
- **Jupyter Notebook** with IRkernel
- **plotly** - Interactive 3D scatter plots
- **viridisLite** - Color palettes for visualization
- **Base R graphics** - Histograms, QQ-plots, bar plots

## Setup

### Prerequisites

- R >= 4.0
- Jupyter with R kernel (IRkernel)
- R packages: `plotly`, `viridisLite`

### Installation

1. Install R from [r-project.org](https://r-project.org)
2. Install Jupyter and IRkernel:
   ```r
   install.packages("IRkernel")
   IRkernel::installspec(user = TRUE)
   ```
3. Install required R packages:
   ```r
   install.packages(c("plotly", "viridisLite"))
   ```

### Running the Notebook

1. Clone the repository:
   ```bash
   git clone https://github.com/sarina-mh/titanic-probability-analysis.git
   cd titanic-probability-analysis
   ```
2. Open the notebook in Jupyter:
   ```bash
   jupyter notebook notebooks/EPS-CA4-810103515_2.ipynb
   ```
3. Run all cells sequentially

## Project Structure

```
titanic-probability-analysis/
├── README.md
├── LICENSE
├── .gitignore
├── data.csv                    # Titanic passenger dataset (1302 rows)
├── notebooks/
│   └── EPS-CA4-810103515_2.ipynb   # Main analysis notebook
├── outputs/                    # Generated plots (regenerated when notebook runs)
│   ├── pmf_Age.png
│   ├── pmf_Fare.png
│   ├── pmf_ReactionTime.png
│   ├── hist_Age.png
│   ├── hist_Fare.png
│   ├── hist_ReactionTime.png
│   ├── qq_Age.png
│   ├── qq_Fare.png
│   └── qq_ReactionTime.png
└── images/                     # Screenshots and reference images
    └── (placeholder for key visualization screenshots)
```

## Data

The dataset contains 1302 Titanic passenger records with the following features:

| Column | Description |
|--------|-------------|
| Pclass | Passenger class (1, 2, or 3) |
| Name | Passenger name |
| Sex | Gender |
| Age | Age in years |
| Fare | Ticket fare |
| ReactionTime | Simulated reaction time to the accident |

## Results

The analysis demonstrates:

1. **Age** follows an approximately Normal distribution (mean ~29.9, sd ~14.5)
2. **Fare** follows an approximately Log-normal distribution (meanlog ~2.8, sdlog ~1.4)
3. **ReactionTime** follows an Exponential distribution (rate ~1.0)
4. Joint probability of matching specific criteria (Age in [19,25], Fare in [30,100], RT in [0.05,0.8]) is approximately 0.02, yielding ~26 expected passengers out of 1309
5. Simulated Poisson process counts match theoretical Poisson distribution
6. Exponential distribution is memoryless: P(X > s+t | X > s) = P(X > t)

## Visual Outputs

Running the notebook generates the following visualizations in the `outputs/` directory:

### Question 1 Outputs

**3D Scatter Plot (Interactive)**
- Plotly interactive visualization of Age vs Fare vs ReactionTime
- Color-coded by ReactionTime using viridis colormap
- Generated inline in notebook

**Marginal Distribution Bar Plots**
- `pmf_Age.png` - Binned marginal probability of Age
- `pmf_Fare.png` - Binned marginal probability of Fare
- `pmf_ReactionTime.png` - Binned marginal probability of ReactionTime

**Density Histograms**
- `hist_Age.png` - Age distribution histogram
- `hist_Fare.png` - Fare distribution histogram
- `hist_ReactionTime.png` - ReactionTime distribution histogram

**QQ-Plots for Distribution Fitting**
- `qq_Age.png` - Age vs Normal, Log-Normal, Exponential (3-panel)
- `qq_Fare.png` - Fare vs Normal, Log-Normal, Exponential (3-panel)
- `qq_ReactionTime.png` - ReactionTime vs Normal, Log-Normal, Exponential (3-panel)

**Binomial Distribution Analysis**
- Binomial distribution histogram (N=1309, p=0.02)
- Normal approximation overlay showing fit quality

### Question 2 Outputs

**Poisson vs Exponential Comparison**
- Side-by-side histograms comparing Poisson samples with exponential-based counts
- QQ-plot showing quantile alignment between the two distributions

## Limitations

- The ReactionTime feature is synthetic (not from the original Titanic dataset)
- Independence assumption for joint probability may not hold in practice
- Normal approximation to Binomial is less accurate for small p (p ~ 0.02)
- The dataset contains 1302 rows but the notebook references N = 1309

## Future Improvements

- Add hypothesis testing for distribution fit (Kolmogorov-Smirnov, Anderson-Darling)
- Explore dependency structure between features (copulas, correlation analysis)
- Add cross-validation for parameter estimation
- Extend simulation to non-Poisson processes
- Add unit tests for custom functions

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
