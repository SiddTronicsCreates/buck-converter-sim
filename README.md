# buck-converter-sim

Browser-based time-domain simulator for a closed-loop PI-controlled synchronous/asynchronous DC-DC buck converter.

**Live demo:** https://SiddTronicsCreates.github.io/buck-converter-sim/

## What it models

Uses a discrete-time Euler state-space solver (20 sub-steps per PWM switching period) to track inductor current $i_L(t)$ and output capacitor voltage $V_{\text{out}}(t)$ across both Continuous Conduction Mode (CCM) and Discontinuous Conduction Mode (DCM).

At each switching cycle $T_{sw} = 1/f_{sw}$, a PI feedback loop samples the output voltage error and updates the PWM duty cycle:

$$D[k] = K_p e[k] + K_i \sum e[k] T_{sw}$$

## Parameters you can tune

- Input voltage ($V_{\text{in}}$) and target reference ($V_{\text{ref}}$)
- Load resistance ($R$), filter inductance ($L$), and output capacitance ($C$)
- Switching frequency ($f_{sw}$) and PI controller gains ($K_p, K_i$)

## Next steps

- Add ESR (Equivalent Series Resistance) to the output capacitor model to show realistic switching spikes
- Add a step-load transient button to test controller recovery time
