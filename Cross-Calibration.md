## Definition

The basic calibration formula can be written as:

$$
\widetilde{V_{ij}} =G_{ij}(t)V_{ij}(t)+\epsilon_{ij}(t)+\eta_{ij}(t)
$$

where:

- $t$ is the time of the observation
- $G_{ij}(t)$ is the baseline-based complex gain
- $\epsilon_{ij}(t)$ is a baseline-based complex offset
- $\eta_{ij}(t)$ is a stochastic complex noise  
 

Since the visibility is sampled at discrete times for each antenna pair, it is useful to express $V_{ij}(t)$ as:

$$
V_{ij}(t) = \int_{-\inf}^{+inf}\int_{-\inf}^{+inf}A_\nu(l,m)I_\nu(l,m)e^{-2\pi i(u_{ij}(t)l+v_{ij}(t)m)}dldm
$$

where:

- the visibility and the spatial frequency coordinates are expresserd as function of baseline $(i,j)$ and time $t$.
- $\Delta\phi=(ul+vm)$ is the geometric phase difference produced by the differential path length between the radiation from the source located at $(l,m)$ to each antenna, compared with a fictitious source at the _phase-tracking centre_ with the assumed baseline between the two antennas. 

The full radio interferometry measurement equation can also be written as a function of the combined Jones matrices $J_{ij} =J_i\timesJ_j^\star$ and of the true visibilities, as follows:

$$
\widetilde{V_{ij}} =  M_{ij}B_{ij}G_{ij}D_{ij}E_{ij}P_{ij}T_{ij}V_{ij}^{\mathrm true}
$$

where:

- $M_{ij}$ : baseline based, non closing errors
- $B_{ij}$ : bandpass repsonse
- $G_{ij}$ : complex gain amplitude and phase
- $D_{ij}$ : instrumental polarization
- $E_{ij}$ : errors due to elevation
- $P_{ij}$ : change in parallactic angle
- $T_{ij}$ : opacity and lenght variations

The Jones matrixes are 2 x 2 matrices describin the antenna based calibrations, for each correlation, for a given correction (gain, bandpass, delay, etc, etc).

Calibration solves for each Jones matrix (when required) given a model for the sky. Under normal conditions bandpass and gain variations are frequency dependent: $B_{ij}(\nu), G_{ij}(\nu)$. While all other effects lead to amplitude and phase changes that are often time-dependent.

Cross-calibration consists of two steps:

- Primary Calibration: use of a “known” standard source to determine time and
direction-independent quantities. For example, [flux density](https://github.com/Fil8/radiobs/wiki/Flux-gain-Calibration), [delay](https://github.com/Fil8/radiobs/wiki/Bandpass-Calibration) and [bandpass calibration](https://github.com/Fil8/radiobs/wiki/Delay-Calibration).
- Secondary Calibration: estimate local time-dependent conditions with a calibrator close to target. For example, [complex gain calibration](https://github.com/Fil8/radiobs/wiki/Flux-gain-Calibration).