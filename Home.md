## Docs:
> [Master documentation]()

> [Develop documentation]()


## Getting started:
```bash 
pip install -U garrus
```
```python
from garrus.metrics import ECE

ece = ECE(n_bins=10)
ece.compute(conf, acc)
```