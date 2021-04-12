# Latest Docs:
> [0.1.0@master documentation](https://github.com/sleep3r/garrus/wiki/0.1.0@master-documentation)

> [0.2.0@develop documentation](https://github.com/sleep3r/garrus/wiki/0.1.0@develop-documentation)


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