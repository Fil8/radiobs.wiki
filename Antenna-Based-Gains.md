## Definition

**Most data corruption occurs before the signal pairs are correlated**, so that the baseline-based complex gain $G_{ij}(t)$ can be approximated by the product of the two associated antenna-based complex gains $g_i(t)$ and $g_j(t)$ and of the residual baseline-based complex gain, so that:

$$
G_{ij}(t)=g_i(t)g^*_j(t)g_ij(t)=a_i(t)a_j(t)e^{i(\phi_i(t)-\phi_j(t))}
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

 

