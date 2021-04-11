# Contents:
* [Metrics:](https://github.com/sleep3r/garrus/wiki/Master-documentation#metrics)
  * [Calibration:](https://github.com/sleep3r/garrus/wiki/Master-documentation#calibration)
    * [ECE](https://github.com/sleep3r/garrus/wiki/Master-documentation#ece)
    * [NLL](https://github.com/sleep3r/garrus/wiki/Master-documentation#nll)
    * [Brier](https://github.com/sleep3r/garrus/wiki/Master-documentation#brier)
  * [Ranking:](https://github.com/sleep3r/garrus/wiki/Master-documentation#ranking)
    * [AURC](https://github.com/sleep3r/garrus/wiki/Master-documentation#aurc)
    * [E-AURC](https://github.com/sleep3r/garrus/wiki/Master-documentation#eaurc)
    * [AUPRE](https://github.com/sleep3r/garrus/wiki/Master-documentation#aupre)
    * [FPR-n%-TPR](https://github.com/sleep3r/garrus/wiki/Master-documentation#fpr-n-tpr)
* [Visualizations:](https://github.com/sleep3r/garrus/wiki/Master-documentation#visualizations)
  * [Reliability Diagram](https://github.com/sleep3r/garrus/wiki/Master-documentation#reliability-diagram)
  * [Confidence Histogram](https://github.com/sleep3r/garrus/wiki/Master-documentation#confidence-histogram)
* [Garrus Profiling](https://github.com/sleep3r/garrus/wiki/Master-documentation#garrus-profiling)
* [Confidence Calibration:](https://github.com/sleep3r/garrus/wiki/Master-documentation#confidence-calibration)
  * [Scaling:](https://github.com/sleep3r/garrus/wiki/Master-documentation#scaling)
    * [Platt](https://github.com/sleep3r/garrus/wiki/Master-documentation#platt)
    * [Temperature](https://github.com/sleep3r/garrus/wiki/Master-documentation#temperature)
  * [Binning:](https://github.com/sleep3r/garrus/wiki/Master-documentation#binning)
    * [Histogram](https://github.com/sleep3r/garrus/wiki/Master-documentation#histogram-binning)
    * [Isotonic Regression](https://github.com/sleep3r/garrus/wiki/Master-documentation#isotonic-regression)
* [Confidence Regularization:](https://github.com/sleep3r/garrus/wiki/Master-documentation#confidence-regularization)
  * [Losses:](https://github.com/sleep3r/garrus/wiki/Master-documentation#losses)
    * [Correctness Ranking Loss](https://github.com/sleep3r/garrus/wiki/Master-documentation#correctness-ranking-loss)
    * [Focal Entropy Penalized Loss](https://github.com/sleep3r/garrus/wiki/Master-documentation#focal-entropy-penalized-loss)
* [Networks:](https://github.com/sleep3r/garrus/wiki/Master-documentation#networks)
  * [ConfidNet](https://github.com/sleep3r/garrus/wiki/Master-documentation#confidnet)
  * [GarrusNet](https://github.com/sleep3r/garrus/wiki/Master-documentation#garrusnet)

# Metrics:
## Calibration:

* ### ECE
```python
from garrus.metrics import ECE


ece = ECE(n_bins=10)
ece.compute(confidences, accuracies)
```

* ### NLL
```python
from garrus.metrics import NLL


nll = NLL()
nll.compute(confidences, accuracies)
```

* ### Brier
```python
from garrus.metrics import Brier


brier = Brier()
brier.compute(confidences, accuracies)
```

## Ranking:
* ### AURC
```python
from garrus.metrics import AURC


aurc = AURC()
aurc.compute(confidences, accuracies)
```

* ### E-AURC
```python
from garrus.metrics import EAURC

eaurc = EAURC()
eaurc.compute(confidences, accuracies)
```

* ### AUPRE
```python
from garrus.metrics import AUPRE


aupre = AUPRE()
aupre.compute(confidences, accuracies)
```

* ### FPR-n%-TPR
```python
from garrus.metrics import FPRnTPR


fpr_n_tpr = FPRnTPR()
fpr_n_tpr.compute(confidences, accuracies, n=0.95)
```

# Visualizations:
* ## Reliability Diagram
```python
from garrus.visualizations import ReliabilityDiagram


rel_diagram = ReliabilityDiagram(n_bins=10, plot_h=650, plot_h=800)
rel_diagram.plot(confidences, accuracies)
```

* ## Confidence Histogram
```python
from garrus.visualizations import ConfidenceHistogram


conf_hist = ReliabilityDiagram(n_bins=10, plot_h=650, plot_h=800)
conf_hist.plot(confidences, accuracies)
```

# Garrus Profiling:
> ### In Development (fork of Pandas Profiling)

# Confidence Calibration:
## Scaling:

* ### Platt
```python
from garrus.calibrations.scaling import Platt


platt = Platt()
platt.fit(confidences, accuracies).transform(confidences)
```

* ### Temperature
```python
from garrus.calibrations.scaling import Temperature


temp = Temperature()
temp.fit(confidences, accuracies).transform(confidences)
```

## Binning:

* ### Histogram
```python
from garrus.calibrations.binning import HistogramBinning


hist_binning = HistogramBinning(n_bins=10)
hist_binning.fit(confidences, accuracies).transform(confidences)
```

* ### Isotonic Regression
```python
from garrus.calibrations.binning import IsotonicRegression


isotonic = IsotonicRegression()
isotonic.fit(confidences, accuracies).transform(confidences)
```

# Confidence Regularization:

## Losses:

* ### Correctness Ranking Loss
> [Paper](https://arxiv.org/abs/2007.01458)

* ### Focal Entropy Penalized Loss
> [Paper](https://arxiv.org/pdf/1909.13550.pdf)

# Networks:
* ## ConfidNet
> [Paper](https://arxiv.org/pdf/1911.00068.pdf)

* ## GarrusNet
> In development