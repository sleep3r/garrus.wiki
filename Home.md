## Docs:
> [Master documentation](https://github.com/sleep3r/garrus/wiki/Master-documentation)

> [Develop documentation](https://github.com/sleep3r/garrus/wiki/Develop-documentation)


## Getting started:
```bash 
pip install -U garrus
```
```python
from garrus.metrics import ECE

ece = ECE(n_bins=10)
ece.compute(conf, acc)
```