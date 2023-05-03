Welcome to the wiki! We will document the design process of the Audiopoli Protone speakers here.
But first the specifications:
* SB acoustics SB26ADC-C000-4 1" dome tweeter in a Somasonus waveguide
* SB acoustics SB17MFC35-4 6" woofer
* ICEpower 50ASX2SE Class D power amplifier
* Custom active analog crossover
<br>

| <img src="https://user-images.githubusercontent.com/61983060/231697721-ad9a7c37-0dc4-4641-9994-a9e776850791.jpg" width=60% height=60%> | 
|:--:| 
| *The speaker in the Aalto's anechoic chamber ready for frequency response measurements* |

The design process can be split into four parts:
1. The preliminary prototyping 
    * Trying to figure out what elements work together
2. Digital crossover phase
    * Using a digital crossover (minidsp 2x4) to apply an easily modifiable crossover
    * Based on ground-plane measurements
3. Anechoic chamber
    * Getting a proper frequency response from the speakers 
    * Measurement included horizontal and vertical off-axis responses in far-field, as well as on-axis in near-field.
4. Design of the analog crossover
    * Based on the anechoic chamber measurements and simulated response.
    * First revision shows that the simulations are accurate. Subjective listening tests also verify the results.

| <img src="https://user-images.githubusercontent.com/61983060/231704371-ce8e149c-9692-4b1c-b551-3bfec84e8be3.jpg" width=100% height=100%> | 
|:--:| 
| *frequency response after simulated crossover* |



