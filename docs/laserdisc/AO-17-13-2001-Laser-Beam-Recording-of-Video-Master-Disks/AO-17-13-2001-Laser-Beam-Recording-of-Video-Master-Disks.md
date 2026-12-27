# Laser beam recording of video master disks

B. A. J. Jacobs

*Applied Optics*, Vol. 17, No. 13, 1 July 1978, pp. 2001–2006

The author is with Philips Research Laboratories, Eindhoven, The Netherlands.

Received 21 June 1977. © 1978 Optical Society of America.

A method for real time recording of video information on a disk by means of a laser beam is described. The laser beam is focused on a rotating substrate, covered with a thin film of positive photoresist. During exposure the laser beam is intensity modulated by means of an electrooptic modulator driven by the encoded video signal. After etching away the exposed areas of photoresist a master disk is obtained with pits, containing the video information in their periodicity and length. Such a master disk will serve as the source for generating submasters, stampers, etc. for the production of a large number of replicas as is usually done in the phonograph record industry.

## I. Introduction

The video long play (VLP) system as developed in our laboratories¹ is an optical video disk system. The main advantages of an optical approach are real-time recording, high information density, and noncontact playback of the disk. This also implies protectable information and freeze-frame capability without damaging the disk.

An FM modulated color TV picture of good quality, including two hi-fi audio channels, require a bandwidth of 12 MHz. A disk diameter of 30 cm and an angular speed corresponding to one complete TV frame per revolution in combination with a playing time of about 30 min determine the requirements of the recording machine.

Using a 350-nm wavelength krypton-ion laser for exposure it is possible, with a specially developed laser beam recorder (LBR), to satisfy the above-mentioned requirements. A description of the system is given below.

## II. General Considerations of the Photochemical Process

### A. Exposure and Development

Exposing a thin photoresist film on a rotating substrate with a focused and intensity-modulated laser beam results in a pit pattern on the disk arranged in a spiral track. Many parameters, such as the modulator signal, the resist film thickness, the applied laser power, the substrate, etc., determine the final dimensions of the pits.

A carefully controlled technological process concerning pit dimensions is necessary because playback of a disk is required to generate the original encoded video signal without other information due to wrong pit geometry.

The FM encoded video signal (rf signal) is in general a square wave function, varying in frequency and duty cycle. This rf signal is converted into a variation in laser intensity [I(t)] by electrooptic modulation. Let h(u,v) be the normalized energy distribution within the focused laser spot, where u and v are cartesian coordinates in the plane of the disk, along and perpendicular to the track, respectively. The energy distribution per unit surface area (E) on the disk is then given by Eq. (1):

$$E_{(u,v)} = \int_{-\infty}^{\infty} I(t) \cdot h(u - st,v)dt, \tag{1}$$

where s is the tangential speed of the disk. This can be written as

$$E_{(u,v)} = \frac{1}{s} \int_{-\infty}^{\infty} I(u') \cdot h(u - u',v)du' \tag{2}$$

with s = 2πrf, where f is the number of disk revolutions per sec and r the radius on the disk. From Eq. (2) it is obvious that E should vary inversely proportional to r.

Now if I(t) = I₀ (in the case of continuous tracks) from Eq. (2) we can write

$$E_{(u,v)} = \frac{I_0}{s} \int_{-\infty}^{\infty} h(u,v)du, \tag{3}$$

assuming that h(u,v) is an even function. The laser power P on the disk becomes

$$P = I_0 \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} h(u,v)dudv. \tag{4}$$

![Fig. 1(a)](assets/img-0.jpeg)

(a)

![Fig. 1(b)](assets/img-1.jpeg)

(b)

Fig. 1. The generation of pit structures in photoresist: (a) The pit profile in the radial direction (v) with maximum and minimum width ($\gamma_2$ and $\gamma_1$). (b) The track profile in the tangential direction (u) in relation to the encoded video signal $H(t)$. The maximum and minimum length of a pit ($\beta_2$ and $\beta_1$) determine the important duty cycle of the signal.

