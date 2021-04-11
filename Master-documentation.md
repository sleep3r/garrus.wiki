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
    * [FPR-n%-TPR](https://github.com/sleep3r/garrus/wiki/Master-documentation#fprntpr)
* [Visualizations:](https://github.com/sleep3r/garrus/wiki/Master-documentation#visualizations)
  * [Reliability Diagram](https://github.com/sleep3r/garrus/wiki/Master-documentation#metrics)
  * [Confidence Histogram](https://github.com/sleep3r/garrus/wiki/Master-documentation#metrics)
* [Garrus Profiling]()
* [Confidence Calibration:]()
  * [Scaling:]()
    * [Platt]()
    * [Temperature]()
  * [Binning:]()
    * [Histogram]()
    * [Isotonic Regression]()
* [Confidence Regularization:]()
  * [Losses:]()
    * [Correctness Ranking Loss]()
    * [Focal Entropy Penalized Loss]()
* [Networks:]()
  * [ConfidNet]()
  * [GarrusNet]()

# Metrics:

## Calibration:

### ECE
```python
from garrus.metrics import ECE
```

### NLL
```python
from garrus.metrics import NLL
```

### Brier
```python
from garrus.metrics import Brier
```

## Ranking:
### AURC
```python
from garrus.metrics import AURC
```

### E-AURC
```python
from garrus.metrics import EAURC
```

### AUPRE
```python
from garrus.metrics import AUPRE
```

### FPR-n%-TPR
```python
from garrus.metrics import FPRnTPR
```

# Visualizations:
## Reliability Diagram
```python
from garrus.visualizations import ReliabilityDiagram
```

## Confidence Histogram
```python
from garrus.visualizations import ConfidenceHistogram
```

# Garrus Profiling:
### In Development (fork of Pandas Profiling)

# Confidence Calibration:
## Scaling:

### Platt
```python
from garrus.calibrations.scaling import PlattCalibration
```

### Temperature
```python
from garrus.calibrations.scaling import Temperature
```

## Binning:

### Histogram
```python
from garrus.calibrations.binning import HistogramBinning
```

### Isotonic Regression
```python
from garrus.calibrations.binning import IsotonicRegression
```

# Confidence Regularization:

## Losses:

### Correctness Ranking Loss
[Paper](https://arxiv.org/abs/2007.01458)

### Focal Entropy Penalized Loss
[Paper](https://arxiv.org/pdf/1909.13550.pdf)

# Networks:
## ConfidNet
[Paper](https://arxiv.org/pdf/1911.00068.pdf)

## GarrusNet
In development