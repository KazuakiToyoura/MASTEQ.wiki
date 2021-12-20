# Welcome to MASTEQ!
<b>MASTEQ</b> is a numerical estimator of atomic diffusivity in crystals using a master equation approach. The diffusion tensor is calculated under the independent particle approximation only by specifying the initial and final sites, jump vector, and jump frequency of every atomic jump in unitcell. See the following references for the detailed theoretical background. Note that interaction between diffusion carriers cannot be treated in the current version.

This code was written by Kazuaki Toyoura. Mr. Takeo Fujii has great contribution to the code development with fruitful discussions.

## References
[1] K. Toyoura, T. Fujii, N. Hatada, D. Han, T. Uda, Carrier–Carrier Interaction in Proton-Conducting Perovskites: Carrier Blocking vs Trap-Site Filling, The Journal of Physical Chemistry C 123, 26823-26830 (2019).

[2] K. Toyoura, T. Fujii, K. Kanamori, I. Takeuchi, Sampling strategy in efficient potential energy surface mapping for predicting atomic diffusivity in crystals by machine learning, Phys. Rev. B 101, 184117/1-11 (2020).

[3] T. Fujii, K. Toyoura, T. Uda, S. Kasamatsu, Theoretical study on proton diffusivity in Y-doped BaZrO3 with realistic dopant configurations, Phys. Chem. Chem. Phys. 23, 5908-5918 (2021).

# Demo
Proton diffusivity in cubic-perovskite-structured BaZrO<sub>3</sub>.