If we define the effective spot diameter

$$d_{\mathrm{eff}} = \frac{4}{\pi} \frac{\int_{-\infty}^{\infty} \int_{-\infty}^{\infty} h(u,v) du dv}{\int_{-\infty}^{\infty} h(u,O) du}, \tag{5}$$

from Eqs. (3), (4), and (5) $E$ at the center of the track becomes

$$E_{(u,O)} = (4P)/(\pi \cdot d_{\mathrm{eff}} \cdot s). \tag{6}$$

According to figures from Beesley and Castledine$^2$ and from Shipley Company the required exposure energy for AZ 1350 photoresist at a wavelength of 350 nm is 60 mJ/cm$^2$. When we take 0.5 $\mu$m for $d_{\mathrm{eff}}$, for exposure at the outer radius the minimum laser power on the disk should be 6 mW. Assuming a 10% transmissive optical path of the LBR we need a 60-mW laser for exposure.

We adopt the following simple model of the exposure and development process. Assume that $E_1$ is the required energy level to etch the exposed photoresist away to the desired pit depth ($d$). $E_2$ is the threshold energy at which etching will just start. Then $E_1$ and $E_2$ determine the maximum and minimum pit width ($\gamma_2$ and $\gamma_1$, respectively) as follows:

$$E_{(i)} = \frac{I_0}{s} \int_{-\infty}^{\infty} h[u,v_{(i)}] du \quad (i = 1,2) \tag{7}$$

so that $\gamma_1 = 2 \cdot v_1$ and $\gamma_2 = 2 \cdot v_2$.

In a similar way a maximum and minimum pit length ($\beta_2$ and $\beta_1$) can be found with Eq. (2). We consider a time-dependent recording signal,

$$I_{(t)} = I_0 \cdot H_{(t)} \tag{8}$$

representing the encoded video signal. From Eq. (2) we now have at the center of a track

$$E_{(i)} = \frac{I_0}{s} \int_{-\infty}^{\infty} H(u') \cdot h[u_{(i)} - u', O] du' \quad (i = 1,2) \tag{9}$$

where $\beta_1 = 2 \cdot u_1$, and $\beta_2 = 2 \cdot u_2$.

The generation of pit profiles in the photoresist film is shown schematically in Fig. 1. The parameters $\gamma_1$, $\gamma_2$, $\beta_1$, and $\beta_2$ determine the steepness of the pit walls. This steepness must be small in replication techniques in order to achieve convenient separation of matrix and replica. On the other hand for optimum detection of the pits the steepness must be high. A compromise between these opposite requirements can be found experimentally by changing the exposure and development conditions [Eqs. (7) and (9)]. For playback of the disk we consider further an effective pit width ($\gamma$) and an effective pit length ($\beta$) with

$$\gamma_1 < \gamma < \gamma_2, \quad \beta_1 < \beta < \beta_2. \tag{10}$$

In Sec. V of this paper we describe how the disk parameters $\beta$ and $\gamma$ can be measured.

### B. Standing Waves

Another important aspect of exposing photoresist films is the use of a monochromatic light source.$^3$ Superposition of two waves of the same frequency traveling in opposite directions causes standing waves. This means that reflection of a part of the incident beam at the resist-substrate interface changes the energy distribution in the resist film and hence affects the pit dimensions. The incident and reflected waves are represented by Eqs. (11) and (12):

$$\Phi(i) = a_i \cdot \sin[k(ct - z)], \tag{11}$$

$$\Phi(r) = a_r \cdot \sin[k(ct + z) + \alpha]. \tag{12}$$

In these expressions $\alpha$ is the phase jump due to reflection at the resist-substrate interface, $k$ is the wavenumber, $c$ is the velocity of light, and $z$ is the position along the direction of propagation.

The intensity distribution along $z$ is then given by

$$A^2 = |a_i|^2 + |a_r|^2 + 2|a_i| \cdot |a_r| \cos(2kz + \alpha). \tag{13}$$

