# Black box vs interpretable models

**Do we really need black boxes?** Master project in forecasting, CentraleSupélec × ESSEC, November 2026.

Cynthia Rudin argues that an interpretable model often performs as well as a black box. We test this claim on three problems: recidivism (COMPAS), US unemployment and electricity demand, with 95% bootstrap intervals.

## Findings

* On recidivism, interpretable models lose nothing.
* On electricity demand, they cost about 2 points of error.
* Among 50 equally accurate models, the most important SHAP variable differs for 36% of individuals. A single explanation is not enough to trust a model.

## Status

The code is being cleaned up and will be added here.