![H-BZO](https://user-images.githubusercontent.com/93914342/146717021-419ab676-3871-48a1-8b86-b87be6da5965.png)

# Documentation
## Programming language
Python 3.x (installed through anaconda)

Imported modules in this code: numpy, scipy, argparse, copy, datetime, os

## Installation
Just download all files in your preferred directory.

## Input file
Only an input file, <b>jmpdata.csv</b>, is required, which includes initial and final site IDs, jump vectors, and jump frequencies for every atomic jump in unitcell. Note that all atomic jumps with initial sites in the unitcell have to be specified including the atomic jumps across the periodic boundary, and that both jumps in the opposite directions have to be specified separately. New line for different atomic jumps. “#” denotes a comment line. Put the following items for every atomic jump separated by comma. (Site IDs have to be sequential numbers starting from 1.)

- Initial site ID [integer]: ID of the initial site for an atomic jump
- Final site ID [integer]: ID of the final site for an atomic jump
- x component of the jump vector [float]: The x component of jump vector in Å for an atomic jump
- y component of the jump vector [float]: The y component of jump vector in Å for an atomic jump
- z component of the jump vector [float]: The z component of jump vector in Å for an atomic jump
- Jump frequency [float]: Jump frequency in Hz for an atomic jump

(jmpdata.csv example)
```
#InitialSiteID,FinalSiteID,jmpVec_x[Ang.],jmpVec_y[Ang.],jmpVec_z[Ang.],frequency[Hz]
1,7,-1.2067005467,1.2067005467,0.0000000000,5.4961104742e+11
1,9,0.0000000000,-0.9114043880,-0.9114043880,1.3907136217e+12
```

## Usage
Type the following command at the directory with jmpdata.csv. The estimated diffusion tensor is printed on the standard output. Please redirect it to a file, e.g., stdout.
```
python [MASTEQ_DIR]/masteq.py --jmp jmpdata.csv --nonzero 1,2,3 --factor 1.0e-3 > stdout
```

## Options
- --h: Help information. List of options in this code.

- --jmp: File name of atomic jump data in a given system. If it is the default name (jmpdata.csv), the argument is not necessary.

- --nonzero: Non-zero elements in diffusion tensor. Specified non-zero elements are estimated in this program. Specify element indexes separated by comma. Default is 1,2,3,4,5,6. Note that the independent elements are six in diffusion tensor, where
<i>D</i><sub><i>xx</i></sub> = <i>D</i><sub>1</sub>, <i>D</i><sub><i>yy</i></sub> = <i>D</i><sub>2</sub>, <i>D</i><sub><i>zz</i></sub> = <i>D</i><sub>3</sub>, <i>D</i><sub><i>yz</i></sub> = <i>D</i><sub><i>zy</i></sub> = <i>D</i><sub>4</sub>, <i>D</i><sub><i>zx</i></sub> = <i>D</i><sub><i>xz</i></sub> = <i>D</i>.<sub>5</sub>, <i>D</i><sub><i>xy</i></sub> = <i>D</i><sub><i>yz</i></sub> = <i>D</i><sub>6</sub>
For example, “--nonzero 1,2,3” means estimating only the diagonal elements.

- --factor: Scaling factor <i>f</i> for wave vector <b>Q</b>. This factor have to be enough small to correspond to large scale for atomic diffusion. The length of the shortest jump vector lmin is used for the standardized scale of reciprocal space, given by 2π/<i>l<sub>min</sub></i>. The magnitude of wave vector |<b>Q</b>| for estimating diffusion tensor is then (2π/<i>l<sub>min</sub></i>)×<i>f</i>. Default value is 1.0e-3.

## Note
This program assumes a single diffusion network without any other competing network in a given system. For example, if several parallel two-dimensional (2D) networks coexist in a given system, the estimated diffusivity reflects only the diffusivity of the fastest one. In such a case, the jump matrix has several eigenvalues close to zero, and this program prints a warning on the standard output. This warning is often output for anisotropic diffusivity at low temperatures, because a single network at high temperatures can substantially be separated into several networks at low temperatures. Generally, the differences in jump frequency between atomic jumps become larger rapidly with decreasing temperatures, which creates negligible paths for atomic jumps at low temperatures, leading to the separated networks.

The accuracy of estimated diffusivity corresponds to the accuracy of the minimum-magnitude eigenvalue in the jump matrix. The smaller scaling factor <i>f</i> for wave vector |<b>Q</b>| is better in terms of larger scale for atomic diffusion, but worse in terms of the accuracy of eigenvalues in the jump matrix. Please carefully check the temperature dependence of estimated diffusivity, which should be a smooth curve (approximately a straight line) in the Arrhenius plot. In the future, this program has a function for checking the diffusion network (site connectivity) in a given system.

## Example
In example directory, the proton diffusivity in the perfect crystal of BaZrO<sub>3</sub> [3] is estimated in the range of 200-1000 K. In the perfect crystal, a proton migrates two types of proton jumps, i.e., rotation around single oxide ions and hopping between adjacent oxide ions. The calculated migration energies of proton rotation and hopping are 0.17 and 0.25 eV, respectively. The input files (jmpdata.csv) at all temperatures can be generated all at once by mkjmpdata.py in the next section. 

## Useful tools
### mkjmpdata.py
This program makes multiple jmpdata.csv all at once in a specified temperature range, using the migration energy &Delta;<i>E</i><sub>mig</sub> and vibrational prefactor &nu;<sub>0</sub> for atomic jump. The jump frequency &nu; is estimated from &nu; = &nu;<sub>0</sub>exp(–&Delta;<i>E</i><sub>mig</sub>/<i>k</i><sub>B</sub><i>T</i>), where <i>k</i><sub>B</sub> and <i>T</i> are the Boltzmann constant and temperature. The input file (default name: emig.csv) have to be prepared in the csv format. The file format is almost same as jmpdata.csv, where &nu; [Hz], is replaced by &Delta;<i>E</i><sub>mig</sub> [eV] and &nu;<sub>0</sub> [Hz] separated by comma. The file example is as follows:

(emig.csv example)
```
#InitialSiteID,FinalSiteID,jmpVec_x[Ang.],jmpVec_y[Ang.],jmpVec_z[Ang.],DEmig[eV],v0[Hz]
1,7,-1.2067005467,1.2067005467,0.0000000000,0.25,1.0e+13
1,9,0.0000000000,-0.9114043880,-0.9114043880,0.17,1.0e+13
```

The temperature range [K] is specified by three parameters, i.e., lb_T (lower bound of temperature), ub_T (upper bound of temperature), and int_T (interval of temperature), which are specified as arguments.

- --h:		Help information. List of options in this code.
- --emig:	File name of migration energy [eV] and vibrational prefactor [Hz] for every atomic jump. If it is the default name (emig.csv), this argument is not necessary.
- --lb_T:		Lower bound of the temperature range [K]. Default value is 300.
- --ub_T:		Upper bound of the temperature range [K]. Default value is 1000.
- --int_T:		Interval of the temperature step [K]. Default value is 100.

When typing the following command, jmpdata_300K.csv, jmpdata_400K.csv, and jmpdata_500K.csv are generated.
```
python [MASTEQ_DIR]/mkjmpdata.py --emig emig.csv --lb_T 300 --ub_T 500 --int_T 100
```

## Theoretical background
### Master equation
Under the independent-particle approximation, the master equation corresponding to the balance of the existence probability pi of a single particle at site i is given by

∂_p_<sub>_i_</sub>(_t_))/∂_t_ = &Sigma;<sub>_j_</sub>[&Gamma;<sub>_ji_</sub>_p_<sub>_j_</sub>(_t_) - &Gamma;<sub>_ij_</sub>_p_<sub>_i_</sub>(_t_)],

