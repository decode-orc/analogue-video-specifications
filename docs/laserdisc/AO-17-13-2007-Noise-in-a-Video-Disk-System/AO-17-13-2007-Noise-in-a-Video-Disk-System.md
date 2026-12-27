# Noise in a video disk system: experiments with an (AlGa)As laser

J. P. J. Heemskerk

*Applied Optics*, Vol. 17, No. 13, 1 July 1978, pp. 2007–2012

The author is with Philips Research Laboratories, Eindhoven, The Netherlands.

Received 21 June 1977. © 1978 Optical Society of America.

In this paper different noise sources are investigated which may be important in an optical readout system for video disks. These noise sources can be divided into three categories: (1) noise due to the light source; (2) noise due to the storage medium; and (3) noise due to the electronics of the detecting system. The relative importance of the three noise terms is discussed for different light levels. Finally an experimental readout scheme is discussed, based upon an AlGaAs diode laser, and it is shown that this laser, like the He–Ne laser, is suitable for video disk reading.

## I. Introduction

In recent years extensive research has been done on an optical video disk player which enables video information to be read out from an embossed plastic disk by means of a small light spot.¹⁻⁵ The information on the disk is encoded in a spiral track of small depressions of varying length and distance (Fig. 1). As the light spot moves along the track the amount of light that is reflected back into the objective lens varies because of the encoded video information.

An important aspect of the system is the occurrence of noise. Both light source and photodetector circuitry have their noise characteristics, and disk noise too will be added to the detector signal. In this paper we discuss in some detail the relative importance of the different noise contributions. In the experimental part we give some quantitative results of noise measurements when reading out a video disk with a diode laser as light source.

## II. Noise Sources

### A. Radiation

A fundamental limit in an optical readout system is the minimum amount of radiation needed to overcome the influence of photon noise. Basically, coherent and incoherent radiation obey different statistics.⁶ However, at the signal frequencies used in our case, this difference is of no importance, and Poisson statistics are adequate.

It is obvious that the amount of noise that can be tolerated depends on the coding system. In the coding system used,¹ for a sinusoidal signal a SNR of 60 dB is needed for the power of the detector signal, when—as is customary—the noise is measured over a bandwidth of 30 kHz. (If the noise bandwidth is taken equal to the signal bandwidth, i.e., 10 MHz, the corresponding SNR is 35 dB.) Taking into account only the shot noise of the detector current, which corresponds to the photon noise of the radiation, the above condition can be written as

$$\mathrm{SNR} = \frac{\frac{1}{2}m^2I_{av}^2}{2qI_{av}B} > 10^6. \tag{1}$$

In this equation m is the modulation depth of the signal, $I_{av}$ the average detector current, q the electron charge, and B the above-mentioned bandwidth of 30 kHz over which the noise is measured. Assuming a typical quantum efficiency of 0.3 for the photodetector and a typical modulation depth of 0.15, one obtains a value of 4 $\mu$W (at a wavelength $\lambda$ of 850 nm) for the minimum radiant power that must reach the detector. This input condition for the detector corresponds to a certain output condition for the light source.

In geometrical optics this output condition must be formulated in terms of necessary radiance (i.e., W/cm² sr), rather than necessary power. The reason is that in the geometrical theory only the former quantity is conserved during propagation through the optical system, apart from transmission losses. In fact the geometrical optics approach is not quite sufficient in the present case because the reading spot must be as small as possible, i.e., little larger than the diffraction-limited spot size of 3 $\mu$m² at a numerical aperture of 0.6. This means that the geometrical image of the light source, whose convolution with the Airy disk gives the actual spot, should be smaller than 1 μm². This corresponds to a necessary radiance of 250 W/cm² sr. With a typical transmission of 10% for the optical system, the radiance condition for the source becomes L = 2500 W/cm² sr. It is interesting to compare this figure with the radiance of a blackbody at 2800 K (incandescent lamp). This radiance is only 25 W/cm² sr, when integrated over the spectral region from 400 nm to 1000 nm. It turns out that also other spatially incoherent light sources are not adequate, because their radiances are smaller by an order of magnitude than the necessary value of 2500 W/cm² sr. This leaves only spatially coherent devices as possible light sources in video disk players.

