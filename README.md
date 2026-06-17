# Statistical_ANN_Option_Hedging
Option hedging is an important problem in financial risk management. The Black-Scholes delta has limitations, but can statistical or Neural Network hedges reduce Mean squared Hedging error?
This project attempts to replicate results of the paper by Johannes Ruf and Weiguan Wang, Hedging with Linear Regressions and Neural Networks
<br> PDF: https://www.tandfonline.com/doi/full/10.1080/07350015.2021.1931241
<br> Original GitHub Repo: https://github.com/weiguanwang/Hedging_Neural_Networks

### Coding Reflection
- **Library functions:** We implemented linear regression as minimisation of squared error in “fit_lin_core”; built a feed-forward network trained by back-propagation (Adam optimisation algorithm) with an L2-regularization penalty in “HedgeNet”/”train_net_core”; We framed the loss as empirical risk minimisation specialised to hedging error rather than a fitted target. We improved on the original row-wise “calc_implvol” function by implementing a vectorised Newton Raphson algorithm which increased computational speed.
- **Simulation Data generation:** We created labelled data for supervised learning with Greeks and moneyness as features and the realised P&L increment as the target, using a known data-generating process (BlackScholes and Heston).
- **Simulation modelling:** We applied a train/validation/test split as empirical risk minimisation with held-out generalisation and validation-based model selection. We fit the regression hedges (Delta-Vega, Hull-White) and trained HedgeNet with validation-MSE checkpoints and the L2-regulariser controlling the bias–variance trade-off.
- **OptionMetrics Data cleaning:** We constructed the real-data feature and labels the ERM procedure consumes, and used feature engineering for implied vol and the greeks.
- **OptionMetrics modelling:** We applied the same regression, network and ERM processes on real data, with rolling windows for a more accurate generalisation test and first 4-windows tuning for model selection.
- **Potential Improvements:** The pipeline could benefit from greater computational efficiency since the Heston pricing runs one option at a time and could be grouped by maturity and moneyness. It could be more robust with memory-efficient data loading and the ability to resume training after a crash instead of restarting. The tuning step could be directly integrated into training, allowing for automatic application of the optimal L2-parameter rather than copying it across manually.
