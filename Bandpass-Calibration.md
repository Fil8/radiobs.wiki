## Definition

Bandpass calibration compensates for the change of gain with frequency. To handle changes of antenna gain with frequency, we can consider the baseline-based complex gain to be a function of frequency $G_{ij}(\nu)$: 

$$
G_{ij}(\nu_k) = \frac{\widetilde{V_{ij}(\nu_k)}}{V_{ij}(\nu_k)}
$$

where $\widetilde{V_{ij}(\nu_k)}$ is the observed visibility and $V_{ij}(\nu_k)$ is the correct visibility.

## Calibration procedure

The relative frequency response of the set of frequency channels can be determined by observing a strong calibrator source for sufficient time to reach the required accuracy.

- Spectrum of the calibrator must be flat over the observed band.
- Calibrator does not need to be a point source.
    - PKS 1934-639: $S_{\mathrm 1.40GHz} = 14.909$ Jy 
- The bandpass function is not a strong function of time and is determined relatively infrequently.
    - In _MeerKAT_, we scan the bandpass calibration three times over the full observation.

The frequency-dependent, baseline dependent gain can be factored into products of antenna-based gains, so that the set of baseline-dependent bandpasses can be [[converted into antenna-based bandpass amplitude and phase calibrations|antenna-based-gains]].

## Data Quality Assessment
### Antenna based DQA
- Plots: 
    - Amplitude and phase of the gains of the bandpass calibrator vs channel
    
    <img src="https://github.com/Fil8/radiobs/wiki/images/cross_cal/bpcal_bandpass_amp.png" width="300" />
    <img src="https://github.com/Fil8/radiobs/wiki/images/cross_cal/bpcal_bandpass_phase.png" width="300" />
    
    - The images show an example of 3 bad-calibrated gains (light points) and 1 good calibration (dark red points).
    - Expected: smooth polynomial over frequency, as in A34.
    - DQA Stats: 
        - Median value over all antennas and r.m.s. of the distribution
        - Over each antenna: running median of the distribution and r.m.s. from median.
    
### Visibility based DQA
- Plots: Imaginary vs Real part of corrected visibilities of bandpass calibrator

    <img src="https://github.com/Fil8/radiobs/wiki/images/cross_cal/bpcal_bandpass_amp.png" width="300" />
    <img src="https://github.com/Fil8/radiobs/wiki/images/cross_cal/bpcal_bandpass_phase.png" width="300" />
    - Expected: circular distribution centred at $Re=S_\nu\,\mathrm{(bpcal)}$ & $Im = 0$
    - DQA Stats: 
        - Centroid,r.m.s. and asymmetry of the distribution.


- Plots: Amplitude of corrected visibilities vs distance in uv-wavelengths. 
    <img src="https://github.com/Fil8/radiobs/wiki/images/cross_cal/bpcal_bandpass_amp.png" width="300" />
    <img src="https://github.com/Fil8/radiobs/wiki/images/cross_cal/bpcal_bandpass_phase.png" width="300" />
     - Expected: smooth 2D polynomial with median $= S_\nu\,\mathrm{(bpcal)}$
     - DQA Stats: 
        - deviation from fit of expected 2D distribution.