![Fig. 1](assets/img-0.jpeg)

Fig. 1. Part of a reflective video disk with the light spot (black circle) moving along a track. Each track consists of a large number of depressions, which cause scattering of the passing light spot. The intertrack distance is 1.7 μm; the width of the depressions is 0.5 μm.

Spatially coherent light sources of zeroth order transverse mode can be represented in geometrical optics as point sources. For such sources, radiance is therefore no longer a valid characteristic. Instead, one can directly use the power of the light source. At 10% transmission of the optical system, the power condition of 4 μW (5.4 μW for 633 nm) for the detector is simply translated into a power condition of 40 μW (54 μW for 633 nm) for the point source. Two different sources which fulfill this condition at reasonable wavelengths; will be discussed: (1) the He–Ne gas laser (λ = 633 nm) and (2) the AlGaAs semiconductor laser (λ = 850 nm).

#### 1. He–Ne Gas Laser

The He–Ne laser is an obvious choice for the readout system described here, because it is reliable and readily available. The output power (≈ 1 mW) of these lasers is higher by an order of magnitude than the required 54 μW, which not only eliminates the importance of photon noise, but also allows a simple design of the photodetector circuit.

In Fig. 2 a possible noise spectrum of a He–Ne laser is given. It is seen that up to 2 MHz several noise peaks occur; above 2 MHz no peaks have been observed. The relative magnitude of the noise peaks may be 1%. From several investigations,⁷⁻⁹ it is known that these peaks have different origins:

(1) Instabilities in the gas discharge due to ionization waves. These striations, as they are called, cause a noise peak at about 1 MHz. This type of noise depends on the exact composition and pressure of the He–Ne mixture and on the geometry of the tube.

(2) Interaction between the longitudinal laser modes. If, for example, three longitudinal modes exist, it turns out that the two intermode spacings are not exactly equal. (They should be c/2L, where c is the speed of light and L the cavity length.) This difference in intermode spacing causes an output modulation with frequencies up to 500 kHz. Noise of this kind will be absent in a laser with only two longitudinal modes.

(3) Off-axis modes. If off-axis modes occur, they cause laser noise up to 2 MHz. The occurrence of these modes can be prevented by reducing the diaphragm in the laser tube. With careful laser design the different noise contributions can be eliminated, resulting in a He–Ne laser with a noise spectrum, which is white within 10 dB, in the frequency range from dc to 20 MHz.

#### 2. AlGaAs Semiconductor Laser

Apart from the He–Ne laser, the AlGaAs diode laser may also become a possible radiation source in video disk readout systems. Disadvantages of this laser are its oblong transverse mode pattern and the relatively long wavelength (850 nm) at which it operates. Moreover, at present the reliability of this type of laser is poor. Still, it looks promising for two practical reasons: small volume and low drive voltage. The small temporal coherence is another interesting property. Phase randomization not only reduces the interference of stray light, but it also means that the output change of the laser, in the case of feedback of light into the cavity, does not depend critically on the distance traveled by the returning light. The noise characteristics of diode lasers are favorable; the general noise level is determined—within a few dB—by photon noise, while no peaks occur in the noise spectrum below 20 MHz.

![Fig. 2](assets/img-1.jpeg)

Fig. 2. Noise spectrum of a He–Ne laser when no special measures are taken for suppressing noise. Horizontal: 200 kHz/div; vertical 10 dB/div. The low frequency noise is due to interference from different longitudinal modes. The strong peak at 800 kHz is due to gas discharge instabilities. The peaks between 1 MHz and 2 MHz are due to off-axis modes.

### B. Receiver

The main contributions to noise in radiation-detecting systems are (1) noise of the preamplifier A, (2) thermal noise of the load resistance $R_L$, and (3) shot noise due to the dark current $I_D$ of the photodiode. In Fig. 3 the different noise contributions are depicted as equivalent current sources. It turns out that the three noise terms are related to the load resistance $R_L$ in different ways.

