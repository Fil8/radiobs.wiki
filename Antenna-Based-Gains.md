## Definition

**Most data corruption occurs before the signal pairs are correlated**, so that the baseline-based complex gain $G_{ij}(t)$ can be approximated by the product of the two associated antenna-based complex gains $g_i(t)$ and $g_j(t)$ and of the residual baseline-based complex gain, so that:

$$
G_{ij}(t)=g_i(t)g_j^\star(t)g_ij(t)=a_i(t)a_j(t)e^{i(\phi_i(t)-\phi_j(t))}
$$

- $a_i(t)$ = antenna-based amplitude correction.
- $\phi_i(t)$ = antenna-based phase correction.

_If the baseline gain can be perfectly factored into a product of antenna gains, then_ $g_{ij}=1$_. For well-designed systems, this residual is within one percent of unity_. This term is commonly called the _closure error_


Let's represent the true and the observed visibility as $V_{ij} = A_{ij}e^{i\psi_{ij}}$ and $\widetilde{V_{ij}} = A_{ij}e^{i\widetilde{\psi_{ij}}}$, respectively. For a point-source of flux-density S, we have $A_{ij} = S$ and $\psi_{ij}=0$. Therefore:

$$
G_{ij}(\nu_k)=\frac{\widetilde{V_{ij}(\nu_k)}}{V_{ij}(\nu_k)}=\frac{\widetilde{A_{ij}}}{A_{ij}}e^{i(\widetilde{\psi_{ij}}-\psi_{ij})}= \frac{\widetilde{A_{ij}}}{S}e^{i\widetilde{\psi_{ij}}}
$$

Hence, the **calibrations equations** can be separated in **amplitude** and **phase** to give:

$$
\widetilde{A_{ij}}=a_ia_ja_{ij}S
$$
$$
\widetilde{\psi_{ij}}=\phi_i-\phi_j+\phi_{ij}
$$

which can easily be **solved for** $a_i$ **and** $\phi_i$ **for all N antennas**, provided that the _closure term_ is close to unity. 


**Data quality assessment**

An important step in calibrating and editing the data is to check the validity of the _assumption that the complex gain of the observations can be approximated by antenna-based solutions, for each antenna, frequency and polarization_. 

The last equations of the previous paragraph define the amplitude and phase fo the closure errors $a_{ij}$ and $\phi_{ij}$, i.e. the residual amplitudes and phases for each baseline, averaged over the scan, which (if applied to the true visibility function after applicaiton of the best antenna based gain) would reproduce the observed visibility function. 

For most arrays, **amplitude closure errors should be less than $2$%, and phase closure errors should be less than $2^\circ$**. 
- If several baselines show significant, constant closure errors using different calibrator sources, then $g_{ij}$ is different from unity and closure correction should be applied to all of the visibility measurements. 
- If all of the large closure errors are associated with baselines to one antenna, that antenna may be malfuctioning and further inspection is needed.

 

