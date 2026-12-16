*********
Changelog
*********


Version 0.1.2
+++++++++++++

Requirements
------------

* Require Python 3.12 or newer and QuTiP 5.4.0 or newer.

Features
--------

* Add a JAX specialization for QuTiP's einsum operations. (#101)
* Support QuTiP's updated integrator interface. (#102, #105)
* Add the ``isherm`` argument to the JAX matrix square root. (#99)

Bug fixes
---------

* Fix restoration of Diffrax integrator state. (#134)
* Fix multiplication of JIT-compiled coefficients. (#128)
* Update JAX coefficient argument handling for QuTiP. (#131)
* Preserve additional Qobj attributes in JAX tree representations. (#104)