The noise of a preamplifier can in general be represented as the sum of two contributions: voltage noise and current noise. These two separate noise terms can be characterized by equivalent noise resistances, the first of which is connected in series with, and the other parallel to, the input terminals. For properly chosen electronic components, e.g., for a FET input stage, the voltage noise is the larger contribution. The preamplifier noise may in that case be written as a voltage source at the input terminals with a mean square value $\overline{v^2} = 4kTR_{eq}B$, where $k$ is the Boltzmann constant, $T$ the temperature, $B$ the measurement bandwidth of 30 kHz, and $R_{eq}$ the equivalent noise resistance of the preamplifier. (In practical cases $R_{eq}$ is of the order of 1 kΩ.) It should be noted that voltage noise can be written as $R_L$ dependent current noise, using $\overline{i_A^2} = \overline{v_A^2}/R_L^2$.

We want to compare the dependence of the three different receiver noise terms on $R_L$. This is most easily done by writing each of them as a current source. In this way we find a mean square current of the preamplifier noise, which is proportional to $R_L^{-2}$, $\overline{i_A^2} = 4kTR_{eq}B/R_L^2$; a mean square current of the thermal noise of the load resistor, which is proportional to $R_L^{-1}$, $\overline{i_B^2} = 4kTB/R_L$; and a mean square current of the dark current shot noise, which is independent of $R_L$, $\overline{i_D^2} = 2qI_D B$. (In practical cases $I_D$ is of the order of 20 nA.) The relative importance of the different receiver noise terms therefore depends on the value of the load resistance. For infinitely large values of $R_L$ only dark current shot noise would be perceptible. However, at a given value of the photodiode capacitance, the value of $R_L$ is limited by the required bandwidth of the receiver circuit. As a result, each of the three receiver noise terms can dominate, depending on the application. In circuits of limited bandwidth the dark current shot noise predominates, and in very high frequency circuits the preamplifier noise becomes important. In our case, where the signal bandwidth is 10 MHz, it turns out that thermal noise due to $R_L$ gives the largest contribution to receiver noise. The requirement of Eq. (1) therefore changes into

$$\mathrm{SNR} = \frac{\frac{1}{2} m^2 I_{av}^2}{(2qI_{av} + 4kT/R_L)B} > 10^6. \tag{2}$$

We want to compare the contributions of the two noise terms in the equation by plugging in numbers for $I_{av}$ and $R_L$. For $I_{av}$, the value of 0.85 $\mu$A is taken. This value corresponds to 4 $\mu$W of light power, which is the shot noise limit discussed previously. For $R_L$, the magnitude is limited by the capacitance of the receiver circuitry. A typical capacitance that can be reached with a small P-I-N photodiode is 2 pF. A similar capacitance may be assumed for the preamplifier input stage. Consequently, the maximum value that can be chosen for $R_L$ is 5 kΩ, corresponding to a receiver bandwidth of nearly 10 MHz. We find that for the above values of $I_{av}$ and $R_L$, the thermal noise is twelve times greater than the shot noise. This means that the minimum amount of light necessary in the readout system studied is determined by the load resistance. From Eq. (2) the minimum light power on the photodiode is found to be 16 $\mu$W.

![Fig. 3](assets/img-2.jpeg)

Fig. 3. Equivalent receiver circuit. $C_{PH}$ is the capacitance of the photodiode, $I_s$ is the signal current, $I_D$ is the dark current of the photodiode, $R_L$ is the load resistance, $\overline{i_B^2}$ its thermal noise current, $A$ the preamplifier, and $\overline{i_A^2}$ the preamplifier noise current.

There are in principle two possible ways to reduce the influence of the thermal noise of the load resistance. One is to use a detector with internal gain (avalanche photodiode or photomultiplier tube); the other is to increase the value of $R_L$ and simultaneously to compensate for the poor frequency response with an equalizing network. It is clear from the above figures for the necessary light power (4 $\mu$W because of shot noise and 16 $\mu$W because of thermal noise) that in our case up to a factor of 4 can be gained by using these methods.

### C. Disk

Another generator of noise is the video disk. Disk noise originates mainly from two sources: (1) surface roughness of the disk and (2) irregularity of the pit dimensions. Other possible contributions to disk noise are refractive index variations of the plastic substrate and inhomogeneities in the reflective aluminum layer. These noise terms can generally be kept small.

