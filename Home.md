## Docs:
> [Master documentation]()

> [Develop documentation]()

## Overview:
Garrus is a python framework for better confidence estimate of deep neural networks. Modern networks are overconfident estimators, that makes themselves unreliable and therefore limits the deployment of them in safety-critical applications.

Garrus provides tools for high quality confidence estimation, helping networks to know correctly what they do not know.

## Getting started:
```bash 
pip install -U garrus
```
```python
from garrus.metrics import ECE

ece = ECE(n_bins=10)
ece.compute(conf, acc)
```