**This page is subject to change as we get the initial PCBA's from the fab.**<br>
<br>
The lowpass filter for the woofer is a combination of a LR4 lowpass and a notch filter. For the tweeter we used LR2 highpass in combination with two notch filters. The notch filters are vital to the design, as they are the ones that actually make the response smooth.<br>
<br>
The filters are designed as described on on [linkwitzlab](https://www.linkwitzlab.com/). The website is absolutely amazing for active filter design with good explanation on the mathematics. The matlab script filtercalc uses that as the source for the equations.<br>
<br>
### Voltage regulation
The crossover also includes step down circuitry using the LM317 and LM337 linear regulators. This enables us to provide the crossover the required supply voltage from the power amplifier's auxiliary power terminals (+-25 V). The first iteration lowered the voltage down to +-15 V, but since it caused the operation amplifiers (OPA1604) to heat up significantly, we opted for +-7 V for the final version. After testing the new regulator configuration the thermals are much more manageable. The entire crossover uses around 30 mA idle current.<br>
<br>
Why OPA1604? Because it's offered in quad-package and it provides really low noise and distortion. The quad-pack was kindof a must-have, to enable the crossover to be as low cost as possible.<br>
<br>
The total cost of a single PCBA became 25€.


| <img src=https://github.com/Ponkala/audiopoli-protone/assets/61983060/05960ba5-1fd6-4bdc-aa07-d97a289570b4 height=70% width=70% >| 
|:--:| 
| *Crossover as it came from the manufacturer* |

One thing worth noting is that the BOM accidentally had a 33k resistor instead of 33, which forced us to do some patchwork.

### Frequency response
| <img src=https://github.com/Ponkala/audiopoli-protone/assets/61983060/fd7f49ee-7fb7-47eb-941f-0d7980e05bc8 height=70% width=70% >| 
|:--:| 
| *Crossover response. Solid lines are simulations and dashed are measurements* |


Measuring the crossover transfer function confirms the simulation results. The results were within the expected range for the chosen component tolerances.

| <img src=https://user-images.githubusercontent.com/61983060/233084580-9177630d-2430-4682-83fc-61edd7248073.PNG height=40% width=40%>|
|:--:| 
| *Crossover block diagram* |
### Schematics
| <img src=https://user-images.githubusercontent.com/61983060/236016844-7e0824f5-2766-43fc-a8f1-4886ca333670.png height=70% width=70%>|
|:--:| 
| *Crossover schematics* |
### Layout
| <img src=https://user-images.githubusercontent.com/61983060/236016449-383ed0cc-f721-4883-9093-2ba4b892c229.png height=70% width=70%>|
|:--:| 
| *Crossover layout with dimensions* |

