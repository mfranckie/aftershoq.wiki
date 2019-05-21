# Creation

Structures are created using the
```
aftershoq.structure.Structure
```
class.

Structures are composed of a list of ```aftershoq.structure.Layer``` instances, each containing a material, width, and interface roughness (specified for the right interface). 


```python
from aftershoq.structure import Structure
from aftershoq.materials import *

s = Structure()
eta, lam =0.1, 10 # nm

well = InGaAs(x = 0.60)
barr = AlInAs(x = 0.50)

s.addLayerIFR(2.5, well, eta, lam)
s.addLayerIFR(1.8, barr, eta, lam)
```

Normally, the same interface roughness is used for all layers:


```python
s.setIFR(eta=0.1, lam = 10)

s.addLayerWM(3.8, well)
s.addLayerWM(1.2, barr)
```

Doping can be added at absolute coordinates or relative to a layer:


```python
s.addDoping(zi = 0, zf = 2.5, density = 1e18)

layerindex = 1
s.addDoping(zi = 0, zf = s.layers[layerindex].width, density = 1e18, layerindex=layerindex)
```

Every structure gets an ID tag ```Structure.sid```. The layer sequence and doping regions can be printed with


```python
print(s)
print("Doping regions:")
for d in s.dopings:
    print(d)
```

    [width, Material, eta, lambda] (id=0)
    [2.5, In_0.6GaAs, 0.1, 10]
    [1.8, Al_0.5InAs, 0.1, 10]
    [3.8, In_0.6GaAs, 0.1, 10]
    [1.2, Al_0.5InAs, 0.1, 10]
    
    Doping regions:
    [0, 2.5, 1e+18]
    [2.5, 4.3, 1e+18]


There are also many pre-defined structures (and more to be added) in the module
```
aftershoq.qcls
```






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


# Strain

The strain of the individual layers will provide the entire structure with an overall strain. The total strain ```h``` has to be kept below a certain critical value ```Sc``` in order to prevent relaxation.

> NOTE: This is a rough estimate. It might be possible to grow more periods than specified!

The strain is evaluated using


```python
h, Sc = s.calcStrain()

print(f"Strain = {h}, critical strain per period = {Sc}.")
print(f"Estimated number of periods that can be grown: {abs(Sc/h):1.1f}")
print(f"Conduction band offset = {s.layers[1].material.params['Ec'] - s.layers[0].material.params['Ec']:1.3f} eV")
```

    Strain = 0.03832463359571908, critical strain per period = -0.5496833430430854.
    Estimated number of periods that can be grown: 14.3
    Conduction band offset = 0.577 eV


Often, one prefers the strain per period to be minimal for a certain conduction band offset. This can be acheived by adjusting the alloy compositions of both the wells and the barriers. The function
```
Structure.compensate_strain(x = None, y = None, Ec = None)
```
achieves this (for two different material compositions in the current implementation) using scipy's minimize module:

> Note that the conduction band offset is kept the same. If this is not possible, Ec will change as little as possible when compensating the strain.


```python
s.compensate_strain()
h, Sc = s.calcStrain()
print(f"New x = {s.layers[0].material.x:1.3f}, new y = {s.layers[1].material.x:1.3f}")
print(f"Strain = {h}, critical strain per period = {Sc}.")
print(f"Estimated number of periods that can be grown: {abs(Sc/h):1.0}")
print(f"Conduction band offset = {s.layers[1].material.params['Ec'] - s.layers[0].material.params['Ec']:1.3f} eV")
```

    New x = 0.516, new y = 0.508
    Strain = 6.382861696976015e-09, critical strain per period = 0.08584002353883216.
    Estimated number of periods that can be grown: 1e+07
    Conduction band offset = 0.552 eV


# Save and load

Like materials, structures can also be stored and re-loaded in xml format using the
```
Structure.save(path, filename)
```
and (the static)
```
Structure.load(filename)
```
methods.


```python

```
