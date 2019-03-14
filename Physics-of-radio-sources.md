## Jet orientation

Let's assume that jet and counter-jet have same luminosity ($L$) and that are simultenaously ejected from the core in opposite directions given by $\cos\theta_0$. Because of doppler boosting, the flux of the approaching jet ($S_a$, _jet_) is higher than the flux of the receding get ($S_r$, _counter-jet_) for the factor:

$$
\frac{S_a}{S_r} = \big(\frac{1+\beta\cos\theta_0}{1-\beta\cos\theta_0}\big)^{3+\alpha}
$$

This relation holds for **isolated components moving away from the radio core**, such as _superluminal jets_, or _overall structure of the radio lobes_. For a typical **continuous jet/core/counter-jet structure** it is more appropirate to consider the _surface brightness_ of the plasma. 

Given $l$ the lenght of each jet, the observed lenghts of the jet and of the counter-jets are $l_a\propto lD_a$ and $l_r\propto lD_r$. The thickness of the jet remains unvaried: $s=s_a=s_r$. Consequently, the surface brightness of the jet and counter-jet is:

$$
B_{a,r}(\nu_0) = \frac{S(\nu_0)}{lD_{a,r}}s = \frac{P(\nu_0)}{4\pi d^2 l s} D_{a,r}^{2+\alpha}
$$

consequently, the **between the surface brightness of the jet and of the counter jet** is given by:

$$
\frac{B_a}{B_r} = R_B = \big(\frac{D_a}{D_r})^{2+\alpha} = \big(\frac{1+\beta\cos\theta_0}{1-\beta\cos\theta_0}\big)^{2+\alpha}
$$

**R_B increases** for **big $\gamma$** and **small $\theta_0$**.  

## Synchrotron radiation

We assume that the evolution of a radio AGN can be well described by a _Continuous Injection model_ (CI model), where the radio lobes are continuously replenished by a constant flow of relativistic particles with a _power law energy distribution, with exponent $\delta$_.

- energy spectrum of injected particles: $N(\epsilon)\propto\epsilon^-\delta$
- total radiation spectrum of source: power law with spectral index \alpha_{\rm inj}=\frac{\delta -1}{2}

This method assumes that the radiative energy losses are dominant with respect to adiabatic losses, so that the synchrotron energy losses are statistically the same for all electrons. Under these assumptions, the **total SED of a radio AGN** has a standard shape with **injection index**: 

$$
\alpha_{\rm inj}=\frac{\delta -1}{2}
$$ 

below a critical frequency $\nu_{\rm break}$ and $\alpha_{\rm high}=\alpha_{\rm inj}+0.5$ for $\nu \gtrsim  \nu_{\rm break}$. Analogously, the **total SED of a radio AGN**, under the assumptions of the CI model, **results in the combination of two power laws**. The _low-energy power law spectral index is $\delta$_, while _above_ $\epsilon_{\rm break}$ _the high energy power-law index is $\delta+1$_.  The spectrum of synchrotron electrons ($N(\epsilon)d\epsilon$ varies because with time the number of electrons with energy ($\epsilon\pm d\epsilon$) decreases since some electrons lose energy, and this loss is not fully replenished by the electrons at higher energies.

$$
\delta = 2\alpha_{\rm inj} + 1
$$


If there is no expansion and the magnetic field is constant, the frequency $\nu_{\rm break}$ (in GHz) depends on the elapsed time since the triggering of the source $\tau_{\rm syn} = \tau_{\rm start}$ (in Myrs) as:

\begin{equation}
	\tau_{\rm start}	 = 1610 \frac{B^{0.5}}{B^2+B^2_{\rm CMB}}\frac{1}{[\nu_{\rm break}(1+z)]^{1/2}]}
\end{equation}

Fitting the spectral data to the numerically computed CI spectrum, one can measure the break frequency $\nu_{\rm br}$. This is related to the magnetic field and the the age of the radio AGN as follows:
		
\begin{equation}
	\epsilon_{\rm break}	 = \frac{1}{c_1B^2_\perp(t-t_0)}
\end{equation} 

A more detailed model of the evolution of the radio AGN assumes that at the time $t_{\rm CI}$ the power supply from the nucleus is switched-off. After that, a new phase of duration $t_{\rm OFF}$ begins (i.e. the _dying phase_ of the AGN), so that $\tau_{\rm start}=t_{\rm CI} + t_{\rm OFF}$. A new break frequency $\nu_{\rm break, high}$ appears beyond which the radiation spectrum drops exponentially. **If there is no turn off, then the model of CI-Off coincides with the model CI, and $\nu_{\rm break} == \nu_{\rm high,break}$ then there is only one break frequency**

\begin{equation}
	\nu_{\rm break, high} = \nu_{\rm break}\bigg(\frac{t_s}{t_{\rm OFF}}\bigg)^2
\end{equation}

The synchrotron model continuous injection plus off time is described by four parameters:
	
	- $\alpha_{\rm inj}$: injection spectral index
	- $\nu_{\rm break}$: lowest break frequency
	- $t_{\rm OFF}/\tau_{\rm start}$: the dying to total source age ratio
	- ${\rm norm}$: the flux normalisation

Differently that what occurs in processes of _bremsstrahlung_ and _adiabatic losses_, the **spectrum of synchtrotron radiaton does change its shape with time**. At each time $t$, there exists an energy $\epsilon_{\rm break}$ such that below this energy the spectrum keeps its original shape, while above this energy there is a rapid cutoff. 


