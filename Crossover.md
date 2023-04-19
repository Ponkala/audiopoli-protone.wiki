**This page is subject to change as we get the initial PCBA's from the fab.**<br>
<br>
The lowpass filter for the woofer is a combination of a LR4 lowpass and a notch filter. For the tweeter we used LR2 highpass in combination with two notch filters. The notch filters are vital to the design, as they are the ones that actually make the response smooth.<br>
<br>
The filters are designed as described on on [linkwitzlab](https://www.linkwitzlab.com/). The website is absolutely amazing for active filter design with good explanation on the mathematics. The matlab script filtercalc uses that as the source for the equations.


| <img src=https://user-images.githubusercontent.com/61983060/233080783-eabd4a5d-3134-4dcd-9049-decba7fde36d.png height=70% width=70% >| 
|:--:| 
| *Crossover simulated response.* |

| <img src=https://user-images.githubusercontent.com/61983060/233084580-9177630d-2430-4682-83fc-61edd7248073.PNG height=40% width=40%>|
|:--:| 
| *Crossover block diagram* |
### Schematics
| <img src=https://user-images.githubusercontent.com/61983060/233099887-9edf3bba-7229-454d-92d0-9efc3b86fd79.PNG height=70% width=70%>|
|:--:| 
| *Crossover schematics* |
### Layout
| <img src=https://user-images.githubusercontent.com/61983060/233101556-f895e066-708a-4028-a172-c422f436b8a9.png height=70% width=70%>|
|:--:| 
| *Crossover layout with dimensions* |

