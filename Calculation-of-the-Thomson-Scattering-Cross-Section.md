The spectral flux Φ<sub>(e,λ)</sub> (W nm<sup>-1</sup>) that should be collected by a detector, due to scattering from a plasma is calculated using a model for the scattered power:

![](https://chart.googleapis.com/chart?cht=tx&chl=%5CPhi_%7Be%2C%5Clambda%7D(%5Clambda_out)%3D%5Cfrac%7B%5Cbar%7BE%7D_en_er_e%5E2cV_s%5COmega_C%7D%7B%5Clambda_%7Bout%7D%5E2%7D(%5Cfrac%7B2%5Clambda_%7Bin%7D%7D%20%7B%5Clambda_%7Bout%7D%7D%20-%201)S(%5Cvec%7Bk%7D%2C%5Comega))

Where E<sub>e</sub> is the average flux density of the probe beam (power per unit area), λ<sub>in</sub> is the probe wavelength, λ<sub>out</sub> is the scattered wavelength, Ω<sub>C</sub> is the solid angle collected by the diagnostic, V<sub>S</sub>  is the scattering volume and r<sub>e</sub>  is the classical electron radius. S(k,ω) is the dynamic structure factor, describing the spectral density of thermally excited electron density fluctuations of wavevector k and frequency ω.

![](https://chart.googleapis.com/chart?cht=tx&chl=S(%5Cvec%7Bk%7D%2C%5Comega)%3D%5Cfrac%7B2%5Cpi%7D%7B%7C%5Cvec%7Bk%7D%7C%7D%7C1-%5Cfrac%7B%5Cchi_e%7D%7B%5Cepsilon%7D%7C%5E2f_%7Beo%7D%2B%5Cfrac%7B2%5Cpi%7D%7B%7C%5Cvec%7Bk%7D%7C%7D%5Csum_i%20%5Cfrac%7BZ_j%5E2n_j%7D%7Bn_e%7D%7C%5Cfrac%7B%5Cchi_e%7D%7B%5Cepsilon%7D%7C%5E2%20f_%7Bio%7D)

![](https://chart.googleapis.com/chart?cht=tx&chl=%5Cvec%7Bk%7D%20%3D%20%5Cvec%7Bk%7D_%7Bout%7D-%5Cvec%7Bk%7D_%7Bin%7D)
	
![](https://chart.googleapis.com/chart?cht=tx&chl=%7C%5Cvec%7Bk%7D_%7Bin%7D%7C%20%3D%5Cfrac%20%7B%5Csqrt%7B%5Comega_%7Bin%7D%5E2-%5Comega_%7Bpe%7D%5E2%7D%7D%7Bc%7D%3B%7C%5Cvec%7Bk%7D_%7Bout%7D%7C%20%3D%5Cfrac%20%7B%5Csqrt%7B%5Comega_%7Bout%7D%5E2-%5Comega_%7Bpe%7D%5E2%7D%7D%7Bc%7D)

![]( https://chart.googleapis.com/chart?cht=tx&chl=%5Comega%20%3D%20%5Comega_%7Bout%7D-%5Comega_%7Bin%7D)

![](%5Comega_%7Bin%7D%3D%5Cfrac%7B2%5Cpi%20c%7D%7B%5Clambda_%7Bin%7D%7D%3B%20%5Comega_%7Bout%7D%3D%5Cfrac%7B2%5Cpi%20c%7D%7B%5Clambda_%7Bout%7D%7D)
In these and the following equations, subscript e is used to label the parameters of the electron population, j the two ion populations and subscript s is used to indicate that the equation may be used for either type of population. Parameters n<sub>j</sub> and Z<sub>j</sub> are the density and charge state of each ion species making up the plasmas, and f<sub>e0</sub>, f<sub>j0</sub> are the velocity distributions of each plasma species. For arbitrary distribution functions the electric susceptibilities χ<sub>s</sub> and the total permittivity ϵ are calculated:

![](https://chart.googleapis.com/chart?cht=tx&chl=%5Cchi_s(%5Comega%2C%5Cvec%7Bk%7D)%20%3D%20%5Cfrac%7B%5Comega_%7Bps%7D%7D%7B%7C%5Cvec%7Bk%7D%7C%5E2%7D%5Cint%5E%5Cinfty_%7B-%5Cinfty%7D%5Cfrac%7B1%7D%7B%5Comega%2F%7C%5Cvec%7Bk%7D%7C-v%7D%5Cfrac%7Bdf_%7Bso%7D(v)%7D%7Bdv%7Ddv)

![](https://chart.googleapis.com/chart?cht=tx&chl=%5Cepsilon%3D1%2B%5Csum_s%20%5Cchi_s)

Where ω<sub>ps</sub> is the species-specific plasma frequency.

![]( https://chart.googleapis.com/chart?cht=tx&chl=%5Comega_%7Bps%7D%3D%5Csqrt%7B%5Cfrac%7Bn_se%5E2Z_s%7D%7B%5Cepsilon_0m_s%7D%7D)

Making the simplifying assumption that the distribution functions are Maxwellian.

![]( https://chart.googleapis.com/chart?cht=tx&chl=f_%7Bs0%7D%3D%5Csqrt%7B%5Cfrac%7B1%7D%7B%5Cpi%20%5Cvec%7Bv%7D_%7BTs%7D%5E2%7D%7Dexp(-%5Cfrac%7B%7C%5Cvec%7Bv%7D_%7B%5Cphi%20s%7D%7C%5E2%7D%7Bv_%7BTs%7D%5E2%7D))

![](https://chart.googleapis.com/chart?cht=tx&chl=%7Bv%7D_%7BTs%7D%3D%5Csqrt%7B%5Cfrac%7B2k_BT_s%7D%7Bm_s%7D%7D%3B%5Cvec%7Bv%7D_%7B%5Cphi%20s%7D%20%3D%20%5Cfrac%7B%5Comega-%5Cvec%7Bk%7D%5Ccdot%5Cvec%7Bv%7D_s%7D%7B%7C%5Cvec%7Bk%7D%7C%7D)

Here v<sub>Ts</sub> is the thermal velocity and v<sub>ϕs</sub> is the species-specific Doppler-corrected phase velocity, which accounts for the bulk flow velocity v<sub>s</sub> of the species with respect to the reference frame in which the scattering is measured. The mean drift velocity of the electron population v<sub>e</sub> is calculated based on the weighted mean v<sub>j</sub> and the plasma current density J:

	v ⃗_e=1/n_e  ∑_j▒〖n_j Z ̅_j 〗 v_j-J/(en_e )	(11)

For Maxwellian distributions the susceptibilities can be reduced to the following expression:
	χ_s=-α_s^2 Z^' (v ⃗_ϕs/v_Ts )	(12)

Where Z^' is the derivative of the plasma dispersion function, α_S is the species-specific, dimensionless scattering parameter and λ_De is the species-specific Debye length.
	Z^' (ζ)=1/(2√π) ∫_(-∞)^∞▒〖e^(-t^2 )/(t-ζ)^2  dt〗	(13)

	α_s=1/(|k ⃗ | λ_Ds );λ_Ds=√((ϵ_o k_B T_s)/(n_s Z ̅_s^2 e^2 ))	(14)

