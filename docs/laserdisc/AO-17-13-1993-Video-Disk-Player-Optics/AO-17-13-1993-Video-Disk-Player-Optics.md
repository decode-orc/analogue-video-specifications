# Video disk player optics

G. Bouwhuis and J. J. M. Braat

*Applied Optics*, Vol. 17, No. 13, 1 July 1978, pp. 1993–2000

The authors are with Philips Research Laboratories, Eindhoven, The Netherlands.

Received 21 June 1977. © 1978 Optical Society of America.

The optics of a video disk player are described. The bandwidth and the playing time of a disk had been specified at 12 MHz and 30 min, respectively. A readout photodetector signal of high quality can be obtained with a well-corrected objective having a numerical aperture of at least 0.4. Some alternative readout modes and track formats are indicated. Methods for the generation of error signals for the radial and the vertical tracking are briefly discussed.

## I. Introduction

This paper describes the optical design of a video disk and the playing unit associated with it (VLP, video long play).¹

The basic specifications that have been chosen for the system are: a bandwidth of up to 12 MHz; a playing time of 30 min; and a maximum disk diameter of 30 cm. The information density on the disk surface has been fixed by these demands.

The geometrical layout of the information is specified by some additional design considerations. The TV signal is FM coded in a narrow track on the disk. The recording of one picture per revolution introduces the possibility of frozen pictures, slow motion, etc. An optical coding of the information based upon a surface relief that affects the phase of the light is favorable for the cheap, fast reproduction of disks. Finally, the information layer should be well protected against dust and scratches.

After a brief description of the transfer of the signal from camera to screen, we discuss the disk geometry and the optical signal transfer in the player. Then we give examples to show how correct radial tracking and focusing of the information can be obtained.

## II. Transmission Channel

The recording and playback of a color TV signal are represented schematically in Fig. 1. The incoming composite video signal, containing the luminance and color information according to the NTSC, PAL, or SECAM standards, together with two sound channels, has to be transferred to the TV set with an acceptable SNR (at least 40 dB measured over the 5-MHz video bandwidth) and a minimum of distortion.

In the electronic coding process the composite video signal is frequency modulated. Two sound channels are added to the FM carrier by pulse width modulation. In choosing the carrier and subcarrier frequencies it is very important to avoid harmful cross products.² The resultant rf signal is fed to a modulator which controls the power or the direction of the writing laser beam of the recorder. The laser beam is focused on a master disk, i.e., a glass disk coated with a thin layer of photoresist. The high power of the beam permits real-time recording. After a chemical treatment a mold is obtained which is used in the mass duplication of disks. At playback the recorded rf signal is transferred optically from the disk to a photodetector. After separation of the sound channels the rf signal is FM demodulated, giving the original video signal. Finally, video and sound signals are remodulated on a standard broadcast channel in the UHF band which can be connected directly to the antenna terminals of a TV receiver.

The most important element in the optical path is the readout objective. The optics also yield the servo error signals needed by the servo drivers. Attention in the first part is restricted to the properties of the rf signal; the error signals are dealt with in the second part.

## III. Optics and Disk Characteristics

The requirements imposed on the readout objective in order to attain the specified bandwidth and playing time are discussed.

The most important part of the optical system is the objective. Its modulation transfer function (MTF) sets the limits of the information density. The MTF is determined by the numerical aperture (N), the wavelength (λ), and the state of correction of the objective. Although the MTF has been defined for black-and-white line gratings³ a similar MTF may be formulated for the imaging of relief structures. In all cases the MTF is zero above the spatial cutoff frequency (fc) given by

![Fig. 1](assets/img-0.jpeg)

Fig. 1. The video signal is rf coded and sent to the recorder which produces the master disk. The duplicated disks are read by the player, and the signal is fed to the TV receiver on a standard UHF carrier.

$$f_c = 2(N/\lambda). \tag{1}$$

For a modulation depth of the rf photosignal of at least 0.05, the maximum useful spatial frequency (fmax) is lower than fc by an amount which largely depends on the state of correction of the objective.

The MTF also determines the track density (D). The maximum value of D is limited by cross talk, that is, the unwanted contribution of the neighboring tracks to the signal of the track to be read. To ensure that cross talk does not exceed -40 dB in the rf signal, calculation and experiment show that (in the case of an approximately linear MTF) D should not be chosen higher than ½fmax.

