# User Guide

## 1. Running the Interactive Web Demo

1. Open the live GitHub Pages deployment ([https://chamoda-s.github.io/hotel-checkin-queueing-sim/](https://chamoda-s.github.io/hotel-checkin-queueing-sim/)) in any modern browser, or open `index.html` directly from disk (no server or internet connection required).

2. Use the sliders under **Model Parameters** to adjust the following parameters:

   - **Receptionists (`c`):** 1 to 4 parallel front-desk staff.
   - **Arrival Rate (`λ`):** 2.0 to 16.0 guests/hour.
   - **Service Rate (`μ`):** 5.0 to 15.0 guests/hour/desk.
   - **Peak Window (`T`):** 1.0 to 6.0 hours.
   - **Replications (`R`):** 10 to 100 Monte Carlo runs.
   - **Service Time Distribution:** Exponential (M/M/c, CV = 1.0) or Lognormal (M/G/c, CV = 0.5).

3. Click **Start** to animate the queue length trajectory across the interval `[0, T]`, **Pause** to inspect a specific point in time, or **Reset** to restore the baseline parameters:

   - Receptionists: `c = 2`
   - Arrival rate: `λ = 8`
   - Service rate: `μ = 10`
   - Peak window: `T = 3`
   - Replications: `R = 30`

## 2. Running the Python / SimPy Notebook

1. Open `Hotel_CheckIn_Queue_Optimisation.ipynb` in Google Colab or Jupyter Notebook (Python 3.10+).

2. Install the required dependencies if running locally:

   ```bash
   pip install simpy numpy pandas matplotlib scipy