where _t_ is the time, and &Gamma;<sub>_ij_</sub> is the jump frequency from site _i_ to site _j_. In the case of no path for atomic jump between sites i and j, &Gamma;<sub>_ij_</sub> is zero. The first and second terms on the right side correspond to the inflow and outflow of the existence probability, respectively. The jump frequency matrix <b>&Gamma;</b> is defined as the negative of the Laplacian matrix for a weighted directed graph, in which the off-diagonal elements are &Gamma;<sub>_ij_</sub> and the diagonal elements are -&Sigma;<sub>(_j≠i_)</sub>&Gamma;<sub>_ij_</sub>. Using the matrix <b>&Gamma;</b>, the above master equation can be expressed as

∂<b>p</b>/∂<i>t</i>=<b>&Gamma;</b><sup>T</sup><b>p</b>,

where <b>p</b> is the vector of the existence probabilities of the single particle at all sites, <b>p</b> = [p1(t), ... , pN(t)]T (N: number of sites in the system). The solution of the master equation is expressed using a given initial condition p0 at t = 0,
p=exp⁡(Γ^T t)p_0.
In a crystal, the dimensions of the matrix  and the vector p can be reduced by the translational symmetry. The master equation is rewritten as
(∂p_i (r,t))/∂t=∑_((j,α)∈A_i)▒[Γ_ji^α p_j (r+s_ij^α,t)-Γ_ij^α p_i (r,t)] 
where i is the site index in the unitcell (i = 1, …, n), pi(r,t) is the existence probability of the single particle at site i as a function of position r and time t, and Ai is the set of all adjacent sites to site i. The set Ai includes adjacent sites in different unitcells from the focused unitcell beyond the periodic boundaries, if any. Therefore, when site i has several adjacent sites j in different unitcells, they are distinguished by the unitcell index . Γ_ij^α and s_ij^α are the jump frequency and jump vector from site i in the focused unitcell to site j in unitcell , respectively.
This master equation is generally solved in Fourier space. With the Fourier transform, pi(r,t) is transformed into P_i (Q,t)  (=∫exp(iQr)p_i (r,t)dr), where Q is the Fourier variable for position r, resulting in the following master equation in Fourier space,
	(∂P_i (Q,t))/∂t=∑_((j,α)∈A_i)▒[Γ_ji^α P_j (Q,t)exp(-iQs_ij^α)-Γ_ij^α P_i (Q,t)] .
Defining the jump matrix  as the n×n matrix with the elements ij,
	Λ_ij=∑_α▒〖Γ_ij^α exp(iQs_ij^α)〗-δ_ij ∑_(j^',α)▒Γ_(ij^')^α   (ij: Kronecker delta),
the master equation in Fourier space is simply expressed as
∂P/∂t=Λ^"T"  P,
where P is the vector of the existence probabilities of the single particle at all n sites in Fourier space. The solution of the master equation is also expressed as exp(Λ^"T"  t) P_0 (P0: existence probability vector in Fourier space at t = 0). When T is eigendecomposed into XYX-1 (Y: diagonal matrix with eigenvalues i, X: transformation matrix), the solution can finally be transformed as follows:
P=exp(XYX^(-1) t) P_0=Xexp(Yt)X^(-1) P_0=X(■(e^(λ_1 t)&&0@&⋱&@0&&e^(λ_n t) )) X^(-1) P_0.
To connect the above solution with the diffusion coefficient tensor D, the Fick’s second law, (∂p(r,t))/∂t=∇[D∇p(r,t)], is solved also in Fourier space, where p(r,t) is the existence probability distribution of a particle at position r and time t. Under the initial condition, p(r,0) = (r), the solution is given by
P(Q,t)=exp[(-∑_(m,n=x,y,z)▒D_mn  Q_m Q_n )t],
where Dmn and Qm are the elements of the D tensor and the Q vector, respectively. Considering the time and spatial scales of atomic diffusion (t→∞, |Q|→0), -∑_(m,n=x,y,z)▒D_mn  Q_m Q_n coincides with the minimum-magnitude eigenvalue of matrix T. Note that all eigenvalues are negative real numbers due to the mathematical property of matrix T relevant to the Laplacian matrix in graph theory.



## Author

* Kazuaki Toyoura, PhD.
  Department of Mater. Sci. & Eng., Kyoto Univ.

## Collaborator

* Takeo Fujii, Mr.
  Department of Mater. Sci. & Eng., Kyoto Univ.

## License

MASTEQ is under [BSD 3-Clause License](https://opensource.org/licenses/BSD-3-Clause)