$$D \approx \frac{1}{2}f_{\max}. \tag{2}$$

With an outer disk radius of ro (145 mm) the number of tracks from the center to the rim of the disk would be No:

$$N_o = r_o D \approx \frac{1}{2}r_o f_{\max}. \tag{3}$$

It is obvious that fmax, and hence the quality of the objective, play a very important role.

In the tangential direction the bandwidth is the relevant parameter. As the upper frequency in the bandwidth B (12 MHz) should still be detectable at the innermost radius ri we find

$$r_i = B/(2\pi f_{\max}F), \tag{4}$$

where F is the number of disk revolutions per second (30 for NTSC; 25 for PAL and SECAM).

Thus a number of tracks Ni within the inner radius ri cannot be used:

$$N_i = r_i D \approx \frac{1}{2}r_i f_{\max}. \tag{5}$$

According to Eqs. (4) and (5) this lost number of tracks equals

$$N_i \approx B/(4\pi F), \tag{6}$$

which is independent of the optical system.

Combining the requirements relating to cross talk and bandwidth, we now obtain the playing time T:

$$T = (N_o - N_i)/F. \tag{7}$$

With T = 30 min we find a value of about 1150 mm⁻¹ for the spatial frequency fmax. A modulation depth of 0.05 at 1150 mm⁻¹ requires well corrected, diffraction-limited objectives with a cutoff frequency fc of about 1300 mm⁻¹. According to Eq. (1) this corresponds to a numerical aperture of at least 0.4 at the He-Ne-laser wavelength of 0.63 μm.

In practice, the demands calculated for the optics can readily be met with carefully manufactured objectives such as are used in microscopy.

The characteristics calculated are a spatial frequency up to fmax = 1150 mm⁻¹ and a track density of D = 600 mm⁻¹. This is easily achieved as the recording⁴ is performed on a professional machine under well controlled working conditions. The result is a disk of which the loss in modulation depth may be neglected with respect to the MTF of the player.

The details inscribed on the disk, however, are appreciably finer than dust, fingerprints, and scratches. Readout at the rear side through the transparent disk ensures that such dirt is far out of focus and does not seriously affect the photosignal.

### A. Transfer Function of the Player

In this section the influence of the readout optics on the rf signal is dealt with in more detail.

Figure 2 shows a schematic representation of the optical readout arrangement. An auxiliary lens L expands the laser beam in order to fill the aperture of the objective O. The primary focus P of the lens L is imaged by the objective O to a spot on the information-carrying surface of the rotating disk. After reflection and diffraction at the disk, a part of the light returns through the same arrangement into the beam splitter from where it is directed to the photodetector, which is positioned in the final image P' of the primary focus P.

![Fig. 2](assets/img-1.jpeg)

Fig. 2. (a) Optical readout scheme. The laser beam fills the objective O with the aid of the auxiliary lens L. A read spot is formed on the upper side, i.e., the information-carrying side of the disk. In the return path the beam is sent to the photodetector. The pivoting mirror M is part of a servoloop for radial tracking. The objective O is mounted in a linear motor which is part of the focus servo. (b) shows the usual track configuration; (c) shows the phase fronts of an incident plane wave and of the reflected wave in the immediate neighborhood of the disk; φ denotes the phase lag caused by a depression.

![Fig. 3](assets/img-2.jpeg)

Fig. 3. Plot of the normalized amplitude of the photosignal as a function of the spatial frequency f. Curve A corresponds to a 1-D grating. Curve B corresponds to depressions along a track of a video disk. In the latter case curve C shows the influence of defocusing through Δz of twice the depth of focus (Δz = λ/N²). For a numerical aperture N of 0.4 and a wavelength of 0.63 μm, the cutoff frequency equals 1270 mm⁻¹. The value of Δz is then 3.9 μm.

![Fig. 4](assets/img-3.jpeg)

Fig. 4. Calculated contribution of a track to the signal power as a function of the radial spot position.

