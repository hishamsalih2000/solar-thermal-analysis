# Physics-Informed ML: Solar Thermal Collector Soft Sensor

**Objective:** Develop a machine learning estimator for thermal power output (`tp__calc`) by integrating the ISO 9806 quasi-dynamic equation with systematic feature engineering.

## Tech Stack
* **Language:** Python
* **Libraries:** Scikit-Learn, Pandas, NumPy, Matplotlib, Seaborn

## Methodology
* **Physics-Based Feature Engineering:** Translated ISO 9806 thermal physics (linear/quadratic heat loss, wind convection, flow-rate interactions) into ML features.
* **V-Shape Model Development:** Incrementally evaluated 7 model architectures, balancing pure data-driven Lasso selection against mechanical engineering principles.
* **Concurrent Estimation Evaluation:** Utilized K-Fold cross-validation to ensure the model generalizes across seasonal weather variations, optimizing for robust concurrent state estimation.

## Data Source
The dataset used in this project is a 17 MB sample sourced from Kaggle, representing operational data from a solar thermal system. It is included directly in the repository for immediate reproducibility.

## Quick Start

Clone the repository and install dependencies:

    git clone https://github.com/hishamsalih2000/solar-thermal-analysis.git
    cd solar-thermal-analysis
    pip install -r requirements.txt

Run the core analysis pipeline:

    jupyter notebook notebooks/solar_thermal_analysis.ipynb

## Repository Structure
* `notebooks/` - Contains the main EDA and modeling Jupyter Notebooks.
* `data/` - Contains the 17 MB Kaggle dataset required to run the pipeline.
