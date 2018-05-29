This **glossary** lists commonly used terms and their definitions.

# Glossary
#### Proper Alignment

An alignment is called *proper* iff it starts and ends at a read boundary. In other words, given alignment begin `b_A`, end `e_A` and length `l_A` on read A and `b_B`, `e_B` and `l_B`, respectively, an alignment is called *proper* iff
![(b_A = 0 or b_B = 0) and (e_A = l_A or e_B = l_B)](https://latex.codecogs.com/png.download?%28b_A%20%3D%200%20%5Cvee%20b_B%20%3D%200%29%20%5Cwedge%20%28e_A%20%3D%20l_A%20%5Cvee%20e_B%20%3D%20l_B%29)

#### Read(s)

The *reads* are a set of (short) DNA sequences given as an input to this algorithm. The anticipated use case is to provide a set of 3rd generation long reads of the genome under examination. Nevertheless, other means of acquisition are equally possible. The DNA sequences may have a high error rate up to 15 % per base pair.

#### Reference

The *reference* an assembly of DNA sequences given as an input to this algorithm. The anticipated use case is to provide an assembly based on 2nd generation short reads. Nevertheless, other means of acquisition are equally possible. The DNA sequence should have a relatively good quality, ie. an error rate below 5 % per base pair[^1].


[^1]: reference need; is this value sensible?