The objective must be diffraction-limited. For such highly corrected lenses the MTF has been extensively studied in the case of incoherently illuminated 1-D gratings. It can be shown that the case of scanning in time with a coherent spot gives an equivalent MTF.⁵ For the video disk an extension to two dimensions and to phase structures is necessary. Calculations⁶ show that the photosignal as a function of the spatial frequency approximates to the signal from a conventional 1-D amplitude grating, even without any special means of phase structure observation other than limiting the detection aperture. The normalized amplitude of the photosignal as a function of the spatial frequency f has been plotted in Fig. 3. Curve A gives the frequency response of a 1-D amplitude grating (see Ref. 3). Curve B represents the response of periodic depressions along the track of a video disk under optimum conditions (diffraction-limited optics, no tracking errors). Measurements yield values which virtually coincide with the calculated curve B. Curve C gives an example of a nonideal case: the influence of defocusing through Δz is shown; Δz has been chosen approximately twice the depth of focus (Δz = λ/N²). Lens aberrations, such as spherical aberration, coma, and astigmatism, of the same order of magnitude as the defocusing Δz yield MTF curves similar to C. Thus defocusing and aberrations cause a considerably smaller amplitude; moreover around the rf carrier at 8.6 MHz the frequency characteristic changes drastically from outer to inner disk radius, thus disturbing the subtle balance between the power of the sidebands in the rf spectrum.

Another important aspect of the player refers to the resolution in radial direction. Figure 4 shows a plot of the relative signal power detected by the reading spot from a certain track n as a function of the distance between the center of the spot and the center of the track. As in Fig. 3, the curves B and C correspond to the diffraction-limited case and the defocused case, respectively. When reading the track (n + 1) the contribution of the neighboring track n is found to be negligible in the diffraction limit; in the defocused case C, however, this cross talk approaches the just acceptable value of -40 dB. The calculations and experiments also showed that in order to suppress cross talk the spot must be less than 0.2 μm off track.

These results, together with many supplementary calculations and experiments, confirmed that it is necessary to use well corrected optical systems which obey, for instance, Maréchal's criterion, that is, the wavefront aberrations should have a variance smaller than λ²/180.

Noise measurements with a 1-mW He-Ne laser light source showed that the noise as a function of the frequency went down in much the same way as the signal, so that the carrier-to-noise ratio was nearly constant over the full frequency range (better than 60 dB, measured over a 30-kHz bandwidth). Shot noise and thermal noise will enter appreciably into the signal when the radiance of the light source is 2 or 3 orders of magnitude lower; even in that range, however, no conventional suitable light sources exist.⁷

### B. Intermodulation

The color information is carried by the two first-order color sidebands of the FM carrier, and sound is transferred by subcarriers. Nonlinear operations in the transmission channel produce spurious cross products of these bands that show up in the spectrum of the rf signal, especially as satellites around the main carrier. In the video signal this gives rise to the phenomenon of intermodulation which disturbs picture quality. The intermodulation effects can be kept below acceptable limits by a proper spectral choice of the FM coding.²,⁸

The optical readout is one of the nonlinear operations in the channel. Nonlinearity in the transfer of spatial frequencies is generally present in optical imaging,⁹ especially in the imaging of phase structures. The basic cause is the spatially coherent illumination of the disk, together with the limited numerical aperture of the objective and the quadratic detection. The strongest satellites generated are the cross products of the main carrier and the color sidebands. From calculations and experiments, we estimate the optical contribution to these satellites in the rf signal to be more than 10 dB below the power of the color sidebands. This readout contribution to intermodulation can be largely canceled by precorrecting during recording of the master disk.

### C. Differential Readout

Instead of all the radiant energy that passes through the lens being collected on one detector without any auxiliary operation, some differential reading arrangement could be used, for instance, the Zernike phase-contrast method,¹⁰ the Nomarski shearing arrangement,¹¹ or the push-pull method.¹² In the latter arrangement the far field is sectioned in two half-circles, each with a photodetector; the difference between the photocurrents yields the required signal. A drawback of these methods is the triangular shape of the transfer function (Fig. 5), especially in our case where the spatial frequency changes by more than a factor of 2 when the disk is played back from inner to outer radius. As regards the important parameters such as cross talk, necessary numerical aperture and depth of focus, there is no marked difference between the direct and the differential readout mode, provided the geometry of the depressions has been adapted to the mode concerned. In the differential mode we expect a smaller readout contribution to intermodulation and a higher sensitivity to disk noise; experiments, however, have not definitely confirmed this up to now.

### D. Track Formats