The disk geometry is depicted in Fig. 1. The readout method is that of a (reflective) scanning microscope. Between two pits, the light of the spot is specularly reflected, at a pit the light is scattered. The scattering, which is due to destructive interference between the light reflected at the bottom and that reflected at the rim of the pit, is most effective if the two interfering parts of the light spot have equal intensities and if the path difference between them is equal to half a wavelength. Stochastic deviations from a chosen pit geometry cause noise in the detected rf signal.

First we will treat the effect of surface roughness. It is known that the contrast in the image of a weak phase object is quadratic in phase amplitude.$^{10}$ Therefore, a small surface undulation of phase amplitude $\phi$ gives an rf signal that is proportional to $\phi^2$. (For a reflective disk, the phase amplitude $\phi$ is connected with the geometrical amplitude $G$ by $\phi = 4\pi nG/\lambda$, where $n$ is the refractive index of the substrate.) The angular time frequency $2\omega_n$ of the spurious rf signal corresponds to twice the spatial frequency of the undulation. Thus $2\omega_n = 4\pi g/p_n$, where $g$ is the disk velocity and $p_n$ the spatial period of the noise. In the actual situation, the video disk is not a simple plane mirror, but information pits are embossed in it. Due to the nonlinearity of the readout method, the rf signal contains in that case not only the above-mentioned baseband signal at $2\omega_n$ but also intermodulation terms between the encoded video signal and the noise signal. The strength of the various intermodulation terms depends on the information structure, as well as on the noise structure. The pit depth is assumed to be optimum; the intermodulation noise is then quadratic in noise amplitude $\phi$. The surface noise is assumed to be an over-all roughness of the disk, as may be introduced during the replication process. For a single noise frequency, the complex amplitude reflection function $R(u,v)$ of the disk is in that case described by

$$R(u,v) = R_0(u,v) \exp[i\phi \cos(2\pi u/p_n)], \tag{3}$$

where $R_0(u,v)$ denotes the noise-free reflection function which contains the video information. Equation (3) describes the superposition of the original information relief with a (small) over-all undulation. Variations in pit depth are not described by such a model. A calculation along the lines sketched in Ref. 4 shows for the disk model of Eq. (3) that each spatial noise frequency gives rise to two temporal frequencies in the spectrum of the rf signal, viz., $2\omega_n$, and $\omega_s - 2\omega_n$. (Here $\omega_s$ denotes the frequency of the encoded information.) As discussed above, both frequency terms are quadratic in $\phi$. However, their relative strength depends on the values of $\omega_s$ and $\omega_n$, because the two contributions involve different MTFs.

We performed a noise calculation in order to see whether the surface roughness of the disk might account for the experimentally observed level of disk noise. The above assumption of single periodicity of the noise was dropped. Instead, we characterized the random part of the disk profile by an rms value and by a spectral distribution of spatial frequencies. For the spatial power spectrum of the noise we made the crude assumption that it is white up to $2\mu m^{-1}$; for the height of the surface roughness we assumed an rms value of 30 Å, which is typical for a disk surface. Carrying out the calculation for a scanning velocity of 15 m/sec, we obtained an SNR value of 70 dB over a bandwidth of 30 kHz. This value is not too far off from the typical experimental value of 60 dB. This indicates that disk noise might be explained on the basis of surface roughness. For a stricter conclusion one needs more information on the spatial spectrum of the surface.

Apart from the over-all roughness of the disk, one may also consider variations in pit depth and pit area. Variations in the pit depth $D$ cause a modulation of the amplitude $A$ of the rf signal: $A = 1 - \cos(4\pi nD/\lambda)$. For the chosen pit depth ($D = 1/4 \lambda/n$), the amplitude modulation is again a second order effect. The depth of the pits is mainly determined by the thickness of the photoresist layer on the master disk,$^{11}$ which is a slowly varying function of the disk coordinates. The resultant low-frequency content of this type of noise further reduces its effect on signal quality: it can therefore be neglected.

