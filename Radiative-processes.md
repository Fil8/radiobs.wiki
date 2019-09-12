## Black Body

For a **black body**, Planck's law gives:

$$
I_{\nu}=\frac{2h\nu^{3}}{c^{2}} \frac{1}{e^{\frac{h\nu}{k_BT}}-1}
$$

where $I_{\nu}$ (the Intensity or Brightness) is the amount of energy emitted per unit surface area per unit time per unit solid angle and in the frequency range between $\nu$  and $\nu +d\nu$; $T$ is the temperature of the black body; $h$ is Planck's constant; $\nu$  is frequency; $c$ is the speed of light; and $k_B$ is Boltzmann's constant.

The brightness temperature of a source with known spectral radiance can be expressed as:

$$
T_{b}=\frac{h\nu}{k_B}\ln^{-1}\big(1+\frac{2h\nu^3}{I_{\nu}c^{2}}\big) 
$$

When $h\nu \ll kT$ we can use the Rayleigh–Jeans law:

$$
T_{b}=\frac{I_{\nu}c^2}{2k\nu^2}
$$

***
If a source has angular size $\theta = 4.3'$ and a flux at $100$ MHz of $1.6\times10^{-19}$ erg cm$^{-2}$ s$^{-1}$ Hz$^{-1}$ then the brightness temperature is computed as follows: 

* the brightness is $I_\nu=F_\nu/\Delta\Omega$, where $\Delta\Omega=1.133\cdot BMAJ\cdot BMIN = 6.25\times 10^{-4}$ radians.
* $I_\nu = 1.3\times 10^{-13}$ erg cm$^{-2}$ s$^{-1}$ Hz$^{-1}$ ster$^{-1}$
* $T = \frac{F_\nu}{\Delta\Omega}\frac{c^2}{2k\nu^2}=  \frac{I_{\nu}c^2}{2k\nu^2} = 4.2\times10^7$ K, since the Rayleigh-Jeans limit holds.

***
**Important constants**
* $c = 2.99792458\times 10^8$ m s$^{-1} = 2.99792458\times 10^{10}$ cm s$^{-1}$ 
* $h = 6.62607015\times 10^{−34}$ J s $= 6.62607015\times 10^{−27} $ erg s
* $k_B = 1.380649\times 10^{−23}$ J K$^{-1} = 1.380649\times 10^{−16}$ erg K$^{-1}$

**Fundamental conversions**
* $1$ Jy $= 10^{-26}$ W m$^{-2}$ Hz$^{-1} = 10^{-23}$ erg s$^{-1}$ cm$^{-2}$ Hz$^{-1}$		
