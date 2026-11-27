# Theoretical Foundations & Mathematical Formulation

## 1. Queueing System Specification (M/M/c and M/G/c)

The hotel front-desk check-in counter is modelled as a multi-server queueing system with a single shared First-Come, First-Served (FCFS) queue and `c ∈ {1, 2, 3, 4}` parallel receptionists.

### Arrival Process (M)

Guests arrive according to a homogeneous Poisson process with a rate of:

- Arrival rate: `λ = 8 guests/hour`
- Finite peak horizon: `T = 3.0 hours`

Interarrival times `A_i` are independent and identically distributed exponential random variables:

$$
f_A(t) = \lambda e^{-\lambda t}, \quad t \geq 0
$$

The expected interarrival time is:

$$
\mathbb{E}[A] = \frac{1}{\lambda}
$$

### Baseline Service Process (M)

Under the Markovian M/M/c baseline model, check-in service times `S_i` follow an exponential distribution with a rate of:

`μ = 10 guests/hour/receptionist`

The expected service time is:

$$
\mathbb{E}[S] = \frac{1}{\mu} = 6.0 \text{ minutes}
$$

The coefficient of variation is:

$$
CV = 1.0
$$

### General Service Sensitivity (G)

Under the M/G/c sensitivity model, service durations follow a lognormal distribution with a mean of `m = 1/μ` and a reduced variability of `CV = 0.5`.

The lognormal distribution parameters are calculated as follows:

$$
\sigma^2 = \ln(1 + CV^2)
$$

$$
\mu_{\ln} = \ln(m) - \frac{1}{2}\sigma^2
$$

## 2. Random Variate Generation

Uniform random variates `U ~ Uniform(0, 1)`, generated using PCG64 (Python) and Mulberry32 (JavaScript), are transformed using inverse cumulative distribution functions.

### Exponential Inverse Transform

Exponential random variables are generated using:

$$
X = F^{-1}(U) = -\frac{1}{\theta}\ln(1-U)
$$

where:

$$
\theta \in \{\lambda, \mu\}
$$

### Lognormal Box–Muller Transform

Given two independent uniform random variables:

$$
U_1, U_2 \sim \text{Uniform}(0, 1)
$$

A standard normal random variable `Z` is generated using:

$$
Z = \sqrt{-2\ln(1-U_1)}\cos(2\pi U_2)
$$

The resulting normal variate is transformed into a lognormal service time:

$$
S = \exp(\mu_{\ln} + \sigma Z)
$$

## 3. Analytical Steady-State Benchmarks (M/M/1 Verification)

For `c = 1` and server traffic intensity `ρ = λ/(cμ) < 1`, the exact steady-state expected waiting time in the queue `W_q` and expected queue length `L_q` satisfy:

$$
W_q^{\text{theory}} = \frac{\lambda}{\mu(\mu-\lambda)}
$$

$$
L_q^{\text{theory}} = \lambda W_q^{\text{theory}} = \frac{\lambda^2}{\mu(\mu-\lambda)}
$$

At `λ = 8 hr⁻¹` and `μ = 10 hr⁻¹` (`ρ = 0.80`):

- Theoretical expected waiting time:

  $$
  W_q^{\text{theory}} = 0.400 \text{ hours} = 24.000 \text{ minutes}
  $$

- Theoretical expected queue length:

  $$
  L_q^{\text{theory}} = 3.200 \text{ guests}
  $$

## 4. Monte Carlo Estimation & Convergence Scaling

Across `R` independent seeded replications producing performance observations `Y_1, ..., Y_R`, the sample mean and 95% Student-t confidence interval are calculated as follows:

**Sample Mean**

$$
\bar{Y} = \frac{1}{R}\sum_{r=1}^{R}Y_r
$$

**95% Confidence Interval**

$$
CI_{95\%} = \bar{Y} \pm t_{0.975, R-1}\frac{s}{\sqrt{R}}
$$

By the Central Limit Theorem, the standard error of the sample mean is:

$$
SE(\bar{Y}) = \frac{s}{\sqrt{R}}
$$

Therefore, the standard error decreases at a rate of:

$$
\mathcal{O}(R^{-1/2})
$$

This corresponds to an expected log-log slope of `-0.50`.
