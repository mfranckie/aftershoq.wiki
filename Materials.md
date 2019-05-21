
# Materials

A database of pre-defined materials commonly used for QCLs (III-V, II-VI, as well as group IV) are provieded in 

```
aftershoq.materials
```




```python
from aftershoq.materials import *
```

## Binary compounds

To create a new material simply import it and call it's constructor:

```
GaAs(name = None, T = 0)
```

which takes as parameters an (alternative) name and a lattice temperature:


```python
gaas = GaAs(T=300)
```


> NOTE: Each material has a default temperature (typically 0 or 300 K)! 

The material parameters are found in the scientific literature. The references are given in the documentation string of each material. If you prefer different parameters, you can easily create your own material database or adjust imported materials via the

```
Material.params
```

dictionary.

To see which parameters are currently defined in we can use:


```python
for key in gaas.params:
    print(f"{key}: {gaas.params[key]}")
```

    meff: 0.06226142885881234
    Ec: 0.0
    Eg: 1.4224821428571428
    EX: 1.898857142857143
    EL: 1.7069642857142857
    Eso: 0.341
    EDel: 0
    Ep: 28.8
    del0: 0
    Valloy: 0
    ELO: 0.0376
    ETO: 0
    eps0: 12.9
    epsinf: 10.89
    ac: -7.17
    acDel: 0
    acL: 0
    av: 1.16
    c11: 1.1738000000000002
    c12: 0.54408
    c44: 0.595
    vlong: 4698.5485896152
    massdens: 5317
    molV: 0.04516838711092578
    lattconst: 5.65325


# Alloys

Alloys are created by combining two binary (or ternary) compounds using bowing parameters (```C```) and the composition ```x```, defined as the relatice concentration of the first element specified.

Below, no bowing paramters are specified and so linear interpolation is used for all parameters.


```python
alas = AlAs(T=300)

algaas = Material(name = "AlGaAs", mat1 = alas, mat2 = gaas, x = 0.15)
print(f'meff = {algaas.params["meff"]:0.3}, Ec = {algaas.params["Ec"]:0.3}')
```

    meff = 0.0748, Ec = 0.148


Many alloys also exist in the database (this includes bowing for Ec):


```python
algaas = AlGaAs(x = 0.15, T = 300)
print(f'meff = {algaas.params["meff"]:0.3}, Ec = {algaas.params["Ec"]:0.3}')
```

    meff = 0.0748, Ec = 0.125


The alloy composition can be updated by:


```python
algaas.updateAlloy(x=0.25)
print(f'meff = {algaas.params["meff"]:0.3}, Ec = {algaas.params["Ec"]:0.3}')
```

    meff = 0.0831, Ec = 0.208


# Strain

Strain is calculated using model-solid theory (van de Walle) for each compound as defined with respect to a substrate material. Each material also has a default substrate:


```python
print(algaas.substrate)
```

    GaAs


The strain is calculated using the
```
Material.calcStrain()
```
method, which updates the band structure parameters according to the strain level.

The critical layer thickness is also estimated (following Matthews and Blakeslee 1974) using
```
Material.hcrit()
```


```python
alinas = AlInAs(x = 0.60, T = 0)
print(f"Substrate: {alinas.substrate}")
print(f'Unstrained Ec = {alinas.params["Ec"]:0.6}')
alinas.calcStrain()
print(f'Strained Ec = {alinas.params["Ec"]:0.6}')
      
hc = alinas.hcrit()
print(f"The critical layer thickness is {hc:3.2f} Å")
```

    Substrate: InP
    Unstrained Ec = 0.246392
    Strained Ec = 0.192242
    The critical layer thickness is 120.02 Å


# Save and load

Materials can also be saved and loaded in xml format using the

```
Material.save()
```
and the (static)
```
loaded_mat = Material.load()
```
methods.


```python

```