A more important source of disk noise is the irregularity of the pit areas. The magnitude of this type of noise can be estimated by considering how far variations in the width of the information pits causes an unbalance between the light intensities reflected from the bottom of the pit and from the record surface around it. At low spatial frequencies (long pits), the two interfering parts of the light spot are equal in intensity at the chosen values for pit width (0.5 $\mu$m) and spot diameter (first dark-ring, 1.8 $\mu$m). For higher spatial frequencies, the pits are too narrow, e.g., at half the cutoff frequency the optimum pit width is 0.8 $\mu$m instead of the chosen value of 0.5 $\mu$m. Consequently, irregularities in the width of the pits cause a first order contribution to disk noise. In order to estimate the importance of this type of disk noise, we calculated the tolerance on pit width variations, using the 60-dB criterion for the SNR (noise bandwidth 30 kHz). If the irregularities in pit width are assumed to be distributed equally over a (temporal) frequency range from 0 MHz to 10 MHz, one finds that an rms width variation of only 6% is permitted. This indicates that this type of noise may be a limiting factor in the system performance.

It is clear that a more careful approach to disk noise must include not only the amplitude variations of the signal caused by the areas and phase depths of the disturbances but also phase variations due to the positions of the disturbances. It will be sufficient to mention here that in general no clear difference in disk noise is observed, whether or not information is present on the disk.

Figure 4 shows a typical noise spectrum from a pressed disk for a simple pulsewidth modulated signal. The bandwidth of the scanning filter is again 30 kHz. The observed noise (SNR = 60 dB) is assumed to be due to the surface roughness of the disk.

![Fig. 4](assets/img-3.jpeg)

Fig. 4. Typical spectrum of the rf signal if a pulsewidth modulated signal with a carrier frequency of 6 MHz is written on the video disk. Horizontal: 1 MHz/div; vertical: 10 dB/div, width of scanning filter 30 kHz. The carrier-to-noise ratio is approximately 60 dB and is determined by disk noise. The lower curve represents the receiver noise when no light is detected.

In the next part we will discuss the relevance of the different noise contributions, i.e., light, disk, and receiver noise, for different experimental situations.

## III. Experimental

From ample experience with video disk players based upon a He–Ne laser, it is known that the noise due to the playback unit, i.e., radiation noise and receiver noise, can be made less than the noise from the disk. We built an experimental setup to investigate whether we could obtain the same result for a player with an AlGaAs diode laser.

One problem arising from the use of diode lasers is the oblong shape of the output beam. Usually the radiation-emitting area of a diode laser has dimensions of the order of 0.5 × 10 μm². There are two possible methods of transforming such a stripe of light into a round spot of 1.8 μm on the disk: either by means of cylindrical optics, which are cumbersome to handle but provide good coupling efficiency, or by imaging the light source greatly reduced in size upon the disk, which results in poor coupling efficiency. We decided to start with the latter method; a schematic diagram of the experimental setup is shown in Fig. 5. The first lens accepts a small cone of light from the diode laser. The acceptance angle of this lens is small enough (numerical aperture N = 0.07) to convert the image of the stripe-shaped output area into a round (diffraction-limited) spot. The spot is imaged with a high aperture objective (N = 0.65) onto the disk. Part of the light returns from the disk into the objective lens and is deflected by a beam splitter toward the rf signal photodiode and toward the focus-control optics.

The track error signal is obtained from the variations in signal amplitude due to wobbling of the light spot around the track center with known frequency and phase. The tracking error is corrected by means of a pivoting mirror. The focusing error is found by means of a knife edge, positioned at the point of focus of the return beam. It is seen from the figure that if the disk goes out of focus, the image F' of F moves along the optical axis. So either the upper or the lower photodiode at P₂ is illuminated, depending on the sign of the focusing error. The focusing error signal drives the readout objective along the optical axis. Details of these servomechanisms have been described elsewhere.¹,⁵