In the foregoing sections we have described the system in which the tracks are discontinuous [Fig. 6(a)], consisting of depressions. This track format guarantees a high SNR. One disadvantage, however, is that the medium is used in a binary mode which may easily give rise to harmful cross products. For instance, a change in the mean ratio of depression length to depression pitch may cause intermodulation. In order to improve the signal it is natural to consider the possibilities of more analog track formats such as continuous tracks with depth modulation or lateral modulation. Tracks with a phase depth of π, that is, the phase of the light reflected in the track lags by π with respect to the light reflected in the neighborhood of the track, are unfavorable for depth modulation because the signal is minimum as a function of the depth around this value. Depth modulation [Fig. 6(b)] therefore has to be performed around a phase depth of π/2. This means that the signal amplitude will be much smaller.

![Fig. 5](assets/img-4.jpeg)

Fig. 5. The triangular shape of the frequency response curve in the case of differential readout (curve D). The normal curve B has been added for the sake of comparison. Each curve is shown under optimum conditions: the phase depth φ for B and D is π and π/2, respectively, and the track width is 0.5 μm and 0.7 μm, respectively.

![Fig. 6](assets/img-5.jpeg)

Fig. 6. Track formats and detector sections: (a) the usual depression track; (b) depth-modulated track; (c) width-modulated track; (d) wobbling track; (e) depression-track with a lower frequency wobble.

A disadvantage of track-width modulation [Fig. 6(c)] stems from the fact that a phase depth of π leads to a signal which is a minimum as a function of the track width not far from the working conditions. Small errors in the track width, or in the dimensions of the readout spot, may thus cause distorted signals. Width modulation at a phase depth of about π/2 requires tangential push-pull detection in which the far field is split into two parts with the separating line perpendicular to the direction of the track. The signal is rather small, and moreover this detection mode has the unfavorable frequency characteristic of curve D in Fig. 5. Normal detection, collecting all the light on one detector, would give a very small signal, for an increase of track width yields an increase in the amount of light reflected in the track and an accompanying decrease of light reflected from the surrounding surface. This means that the sum of the two waves having a mutual phase of $\pi/2$ does not change appreciably in power.

A wobbling track [Fig. 6(d)] needs a phase depth of $\pi/2$. Readout is performed in the radial push-pull mode, that is, in the far field the signal is generated from the difference between two detector halves separated by a line parallel to the track direction. Calculations and experiments indicated that the carrier-to-noise ratio can definitely be higher than 50 dB (over a 30-kHz bandwidth) while the harmonics are less than -30 dB; in this case the wobble amplitude is 0.15 $\mu$m, and the radial-tracking error does not exceed 0.05 $\mu$m. The frequency characteristic approaches the normal readout situation [Fig. 3 (Curve B)] except for the cutoff frequency, which is about 15% lower. This disadvantage is avoided in the track with depressions modulated in accordance with the luminance signal and with a wobble at a lower frequency for color or sound carriers$^{13}$ [Fig. 6(e)]. With a suitable arrangement of photodetectors in the far field it is possible to obtain signals with a low amount of intermodulation.

If the tracks do not consist of a phase structure but of a black-and-white structure, by far the most favorable format is a dotted track [similar to Fig. 6(a)]; the readout photodetector should not be sectioned.

## IV. Tracking the Information

Several tracks on the disk cross a fixed readout spot during one revolution, because of the inevitable eccentricity of the tracks with respect to the axis of rotation and the imperfect roundness of the tracks. Consequently, a servosystem, fed with an appropriate error signal, is necessary in order to adjust the position of the light spot continuously. The adjustment is effected by means of a mirror whose angular position in the radial direction is controlled by the servosystem. A precision of 0.2 $\mu$m is sufficient.

A correction must also be made for the vertical movements of the disk because they greatly exceed the depth of focus ($\approx$2 $\mu$m) of the readout spot. These movements can be minimized by using an air bearing, but the transparent layer which protects the information against dust and scratches generally makes this kind of vertical adjustment insufficient. A servosystem that focuses the laser beam on the disk surface is indispensable for obtaining an rf signal of good quality. For this the objective has been mounted in a similar way to a magnet in a loudspeaker coil in such a way that the readout spot can be prevented from going out of focus by moving the objective in the axial direction.