The disturbance has maximum intensity at $2kz + \alpha = p \cdot 2\pi$ ($p$ is an integer) and minimum intensity at $2kz + \alpha = (p + \frac{1}{2})2\pi$. The distance between adjacent maxima and minima in the photoresist film is

![Fig. 2](assets/img-2.jpeg)

Fig. 2. The modulation depth of standing waves in a photoresist film vs the reflectance of the incident beam at the resist-substrate interface. A represents the resist-glass configuration and B the resist-chromium configuration, where the chromium layer is about 30 nm thick.

$$z_2 - z_1 = \lambda_{air}/(4 \cdot n_{resist}). \tag{14}$$

If $a_r$ is of the same order of magnitude as $a_i$ the modulation depth of the disturbance becomes high. Figure (2) shows a plot of the modulation depth vs the reflectance of the substrate.

In the technological process described here great care should therefore be taken in the choice of the substrate and also in the choice of applied intermediate layers. How different intermediate layers can affect the pit profiles is shown in the electron microscope (EM) pictures in Fig. 3.

## III. Laser Beam Recorder

A flow diagram of the signal conditioning and encoding system of the LBR is given in Fig. 4; any real time TV source, e.g., camera, film scanner, tape recorder, can be used as a signal generator. Two audio channels as well as test sequences, frame numbers, and other signals can be added to the original signal. All signals are encoded into an rf signal suitable for this particular application.⁴ Using a direct system (where a composite video signal is FM modulated in one step) the frequency of the square wave signal is proportional to the luminance and chrominance components, while the duty cycle is proportional to the sound component. The rf signal, amplified to a sufficient level, drives the electrooptic modulator. The LBR is shown in Fig. 5, and details of the optical path are given in Fig. 6. From Fig. 6 it is seen that the laser beam is intensity modulated after the polarizer $P_1$. The intensity control unit, consisting of a half-wave plate and a second polarizer, adapts the beam intensity to the track radius on the disk. After the beam splitter the laser beam is focused on the disk by an objective lens. The numerical aperture ($N$) of this lens is chosen so that the recorded track width is about one third of the readout spot of the playback system. This corresponds to maximum modulation depth of the readout signal.⁵ When $N = 0.7$ and the laser wavelength is 350 nm the effective diameter ($d_{eff}$) of the recording spot is about 0.4 $\mu$m if we take for $h(u,v)$ [Eq. (5)] an Airy pattern. The depth of focus ($\Delta 1 = \pm d_{eff}/2N$) of such a system is about $\pm 0.3$ $\mu$m. This means that an accurate focus control system is necessary to maintain focus during recording, since it is hardly possible to make master disks sufficiently flat or to keep mechanical vibrations below this limit.

Focus control is carried out by the skew beam method.⁵ A change in the distance between the objective lens and the master disk surface causes an error signal on the photodetector. This resultant error signal drives the objective. The objective is allowed to move along the optical axis, because it is mounted with air bearings in a loudspeaker coil. In this way the lens follows the vertical displacements of the disk surface with a limited amplitude of $\pm 1$ mm. An error reduction of 200 times at an angular frequency of 30 Hz can be obtained. This determines also the flatness requirements of the master disk.

![Fig. 3(a)](assets/img-3.jpeg)

(a)

![Fig. 3(b)](assets/img-4.jpeg)

(b)

![Fig. 3(c)](assets/img-5.jpeg)

(c)

Fig. 3. Profiles of pits in photoresist for different intermediate layers on the glass substrate. EM pictures from carbon replicas of master disks. (a) Resist-chromium (thickness, 30 nm)-substrate configuration. The reflectance is about 50%. (b) Resist-chromium-SiO-chromium-substrate configuration. The reflectance is about 10%. (c) Resist-chromium (thickness, 5 nm)-substrate configuration. The reflectance is about 2%.

![Fig. 4](assets/img-6.jpeg)

Fig. 4. Block diagram of the electronic signal processing of video signals to an FM encoded signal suitable for driving an electrooptic modulator. Instead of video signals all kinds of test signals can be recorded on a master disk for process investigations.

