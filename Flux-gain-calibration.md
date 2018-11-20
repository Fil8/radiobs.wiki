## Definition

**Flux density calibration**: the correlator, where signals at specific frequencies from the antennas are combined into visibilities, only processes what it gets fed from the electronics system in terms of relative signal strength and relative phase. The correlator products need to be readjusted to represent the flux density as measured from the sky visibilities.  

**Gain calibration**: tracks time variable properties due to changing conditions of the instrument with time. The largest time variable contribution is from the environment and atmosphere: mostly the ionosphere at low frequencies, the troposphere at high frequencies, water content/opacity on cloudy days, elevation/opacity due to observing geometry. 

Gain calibration is normally considered antenna based (see [Antenna-Based-gains](https://github.com/Fil8/radiobs/wiki/Antenna-Based-Gains)) and _assumes that fluctuations in the antenna gain are due to slowly varying amplitudes and phases_. Slowly here means that the interval of the gain calibration scans are short enough that the variations can be interpolated by a relative smooth function which would represent the true variation at the antenna. Gain phase varies much, much faster than gain amplitude as most of the time dependent effects affect phase more than amplitude. Additionally, phase variations scale with baseline length with more rapid changes on longer projected baselines. The typical time for such changes to become large enough to require calibration is referred to as the coherence time, i.e., when the visibility phase has changed by a radian. This coherence time may be some tens of minutes at short baselines and low frequencies or, in some realistic cases, sub-minute on long baselines for high frequency observations in non-optimal weather. Because of this huge range and frequency specific dependence, consult the Cycle Time section at the end of this document.

## Calibration procedure


### Flux density calibration
The correlator products need to be readjusted to represent the flux density as measured from the sky visibilities. One method is to observe a calibrator with a postulated (or assumed) known flux density at these frequencies. In post-processing, the visibilities are then rescaled for this calibrator to the flux density for this frequency. Other visibilities in the same observation, using the same setup, can simply be matched using the relative scale and the absolute flux density of the calibrator.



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