As regards the servosystems, we shall confine ourselves in this paper to the aspect of providing their inputs with the appropriate optical error signals. In general, it is sufficient to generate an error signal that changes its sign on crossing the equilibrium position. An acquisition range of tens of micrometers is desirable for the vertical error signal as this appreciably facilitates the startup procedure for the servosystem.

![Fig. 7](assets/img-6.jpeg)

Fig. 7. Generation of an error signal for radial tracking with the aid of a small wobble $\Delta r$ imparted to the radial spot position. The low frequency content $S(r)$ of the photosignal is thus modulated, yielding the error signal $\Delta S$ whose magnitude (with sign) is approximately linear with the deviation of the spot from the center of the track.

### A. Radial Error Signal

The average radiant energy reflected back from the disk through the objective depends on the position of the focal spot with respect to the tracks. As a function of the radial spot position $r$, the low frequency signal variations $S(r)$ of a detector that collects the energy show minima of $S_{\min}$ and maxima of $S_{\max}$, which mainly depend on the track density $D$ and the phase lag $\varphi$ in the wavefront caused by a depression. For track densities $D$ larger than $N/\lambda$, the function $S(r)$ becomes purely sinusoidal for the lens cannot transfer the higher harmonics:

$$S(r) = 1 - m \cos 2\pi r D, \tag{8}$$

where $m$ is a modulation index smaller than unity, and $m$ reaches its maximum value for a phase depth of $\pi$. Methods should now be found for the detection of the minimum $S_{\min}$ that corresponds to the position $r = 0$. It is obvious that $S(r)$ is an unfavorable function in a servoloop as it is quadratic around $r = 0$. The derivative of $S(r)$, however, is linear in $r$ in the neighborhood of $r = 0$. Approximations to generating a signal which is proportional to the derivative are found in the twin spot method,$^{14}$ now most widely used, in the wobbling spot method (Fig. 7), and the wobbling track method. The latter method is similar to the preceding one except for the wobble, which is imparted to the track at the recording stage. The radial amplitude of the wobble must be about 0.1 $\mu$m; it is synchronized to the line scanning frequency of the video signal. The photosignal will be modulated with the wobble frequency; the amplitude of this modulation is approximately proportional to the tracking error. Synchronous detection with a reference signal derived from the line scan determines the sign of the error.

When the phase depth of the structure becomes small the push-pull method¹⁵ in the far field also yields a linear error signal.

A heterodyne method,¹⁶ using the phase relations of the rf signal at various positions in the far field, is independent of the phase depth. At the rim of the far field, in a direction tangential to the tracks, two photodetectors are positioned with a small mutual radial distance. The amplitude of the rf difference signal is proportional to the sine of the normalized tracking error. The sign (polarity) of the error signal is found by multiplication with the π/2 phase-shifted rf sum signal.

With all these methods the servosystem ensures radial tracking with a precision of at least 0.1 μm.

### B. Vertical Error Signal

Many methods have been developed for the vertical probing of the disk position with a precision better than the depth of focus (≈2 μm). The methods can be divided into two groups.

(A) In deriving an error signal, no use is made of the information on the disk. The disk surface is considered to be a plane mirror. The acquisition range of these methods is large (up to 1 mm). The vertical position of the disk which yields a change in the sign of the error signal does not necessarily coincide with the best focus setting for the information: a focus offset is possible.

(B) The information recorded on the disk is used for generating an error signal. The acquisition range of these methods is small (only 1 order of magnitude larger than the depth of focus). The optimum focus setting for readout of the disk is obtained automatically. The disk can be read both in reflection and in transmission.

The corrective action of the servosystems can be accomplished with a varifocal optical element, by axially displacing the object point or by moving the objective itself as in a microscope. The latter method is the one most widely used at present.

Before giving examples of error signals from groups (A) and (B), we shall first mention an arrangement that optically compensates for vertical displacements of the disk without moving the objective.¹⁷ The method is depicted in Fig. 8. The incident beam B₁ is focused with the objective O₁ (focal distance f₁) onto a thin reflective surface V. The beam is reflected back from this surface and guided toward the top side of the surface by means of the beam splitter BS₁, the mirrors M₁ and M₂, and the beam splitter BS₂. A second objective O₂ (focal distance f₂) focuses the beam onto the top surface of V. It can now be shown that a vertical displacement Δz of the surface V (e.g., a video disk surface) does not affect the focus setting of the objective O₂ on the top surface of V, subject to the condition that the focal distance f₁ equals f₂√2. The optical information is fed out to a detector D by means of the beam splitter BS₂. Because of the severe tolerances on the optical pathlength d₁₂ this method is not very suitable for practical applications.