![Fig. 5](assets/img-7.jpeg)

Fig. 5. Laser beam recorder: A = krypton-ion laser (wavelength 350 nm); B = electrooptic modulator; C = He-Ne laser for focus control; D = master disk; E = objective lens housing.

![Fig. 6](assets/img-8.jpeg)

Fig. 6. The optical path in the laser beam recorder. The half-wave plate together with the polarizer $P_2$ serve as the laser intensity control. The path with the He-Ne laser generates the error signal for the focus servo system. During recording the rotating disk moves in the direction $x$, such that a spiral track is generated in the photoresist layer.

The master disk is rotated and meanwhile translated by a linear motor in the $x$ direction, so that the video signal is recorded in a spiral track. Irregular track pitch can cause cross talk from neighboring tracks, and difficulties in radial tracking can occur during playback. With 600 tracks/mm and a maximum cross talk level of -40 dB the limit to which the spot may be off the track is $\pm 0.2$ $\mu$m.$^5$ Therefore an inductive speed control system is incorporated in the recorder. In the event of irregular translation, it yields an error signal, which is fed back to the linear motor.

Time base errors in the playback signal may be generated by irregular rotation of the disk during recording. For a normal TV receiver we found that these time base errors should remain smaller than 25 nsec from track to track. Therefore another servo system is required to maintain a constant angular speed. An error signal is obtained by comparing the angular frequency of the disk with the line frequency of the video signal. This error signal is added to the motor drive voltage.

## IV. Technological Aspects

### A. Substrate

The substrate material we use is sheet glass. By simple grinding and polishing a disk can be made (6 mm thick and 365 mm in diameter) which is sufficiently flat to satisfy the focus conditions. Nevertheless because of the special requirements with regard to picture quality, dropouts, and SNR, improved polishing is needed. Micron-size defects on the surface have to be less than one per mm$^2$ if we allow no more than one dropout per TV frame in the playback signal.

Prior to coating and recording, the disk is carefully cleaned. It is obvious that cleaning and further preparation must be carried out under clean-room conditions.

The same glass disk can be used several times over by recycling. All coatings are then stripped to the bare glass surface, after which the surface is repolished.

### B. Photosensitive Layer

Because of its high resolution and adequate sensitivity Shipley AZ 1350 positive photoresist was found to be a good photosensitive material for our purpose. Unfortunately the adhesion of this resist to glass is insufficient to survive subsequent etching and processing. An intermediate layer is therefore necessary. Since this resist was specially developed for application to metals, a thin evaporated metal film on the glass disk can overcome this problem. As was seen in Sec. II.B, highly reflective intermediate layers will generate undesired standing waves in the resist film. Therefore the metal film should be as thin as possible to keep the reflectivity low but thick enough to accomplish a good adhesion. A 5-nm thick chromium layer satisfies these conditions well and even diminishes the reflectivity at the resist-substrate interface.

The optimum depth of the pits, i.e., the thickness of the resist film, is determined by the playback system.$^6$ Reading out a replica in reflection through the bulk material yields an optimum modulation depth of the signal at a pit depth of

$$d_{\text{opt.}} = \lambda/(4n). \tag{15}$$

When $\lambda$ is 633 nm and the refractive index $n$ for a vinyl disk is 1.54, the optimum resist thickness on a master disk is 103 nm. This thickness of the resist film and the large substrate area are rather unusual circumstances in resist applications. The generation of these photoresist films was accomplished by a specially developed spinning technique. Dilution of the photoresist with an appropriate thinner allows us to vary the resist thickness over a wide range including the optimum value of 103 nm.

![Fig. 7](assets/img-9.jpeg)

Fig. 7. Representation of a simple rectangular pit pattern. $\gamma/q$ is the radial duty cycle, and $\beta/p$ is the tangential duty cycle.

The coating procedure is then followed by baking at 80°C to remove the solvent residue. The master disk is then ready for recording.

### C. Exposure and Development