With this setup the efficiency of the optical system was very low, however, because the first lens accepted only 5% of the laser output. In the actual apparatus only 3 μW of light reached the rf signal photodiode. As is clear from Sec. II, it is then impossible to obtain the desired SNR. This experiment made it clear that the wide-stripe geometry of the conventional diode laser is not very suitable for video disk applications. However, using a special diode laser with an approximately square output area (stripe width ≈ 3 μm), we were able to collect a light cone with a numerical aperture of 0.30. With this symmetrical type of laser we succeeded in reducing the player noise to below the level of disk noise.

Apart from the above-mentioned optical setup, we also employed a quite different method of reading out a video disk, viz., a setup in which the diode laser plays simultaneously the role of light source and detector.¹²,¹³ In this case, the light returning from the video disk is fed back into the laser cavity where it will induce further light emission. Thus the laser output itself becomes a function of the reflectance of the disk and will therefore contain the coded video information. A necessary condition for this detection method is that the optical cavity, formed between disk and laser, is longer than the coherence length of the light. Only then will the output change of the laser be independent of the precise distance between laser and disk.¹⁴ The variation in output can be measured directly with a photodetector at the rear mirror. An alternative detection method makes use of the voltage change across the diode laser in the case of optical feedback.

Both methods have been used to obtain the video signal from the disk. An estimated 10% of the light output is fed back to the laser. Just above the threshold current this feedback results in a light increase by a factor of 4. The voltage change across the diode laser is then about 0.2 mV. Using these feedback phenomena for reading, we again obtained an SNR of 60 dB over 30 kHz.

At present the mechanism of optical feedback is not well understood. From the point of view of noise one may consider such a self-coupled system as a photodetector with internal gain. Although at the time of writing little is known about the noise accompanying this gain, it has become clear from the experiments that such noise does not prevent good system performance.

## IV. Conclusion

Several noise sources in a video disk system have been investigated, and their contributions to the total noise figure have been calculated. An important role in this noise balance is played by the amount of light available. In the high light level limit, the noise figure is determined by disk noise and intrinsic laser noise. At low light levels, photon noise is the fundamental limit. In practice, however, considerations of simple design prohibit the use of photomultipliers or avalanche photodiodes, and the noise at low light levels is therefore rather determined by the load resistance of the photodiode.

![Fig. 5](assets/img-4.jpeg)

Fig. 5. Schematic diagram of the experimental setup. D is the diode laser, L₁ and L₂ are microscope objectives, S are beam splitters, R is the video disk, K is the knife edge, positioned at focal point F'. P₁ is the signal photodiode, and P₂ are the photodiodes of the focusing servo system.

It appears from the calculations that incoherent light sources do not produce enough radiance to be used in an information readout system of our specifications. It was shown experimentally that apart from the usual He-Ne lasers, AlGaAs diode lasers can also be used as light sources in video disk players.

During this investigation on noise, I received help and advice from workers at Philips Laboratories. I thank especially C. H. F. Velzel, K. Immink, and W. G. Ophey.

## References

1. P. W. Bögels, IEEE Trans. Consumer Electron. 22, 309 (1976).

2. C. Bricot, J. C. Lobureau, and C. Puech, IEEE Trans. Consumer Electron. 22, 304 (1976).

3. L. J. Laub, IEEE Trans. Consumer Electron. 22, 258 (1976).

4. C. H. F. Velzel, Appl. Opt., 17, 2029 (1978).

5. G. Bouwhuis and J. J. M. Braat, Appl. Opt. 17, 1993 (1978).

6. R. Loudon, The Quantum Theory of Light (Clarendon, Oxford, 1973).

7. T. Suzuki, Jpn. J. Appl. Phys. 9, 309 (1970).

8. W. E. Lamb, Phys. Rev. A 134, 1429 (1964).

9. R. A. J. Keijser, Philips Research Labs.; private communication.

10. M. Born and E. Wolf, Principles of Optics (Pergamon, Oxford, 1975), Sec. 8.63.

11. B. A. J. Jacobs, Appl. Opt. 17, 2001 (1978).

12. M. Börner et al., German Patent DT 2244119 B2 (1975).

13. Y. Mitsuhashi, T. Morikawa, K. Sakurai, A. Seko, and J. Shimada, Opt. Commun. 17, 95 (1976).

14. C. Voumard, R. Salathé, and H. Weber, Appl. Phys. 12, 369 (1977).
