# Docs:
> [Master documentation](https://github.com/sleep3r/garrus/wiki/Master-documentation)

> [Develop documentation](https://github.com/sleep3r/garrus/wiki/Develop-documentation)


# Getting started:
```bash 
pip install -U garrus
```
```python
from garrus.metrics import ECE
from garrus.calibrations.scaling import PlattCalibration

ece = ECE(n_bins=10)
ece.compute(conf, acc)

platt = PlattCalibration()
platt.fit(conf, acc)
ece.compute(platt.transform(conf), acc)
```

# Garrus profiler:
> ## In development (Pandas Profiling fork)