Calculation of the exposure and development parameters as indicated in Sec. II.A calls for a further empirical refinement. Optimum exposure energy levels can be obtained afterwards from the signal quality control of test masters and replicas. Other test methods, outlined in Sec. V, are used to investigate the pit pattern in order to obtain sufficient information to adjust the exposure and development parameters. As described above, the exposure energy is adapted to the track radius by the intensity control unit.

Development of the exposed photoresist is carried out in an aqueous solution (AZ 1350 developer). Spraying the solution on a slowly rotating disk turned out to give good results.

Since exposure energy, resist thickness, developer concentration, resist sensitivity, etc. can vary from disk to disk, the development time should be reinvestigated for every master disk. Therefore, to obtain more reproducible results, a setup like that of Beesley and Castledine$^2$ was made to determine the state of development from the diffraction efficiency of the pit pattern. If we consider the disk as a 2-D grating composed of rectangular pits (Fig. 7), the amplitude of the diffracted orders is given by a scalar diffraction theory [Eq. (16)]:

$$R_{(m,n)} = S(\pi m) \cdot S(\pi n) + (e^{i\varphi} - 1) \frac{\beta}{p} \cdot \frac{\gamma}{q} \cdot S\left(\pi m \frac{\beta}{p}\right) \cdot S\left(\pi n \frac{\gamma}{q}\right). \tag{16}$$

Here $m$ and $n$ are the tangential and radial order numbers, $\varphi$ is the phase depth of the pits, and $S(x)$ is the function $[\sin(x)]/x$. The first diffracted order in the radial direction is

$$R_{(0,1)} = (e^{i\varphi} - 1) \frac{\beta}{p} \cdot \frac{\gamma}{q} \cdot S\left(\pi \frac{\gamma}{q}\right). \tag{17}$$

By measuring the radiant power of this order $|R_{0,1}|^2$ during development it is possible to stop this process at a desired value of $|R_{0,1}|^2$. Assuming that the phase depth ($\varphi$) and the radial duty cycle ($\gamma/q$) on the disk are fixed, the value of $|R_{0,1}|^2$ corresponds to a desired value of the tangential duty cycle ($\beta/p$).

In this way it is possible to generate master disks with reproducible quality, especially with respect to the duty cycle. A picture of a pit pattern on a master disk is shown in Fig. 8.

## V. Test Methods

Quality control is an important aspect of the mastering process. The most direct and simple control would be to play back the disk. Measurement of SNR, intermodulation products, dropouts, etc. can be carried out easily. For this control method, however, one needs in addition to a playback system for master disks a reflective layer on the disk surface, which is sometimes not compatible with the further processing. Therefore, some alternative test methods are described in Secs. V.A-V.C.

### A. Measurement of the Radial Duty Cycle

In the previous section it was outlined that the measurement of the radial duty cycle gives information about the pit geometry. From Eq. (16) we have

$$\frac{|R_{0,0}|^2}{|R_{0,1}|^2} = \cos^2\left(\pi \frac{\gamma}{q}\right), \tag{18}$$

which means that the intensity ratio of the first and second radially diffracted orders gives the value of the radial duty cycle ($\gamma/q$). If the resist thickness is known and hence the phase depth of the pits ($\varphi$),$^7$ the tangential duty cycle ($\beta/p$) can be determined from Eqs. (17) and (18).

### B. Measurement of the Phase Depth of Pits

With a special setup the phase difference ($\psi_0$) between the first and the zeroth radially diffracted order is measured. From Eq. (16) a relation between $\psi_0$ and the phase depth $\varphi$ can be derived:

![Fig. 8](assets/img-10.jpeg)

Fig. 8. SEM picture of a pit pattern on a recorded master disk.

![Fig. 9](assets/img-11.jpeg)

Fig. 9. The ratio of intermodulation products $I(\omega_0 \pm \omega_1)$ and main carrier $I(\omega_0)$ vs the average duty cycle of the pit pattern. $I(\omega_1)/I(\omega_0)$ in this case is -14 dB.

$$\tan\psi_0 = \frac{-\cot(\varphi/2)}{1 - 2 \cdot \frac{\beta}{p} \cdot \frac{\gamma}{q}}. \tag{19}$$

