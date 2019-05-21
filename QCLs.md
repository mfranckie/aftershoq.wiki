
There are many pre-defined structures (and more to be added) in the module
```
aftershoq.qcls
```

Every structure is documented to provide reference to publication in which is it defined and/or measured. They are defined with a default lattice temperature, which can be changed setting the ```T``` keyword parameter.  This sets the temperature used for the materials in all layers.

```python
from aftershoq.qcls import EV2416

s2 = EV2416()
print(s2)
print("Doping regions:")
for d in s2.dopings:
    print(d)
```

    [width, Material, eta, lambda] (id=1)
    [3.1, Al_0.25GaAs, 0.1, 10]
    [8.5, GaAs, 0.1, 10]
    [1.8, Al_0.25GaAs, 0.1, 10]
    [8.7, GaAs, 0.1, 10]
    [3.0, GaAs, 0.1, 10]
    [6.0, GaAs, 0.1, 10]
    
    Doping regions:
    [22.1, 25.1, 1.5e+17]
