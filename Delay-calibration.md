## Definition

The visibility function can be expressed as a function of frequency, since interferometric observations are taken over a finite bandwidth:

$$
V_{ij}(t) = \int_0^\inf\int_{-\inf}^{\inf}\int_{-\inf}^{\inf}A_\nu(l,m)I_\nu(l,m)e^{-2\pi i\Delta\tau_g}dldm\,e^{2\pi i\nu\Delta\tau_r}$G_{ij}(\nu)$d\nu
$$

where

- $(i,j)$ denotes an antenna pair
- $\nu$ is the frequency
- $V_{ij}(t)$ is the visibility function integrated over 
- $G_{ij}(t)$ is the complex gain as a function of frequency.
- $\Delta\tau_g$ is the differential geometric delay for the $ij$ baseline
- $\Delta\tau_r$ is the residual instrumental delay for the $ij$ baseline (the error in inserted delay for the delay tracking centre).

If $\Delta\nu$ is used to denote the full bandwidth of the observations, then the phase difference $\Delta\phi$ between the ends of the bad, that results from a net residual delay $\Delta\tau_g\Delta\tau_r$, is given by:

$$
\Delta\phi = 2\pi\Delta\nu(\Delta\tau_g-\Delta\tau_r)
$$

**A significant loss of coherence across the band will occur if $\Delta\phi>1rad$. Thus, the delay between signals must be less than about $160/\Delta\nu$ nanoseconds, assuming $\Delta\nu$ is expressed in MHz.**

There are two different origins for a delay error:

- geometric. Only the delays fro the delay-tracking centre can be offset through insertion of delay in the system.
- errors in the inserted delays. Either due to mis-calculation or mis-calibration of the required delay.

Although the geometric delay can be precisely calculated, assuming knowledge of the antenna positions, a small residual delay error will in general remain, due to differences in signal propagation times through the different electronic paths. These will vary between frequencies and polarizations within a single antenna, as well as between antennas. **Delay calibration normally refers to the measurement of these small, but important, residual delays.**


## Calibration procedure

The usual procedure is to observe a strong, isolated source of emission (as the bandpass calibrator) and vary the delays in small steps until a maximum in the coherence is found. 

Another method, in principle much more sensitive, is to utilize the _phase slope in frequency caused by a delay error (_$\Delta\phi(\nu)$_)._  Deviations from the model that are noticeable as a **time-constant linear phase slope as function of frequency in the correlated data for a single baseline**. This phase slope, known as a delay, is a property of the intermediate frequency (IF) baseband and the same for all subbands (spectral windows) in a baseband. The delays are varied until the _phase slope across the passband is zero_. The delay calibration is determined on a short time interval on a strong source in order to achieve high signal to noise for the solution without including the time dependent variations.

A last method consists in the equalization of the delay between two orthogonal polarization channels. Unless corrected, these delays produce decorrelation of the cross-hand response, which normally provides the information on source polarization. Observing a highly polarized source is possible to adjust the delays until maximum signal is obtained on a cross-channel visibility function.



## Data Quality Assessment
### Antenna based DQA
- Plots: 
  - **bla bla**
    

- DQA Stats: 
  - **bla bla**
    
### Visibility based DQA
- Plots: Imaginary vs Real part of corrected visibilities of bandpass calibrator
  - **bla bla**

- DQA Stats: 
  - **bla bla**

- Plots: Amplitude of corrected visibilities vs distance in uv-wavelengths. 
  - **bla bla**

- DQA Stats: 
  - **bla bla**