With Eq. (18) and the method described in section V.A, $\gamma/q$ can be measured while the average value of $\beta/p$, if not measured, can be taken to be 0.5. Then the phase depth immediately follows from the value of $\psi_0$.

### C. General Inspection

Track pitch regularity, dropouts, and other defects on a disk are investigated by visual inspection as well as by visible light microscopy. Electron microscopy can also be very helpful in quality control. The latter method, however, generally needs small samples, which makes application of this method in the running process rather difficult.

### D. Quality Control by Playback

So far the test methods have been indirect measurements of pit geometry without a strong relation to the picture quality. A more convenient way would be the control of the master by playback. The master quality is then derived from the image on a TV screen.

### E. Duty Cycle Control by Playback

The duty cycle is one of the most important parameters of a video disk and should be carefully controlled.

It is possible to check the tangential duty cycle in the following way. A special electronic signal consisting of a main carrier ($\omega_0 = 8$ MHz), pulse width modulated with a subcarrier ($\omega_1 = 0.4$ MHz) is recorded as a test signal on the master disk. Intermodulation (IM) products will then appear in the playback signal at frequencies $\omega_0 \pm \omega_1$ if the average duty cycle differs from 0.5.⁴ The same kind of IM products will interfere with the video signal, since the luminance signal (main carrier) is pulse width modulated with the sound signal (subcarrier). In Fig. 9 the ratio of the IM products and the main carrier is plotted vs the duty cycle. This ratio must remain smaller than -24 dB as was empirically determined to satisfy the requirements of TV picture quality. Hence the duty cycle of the playback signal may vary between the values 0.6 and 0.4 assuming that the average duty cycle ought to be 0.5.

Typical values of masters produced in the way described above are:

|  Carrier-to-noise ratio: | inner radius | 58 dB,  |
| --- | --- | --- |
|   | outer radius | 68 dB,  |
|  IM products due to | inner radius | -27 dB,  |
|  asymmetrical duty cycle: | outer radius | -30 dB,  |

Drop-outs: less than or equal to one per TV frame caused by micron-size or bigger defects on the disk.

## VI. Final Processing

Since the master disk cannot serve as a stamper to produce inexpensive replicas, it is necessary to generate submasters and stampers. This is done by first covering the resist film, which contains the pit pattern, with a thin conductive layer (evaporated, sputtered, or electroless deposited) followed by plating. After the plated copy has been separated from the master disk, this copy can be used to generate a large number of replicas by means of compression molding of vinyl, as is usually done in the phonograph record industry.

## VII. Conclusions

With the method described it is possible to produce optical video master disks. The technology outlined here allows us to meet the requirements of bandwidth, SNR, etc. of a broadcast quality color TV picture. For this purpose a special laser beam recorder was developed, mainly consisting of an exposure light source, an electrooptic modulator, a focus system, and an accurately translating turntable. Several servo systems provide for continuous adjustment of the recording spot with respect to the master disk. The photosensitive layer on the master disk is Shipley AZ 1350 photoresist, which makes real-time recording possible using a krypton-ion laser as the exposure light source.

## References

1. K. Compaan and P. Kramer, Philips Tech. Rev. 33, 178 (1973).

2. M. J. Beesley and J. G. Castledine, Appl. Opt. 9, 2720 (1970).

3. S. Middelhoek, IBM J. Res. Dev. 14, 117 (1970).

4. M. R. de Haan and C. H. F. Velzel, Philips Res. Repts. 32, 436 (1977).

5. G. Bouwhuis and J. J. M. Braat, Appl. Opt. 17, 1993 (1978).

6. C. H. F. Velzel, Appl. Opt. 17, 2029 (1978).

7. This statement is valid in the case of a simple pit pattern (Fig. 7) with steep sides. If we are concerned with rounded pits and beveled sides the model is more complicated. For exact calculations a vectorial model should be used instead of the scalar model from which Eqs. (16), (17), and (18) are derived.