![Fig. 8](assets/img-7.jpeg)

Fig. 8. Self-correcting focus arrangement. In order to project a well focused spot on the information layer V with the objective O₂, independently of its vertical position z, the focal distances should satisfy the relation f₁² = 2f₂².

![Fig. 9](assets/img-8.jpeg)

Fig. 9. Focus error signal generation with an auxiliary skew beam b. The slit-detector unit D₁D₂ is axially positioned in the plane of the object spot A. A defocusing Δz of the disk leads to an imbalance in the two photosignals of D₁ and D₂.

### C. Generation of Vertical Error Signals Without Using the Information

In the methods based on the plane mirror properties of the disk, use is made of the fact that the object is finally imaged onto itself if its first image is formed in the plane of the mirror. From the many possible ways of detecting the position of the final spot image we mention those which are most commonly used, namely, the skew beam method, the astigmatic method,¹⁵,¹⁸ and the Foucault method.

In the skew beam method (Fig. 9) use is made of an auxiliary narrow beam b which passes the objective off axis. The returning beam b' hits the detector D₁ or D₂. The difference photosignal is a linear measure of the defocus around z = 0. The mounting of the slit and the detectors in one unit simplifies mechanical tolerancing. The skew beam has a very large acquisition range and senses over tens of tracks, thus producing an average which is less liable to error.

The knife-edge test of Foucault¹⁹ in its original version is not very practical because of the severe tolerance on the lateral knife-edge position. A modification is shown in Fig. 10. The beam reflected back from the disk through the objective is incident on a prism P with a large apex angle. The converging beam is refracted into two beams, each of which shows the characteristic Foucault intensity distribution as a function of the defocusing of the beam with respect to the apex of the prism. An error-signal S_EF for Δz can be obtained by adding and subtracting the detector signals as follows:

$$S_{EF} = (S_1 + S_4) - (S_2 + S_3). \tag{9}$$

Lateral displacements of the prism only lower the sensitivity of the method but do not introduce a focus offset, as they would with a knife obstruction.

In a variant of this method the prism is far in front of the image spot P' and the detector arrangement is positioned in the image plane.

The acquisition range of both methods can be 1 mm.

