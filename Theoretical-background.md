We adopt the two equations here below for the calculation of the stress concentration factor (SCF) at tubular butt welds with eccentricities.

Particularly, if the transition in thickness is on the inside of the tubular and the weld is made from both sides, the following is valid on the inside weld toe:

```math
\text{SCF} = 1 + \frac{6 \cdot \left( \delta_t + \delta_m - \delta_0 \right)}{t} \cdot \frac{1}{1 + \left(\frac{T}{t}\right)^{\beta}}\cdot \exp{(-\alpha)}
```

And the following is valid on the outside weld toe:

```math
\text{SCF} = 1 - \frac{6 \cdot \left( \delta_t - \delta_m + \delta_0 \right)}{t} \cdot \frac{1}{1 + \left(\frac{T}{t}\right)^{\beta}}\cdot \exp{(-\alpha)}
```

where:

* $\delta_0 = 0.05t\rightarrow$ misalignment inherent in the SN data and analysis procedure for as-welded butt welds (not fro ground connections)
* $D\rightarrow$ outer tubular diameter
* $T,t\rightarrow$ Larger and smaller thickness respectively
* $L \thicksim 4\cdot(T-t)\rightarrow$ Transition length
* $\alpha = 1.82L / \sqrt{Dt} \cdot \left(1 + \left(\frac{T}{t}\right)^\beta\right)^{-1}$
* $1.5 - \frac{1.0}{\ln{\left(D/t\right)}} + \frac{3.0}{\left(\ln{\left(D/t\right)}\right)^2}$
<img width="362" height="841" alt="image" src="https://github.com/user-attachments/assets/32406a8d-a409-4fe5-83d5-5f16341b9538" />



