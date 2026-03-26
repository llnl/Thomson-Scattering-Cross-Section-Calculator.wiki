The spectral flux Φ<sub>(e,λ)</sub> (W nm<sup>-1</sup>) that should be collected by a detector, due to scattering from a plasma is calculated using a model for the scattered power:

![](https://latex.codecogs.com/svg.image?{&\bg{black}\color{white}{%5CPhi_%7Be%2C%5Clambda%7D(%5Clambda_out)%3D%5Cfrac%7B%5Cbar%7BE%7D_en_er_e%5E2cV_s%5COmega_C%7D%7B%5Clambda_%7Bout%7D%5E2%7D\left(%5Cfrac%7B2%5Clambda_%7Bin%7D%7D%20%7B%5Clambda_%7Bout%7D%7D%20-%201\right)S(%5Cvec%7Bk%7D%2C%5Comega))}

Where E<sub>e</sub> is the average flux density of the probe beam (power per unit area), λ<sub>in</sub> is the probe wavelength, λ<sub>out</sub> is the scattered wavelength, Ω<sub>C</sub> is the solid angle collected by the diagnostic, V<sub>S</sub>  is the scattering volume and r<sub>e</sub>  is the classical electron radius. S(k,ω) is the dynamic structure factor, describing the spectral density of thermally excited electron density fluctuations of wavevector k and frequency ω.

![](https://latex.codecogs.com/svg.image?{\bg{black}\color{white}S(%5Cvec%7Bk%7D%2C%5Comega)%3D%5Cfrac%7B2%5Cpi%7D%7B%7C%5Cvec%7Bk%7D%7C%7D%5Cleft%7C1-%5Cfrac%7B%5Cchi_e%7D%7B%5Cepsilon%7D%5Cright%7C%5E2f_%7Beo%7D%2B%5Cfrac%7B2%5Cpi%7D%7B%7C%5Cvec%7Bk%7D%7C%7D%5Csum_i%20%5Cfrac%7BZ_j%5E2n_j%7D%7Bn_e%7D%5Cleft%7C%5Cfrac%7B%5Cchi_e%7D%7B%5Cepsilon%7D%5Cright%7C%5E2%20f_%7Bio%7D)}

![](https://latex.codecogs.com/svg.image?{\bg{black}\color{white}%5Cvec%7Bk%7D%20%3D%20%5Cvec%7Bk%7D_%7Bout%7D-%5Cvec%7Bk%7D_%7Bin%7D)}
	
![](https://latex.codecogs.com/svg.image?{\bg{black}\color{white}%7C%5Cvec%7Bk%7D_%7Bin%7D%7C%20%3D%5Cfrac%20%7B%5Csqrt%7B%5Comega_%7Bin%7D%5E2-%5Comega_%7Bpe%7D%5E2%7D%7D%7Bc%7D%3B%7C%5Cvec%7Bk%7D_%7Bout%7D%7C%20%3D%5Cfrac%20%7B%5Csqrt%7B%5Comega_%7Bout%7D%5E2-%5Comega_%7Bpe%7D%5E2%7D%7D%7Bc%7D)}

![]( https://latex.codecogs.com/svg.image?{\bg{black}\color{white}%5Comega%20%3D%20%5Comega_%7Bout%7D-%5Comega_%7Bin%7D)}

In these and the following equations, subscript e is used to label the parameters of the electron population, j the two ion populations and subscript s is used to indicate that the equation may be used for either type of population. Parameters n<sub>j</sub> and Z<sub>j</sub> are the density and charge state of each ion species making up the plasmas, and f<sub>e0</sub>, f<sub>j0</sub> are the velocity distributions of each plasma species. For arbitrary distribution functions the electric susceptibilities χ<sub>s</sub> and the total permittivity ϵ are calculated:

![](https://latex.codecogs.com/svg.image?{\bg{black}\color{white}%5Cchi_s(%5Comega%2C%5Cvec%7Bk%7D)%20%3D%20%5Cfrac%7B%5Comega_%7Bps%7D%7D%7B%7C%5Cvec%7Bk%7D%7C%5E2%7D%5Cint%5E%5Cinfty_%7B-%5Cinfty%7D%5Cfrac%7B1%7D%7B%5Comega%2F%7C%5Cvec%7Bk%7D%7C-v%7D%5Cfrac%7Bdf_%7Bso%7D(v)%7D%7Bdv%7Ddv)}

![](https://latex.codecogs.com/svg.image?{\bg{black}\color{white}%5Cepsilon%3D1%2B%5Csum_s%20%5Cchi_s)}

Where ω<sub>ps</sub> is the species-specific plasma frequency.

![]( https://latex.codecogs.com/svg.image?{\bg{black}\color{white}%5Comega_%7Bps%7D%3D%5Csqrt%7B%5Cfrac%7Bn_se%5E2Z_s%7D%7B%5Cepsilon_0m_s%7D%7D)}

Making the simplifying assumption that the distribution functions are Maxwellian.

![]( https://latex.codecogs.com/svg.image?{\bg{black}\color{white}f_%7Bs0%7D%3D%5Csqrt%7B%5Cfrac%7B1%7D%7B%5Cpi%20%5Cvec%7Bv%7D_%7BTs%7D%5E2%7D%7Dexp\left(-%5Cfrac%7B%7C%5Cvec%7Bv%7D_%7B%5Cphi%20s%7D%7C%5E2%7D%7Bv_%7BTs%7D%5E2%7D\right))}

![](https://latex.codecogs.com/svg.image?{\bg{black}\color{white}%7Bv%7D_%7BTs%7D%3D%5Csqrt%7B%5Cfrac%7B2k_BT_s%7D%7Bm_s%7D%7D%3B%5Cvec%7Bv%7D_%7B%5Cphi%20s%7D%20%3D%20%5Cfrac%7B%5Comega-%5Cvec%7Bk%7D%5Ccdot%5Cvec%7Bv%7D_s%7D%7B%7C%5Cvec%7Bk%7D%7C%7D)}

Here v<sub>Ts</sub> is the thermal velocity and v<sub>ϕs</sub> is the species-specific Doppler-corrected phase velocity, which accounts for the bulk flow velocity v<sub>s</sub> of the species with respect to the reference frame in which the scattering is measured. The mean drift velocity of the electron population v<sub>e</sub> is calculated based on the weighted mean v<sub>j</sub> and the plasma current density J:

![](https://latex.codecogs.com/svg.image?{\bg{black}\color{white}%5Cvec%7Bv%7D_e%20%3D%20%5Cfrac%7B1%7D%7Bn_e%7D%5Csum_jn_jZ_jv_j-%5Cfrac%7BJ%7D%7Ben_e%7D)}

For Maxwellian distributions the susceptibilities can be reduced to the following expression:

![](https://latex.codecogs.com/svg.image?{\bg{black}\color{white}%5Cchi_s%3D-%5Calpha_s%5E2Z%5E%5Cprime%5Cleft(%5Cfrac%7B%7B%5Cvec%7Bv%7D%7D_%7B%5Cphi%20s%7D%7D%7Bv_%7BTs%7D%7D%5Cright))}

Where Z' is the derivative of the plasma dispersion function, α<sub>S</sub> is the species-specific, dimensionless scattering parameter and λ<sub>Ds</sub> is the species-specific Debye length.

![](https://latex.codecogs.com/svg.image?{\bg{black}\color{white}Z%5E%5Cprime%5Cleft(%5Czeta%5Cright)%3D%5Cfrac%7B1%7D%7B2%5Csqrt%5Cpi%7D%5Cint_%7B-%5Cinfty%7D%5E%7B%5Cinfty%7D%7B%5Cfrac%7Be%5E%7B-t%5E2%7D%7D%7B%5Cleft(t-%5Czeta%5Cright)%5E2%7Ddt%7D)}

![](https://latex.codecogs.com/svg.image?{\bg{black}\color{white}%5Calpha_s%3D%5Cfrac%7B1%7D%7B%5Cleft%7C%5Cvec%7Bk%7D%5Cright%7C%5Clambda_%7BDs%7D%7D%3B%5Clambda_%7BDs%7D%3D%5Csqrt%7B%5Cfrac%7B%5Cepsilon_ok_BT_s%7D%7Bn_s%7B%5Cbar%7BZ%7D%7D_s%5E2e%5E2%7D%7D)}

The plasma dispersion function can be calculated using the Faddeeva function:

![](https://latex.codecogs.com/svg.image?{\bg{black}\color{white}w(%5Czeta)%20%3De%5E%7B-%5Czeta%5E2%7D%5Cleft(1%2B%5Cfrac%7B2i%7D%7B%5Csqrt%7B%5Cpi%7D%7D%5Cint%5E%5Czeta_0exp(t%5E2)dt%5Cright)%3B%20%5Cquad%20Z(%5Czeta)%20%3D%20i%5Csqrt%7B%5Cpi%7Dw(%5Czeta)%3B%20%5Cquad%20Z'%3D-2(%5Czeta%20Z(%5Czeta)%2B1))}

References:
J. Sheffield, D. Froula, S.H. Glenzer, N.C. Luhmann, and Jr., Plasma Scattering of Electromagnetic Radiation: Theory and Measurement Techniques, 2nd ed. (Academic Press, 2010).