In the astigmatic method a cylindrical lens is inserted in the beam between the beam splitter and the final image (P' in Fig. 2). With the aid of a quadrant photodetector a signal can be derived which is approximately proportional to the difference in distance of the detector to the two astigmatic focal lines. An acquisition range of 40 μm is typical.

### D. Generation of Vertical Error Signals Using the Radio Frequency Information

The amplitude of the rf signal is a quadratic function of the defocus Δz. We therefore want to generate the derivative just as we did in the case of radial tracking.

By analogy with the radial wobbling methods, a vertical wobble can be given to the objective, and the variations in amplitude of the rf signal caused by the vertical movement of the information can be measured with respect to the focal spot. It is obvious that these variations are in phase with the driving signal on one side of the optimum focus setting, but in phase opposition on the other side of focus. Synchronous detection of the rf signal variations and the objective driver signal yields a vertical error signal. The amplitude of the vertical vibration (typically 0.1 μm) is much less than the focal depth in order to avoid intermodulation of the drive frequency with the rf signal. The acquisition range is of the order of magnitude of the focal depth of the illuminating beam (2 μm).

A high frequency vertical wobble can also be obtained by introducing a periodic vertical relief on the disk. Synchronous detection of the small rf signal amplitude variations and the reference signal provides a vertical error signal. The reference signal is present in the rf signal because the relief pattern has been given a known phase relation with the recorded information.

![Fig. 10](assets/img-9.jpeg)

Fig. 10. Focus error signal generation with a variant of the classical Foucault knife-edge test. The tolerances on the lateral position of the prism are simplified by effectively doubling the knife edge with the prism P. Moreover, this compensates considerably for unwanted inhomogeneities over the beam cross section.

Another method, analogous to the radial twin spot method, makes use of two or three spots, displaced both axially and transversely, which are projected onto the disk. The signal strength of each spot in the returning path is measured separately, and the derived error signal is fed to the servoloop.

A heterodyne method is described elsewhere.¹⁶ At the rim of the far field, in a direction tangential to the tracks, two photodetectors are positioned with a small mutual tangential distance. The amplitude of the rf difference signal is in first approximation proportional to the focus error. The sign of the error signal is found by multiplication with the π/2 phase-shifted rf sum signal of the detectors.

The acquisition range of these methods is only a few times the depth of focus.

## V. Conclusion

Video disk player optics have to be adapted to the rf electronics and the servosystems used. Well corrected optics, with a readout numerical aperture of over 0.4, are needed to fulfill the rf signal demands with regard to SNR, avoidance of cross talk from neighboring tracks, and constancy of relative sideband power from the inner to the outer part of the disk. Servosystems need linear (bipolar) error signals for radial tracking and for focusing, together with a certain acquisition range for the latter.

In the players in use, error signals for radial tracking are generated by the twin spot method as well as by the wobble method; the focus is controlled by using the skew-beam method, the astigmatic method, or the Foucault knife-edge method. In all these cases the servosystems meet the requirements for reading the rf signal under optimum conditions. Even at the inner track the SNR of the video signal is better than 40 dB.

Experience has proved that the quality standards required for color TV can be effectively attained by using the methods described.²⁰

## References

1. K. Compaan and P. Kramer, *Philips Tech. Rev.* **33**, 178 (1973).
2. M. R. de Haan, paper presented at the IERE Conference on Video and Data Recording, Birmingham (July 1976).
3. M. Born and E. Wolf, *Principles of Optics* (Pergamon, New York, 1975), Chap. 9.5.
4. B. A. J. Jacobs, *Appl. Opt.* **17**, 2001 (1978); K. D. Broadbent, *IEEE Trans. Broadcast Telev. Receivers* **20**, 338 (1974).
5. M. E. Barnett, *Optik* **38**, 585 (1973).
6. The calculations are largely based on a mathematical analysis by H. H. Hopkins, Reading, England. A recent approximative treatment by C. H. F. Velzel will be found in *Appl. Opt.* **17**, 2029 (1978).
7. J. P. J. Heemskerk, *Appl. Opt.* **17**, 2007 (1978).
8. M. R. de Haan and C. H. F. Velzel, to be published in *Philips Res. Rep.*
9. H. H. Hopkins, Proc. R. Soc. London Ser. A: **217**, 408 (1953); R. Swing and J. Clay, *J. Opt. Soc. Am.* **57**, 1180 (1967); R. Becherer and G. Parrent, *J. Opt. Soc. Am.* **57**, 1479 (1967).
10. F. Zernike, *Z. Tech. Phys.* **16**, 454 (1935).
11. G. Nomarski, *J. Phys. Rad.* **16**, 9(s) (1955).
12. G. Broussaud, E. Spitz, C. Tinet, and F. le Carvennec, *IEEE Trans. Broadcast Telev. Receivers* **BTR-20**, 332 (1974); N. Dekkers and H. de Lang, *Optik* **41**, 452 (1974).
13. J. J. M. Braat and G. Bouwhuis, *Appl. Opt.* **17**, 1993 (1978).
14. G. Bouwhuis and P. Burgstede, *Philips Tech. Rev.* **33**, 186 (1973).
15. C. Bricot, J. C. Lehureau, C. Puech, and F. le Carvennec, *IEEE Trans. Cons. Electr.* **CE-22**, 304 (1976); R. Adler, *IEEE Trans. Broadcast Telev. Receivers* **20**, 230 (1974); G. Hrbek, *J. Soc. Motion Pict. Telev. Eng.* **83**, 580 (1974).
16. J. J. M. Braat and G. Bouwhuis, *Appl. Opt.* **17**, 2013 (1978).
17. H. de Lang of this laboratory drew our attention to this method several years ago.
18. L. J. Laub, *IEEE Trans. Cons. Electr.* **CE-22**, 258 (1976).
19. L. Foucault, *Ann. Obs. Paris* **5**, 203 (1859).
20. P. W. Bögels, *IEEE Trans. Cons. Electr.* **CE-22**, 309 (1976).
