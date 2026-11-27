# Peak-Hour Hotel Front-Desk Check-In Queueing Simulator ($M/M/c$ and $M/G/c$)

A discrete-event simulation (DES) study and interactive web simulator evaluating peak-hour guest check-in operations at a mid-sized urban business hotel. Using `SimPy` in Python and a client-side JavaScript DES engine, the project determines optimal front-desk receptionist staffing levels ($c \in \{1, 2, 3, 4\}$) under stochastic arrival and service dynamics.

## Live Interactive Demo
* **GitHub Pages Web Demo:** https://chamoda-s.github.io/hotel-checkin-queueing-sim/

## Repository Structure
* `Hotel_CheckIn_Queue_Optimisation.ipynb` — Full Python/SimPy simulation, analytical verification ($M/M/1$ steady state, Little's Law, zero-arrival limit), Monte Carlo $\mathcal{O}(R^{-1/2})$ convergence scaling, and arrival-surge / service-variance sensitivity experiments.
* `index.html` — Self-contained browser-based discrete-event simulator with interactive parameter controls (`c`, `λ`, `μ`, `T`, `R`, service distribution) and live queue trajectory visualization.
* `THEORY.md` — Mathematical formulation, queueing theory equations, inverse-transform random variate generation, and statistical confidence interval derivations.
* `USER_GUIDE.md` — Step-by-step instructions for running both the Python notebook and the interactive web demo.
* `REFERENCES.md` — Academic references in IEEE format.

## Key Findings Summary
For a 3-hour afternoon peak check-in window ($\lambda = 8\text{ guests/hour}$, $\mu = 10\text{ guests/hour/receptionist}$, $R = 30$ replications):
* **1 Receptionist ($c = 1$):** Mean wait = $11.24\text{ min}$ (95% CI: $[7.12, 15.36]$), P90 wait = $24.84\text{ min}$, utilisation = $70.1\%$ — **fails** the $<2.0\text{ min}$ mean wait SLA.
* **2 Receptionists ($c = 2$):** Mean wait = $0.94\text{ min}$ (95% CI: $[0.58, 1.30]$), P90 wait = $3.19\text{ min}$, utilisation = $40.3\%$ — **optimal configuration** satisfying both wait-time and utilisation targets.
* **3–4 Receptionists ($c \in \{3, 4\}$):** Mean wait $<0.20\text{ min}$, but staff utilisation drops below $30\%$ ($28.2\%$ and $20.3\%$).
