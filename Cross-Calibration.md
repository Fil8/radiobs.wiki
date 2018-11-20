## Definition

The basic calibration formula can be written as:

$$
\widetilde{V_{ij}} =G_{ij}(t)V_{ij}(t)+\epsilon_{ij}(t)+\eta_{ij}(t)
$$

where

- $t$ is the time of the observation
- $G_{ij}(t)$ is the baseline-based complex gain
- $\epsilon_{ij}(t)$ is a baseline-based complex offset
- $\eta_{ij}(t)$ is a stochastic complex noise  
 

Since the visibility is sampled at discrete times for each antenna pair, it is useful to express $V_{ij}(t)$ as:

$$
V_{ij}(t) = \int_{-\inf}^{+inf}\int_{-\inf}^{+inf}A_\nu(l,m)I_\nu(l,m)e^{-2\pi i(u_{ij}(t)l+v_{ij}(t)m)}dldm
$$

where

- the visibility and the spatial frequency coordinates are expresserd as function of baseline $(i,j)$ and time $t$.
- $\Delta\phi=(ul+vm)$ is the geometric phase difference produced by the differential path length between the radiation from the source located at $(l,m)$ to each antenna, compared with a fictitious source at the _phase-tracking centre_ with the assumed baseline between the two antennas. 