# Diffraction theory of laser read-out systems for optical video discs

H. H. Hopkins

Department of Physics, University of Reading, Reading, England

*Journal of the Optical Society of America*, Vol. 69, No. 1, January 1979, pp. 4–24

Received 19 August 1978. © 1979 Optical Society of America.

The form of discs considered has λ/4-deep pits along the track, the spacings and lengths of which are modulated. A laser beam is focused on the track by means of a high-aperture objective, and the light which is scattered back through the objective is detected. The diffraction theory of this system is treated, both for simple periodic and for more complicated forms of disc. Formulas are obtained for the fundamental and harmonics of the read-out signal. The influences of focus error and aberrations are studied, for certain cases of which numerical results are given. Also treated are cross-talk between adjacent tracks and intermodulation between the pit-spacing frequencies and those of the length modulation of the pits.

## I. INTRODUCTION

The Video Long Play (VLP) system of Philips¹,² allows the recording and reproduction of color television programs. The recording is made on a conventional size 30-cm diameter gramophone disc, and has a playing time of about 30 min. In such a system it is necessary to record a luminance signal and also chrominance and sound signals. The time-bandwidth product is thus large, and accordingly the signals must be encoded on a very small physical scale. This is achieved by using small "pits" along a spiral track in the disc and an optical read-out system, as indicated schematically in Fig. 1. The appearance of three adjacent tracks is shown schematically in Fig. 2. The repetition frequency of the pits along the track determines the luminance signal, whilst the chrominance and sound signals can be encoded as a modulation of the length of the pits. The optical read-out system is illustrated in Fig. 1.

Light from a small He-Ne laser B passes through a grating G and produces three spots of light at O. The center spot at O is imaged on the track at O', after passing through a polarizing beamsplitter P, reflection at the mirror M, and traversal of the λ/4-plate W. The role of the polarizer and λ/4-plate is two-fold: it gives an efficient use of the polarized beam of light from the laser, and also avoids feedback to the laser of light reflected from the disc at O'. With no pits on the disc all of the light is reflected back to the detector at D. If the light spot at O' falls on a pit, some light is diffracted outside the aperture of the objective and so a reduced signal is given by the detector. This signal is thereby modulated as the disc rotates, and the signal from the detector then contains the necessary frequencies for the reproduction of the picture and sound.

The two first-order diffracted beams from the grating are imaged as spots on either side of the tracks being read, as shown diagrammatically at A₁ and A₂ in Fig. 2. The light reflected from these spots falls on two additional detectors at D, and these signals are employed for tracking. If the spots move off-center, that is upwards or downwards in Fig. 2, the signal from one will increase and that from the other will decrease in strength. In the same manner the amount of undiffracted light from the read-out spot at O' will also change if it moves off-center. The study of these factors, namely the required precision of tracking and the sensitivity of the error signals from A₁ and A₂, are all made possible by the detailed diffraction analysis to be described here.

Each pit has a width of about 0.5 μm and adjacent tracks are spaced center-to-center typically by 1.7 μm. Using an objective of numerical aperture NA = 0.4 and a He-Ne laser, λ = 632.8 nm, the diameter of the Airy disc is 1.93 μm, and this size is indicated by the three circles centered on A₁, O', and A₂ in Fig. 2. The optical depth of each pit is λ/4, and thus imposes a phase change of π on light which falls inside it. In practice the sides of the pits are sloping, but this is also taken into account in the analysis to be described.

In addition to tracking errors, the signals received at the detectors will also be influenced by focus error of the objective and by its aberrations. It was the purpose of the diffraction theory of the read-out system to make possible the study of the influence of all of these factors on the detector signals. The analysis will first be developed for the special case shown in Fig. 2, in which all pits have the same length, and where the pits in adjacent tracks have no "stagger" relative to each other. It will then be indicated how the relative "staggering" of adjacent tracks and the duty cycle of length modulation of the pits may be included. The case of adjacent tracks having different repetition frequencies for the pits is also treated.

Scalar diffraction theory is employed in the analysis, and this calls for two comments. In the first place, the objective used has a numerical aperture which can be as high as 0.5. It is known, however, that the vector diffraction theory of the Airy disc gives results which do not differ very significantly from those given by the scalar theory provided the numerical aperture does not exceed about 0.5. The second consideration is that the size of detail on the video disc is of the same order of magnitude as the wavelength of the light employed. In consequence the appropriate boundary-value problem should, strictly speaking, be solved in order to find the variation of the reflection coefficient over the disc. The structure on the disc has, however, a periodic or quasi-periodic nature so that the theory given here would still apply, given only that the coefficients in the Fourier series employed are suitably changed to take account of any differences between their values given by the simpler treatment employed here and a full boundary-value calculation. Account would also need to be taken of differences between directions of polarization.

## II. COORDINATE SYSTEMS EMPLOYED

It is convenient here, as in other cases in both the geometrical and physical treatments of image formation, to use canonical coordinates³ for the object and image planes, and also for the entrance and exit pupils. In Fig. 3, (ξ,η) are real-space coordinates in the object plane at $O$, similarly $(\xi', \eta')$ are real-space coordinates for the image plane at $O'$. The incident and emergent portions of the marginal ray are shown as $OP_0$ and $P'_0O'$ respectively. The numerical apertures in the object and image spaces are respectively $(n \sin \alpha)$ and $(n' \sin \alpha')$, where $n$ and $n'$ are the refractive indices of the object and image spaces. The reduced coordinates of an object point $Q$, having real-space coordinates $(\xi, \eta)$, are defined by

![Fig. 1](assets/img-0.jpeg)

FIG. 1. Optical scanning system.

$$u = (n \sin \alpha / \lambda) \xi \quad v = (n \sin \alpha / \lambda) \eta \tag{2.1}$$

and the coordinates for an image point $Q'$, real-space coordinates $(\xi', \eta')$, are similarly defined to be

$$u' = (n' \sin \alpha' / \lambda) \xi' \quad v' = (n' \sin \alpha' / \lambda) \eta', \tag{2.2}$$

where $\lambda$ is the vacuum wavelength of the light employed. The angles $\alpha$ and $\alpha'$ are respectively negative and positive for the case shown in Fig. 3, so that $(u,v)$ and $(u',v')$ are oriented as indicated in the diagram. If $Q'$ is the geometrical image of $Q$, its coordinates are given by $\xi' = M\xi, \eta' = M\eta$, where

$$M = \eta \sin \alpha / \eta' \sin \alpha' \tag{2.3}$$

is the geometrical magnification. Thus, the geometrical image of the point $(u,v)$ has coordinates $(u' = u, v' = v)$.

The entrance and exit pupils are shown in Figs. 3 and 4 at $E$ and $E'$. The marginal ray intersects the pupil planes at $P_0$ and $P_0'$. It is, however, essential in the theory of image formation to identify the pupil surfaces with the pupil spheres, rather than the pupil planes, if Fourier transform theory is to be applied. Thus, in Fig. 4, the pupil spheres are $EBP$ and $E'B'P'$ with centers at $O$ and $O'$ respectively. Any general aperture ray, $OB \dots B'O'$, intersecting the pupil spheres in $B$ and $B'$, having real-space coordinates $(X,Y)$ and $(X',Y')$, has reduced coordinates defined by

![Fig. 2](assets/img-3.jpeg)

FIG. 2. Read-out and tracking spots.

![Fig. 3](assets/img-1.jpeg)

FIG. 3. Object and image-plane coordinates.

$$x = X/h, \quad y = Y/h,$$

$$x' = X'h', \quad y' = Y'/h', \tag{2.4}$$

so that $x^2 + y^2 = 1$ and $x'^2 + y'^2 = 1$ are the peripheries of the entrance and exit pupils.

For a system satisfying the sine condition, the angles $\theta$ and $\theta'$ in Fig. 4, which is shown in two dimensions merely for convenience, are such that

$$\sin \theta' / \sin \alpha' = \sin \theta / \sin \alpha$$

and, multiplying the two sides by $R'_0/R'_0$ and $R_0/R_0$ respectively, gives

$$X'/h' = X/h, \quad Y'/h' = Y/h \tag{2.5}$$

for any ray. Thus a ray entering with entrance pupil coordinates $(x,y)$ emerges from the point $(x' = x, y' = y)$ of the exit pupil sphere.

In the present context the use of the above canonical coordinates is important from a number of points of view. Of particular importance is their relevance to diffraction theory. Thus, if $f(x',y')$ is the distribution of complex amplitude over the pupil sphere $E'B'P'$, of Fig. 4, the complex amplitude at any point $D'$, with reduced coordinates $(u',v')$, in the diffraction image formed at $O'$, is given, apart from an irrelevant constant, very exactly by

$$U_{D'} = \exp \left[ -ik \left( \frac{\xi'^2 + \eta'^2}{2R_0^2} \right) \right] F(u',v'), \tag{2.6}$$

where

$$F(u',v') = \int_{-\infty}^{+\infty} \int_{-\infty}^{+\infty} f(x',y') \times \exp \left[ i 2\pi (u'x' + v'y') \right] dx' dy' \tag{2.7}$$

![Fig. 4](assets/img-2.jpeg)

FIG. 4. Pupil sphere coordinates.

is the Fourier transform of $f(x',y')$, and $(\xi',\eta')$ are the real-space coordinates of $D'$. In the case to be considered the exit pupil $E'$ is at infinity, so that $R_0 = \infty$ and

$$U_{D'} = F(u',v') \tag{2.8}$$

which is the basic Fourier transform relation between the aperture and the image distributions of complex amplitude. The relations (2.6) and (2.8) only hold accurately if the function $f(x',y')$ expresses the complex amplitude over the pupil sphere as a function of the rectangular coordinates $(x',y')$ of points on this sphere.

When the exit pupil is at infinity, both $h'$ and $(X',Y')$ become infinite, but the exit pupil is still the unit circle $x'^2 + y'^2 \le 1$ when the relative coordinates (2.4) are employed. It is also useful to note that the dimensionless coordinates $(u,v)$ and $(u',v')$ both have the values 0.61 corresponding to the Airy disc radii in the object and image spaces respectively, independently of the numerical aperture of the optical system and of the wavelengths of the light used.

## III. GENERAL FORMULAS FOR THE LIGHT RECEIVED BY THE DETECTOR

Light from the focal point $O$ of the laser beam, Fig. 1, will give a diverging spherical wave at the entrance pupil of the objective, but it is a wave which is inhomogeneous in real amplitude. This we shall denote by $\tau(x,y)$, where for the particular laser mode

$$\tau(x,y) = \exp[- (1/2)\sigma(x^2 + y^2)] \tag{3.1}$$

corresponding to an intensity distribution

$$I(x,y) = \exp[- \sigma(x^2 + y^2)] \tag{3.2}$$

so that the intensity at the center of the wave is normalized to unity, and

$$I_m/I_0 = \exp(- \sigma) \tag{3.3}$$

is the ratio of the intensity at the edge of the pupil to that at the midpoint. The subsequent analysis is not restricted to the above case; and accordingly the nonuniform amplitude of the wave at the entrance pupil will be denoted simply by $\tau(x,y)$. Since, for corresponding rays in the image and object spaces we have $(x' = x,y' = y)$ for the exit pupil coordinates, the real amplitude over the exit pupil sphere will be given by $\tau(x',y')$. It is assumed here that the pupil is of uniform transmittance.

If the objective has focus error and/or aberration the wavefront at the exit pupil of the objective will be specified by its wavefront aberration $W(x',y')$. The distribution of complex amplitude over the exit pupil sphere will then be given by

$$\begin{array}{l} f(x,y) = \tau(x,y) \exp[i2\pi W(x,y)] \quad (x^2 + y^2) \le 1, \\ \phantom{f(x,y)} = 0 \quad (x^2 + y^2) > 1, \end{array} \tag{3.4}$$

where the primes may be omitted since $x' = x,y' = y$ for any given ray. In (3.4) the wavefront aberration and/or focus error will be expressed using the wavelength of the light as the unit of length. With the entrance pupil at the front focus of the objective, the exit pupil is at infinity; in accordance with (2.8), the complex amplitude in the point-spread function, formed at $O'$ in Fig. 1, is given by

$$F(u',v') = \int_{-\infty}^{+\infty} \int_{-\infty}^{+\infty} f(x,y) \exp[i2\pi(u'x + v'y)] dx \, dy; \tag{3.5}$$

i.e., the Fourier transform of $f(x,y)$. This light is diffracted by the pits of the disc recording, and it is required to calculate how much of this diffracted light falls inside the exit pupil of the objective. This is the light which eventually falls on the detector at $D$ in Fig. 1.

The upper surface of the disc, $R$ in Fig. 1, is metallized. We shall assume its real amplitude reflection coefficient to be uniform and equal to unity. This last merely omits an irrelevant scaling factor. The complex amplitude reflection coefficient we shall denote by $R(u',v')$. Thus, outside a pit we shall have $R(u',v') = 1$; and inside a pit $R(u',v') = \exp[i\phi(u',v')]$, where $\phi(u',v')$ describes the phase profile of the pit. The light leaving the disc has thus a complex amplitude distribution $F(u',v')R(u',v')$; and, by the converse of (2.8), the complex amplitude diffracted back to the point $(x,y)$ of the exit pupil will be given by

$$\begin{array}{l} a'(x,y) = \int_{-\infty}^{+\infty} \int_{-\infty}^{+\infty} F(u',v')R(u',v') \\ \phantom{a'(x,y)} \times \exp[- i2\pi(u'x + v'y)] dx \, dy \end{array}$$

which is simply the (inverse) Fourier transform of the product $F(u',v')R(u',v')$. Hence

$$a'(x,y) = \int_{-\infty}^{+\infty} \int_{-\infty}^{+\infty} f(x - x',y - y')r(x',y') dx' \, dy' \tag{3.6}$$

by a standard theorem in Fourier analysis.

We shall initially assume the simple form of disc depicted in Fig. 2. The position of the disc is there shown with no tracking error and with a pit of the center track at the origin at time $t = 0$. We denote by $R_0(u',v')$ the complex reflection coefficient of the disc in this position. If $\omega$ is the angular velocity of the disc, and $a$ the radius of the given track, the disc will have moved a reduced distance

$$u = (n' \sin\alpha'/\lambda)\omega at \tag{3.7}$$

at time $t$. If there is then also a tracking error of reduced amount $v$, the complex reflection coefficient of the disc at time $t$ will be

$$R(u',v') = R_0(u' - u,v' - v), \tag{3.8}$$

where, for the case in question, the function $R_0(u',v')$ is doubly periodic with respect to the rectangular axes $(u',v')$.

Thus, if $p$ and $q$ are the reduced center-to-center separations of the pits along each track and the center-to-center spacings of the tracks respectively, the "unit cell" for $R_0(u',v')$ is the rectangle bounded by $u' = \pm p/2$, $v' = \pm q/2$ as indicated in Fig. 2. The function $R_0(u',v')$ may thus be written as a complex Fourier series,

$$\begin{array}{l} R_0(u',v') = \sum_{m=-\infty}^{+\infty} \sum_{n=-\infty}^{+\infty} R(m,n) \\ \phantom{R_0(u',v')} \times \exp\left\{i2\pi \left[\left(\frac{m}{p}\right)u' + \left(\frac{n}{q}\right)v'\right]\right\}, \tag{3.9} \end{array}$$

where

$$R(m,n) = \frac{1}{pq} \int_{-p/2}^{+p/2} \int_{-q/2}^{+q/2} R_0(u',v') \times \exp \left\{ -i2\pi \left[ \left(\frac{m}{p}\right) u' + \left(\frac{n}{q}\right) v' \right] \right\} du' dv' \quad (3.10)$$

are the coefficients. By (3.8) and (3.9) the reflection coefficient of the disc at time $t$ will be of the form

$$R(u',v') = \sum_{m=-\infty}^{+\infty} \sum_{n=-\infty}^{+\infty} \exp \left\{ -i2\pi \left[ \left(\frac{m}{p}\right) u + \left(\frac{n}{q}\right) v \right] \right\} \times R(m,n) \exp \left\{ i2\pi \left[ \left(\frac{m}{p}\right) u' + \left(\frac{n}{q}\right) v' \right] \right\}$$

whose inverse Fourier transform is

$$r(x',y') = \sum_{m=-\infty}^{+\infty} \sum_{n=-\infty}^{+\infty} \exp \left\{ -i2\pi \left[ \left(\frac{m}{p}\right) u + \left(\frac{n}{q}\right) v \right] \right\} \times R(m,n) \delta \left( x' - \frac{m}{p}, y' - \frac{n}{q} \right), \quad (3.11)$$

where $\delta(\cdot)$ is a delta function of two variables. We now substitute (3.11) in (3.6), and evaluate the integrals using the sifting property of the $\delta$ function. This gives

$$a'(x,y) = \sum_{m=-\infty}^{+\infty} \sum_{n=-\infty}^{+\infty} \exp \left\{ -i2\pi \left[ \left(\frac{m}{p}\right) u + \left(\frac{n}{q}\right) v \right] \right\} \times R(m,n) f \left( x - \frac{m}{p}, y - \frac{n}{q} \right), \quad (3.12)$$

for the complex amplitude diffracted backwards to the point $(x,y)$ of the exit pupil. The intensity falling at this point is given by the squared modulus of (3.12); that is, by

$$I(x,y) = \sum_m \sum_n \sum_{m'} \sum_{n'} \exp \left\{ -i2\pi \left[ \left(\frac{m-m'}{p}\right) u + \left(\frac{n-n'}{q}\right) v \right] \right\} \times R(m,n) R^*(m',n') f \left( x - \frac{m}{p}, y - \frac{n}{q} \right) f^* \left( x - \frac{m'}{p}, y - \frac{n'}{q} \right), \quad (3.13)$$

where $m, n, m'$, and $n'$ each take the values $0, \pm 1, \pm 2, \ldots$, and * denotes the complex conjugate.

The total light diffracted back to the detector is found by integrating $I(x,y)$ over the pupil area; that is, by

$$I = \sum_m \sum_n \sum_{m'} \sum_{n'} \exp \left\{ -i2\pi \left[ \left(\frac{m-m'}{p}\right) u + \left(\frac{n-n'}{q}\right) v \right] \right\} \times R(m,n) R^*(m',n') D(m,n;m',n'), \quad (3.14)$$

where

$$D(m,n;m',n') = \iint_{(x^2+y^2)\le 1} f \left( x - \frac{m}{p}, y - \frac{n}{q} \right) \times f^* \left( x - \frac{m'}{p}, y - \frac{n'}{q} \right) dx dy, \quad (3.15)$$

the pupil being bounded by the circle $x^2 + y^2 = 1$. It is to be noted that in (3.14) the light flux $I$ is expressed as a function of $u$ and $v$, the former of which is related to time through (3.7) whilst $v$ is the reduced magnitude of the tracking error. The ranges of values of $m, n, m'$, and $n'$ in the summations of (3.14) are restricted to those values for which the integral $D(m,n,m',n)$ of (3.15) has nonzero values. This will be considered further in the next section, in which (3.14) is used to find the dc and ac components of the detector light flux $I$ considered as a function of time.

## IV. THE FOURIER COMPONENTS OF THE TIME VARIATION OF THE LIGHT FLUX REACHING THE DETECTOR

We put in (3.14),

$$(m' - m) = \mu, \quad (n' - n) = \nu \quad (4.1)$$

and, writing $I(t)$ for $I$, we then obtain

$$I(t) = \sum_m \sum_n \sum_{\mu} \sum_{\nu} \exp \left\{ i2\pi \left[ \left(\frac{\mu}{p}\right) u + \left(\frac{\nu}{q}\right) v \right] \right\} R(m,n) \times R^*(m + \mu, n + \nu) D(m,n; m + \mu, n + \nu), \quad (4.2)$$

in which $\mu$ and $\nu$ now also take the values $0, \pm 1, \pm 2, \ldots$, subject to $D(m,n,m + \mu,n + \nu)$ being nonzero. Using (3.7) for $u$, we write

$$\omega_\mu t = 2\pi(\mu/p)u = \mu|2\pi(n' \sin\alpha'/\lambda) \omega a/p|t \quad (4.3)$$

or, since the reduced period $p$ is given by

$$p = (n' \sin\alpha'/\lambda)\xi' \quad (4.4)$$

where $\xi'$ is the real-space center-to-center distance between the pits, (4.3) gives

$$\omega_\mu = \mu|2\pi(\omega a/\xi')| = \mu\omega_1,$$

$$\omega_1 = 2\pi(\omega a/\xi'). \quad (4.5)$$

Inverting the order of the summations, (4.2) is now written

$$I(t) = \sum_\mu \left\{ \sum_\nu \sum_m \sum_n \exp[i2\pi \left(\frac{\nu}{q}\right) v] R(m,n) R^*(m + \mu, n + \nu) \times D(m,n; m + \mu, n + \nu) \right\} \exp(i\omega_\mu t) \quad (4.6)$$

which, being the integral of the squared modulus of $a'(x,y)$ in (3.12), is essentially real.

The expression (4.6), considered as a function of $t$, is the complex Fourier series representing the time-varying signal $I(t)$. If we write (4.6) as

$$I(t) = \sum_{\mu=-\infty}^{+\infty} I_\mu \exp[i\mu\omega_1 t] \quad (4.8)$$

the coefficients

$$I_\mu = \sum_\nu \sum_m \sum_n \exp \left[ i2\pi \left(\frac{\nu}{q}\right) v \right] R(m,n) R^*(m + \mu, n + \nu) \times D(m,n; m + \mu, n + \nu) \quad (4.9)$$

must be such that $I_0 = \text{real}$, and $I_{-\mu} = I_\mu^*$ for $\mu = +1, +2, +3, \ldots$, since $I(t)$ is a wholly real function. We may, therefore, write from (4.8)

$$I(t) = I_0 + \sum_{\mu=1}^{\infty} [I_\mu \exp(i\mu\omega_1 t) + I_\mu^* \exp[-i\mu\omega_1 t]]$$

and only non-negative values of $\mu$ now occur. Replacing $\mu\omega_1$ by $\omega_\mu$, this formula gives

$$I(t) = A_0 + \sum_{\mu=1}^{\infty} [A_\mu \cos(\omega_\mu t) + B_\mu \sin(\omega_\mu t)] \quad (4.10)$$

where

![Fig. 5](assets/img-4.jpeg)

FIG. 5. Region of integration for $D(m,n;m + \mu,n + \nu)$.

$$A_0 = I_0, \quad A_\mu = 2\text{Re}(I_\mu), \quad B_\mu = -2\text{Im}(I_\mu) \tag{4.11}$$

in which Re ( ) and Im ( ) denote respectively the real and imaginary parts. In (4.10) $A_0$ gives, apart from a constant factor, the dc component of the time-varying light flux falling on the detector, whilst $A_\mu, B_\mu$ (with the same constant factor omitted) give the amplitudes of the two quadrature components of the fundamental and harmonics of the ac components.

If the disc has no pits, $R_0(u',v') = 1$ and the coefficients in the Fourier series (3.9) are all zero except for $m = n = 0$, when $R(0,0) = 1$. (4.9) is then also zero except for $m = n = 0$, when it has the value

$$I_\mu = \sum_\nu \exp\left[i2\pi\left(\frac{\nu}{q}\right)v\right]R(0,0)R^*(\mu,\nu)D(0,0;\mu,\nu)$$

and, since the factor $R^*(\mu,\nu) = 0$ except when $\mu = \nu = 0$, this reduces to

$$I_0 = |R(0,0)|^2D(0,0;0,0). \tag{4.12}$$

The disc is assumed to have unit real amplitude reflection coefficient, so that, using (3.15), this expression becomes

$$I_0 = \iint_{(x^2+y^2)\le 1} |f(x,y)|^2 dx dy, \tag{4.13}$$

which is simply the total flux falling on the entrance pupil, as was to be expected. We shall divide (4.10) by this quantity in order to normalize $I(t)$ such that the detector signal is unity when there are no pits on the disc.

We shall denote the quantity (4.13) by $A$. For the present case, $|f(x,y)| = \tau(x,y)$ has the Gaussian form (3.1). The normalizing factor (4.13) is then given by

$$A = \iint_{(x^2+y^2)\le 1} \exp[-\sigma(x^2 + y^2)] dx dy,$$

which is easily integrated to give

$$A = (\pi/\sigma)[1 - \exp(-\sigma)] \tag{4.14}$$

and, after computing the coefficients $A_0, A_\mu$, and $B_\mu$ in (4.10), they have all finally to be divided by this quantity $A$ in order to give $I(t)$ in the suitably normalized form. It will be seen that, in this form, the assumption of 100% reflection coefficient for the disc is merely one of convenience, which has no influence on the normalized forms of the coefficients $A_0, A_\mu$, and $B_\mu$.

## V. FORMULAS FOR THE FOURIER COEFFICIENTS OF THE DETECTOR SIGNAL

To evaluate the Fourier coefficients it is necessary to find the real and imaginary parts of the coefficients $I_\mu$ of (4.9), in which $\nu, m$, and $n$ take the values $0, \pm 1, \pm 2, \ldots$. The ranges of values of $\mu, \nu, m$, and $n$ in the summations of (4.10) and (4.9) are determined by those values for which the integral (3.15), with $m' = m + \mu$, and $n' = n + \nu$, namely

$$D(m,n;m + \mu,n + \nu) = \iint_{x^2+y^2\le 1} f\left(x - \frac{m}{p}, y - \frac{n}{q}\right) \times f^*\left(x - \frac{m+\mu}{p}, y - \frac{n+\nu}{q}\right) dx dy, \tag{5.1}$$

has nonzero values. The region of integration for (5.1) is shown in Fig. 5. The circle (1) in the diagram is the region $x^2 + y^2 \le 1$, with center at the origin: this is the formal region of integration. However, $f(x,y) = 0$ for $x^2 + y^2 > 1$, so that the integrand in (5.1) is zero except in the region of overlap of the circles

$$(x - m/p)^2 + (y - n/q)^2 = 1 \tag{5.2}$$

and

$$[x - (m + \mu)/p]^2 + [y - (n + \nu)/q]^2 = 1 \tag{5.3}$$

with centers $C_2$ and $C_3$ at $(x = m/p, y = n/q)$ and $[x = (m + \mu)/p, y = (n + \nu)/q]$ respectively. These circles are denoted by (2) and (3) respectively in Fig. 5. The effective region of integration is thus the region common to the three circles (1), (2), and (3), which is shown shaded in the figure. Each of these circles is of unit radius.

The integrand in (5.1) is thus zero unless at least the circles (2) and (3) overlap each other; that is, we require the distance $(C_2C_3)$ to be numerically less than 2. The coordinates of $C_2$ are $x = m/p, y = n/q$, and those of $C_3$ are $x = (m + \mu)/p, y = (n + \nu)/q$: one necessary condition for $D(m,n;m + \mu,n + \nu) \neq 0$ is thus

$$(\mu/p)^2 + (\nu/q)^2 < 4 \tag{5.4}$$

and $\mu$ will have its numerically largest permissible value when $\nu = 0$. The range of values of the integer $\mu$ in (4.10) is, therefore, restricted to

$$0 \le \mu \le \mu_0, \tag{5.5}$$

where $\mu_0$ is the largest integer for which

$$\mu_0 < 2p \tag{5.6}$$

in accordance with (5.4) when $\nu = 0$.

We may note that the highest temporal frequency that can be present in the detector signal will be given by (4.3) with $\mu = 2p$. These temporal frequencies will thus never exceed the value

$$f = 2(n' \sin\alpha'/\lambda)\omega a \tag{5.7}$$

since $f = \omega_\mu/2\pi$, and $\mu$ in (4.3) may never exceed the value $2p$.

We now consider the range of values assumed by the integer $\nu$ in the summations (4.9) for the coefficients $I_\mu$, when $\mu$ has any given value. It follows at once from (5.4) that $\nu$ must lie in the range

$$- q[4 - (\mu/p)^2]^{1/2} < \nu < q[4 - (\mu/p)^2]^{1/2} \tag{5.8}$$

so that, if $\nu_0$ is the largest positive integer for which

$$\nu_0 < q[4 - (\mu/p)^2]^{1/2} \tag{5.9}$$

the values taken by $\nu$ will be

$$\nu = 0, \pm 1, \pm 2, \dots, \pm \nu_0, \tag{5.10}$$

and, for each positive value of $\nu$ there will be a corresponding negative value.

We may now write (4.10) as

$$I(t) = A_0 + \sum_{\mu=1}^{\mu_0} [A_\mu \cos(\omega_\mu t) + B_\mu \sin(\omega_\mu t)] \tag{5.11}$$

with, as in (4.4),

$$A_0 = I_0, \quad A_\mu = 2 \operatorname{Re}(I_\mu), \quad B_\mu = -2 \operatorname{Im}(I_\mu), \tag{5.12}$$

and (4.9) has the form

$$\begin{array}{l} I_\mu = \sum_m \sum_n R(m,n)R^*(m+\mu,n)D(m,n;m+\mu,n) \\ + \sum_{\nu=1}^{\nu_0} \exp\left[i2\pi\left(\frac{\nu}{q}\right)v\right] \sum_m \sum_n R(m,n)R^*(m+\mu,n+\nu) \\ \quad \times D(m,n;m+\mu,n+\nu) \\ + \sum_{\nu=1}^{\nu_0} \exp\left[-i2\pi\left(\frac{\nu}{q}\right)v\right] \sum_m \sum_n R(m,n)R^*(m+\mu,n-\nu) \\ \quad \times D(m,n;m+\mu,n-\nu), \tag{5.13} \end{array}$$

where $\mu_0$ and $\nu_0$ are given by the conditions (5.6) and (5.9) respectively. It remains to find the ranges of the inner summations in (5.13), that is, over $m$ and $n$.

We have so far used only the condition that the circles (2) and (3) overlap. Two further necessary conditions are that the circles (1) and (3), and also the circles (1) and (2), overlap; that is, that $(C_1C_3) < 2$ and $(C_1C_2) < 2$. These two conditions are

$$[(m+\mu)/p]^2 + [(n \pm \nu)/q] < 4 \tag{5.14}$$

and

$$(m/p)^2 + (n/q)^2 < 4. \tag{5.15}$$

In (5.14), $\nu = 0$ for the first series in (5.13) whilst the positive and negative signs apply to the second and third series respectively. Since $\mu$ takes only values greater than or equal to 0, the maximum numerical values of $m$ permitted by (5.14) and (5.15) will be when $(n \pm \nu) = 0$ and $n = 0$ respectively. (5.14) then gives

$$(-2p) < (m+\mu) < (+2p)$$

or

$$(-2p - \mu) < m < (2p - \mu) \tag{5.16}$$

and (5.15) similarly requires

$$-2p < m < +2p. \tag{5.17}$$

Since $\mu$ is never negative, we shall always have $(-2p) > (-2p - \mu)$ and $(2p - \mu) < 2p$. It is thus (5.17) which determines the lower limit for $m$, and (5.16) which determines the upper limit. Hence, if $m_1$ and $m_2$ are respectively the algebraically smallest and largest integers for which

$$m_1 > (-2p)$$

$$m_2 < (2p - \mu) \tag{5.18}$$

the range of values of $m$ will be

$$m_1 \le m \le m_2 \tag{5.19}$$

for all three series in (5.13).

The above considerations serve to impose necessary conditions on the values of $\mu, \nu$, and $m$. For given values of these integers, (5.14) imposes necessary conditions on the values of $n$. With the positive sign, and $\nu > 0$, (5.14) applies to the first two series in (5.13): the values of $n$ must now satisfy

$$-\left[4 - \left(\frac{m+\mu}{p}\right)^2\right]^{1/2} < \left(\frac{n+\nu}{q}\right) < +\left[4 - \left(\frac{m+\mu}{p}\right)^2\right]^{1/2};$$

that is,

$$\left\{-q\left[4 - \left(\frac{m+\mu}{p}\right)^2\right]^{1/2} - \nu\right\} < n < \left\{+q\left[4 - \left(\frac{m+\mu}{p}\right)^2\right]^{1/2} - \nu\right\}$$

and similarly (5.15) requires that

$$\left\{-q\left[4 - \left(\frac{m}{p}\right)^2\right]^{1/2}\right\} < n < \left\{+q\left[4 - \left(\frac{m}{p}\right)^2\right]^{1/2}\right\}$$

in which both $\mu$ and $\nu$ are greater than 0. Now $\mu > 0$ will make $[4 - (m+\mu)^2/p^2]^{1/2} < [4 - m^2/p^2]^{1/2}$, so that the upper limit for $n$ will always be the algebraically largest integer $n_2$ for which

$$n_2 < q[4 - [(m+\mu)/p]^2]^{1/2} - \nu, \tag{5.20}$$

but the lower limit will depend on the particular values of $\mu$ and $\nu$. We thus choose the algebraically lowest value $n_1$ such that both the conditions

$$n_1 > -q[4 - [(m+\mu)/p]^2]^{1/2} - \nu,$$

$$n_1 > -q[4 - (m/p)^2]^{1/2}, \tag{5.21}$$

are satisfied. The ranges of values of $n$ in the first and second series of (5.13) are then

$$n_1 \le n \le n_2 \tag{5.22}$$

with $n_2$ given by (5.20) and $n_1$ by one or other of the expressions in (5.21). For the special case $\mu = 0$, for example, the limits will be given by

$$n_1 > -q[4 - (m/p)^2]^{1/2}, \quad (\mu = 0) \tag{5.23}$$

$$n_2 < +q[4 - (m/p)^2]^{1/2} - \nu,$$

for the first and second series of (5.13).

The third series in (5.13) has the negative sign in (5.14). The conditions to be imposed on $n$ are now

![Fig. 6](assets/img-5.jpeg)

FIG. 6. Special case of the circles $C_1$, $C_2$, and $C_3$.

$$\left\{-q\left[4-\left(\frac{m+\mu}{p}\right)^2\right]^{1/2}+\nu\right\} \\ <n<\left\{+q\left[4-\left(\frac{m+\mu}{p}\right)^2\right]^{1/2}+\nu\right\}$$

and

$$|-q[4-(m/p)^2]^{1/2}|<n<|+q[4-(m/p)^2]^{1/2}|$$

giving for the lower limit

$$n_3>-q|4-[(m+\mu)]^2/p|^{1/2}+\nu \tag{5.24}$$

since again $\mu$ and $\nu$ are both greater than 0. The upper limit is given by the algebraically largest integer $n_4$ such that both the conditions

$$n_4<+q|4-[(m+\mu)/p]^2|^{1/2}+\nu,$$

$$n_4<+q[4-(m/p)^2]^{1/2}, \tag{5.25}$$

are satisfied and the range of values of $n$ is then

$$n_3 \le n \le n_4 \tag{5.26}$$

for the third series of (5.13). For the special case $\mu=0$, the limits will be given by

$$n_3>-q[4-(m/p)^2]^{1/2}+\nu \quad (\mu=0) \tag{5.27}$$

$$n_4<+q[4-(m/p)^2]^{1/2}$$

for the third series.

The complex coefficient $I_\mu$, given by (5.13), is now written

$$\begin{array}{l} I_\mu = \sum_{m=m_1}^{m_2} \sum_{n=n_1}^{n_2} R(m,n)R^*(m+\mu,n)D(m,n;m+\mu,n) \\ \quad + \sum_{\nu=1}^{\nu_0} \exp\left\{i2\pi\left(\frac{\nu}{q}\right)v\right\} \sum_{m=m_1}^{m_2} \sum_{n=n_1}^{n_2} R(m,n) \\ \quad \times R^*(m+\mu,n+\nu)D(m,n;m+\mu,n+\nu) \\ \quad + \sum_{\nu=1}^{\nu_0} \exp\left\{-i2\pi\left(\frac{\nu}{q}\right)v\right\} \sum_{m=m_1}^{m_2} \sum_{n=n_1}^{n_2} R(m,n) \\ \quad \times R^*(m+\mu,n-\nu)D(m,n;m+\mu,n-\nu) \tag{5.28} \end{array}$$

with $\nu_0, m_1, m_2, n_1, n_2, n_3$, and $n_4$ given by (5.9), (5.18), (5.21), (5.20), (5.24), and (5.25) respectively. Consideration of these conditions and of the different values of $\mu$ and $\nu$ shows that the maximum numbers of terms in the various summations in (5.28) are always limited by

$$(n_2-n_1+2) \le 4q+2$$

$$(n_4-n_3+2) \le 4q+2$$

$$(m_2-m_1+2) \le 4p+2 \tag{5.29}$$

so that the total number of terms is never excessively large.

It should be emphasized that the above are only necessary conditions, namely that each of the circles (1), (2), and (3) overlap the other two: they do not ensure that all three circles have a region in common. In a few instances the special case illustrated in Fig. 6 may arise, where the circles all overlap in pairs, but where there is no common overlap of the three circles. Such cases are included formally in the summations, but they are automatically excluded at the stage of numerical evaluation of the integrals $D(m,n;m+\mu,n+\nu)$.

We are now in a position to obtain explicit formulas for the coefficients $A_0, A_\mu$, and $B_\mu$, in the expression (5.11) for the time-varying light flux $I(t)$ falling on the detector. From (5.12), we have $A_0=I_0$; or, using (5.28)

$$\begin{array}{l} A_0 = \sum_{m_1}^{m_2} \sum_{n_1}^{n_2} R(m,n)R^*(m,n)D(m,n;m,n) \\ \quad + \sum_{\nu=1}^{\nu_0} \exp\left\{i2\pi\left(\frac{\nu}{q}\right)v\right\} \sum_{m_1}^{m_2} \sum_{n_1}^{n_2} R(m,n) \\ \quad \times R^*(m,n+\nu)D(m,n;m,n+\nu) \\ \quad + \sum_{\nu=1}^{\nu_0} \exp\left\{-i2\pi\left(\frac{\nu}{q}\right)v\right\} \sum_{m_1}^{m_2} \sum_{n_3}^{n_4} R(m,n) \\ \quad \times R^*(m,n-\nu)D(m,n;m,n-\nu) \tag{5.30} \end{array}$$

which, we shall now show, is always wholly real.

From the definition (3.15), we have

$$\begin{array}{l} D(m,n;m',n') = \iint_{(x^2+y^2)\le 1} f\left(x-\frac{m}{p},y-\frac{n}{q}\right) \\ \quad \times f^*\left(x-\frac{m'}{p},y-\frac{n'}{q}\right) dx\,dy, \tag{5.31} \end{array}$$

so that

$$D(m,n;m,n) = \iint_{(x^2+y^2)\le 1} \left|f\left(x-\frac{m}{p},y-\frac{n}{q}\right)\right|^2 dx\,dy$$

is wholly real. Thus, each term in the first series of (5.30) is necessarily real. In the second and third series, the ranges of the parameters $\nu$ and $m$ are identical. For the case $\mu=0$, (5.23) and (5.27) give, for the ranges of $n$,

$$\begin{array}{ll} n_1 > -q[4-(m/p)^2]^{1/2} & n_2 < +q[4-(m/p)^2]^{1/2}-\nu \\ n_3 > -q[4-(m/p)^2]^{1/2}+\nu & n_4 < +q[4-(m/p)^2]^{1/2} \end{array} \tag{5.32}$$

so that, for each term $n=\bar{n}$ in the second series there will be a term $n=(\bar{n}+\nu)$ in the third series. These corresponding terms will be

$$R(m,\bar{n})R^*(m,\bar{n}+\nu)D(m,\bar{n};m,\bar{n}+\nu)$$

and

$$R(m,\bar{n}+\nu)R^*(m,\bar{n})D(m,\bar{n}+\nu;m,\bar{n})$$

respectively. From (5.31) it is seen that

$$D(m,\bar{n} + \nu; m,\bar{n}) = D^*(m,\bar{n}; m,\bar{n} + \nu) \tag{5.33}$$

and it follows that to each term in the second series there will exist a term in the third series which is its complex conjugate. We have, therefore, shown that $A_0$ is always wholly real. (5.30) may thus be written

$$\begin{array}{l} A_0 = \sum_{m_1}^{m_2} \sum_{n_1}^{n_2} R(m,n)R^*(m,n)D(m,n;m,n) \\ \quad + 2 \operatorname{Re} \left\{ \sum_{\nu=1}^{\nu_0} \exp \left[ i 2\pi \left(\frac{\nu}{q}\right) v \right] \sum_{m_1}^{m_2} \sum_{n_1}^{n_2} R(m,n) \right. \\ \left. \quad \times R^*(m,n + \nu) D(m,n;m,n + \nu) \right\} \tag{5.34} \end{array}$$

where Re | | denotes the real part.

To separate the real and imaginary parts for use in computation, the following general notation will be used. Let

$$R(m,n) = G(m,n) + iK(m,n), \tag{5.35}$$

where $G(m,n)$ and $K(m,n)$ are the real and imaginary parts, respectively, of $R(m,n)$. We now write

$$R(m,n)R^*(m',n') = M(m,n;m',n') + iN(m,n;m',n'), \tag{5.36}$$

where

$$M(m,n;m',n') = G(m,n)G(m',n') + K(m,n)K(m',n') \tag{5.37}$$

and

$$N(m,n;m',n') = K(m,n)G(m',n') - G(m,n)K(m',n') \tag{5.38}$$

are the real and imaginary parts of the product $R(m,n)R^*(m',n')$. We shall also write

$$D(m,n;m',n') = C(m,n;m',n') + iS(m,n;m',n'), \tag{5.39}$$

where $C(\cdot)$ and $S(\cdot)$ are the real and imaginary parts respectively of the integral (5.31). For $m' = m$, $n' = n$, the imaginary parts $N(m,n;m,n)$ and $S(m,n;m,n)$ are identically zero. Substitution of (5.36) and (5.39) in (5.34) now easily gives

$$\begin{array}{l} A_0 = \sum_{m_1}^{m_2} \sum_{n_1}^{n_2} M(m,n;m,n) C(m,n;m,n) \\ \quad + 2 \sum_{\nu=1}^{\nu_0} \cos \left[ 2\pi \left(\frac{\nu}{q}\right) v \right] \sum_{m_1}^{m_2} \sum_{n_1}^{n_2} |M(m,n;m,n + \nu) \\ \quad \times C(m,n;m,n + \nu) - N(m,n;m,n + \nu)S(m,n;m,n + \nu)| \\ \quad + 2 \sum_{\nu=1}^{\nu_0} \sin \left[ 2\pi \left(\frac{\nu}{q}\right) v \right] \sum_{m_1}^{m_2} \sum_{n_1}^{n_2} |-M(m,n;m,n + \nu) \\ \quad \times S(m,n;m,n + \nu) - N(m,n;m,n + \nu)C(m,n;m,n + \nu)| \tag{5.40} \end{array}$$

for the dc component of $I(t)$.

The coefficients $A_\mu$ and $B_\mu$ of the quadrature components of the ac components are given by $2 \operatorname{Re}(I_\mu)$ and $-2 \operatorname{Im}(I_\mu)$ respectively, as in (4.11). Substitution of (5.36) and (5.39) in the formula (5.28) for $I_\mu$, gives

$$\begin{array}{l} A_\mu = 2 \sum_{m_1}^{m_2} \sum_{n_1}^{n_2} [M(m,n;m + \mu,n)C(m,n;m + \mu,n) \\ \quad - N(m,n;m + \mu,n) S(m,n;m + \mu,n)] \\ + 2 \sum_{\nu=1}^{\nu_0} \cos \left[ 2\pi \left(\frac{\nu}{q}\right) v \right] \sum_{m_1}^{m_2} \sum_{n_1}^{n_2} [M(m,n;m + \mu, n + \nu) \\ \quad \times C(m,n;m + \mu,n + \nu) - N(m,n;m + \mu,n + \nu) \\ \quad \times S(m,n;m + \mu, n + \nu)] \\ + 2 \sum_{\nu=1}^{\nu_0} \sin \left[ 2\pi \left(\frac{\nu}{q}\right) v \right] \sum_{m_1}^{m_2} \sum_{n_1}^{n_2} [-M(m,n;m + \mu, n + \nu) \\ \quad \times S(m,n;m + \mu,n + \nu) - N(m,n;m + \mu,n + \nu) \\ \quad \times C(m,n;m + \mu,n + \nu)] \\ + 2 \sum_{\nu=1}^{\nu_0} \cos \left[ 2\pi \left(\frac{\nu}{q}\right) v \right] \sum_{m_1}^{m_2} \sum_{n_1}^{n_2} [M(m,n;m + \mu,n - \nu) \\ \quad \times C(m,n;m + \mu,n - \nu)N(m,n;m + \mu,n - \nu) \\ \quad \times S(m,n;m + \mu,n - \nu)] \\ + 2 \sum_{\nu=1}^{\nu_0} \sin \left[ 2\pi \left(\frac{\nu}{q}\right) v \right] \sum_{m_1}^{m_2} \sum_{n_1}^{n_2} [M(m,n;m + \mu,n - \nu) \\ \quad \times S(m,n;m + \mu,n - \nu) + N(m,n;m + \mu,n - \nu) \\ \quad \times C(m,n;m + \nu)] \tag{5.41} \end{array}$$

for twice its real part, and

$$\begin{array}{l} B_\mu = 2 \sum_{m_1}^{m_2} \sum_{n_1}^{n_2} [-M(m,n;m + \mu,n)S(m,n;m + \mu,n) \\ \quad - N(m,n;m + \mu,n)C(m,n;m + \mu,n)] \\ + 2 \sum_{\nu=1}^{\nu_0} \cos \left[ 2\pi \left(\frac{\nu}{q}\right) v \right] \sum_{m_1}^{m_2} \sum_{n_1}^{n_2} [-M(m,n;m + \mu,n + \nu) \\ \quad \times S(m,n;m + \mu,n + \nu) - N(m,n;m + \mu,n + \nu) \\ \quad \times C(m,n;m + \mu,n + \nu)] \\ + 2 \sum_{\nu=1}^{\nu_0} \sin \left[ 2\pi \left(\frac{\nu}{q}\right) v \right] \sum_{m_1}^{m_2} \sum_{n_1}^{n_2} [-M(m,n;m + \mu,n + \nu) \\ \quad \times C(m,n;m + \mu,n + \nu) + N(m,n;m + \mu,n + \nu) \\ \quad \times S(m,n;m + \mu,n + \nu)] \\ + 2 \sum_{\nu=1}^{\nu_0} \cos \left[ 2\pi \left(\frac{\nu}{q}\right) v \right] \sum_{m_1}^{m_2} \sum_{n_1}^{n_2} [-M(m,n;m + \mu,n - \nu) \\ \quad \times S(m,n;m + \mu,n - \nu) - N(m,n;m + \mu,n - \nu) \\ \quad \times C(m,n;m + \mu,n - \nu)] \\ + 2 \sum_{\nu=1}^{\nu_0} \sin \left[ 2\pi \left(\frac{\nu}{q}\right) v \right] \sum_{m_1}^{m_2} \sum_{n_1}^{n_2} [M(m,n;m + \mu,n - \nu) \\ \quad \times C(m,n;m + \mu,n - \nu) - N(m,n;m + \mu,n - \nu) \\ \quad \times S(m,n;m + \mu,n - \nu)] \tag{5.42} \end{array}$$

for minus twice the imaginary part of $I_\mu$. In the above formulas, the quantities $M(\cdot)$ and $N(\cdot)$ depend only on the coefficients $R(m,n)$ of the complex Fourier series representing the complex amplitude reflection coefficient $R_0(u',v')$ of the disc. Also the quantities $C(\cdot)$ and $S(\cdot)$, being the real and imaginary parts of $D(\cdot)$ defined by (5.31), depend only on the real amplitude $\tau(x,y)$ of the laser beam and the aberration and/or focus error of the objective. It is accordingly convenient to condense the above notation in the following manner.

![Fig. 7](assets/img-6.jpeg)

FIG. 7. Form of each pit.

We represent the various series in (5.40), (5.41) and (5.42) by

$$P_1(\mu,\nu) = \sum_{m_1}^{m_2} \sum_{n_1}^{n_2} [M(m,n;m + \mu,n + \nu)C(m,n;m + \mu,n + \nu) - N(m,n;m + \mu,n + \nu)S(m,n;m + \mu,n + \nu)], \tag{5.43}$$

$$P_2(\mu,\nu) = \sum_{m_1}^{m_2} \sum_{n_1}^{n_2} [M(m,n;m + \mu,n + \nu)S(m,n;m + \mu,n + \nu) + N(m,n;m + \mu,n + \nu)C(m,n;m + \mu,n + \nu)], \tag{5.44}$$

and

$$Q_1(\mu,\nu) = \sum_{m_1}^{m_2} \sum_{n_0}^{n_4} [M(m,n;m + \mu,n - \nu)C(m,n;m + \mu,n - \nu) - N(m,n;m + \mu,n - \nu)S(m,n;m + \mu,n - \nu)], \tag{5.45}$$

$$Q_2(\mu,\nu) = \sum_{m_1}^{m_2} \sum_{n_3}^{n_4} [M(m,n;m + \mu,n - \nu)S(m,n;m + \mu,n - \nu) + N(m,n;m + \mu,n - \nu)C(m,n;m + \mu,n - \nu)], \tag{5.46}$$

respectively. Using this notation we now write for (5.40)

$$A_0 = P_1(0,0) + 2 \sum_{\nu=1}^{\nu_0} \left\{ P_1(0,\nu) \cos \left[ 2\pi \left( \frac{\nu}{q} \right) v \right] - P_2(0,\nu) \sin \left[ 2\pi \left( \frac{\nu}{q} \right) v \right] \right\} \tag{5.47}$$

and, similarly for (5.41),

$$A_\nu = 2P_1(\mu,0) + 2 \sum_{\nu=1}^{\nu_0} \left\{ [P_1(\mu,\nu) + Q_1(\mu,\nu)] \cos \left[ 2\pi \left( \frac{\nu}{q} \right) v \right] + [-P_2(\mu,\nu) + Q_2(\mu,\nu)] \sin \left[ 2\pi \left( \frac{\nu}{q} \right) v \right] \right\}, \tag{5.48}$$

whilst (5.42) gives

$$B_\mu = -2P_2(\mu,0) + 2 \sum_{\nu=1}^{\nu_0} \left\{ -P_2(\mu,\nu) - Q_2(\mu,\nu) \right\} \cos \left[ 2\pi \left( \frac{\nu}{q} \right) v \right] + [-P_1(\mu,\nu) + Q_1(\mu,\nu)] \sin \left[ 2\pi \left( \frac{\nu}{q} \right) v \right] \tag{5.49}$$

and the influence of tracking error may now very easily be studied, once the values of $P_1(\mu,\nu)$, $P_2(\mu,\nu)$, $Q_1(\mu,\nu)$, and $Q_2(\mu,\nu)$, are known, merely by inserting suitable values of $v$.

## VI. COMPUTING PROCEDURES

For any given disc the Fourier coefficients $R(m,n)$ are calculated, giving the real and imaginary parts $G(m,n)$ and $K(m,n)$, from which the quantities $M(m,n;m',n')$ and $N(m,n;m',n')$ defined in (5.37) and (5.38) are found. The real and imaginary parts, $C(m,n;m',n')$ and $S(m,n;m',n')$, of $D(m,n;m',n')$ defined by the integral (5.31) depend only on the aberrations and/or focus error of the objective. We shall first describe the calculation of the Fourier coefficients $R(m,n)$ of the complex reflection function of the disc, and then outline the procedure used for the evaluation of the integrals $D(m,n;m'n')$.

### A. Calculation of the Fourier coefficients R(m,n)

The formula (3.10) gives

$$R(m,n) = \frac{1}{pq} \int_{-1/2p}^{+1/2p} \int_{-1/2q}^{+1/2q} R_0(u',v') \times \exp \left\{ -i 2\pi \left[ \left( \frac{m}{p} \right) u' + \left( \frac{n}{q} \right) v' \right] \right\} du' dv' \tag{6.1}$$

for the coefficients in the Fourier series representing the complex reflection function $R_0(u',v')$ of the disc. The "unit cell" of this function is of reduced dimensions $(p,q)$, as shown in Figs. 2 and 7. To find the values of the coefficients $R(m,n)$ it is necessary to specify the form of each pit.

Arising from the production technique employed, each pit is of the general form suggested in Fig. 7: the two ends are rounded, and the side walls slope inwards. In the diagram the side walls are depicted as inclined straight sides, which meet the flat floor of each pit in a sharp angle. This is merely for the purposes of illustration, and the analysis to be described is in no way restricted to this simple form.

For the purposes of illustration we also assume here that the real amplitude reflection coefficient is the same at all points, both in the interior of the pits and on the surface of the disc, and further that the effect of a pit on the phase of the reflected light is merely to impose a phase difference corresponding to twice the optical depth. It will be appreciated that, as mentioned in the introduction, a full boundary-value solution of the problem would merely alter the values of the Fourier coefficients, but the general analysis would no way be invalidated.

We regard each pit as composed of a rectangle, of reduced length $\beta$ and reduced width $\gamma$, together with two semicircles of radius $(1/2)\gamma$ as indicated in Fig. 7. For pits of different lengths it is merely the length $\beta$ of the rectangular portion which changes; and it is, accordingly, useful to compute the coefficients $R(m,n)$ in such a way that the dependence on $\beta$ is isolated from those factors which remain unchanged.

It is of importance to note that in all cases the pits have symmetry about the $u'$ and $v'$ axes: that is $R_0(-u',v') = R_0(u',v')$ and $R_0(u',-v') = R_0(u',v')$. It then follows from (6.1) that

$$R(-m,n) = R(m,n),$$

$$R(m,-n) = R(m,n), \tag{6.2}$$

$$R(-m,-n) = R(m,n),$$

so that it is only necessary to tabulate $R(m,n)$ for the values $m = 0, +1, +2, \ldots, m_2$ and $n = 0, +1, +2, \ldots, n_2$ where $m_2$ and $n_2$ are respectively the values of $m_2$ and $n_2$ defined by (5.18) with $\mu = 0$ and by (5.20) with $m = \mu = \nu = 0$. By (5.25) with $m = 0$ the maximum value of $n_4$ is never greater than that of $n_2$. There will thus be no more than $2p$ values of $m$ and so no more than $2q$ values for $n$.

For the moment, and for later reference, we shall regard $R_0(u',v')$ as zero outside the unit cell at the origin, and then denote it by $R_{00}(u',v')$. The inverse Fourier transform of this function is

$$r_{00}(x',y') = \int_{-1/2p}^{+1/2p} \int_{-1/2q}^{+1/2q} R_{00}(u',v') \times \exp[-i2\pi(x'u' + y'v')] \, du' \, dv' \tag{6.3}$$

and comparison with (6.1) then shows that

$$R(m,n) = (1/pq)r_{00}(m/p,n/q) \tag{6.4}$$

gives the Fourier coefficients of the reflection function for the whole disc.

We now let the unit cell be divided into the four regions $R_1$, $R_2$, $R_3$, and $R_4$ shown in Fig. 7. If $R_1(u',v')$, $R_2(u',v')$, $R_3(u',v')$, and $R_4(u',v')$, are the complex reflection functions for each of these regions, we have

$$R_{00}(u',v') = R_1(u',v') + R_2(u',v') + R_3(u',v') + R_4(u',v') \tag{6.5}$$

for the whole region of the unit cell. To deal with $R_3(u',v')$ and $R_4(u',v')$, relating to the semicircular regions $R_3$ and $R_4$, we consider first the region $R_5$ shown at (a) in Fig. 7. If $R_3(u',v')$ is the reflection function for $R_5$, we shall have in place of (6.5)

$$R_{00}(u',v') = R_1(u',v') + R_2(u',v') + R_5(u' - \beta/2, v') + R_5(-u' - \beta/2, v'), \tag{6.6}$$

and it remains to specify $R_1(u',v')$, $R_2(u',v')$, and $R_5(u',v')$.

Let the following "window" functions be defined:

$$G_1(u';p) = 1, \quad |u'| \le (1/2)p \tag{6.8}$$

$$0, \quad |u'| > (1/2)p$$

$$G_2(u',v';\gamma) = 1, \quad u' \ge 0; (u'^2 + v'^2) \le (\gamma/2)^2 \tag{6.9}$$

$$= 0, \quad u' < 0; (u'^2 + v'^2) > (\gamma/2)^2$$

so that $G_2(u',v';\gamma) = 1$ inside the region $R_5$ and is zero outside this region. In terms of (6.8) and (6.9) we may write

$$R_1(u',v') = G_1(u';p)G_1(v';q) - G_1(u';\beta)G_1(v';\gamma) - G_2(u' - \beta/2, v';\gamma) - G_2(-u' - \beta/2, v';\gamma), \tag{6.10}$$

which is equal to 1 for all points of the unit cell excluding the region occupied by the pit.

If $H(v')$ is the "phase-profile" across the rectangular region of the pit, the reflection function for this region is

$$R_2(u',v') = G_1(u';\beta)G_1(v';\gamma) \exp[iH(v')], \tag{6.11}$$

where, it should be noted, $H(v')$ is twice the phase depth of the pit. In a similar manner

$$R_5(u',v') = G_2(u',v';\gamma) \exp[iH[(u'^2 + v'^2)^{1/2}]] \tag{6.12}$$

gives the reflection function for the region $R_5$ of Fig. 7(a).

Using (6.10), (6.11), and (6.12) in (6.6), the reflection function for the whole unit cell becomes

$$R_{00}(u',v') = G_1(u';p)G_1(v';q) + G_1(u';\beta)G_1(v';\gamma)|\exp[iH(v')] - 1| + G_2(u' - \beta/2, v';\gamma)|\exp[iH[(u' - \beta/2)^2 + v'^2]| - 1| + G_2(-u' - \beta/2, v';\gamma)|\exp[iH(V(-u' - \beta/2)^2 + v'^2]| - 1) \tag{6.13}$$

whose inverse Fourier transform is given by

$$r_{00}(x',y') = [\sin(\pi px')/\pi x'][\sin(\pi qy')/\pi y'] + [\sin(\pi \beta x')/\pi x'] I_1(y';\gamma) + \exp(-i\pi \beta x')I_2(x',y';\gamma) + \exp(+i\pi \beta x')I_2(-x',y';\gamma), \tag{6.14}$$

where

$$I_1(y';\gamma) = \int_{-\gamma/2}^{+\gamma/2} \exp[iH(v')]\exp|-i2\pi y'v'| \, dv' \tag{6.15}$$

and

$$I_2(x',y';\gamma) = \iint_{R_5} [\exp[iH[u'^2 + v'^2]^{1/2}] - 1] \times \exp|-i2\pi(u'x' + v'y')| \, du' \, dv' \tag{6.16}$$

in which $R_5$ is the region shown in Fig. 7(a). Using polar coordinates $(\rho', \theta')$, with origin at $O_5$, (6.16) becomes

$$I_2(x',y';\gamma) = \int_0^{\gamma/2} \int_{\pi/2}^{+\pi/2} |\exp[iH(\rho')]| - 1| \times \exp[-i2\pi(x'\rho'\cos\theta' + y'\rho'\sin\theta')]p \, d\rho' \, d\theta', \tag{6.17}$$

which, like the integral $I_1(y';\gamma)$, depends only on the width of the pit and the phase profile across it.

Both $I_1(y';\gamma)$ and $I_2(x',y';\gamma)$ are thus quite independent of the length of the pit, and also do not depend on the spacings $p$ and $q$ of the pits and tracks respectively. (6.14) is usefully written

$$r_{00}(x',y') = [\sin(\pi px')/\pi x'] [\sin(\pi qy')/\pi y'] + \left[\frac{i}{(2\pi x')} I_1(y';\gamma) + I_2(x',y';\gamma)\right] \exp(-i\pi \beta x') + \left[\frac{-i}{(2\pi x')} I_1(y';\gamma) + I_2(x',y';\gamma)\right] \exp(+i\pi \beta x'), \tag{6.18}$$

where the dependence on $\beta$ is now determined solely by the two exponential functions. For the present case of a simply periodic disc, the Fourier coefficients of the reflection function for the whole disc are given by (6.4): that is, putting $x' = m/p$ and $y' = n/q$ in (6.18),

$$R(m,n) = \frac{\sin(\pi m)}{\pi m} \frac{\sin(\pi n)}{\pi n} + \left[\left(\frac{i}{2\pi mq}\right) I_1\left(\frac{n}{q};\gamma\right) + \left(\frac{1}{pq}\right) I_2\left(\frac{m}{p}, \frac{n}{q};\gamma\right)\right] \times \exp\left[-i\pi\left(\frac{m}{p}\right)\beta\right] + \left[\left(\frac{-i}{2\pi mq}\right) I_1\left(\frac{n}{q};\gamma\right) + \left(\frac{1}{pq}\right) I_2\left(-\frac{m}{p}, \frac{n}{q};\gamma\right)\right] \exp\left[+i\pi\left(\frac{m}{p}\right)\beta\right], \tag{6.19}$$

the first term of which is zero except for $m = n = 0$ when it has the value +1. The integrals $I_1(n/q;\gamma)$ and $I_2(m/p,n/q;\gamma)$ may be evaluated numerically using (6.15) and (6.17) for any given form of the phase profile $H(v')$ and pit width $\gamma$; $R(m,n)$ is then found for any value of $\beta$ using (6.19). In this manner the values of the real and imaginary parts are found and tabulated for the requisite values of $m$ and $n$.

### B. Evaluation of the integrals D(m,n;m′,n′)

The integrals to be evaluated are of the form (5.31), namely

$$\begin{array}{l} D(m,n;m',n') = \iint_{(x^2+y^2)\le 1} \\ \quad \times f\left(x - \frac{m}{p}, y - \frac{n}{q}\right) f^*\left(x - \frac{m'}{p}, y - \frac{n'}{q}\right) dx dy \tag{6.20} \end{array}$$

with, from (3.4)

$$\begin{array}{l} f(x,y) = \tau(x,y) \exp[i2\pi W(x,y)], \quad (x^2+y^2) \le 1 \\ \quad = 0 \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \tag{6.21} \end{array}$$

and for $m' = m + \mu, n' = n \pm \nu$, where $\mu$ and $\nu$ take the non-negative values 0, 1, 2, . . . . The function $\tau(x,y)$ is of the form (3.1), namely

$$\tau(x,y) = \exp[-(\sigma/2)(x^2+y^2)] \tag{6.22}$$

and describes the variation of real amplitude over the incident laser beam.

It simplifies the tabulation of the integrand, and also reduces the numerical work, if the origin in (6.20) is moved to the point ($x = m/p, y = n/y$). The integral then becomes, with $m' = m + \mu, n' = n \pm \nu$,

$$\begin{array}{l} D(m,n;m + \mu, n \pm \nu) = \iint_{(x-m/p)^2+(y-n/q)^2\le 1} \\ \quad \times f(x,y) f^*\left(x - \frac{\mu}{p}, y \pm \frac{\nu}{q}\right) dx dy \tag{6.23} \end{array}$$

and the regions of integration are now those shown shaded in Fig. 8. For the numerical integration the values of the integrand are tabulated at a suitable set of mesh-points in the circle $x^2 + y^2 = 1$: this is the base tabulation.

The regions of integration shown in Figs. 8(a) and 8(b) are for the cases $D(m,n;m + \mu, n + \nu)$ and $D(m,n;m + \mu, n - \nu)$ respectively. Only positive or zero values of $\mu$ and $\nu$ occur. The three circles, with centers $C_1, C_2$, and $C_3$, correspond to those of Fig. 5. $C_1$ now has coordinates ($x = m/p, y = n/q$); and $C_3$ has coordinates ($x = \mu/p, y = \nu/q$). Thus, for any given values of $(\mu,\nu)$ the region of summation includes only points in the region of overlap of the circles (2) and (3), and the integrand in (6.23), that is

![Fig. 8](assets/img-7.jpeg)

FIG. 8. Regions of integration for (a) $D(m,n;m + \mu, n + \nu)$ and (b) $D(m,n;m + \mu, n - \nu)$.

![Fig. 9](assets/img-8.jpeg)

FIG. 9. Mesh points for the base tabulation.

$$f(x,y) f^*(x - \mu/p, y - \nu/q)$$

has therefore to be subtabulated only at points in this region, no matter what the values of m and n.

It is convenient to employ polar coordinates for (6.23). We use $(r,\phi)$, where $\phi = 0$ is along the positive $y$ axis and $\phi$ increases in a clockwise direction. Thus $(r_j, \phi_k)$ are the polar coordinates of the point $P_{jk}$ in Fig. 9. Using these coordinates we have, for (6.23),

$$D(m,n;m + \mu, n \pm \nu) = \iint_D f(r,\varphi) f^*(r',\varphi') r dr d\phi, \tag{6.24}$$

where $D$ denotes the region of integration, and $(r',\phi')$ are the polar coordinates corresponding to the rectangular coordinates ($x - \mu/p, y \mp \nu/q$); that is,

$$r' = |[(r \sin\phi - \mu/p)^2 + (r \cos\alpha \mp \nu/q)^2]|^{1/2}, \tag{6.25}$$

$$\cos\phi' = \frac{r \cos\phi \mp (\nu/q)}{r'}$$

give the values of $(r',\phi')$ for $f^*(r',\phi')$ corresponding to any values of $(r,\phi)$ in $f(r,\phi)$.

Writing (6.21) and (6.22) in polar coordinates gives

$$f(r,\phi) = \exp[-\sigma/2)r^2] \exp[i2\pi W(r,\varphi)], \tag{6.26}$$

where the wave front aberration, $W(r,\phi)$, is a function of the variables in the combinations $r^2$ and $r \cos\phi$. For an off-axis image formed by a microscope objective, a typical form of $W(r,\phi)$ will be

$$\begin{array}{l} W(r,\phi) = (W_{20}r^2 + W_{22}r^2 \cos^2\varphi) + (W_{40}r^6 \\ \quad + W_{60}r^6 + W_{80}r^8 + W_{100}r^{10}) + (W_{31}r^3 \cos\phi + W_{51}r^5 \cos\varphi \\ \quad + W_{71}r^7 \cos\varphi + W_{91}n^9 \cos\varphi), \tag{6.27} \end{array}$$

where $W_{20}$ represents the focal shift from the chosen plane of focus to the sagittal focal line, $W_{22}$ is the focal shift between the sagittal and tangential focal lines, and the next two brackets represent different orders of spherical aberration and coma respectively.

For the purpose of numerical integration the variables ($t = r^2, \phi$) will be used. We then have, for (6.24)

$$D(m,n;m + \mu,n \pm \nu) = \frac{1}{2} \iint_D f(t,\varphi)f^*(t',\varphi') \, dt \, d\phi, \tag{6.28}$$

where, from (6.25),

$$r' = [(\sqrt{t} \sin\varphi - \mu/p)^2 + (\sqrt{t} \cos\phi - \nu/q)^2]^{1/2},$$

$$\cos\phi' = \frac{\sqrt{t} \cos\phi + (\nu/q)}{r'}, \tag{6.29}$$

for any given values of $(\mu,\nu)$. We also have, for (6.26),

$$f(t,\phi) = \exp[-(1/2)\sigma t] \exp[-i2\pi W(\sqrt{t},\phi)], \tag{6.30}$$

whilst the wave-front aberration, (6.27), is written

$$W(t,\varphi) = U(t,\varphi) + V(t,\varphi),$$

where

$$\begin{array}{l} U(t,\varphi) = W_{20}t + W_{22}t \cos^2\phi + W_{40}t^2 + W_{60}t^3 \\ \quad + W_{80}t^4 + W_{100}t^5 \tag{6.31} \end{array}$$

and

$$V(t,\varphi) = (W_{31}t + W_{51}t^2 + W_{71}t^3 + W_{91}t^4)\sqrt{t} \cos\phi \tag{6.32}$$

are, respectively, the even and odd parts of the wave front aberration.

Because of the form of $f(t,\phi)$ the quantities

$$T(t) = \exp[-(\sigma/2)t]$$

$$\Phi(t,\varphi) = 2\pi W(t,\varphi) = 2\pi U(t,\varphi) + 2\pi V(t,\varphi) \tag{6.33}$$

need to be tabulated only in the first quadrant. This is divided into $K$ equal sectors and by $J$ circles equally spaced in $t = r^2$. The coordinates of the center of the mesh point $P_{jk}$, Fig. 9, are then

$$t_j = 1 - (2j - 1)/2J, \tag{6.34}$$

$$\varphi_k = [(2k - 1)/4K]\pi,$$

$j = 1$ being the outermost annulus bounded by the pupil periphery $t = 1$. The mesh points in other quadrants are labeled as shown in Fig. 9, and the values of $\Phi(t,\phi)$ in the other quadrants are given by the rules

$$\Phi(t_j, \phi_{2K-k}) = 2\pi U(t_j, \phi_k) - 2\pi V(t_j, \phi_k),$$

$$\Phi(t_j, \phi_{2K+k}) = 2\pi U(t_j, \varphi_k) - 2\pi V(t_j, \varphi_k), \tag{6.35}$$

$$\Phi(t_j, \phi_{4K-k}) = 2\pi U(t_j, \phi_k) + 2\pi V(t_j, \varphi_k),$$

for any value of $j$ and for $1 \le k \le K$. These rules follow from the forms of the dependence of $U(t,\phi)$ and $V(t,\phi)$ on $\phi$.

With the particular form of mesh employed, the mesh elements all have the same area

$$\delta D = \pi/(2JK) \tag{6.36}$$

and the value of the integral (6.28) is then approximated by the sum

$$\begin{array}{l} D(m,n;m + \mu,n \pm \nu) = D \left[ \frac{1}{D} \sum_j \sum_k T(t_j)T(t'_j). \right. \\ \quad \times \exp[i[\Phi(t_j, \phi_k) - \Phi(t'_j, \phi'_k)]] \left| \frac{\pi}{2JK} \right], \tag{6.37} \end{array}$$

where each factor in the integrand has been written using (6.33), and the values of $(t'_j, \phi'_k)$ are related to those of $(t_j, \phi_k)$ by means of (6.29). The summations extend over all mesh elements whose midpoints fall in the region of overlap, if any, of the three circles (1), (2), and (3). The quantity $D$ is the area of this region of overlap, so that the quantity in square brackets in (6.37) represents the mean value of the integrand over this region. Thus if $N$ is the total number of such mesh elements, $D = N\delta D = N\pi/2JK$ is the area of the region covered by the mesh elements, which will not coincide exactly with the boundary of the region of overlap. We, therefore, write (6.37) as

$$\begin{array}{l} D(m,n;m + \mu,n \pm \nu) = D \left[ \frac{1}{N} \sum_j \sum_k T(t_j)T(t'_j). \right. \\ \quad \times \exp[i[\Phi(t_j, \phi_k) - \Phi(t'_j, \phi_k')]] \tag{6.38} \end{array}$$

and the area $D$ may be found exactly, so that any error lies only in the difference between the mean value of the integrand over the approximation to the region $D$ and its value for the exact region. The values of $\Phi(t_j, \phi_k)$ and $T(t_j)$ are given directly by the base tabulation, whilst those of $T(t'_j)$ and $\Phi(t'_j, \phi'_k)$ are found by linear interpolation between adjacent points in the base tabulation.

### C. Computation of the Fourier coefficients A₀, A_μ, and B_μ of the detector signal

These Fourier coefficients are given by (5.47), (5.48), and (5.49), and each requires the evaluation of the series, $P_1(\mu,\nu)$, $P_2(\mu,\nu)$, $Q_1(\mu,\nu)$, and $Q_2(\mu,\nu)$ for the given value of $\mu$ and the appropriate range of values $\nu = 0, 1, 2, \dots, \nu_0$. For each value of $\nu$ there will be ranges of $m$ and $n$ as specified earlier. The subtabulation described in the previous section is carried out for each value of $\nu$ in turn, and for each $\nu$ the set of different values of $m$ and $n$ give different centers for the circle $C_1$ in Fig. 8, and thus different ranges of $(j,k)$ in the sum (6.38). In this manner the real and imaginary parts, $C(m,n;m + \mu,n \pm \nu)$ and $S(m,n;m + \mu,n \pm \nu)$, of $D(m,n;m + \mu,n \pm \nu)$ are calculated. The corresponding values of the real and imaginary parts, $M(m,n;m + \mu,n \pm \nu)$ and $N(m,n;m + \mu,n \pm \nu)$, of the product $R(m,n)R^*(m + \mu,n \pm \nu)$ are then found using the tabulated values of $G(m,n)$ and $K(m,n)$ in (5.37) and (5.38).

In the above manner, the values of the coefficients $P_1(\mu,\nu)$, $P_2(\mu,\nu)$, $Q_1(\mu,\nu)$, and $Q_2(\mu,\nu)$ are easily obtained, whence $A_0$, $A_\mu$, and $B_\mu$ are found as simple functions of the tracking error $v$ by (5.47), (5.48), and (5.49), respectively.

## VII. THE CASE OF OFF-AXIS BEAMS

The above treatment has assumed the entrance pupil of the objective in Fig. 1 to be at the front focal plane of the objective, and also that the incident laser beam enters along the optical axis. If these conditions are not satisfied it requires only simple modifications to the above formulas.

In Fig. 10 the entrance pupil has its axial point at $E$, and the central ray from the extra-axial object point $Q$ is $QE$. This ray meets the image plane $OQ'$ at $Q$ and the ray has non-normal incidence when $E$ is not at the front focal plane of the objective, which is represented in Fig. 10 by its principal planes $H$ and $H'$. The ray reflected at $Q'$ returns to give an image of the pupil at $\hat{E}$, and then cuts the entrance pupil at $\overline{E}$. The zero-order undiffracted beam thus focuses at $\hat{E}$, and proceeds to $\overline{E}$ where the limiting aperture is a circle of center $E$.

![Fig. 10](assets/img-9.jpeg)

FIG. 10. Ray paths for the general case.

Let $\overline{E}$ have real-space coordinates $(\overline{X}, \overline{Y})$, and let $h$ be the radius of the entrance pupil as in Fig. 4. If we note that the ray from $O$ through $P_0$ returns after reflection at $O'$ to cut the entrance pupil plane at $\hat{P}_0$, we see that the normalizing radius is $-h$, and

$$\overline{x} = -\overline{X}/h, \quad \overline{y} = -\overline{Y}/h \tag{7.1}$$

are the reduced coordinates of the point $\overline{E}$ of the ray returned from $Q'$. The returned diffracted distribution of light at the pupil plane $E$ is centered in the point $\overline{E}$, so we have the same situation as moving the center of the circular aperture $E$ to the point $(-\overline{x}, -\overline{y})$ and the integrals $D(m,n;m + \mu, n \pm \nu)$ of (6.20) then become

$$\begin{array}{l} D(m,n;m + \mu, n \pm \nu) \\ = \iint_{(x-\bar{x})^2+(y-\bar{y})^2 \le 1} f\left(x - \frac{m}{p}, y - \frac{n}{q}\right) \\ \quad \times f^*\left(x - \frac{m + \mu}{p}, y - \frac{n \pm \nu}{q}\right) dx dy, \end{array}$$

or, shifting the origin to $(x = m/p, y = n/q)$,

$$D(m,n;m + \mu, n \pm \nu)$$

$$= \iint f(x,y)f^*\left(x - \frac{\mu}{p}, y - \frac{\pm \nu}{q}\right) dx dy,$$

$$\left[x - \left(\frac{m}{p} - \overline{x}\right)\right]^2 + \left[y - \left(\frac{n}{q} - \overline{y}\right)\right]^2 \le 1, \tag{7.2}$$

so that the only effect is that the circle (1) now has its center at the point $(x = m/p - \overline{x}, y = n/q - \overline{y})$. Apart from this the evaluation of the integrals is exactly as described above.

If the laser beam focuses at $Q$, but is not aimed symmetrically at the pupil, the axis ray of the beam will cut the pupil at a point such as $E_0$ in Fig. 10. If this point has reduced coordinates

$$x_0 = X_0/h \quad y_0 = Y_0/h \tag{7.3}$$

the factor $\tau(x,y)$ in the function $f(x,y)$ has to be written

$$\tau(x,y) = \exp[-(1/2)\sigma[(x - x_0)^2 + (y - y_0)^2]] \tag{7.4}$$

in place of (3.1), and the previous analysis then applies without change.

## VIII. MORE COMPLICATED FORMS OF DISC: INTERMODULATION AND CROSS-TALK

The first arrangement of pits to be considered here is shown in Fig. 11, in which the tracks are numbered $n = 0, \pm 1, \pm 2, \ldots$, and the pits along each track have the numbers $m = 0, \pm 1, \pm 2, \ldots$. In each track the center-to-center separation between adjacent pits is constant, with reduced value $p$. The tracks are "staggered" in the sense that the center points of corresponding pits in adjacent tracks are relatively displaced along the direction of $u'$. The track $n$ is thus the same as the track $n = 0$ but displaced by $ns$ where $s$ is the reduced value of the stagger.

In each track the pit length is modulated, and such that the $m$th pit of each track has a reduced length $\beta_m$ for the rectangular portion of the pit. For the central track $n = 0$, the $m$th pit has coordinate $u' = mp$ and its length parameter is taken to have the form

$$\beta_m = \beta[1 + M \cos(2\pi mp/P)], \tag{8.1}$$

where $\beta$ is the mean value, $M$ is the amplitude of modulation of $\beta$, and $P$ is the reduced period of this duty cycle.

It will be shown that the preceding analysis for the case of the simply periodic disc of Fig. 2 is readily adapted to the form of disc shown in Fig. 11. We let $\hat{R}_{00}(u',v')$ be the reflection function for the $m$th pit of the central track, $n = 0$, with the origin taken at the midpoint ($u' = mp, v' = 0$) of this pit. We define $\hat{R}_{00}(u',v')$ to be zero outside the region of the pit. The reflection function for the pits of the central track when the origin is taken to be at the midpoint of the pit $m = 0$, is then given by

$$\sum_{m=-\infty}^{+\infty} \hat{R}_{00}(u' - mp, v') \tag{8.2}$$

and the $n$th track will be of the form

$$\sum_{m=-\infty}^{+\infty} \hat{R}_{00}(u' - mp - ns, v' - nq) \tag{8.3}$$

since the $n$th track is merely the track $n = 0$ displaced a distance $ns$ along $u'$ and $nq$ along $v'$, where $q$ is the reduced spacing of the tracks. The reflection function for the whole disc is obtained by summing the expression (8.3) over $n$; that is,

![Fig. 11](assets/img-10.jpeg)

FIG. 11. Disc with staggered tracks and length-modulated pits.

$$\hat{R}_0(u', v') = \sum_{m=-\infty}^{+\infty} \sum_{n=-\infty}^{+\infty} \hat{R}_{00}(u' - mp - ns, v' - nq) \tag{8.4}$$

is the reflection function when the center of the pit $m = 0$ of the track $n = 0$ is at the origin. That is, $R_0(u', v')$ corresponds to the reflection function $R_0(u', v')$ for the simply periodic track of the earlier analysis.

As before, we need to find the inverse Fourier transform of $\hat{R}_0(u', v')$. Using (8.4), this is given by

$$\hat{r}_0(x', y') = \iint_{-\infty}^{+\infty} \sum_{m=-\infty}^{+\infty} \sum_{n=-\infty}^{+\infty} \hat{R}_{00}(u' - mp - ns, v' - nq) \times \exp[-i2\pi(u'x' + v'y')] \, du' \, dv'$$

or, with $u' - mp - ns = \alpha, v' - nq = \beta$,

$$\hat{r}_0(x', y') = \sum_{m=-\infty}^{+\infty} \sum_{n=-\infty}^{+\infty} \iint_{-\infty}^{+\infty} \hat{R}_{00}(\alpha, \beta) \times \exp[-i2\pi(\alpha x' + \beta y')] \, d\alpha \, d\beta \times \exp[-i2\pi[(mp + ns)x' + nqy')];$$

that is,

$$\hat{r}_0(x', y') = \sum_{m=-\infty}^{+\infty} \sum_{n=-\infty}^{+\infty} \hat{r}_{00}(x', y') \times \exp[-i2\pi[m(px') + n(qy' + sx')]], \tag{8.5}$$

where $\hat{r}_{00}(x', y')$ is the inverse Fourier transform of the function $\hat{R}_{00}(u', v')$.

The function $\hat{R}_{00}(u', v')$ is identical with the function $R_{00}(u', v')$ of the earlier analysis in Sec. VI, except that $\beta$ is now replaced by the form (8.1). Thus, using this in (6.18), we obtain

$$\hat{r}_{00}(x', y') = E_1(x', y') + E_2(x', y') \times \exp[-i\pi\beta[1 + M \cos(2\pi mp/p)]x'] + E_3(x', y')\exp[+i\pi\beta[1 + M \cos(2\pi mp/p)]x'], \tag{8.6}$$

where

$$E_1(x', y') = [\sin(\pi px')/(\pi x')][\sin(\pi qy')/(\pi y')], \quad E_2(x', y') = (i/2\pi x')I_1(y'; \gamma) + I_2(x', y'; \gamma), \tag{8.7}$$

$$E_3(x', y') = -(i/2\pi x')I_1(y'; \gamma) + I_2(-x', y'; \gamma),$$

denote the expressions occurring in (6.18).

Using the expansion

$$\exp(\pm ir \cos\phi) = \sum_{r=-\infty}^{+\infty} (\pm i)^r J_r(r) \exp(\pm ir\phi), \tag{8.8}$$

where $J_r(z)$ denotes the Bessel function of the first kind of order $r$, (8.6) may be written

$$\hat{r}_{00}(x', y') = E_1(x', y') + E_2(x', y') \exp(-i\pi\beta x') \times \sum_{r=-\infty}^{+\infty} (-i)^r J_r(\pi\beta M x') \exp\left[-ir\left(\frac{2\pi mp}{p}\right)\right] + E_3(x', y') \exp(+i\pi\beta x') \times \sum_{r=-\infty}^{+\infty} (+i)^r J_r(\pi\beta M x') \exp\left[+ir\left(\frac{2\pi mp}{p}\right)\right], \tag{8.9}$$

which reduces to $r_{00}(x', y')$ of (6.18) if $M = 0$.

Substitution of (8.9) in (8.5) gives

$$\hat{r}_0(x', y') = E_1(x', y') \sum_{m=-\infty}^{+\infty} \exp[-i2\pi m(px')] \times \sum_{n=-\infty}^{+\infty} \exp[-i2\pi n(qy' + sx')] + E_2(x', y') \exp(-i\pi\beta x') \sum_{r=-\infty}^{+\infty} (-i)^r J_r(\pi\beta M x') \sum_{m=-\infty}^{+\infty} \times \exp\left[-i2\pi m\left(px' + \frac{rp}{p}\right)\right] \sum_{n=-\infty}^{+\infty} \exp[-i2\pi(qy' + sx')] + E_3(x', y') \exp(+i\pi\beta x') \sum_{r=-\infty}^{+\infty} (+i)^r J_r(\pi\beta M x') \sum_{m=-\infty}^{+\infty} \times \exp\left[-i2\pi m\left(px' - \frac{rp}{p}\right)\right] \sum_{n=-\infty}^{+\infty} \exp[-i2\pi n(qy' + sx')], \tag{8.10}$$

or, replacing $r$ by $-r$ in the third term, and noting that $J_{-r}(z) = (-1)^r J_r(z)$,

$$\hat{r}_0(x', y') = E_1(x', y') \sum_{m=-\infty}^{+\infty} \exp[-i2\pi m(px')] \times \sum_{n=-\infty}^{+\infty} \exp[-i2\pi n(qy' + sx')] + \sum_{r=-\infty}^{+\infty} [E_2(x', y') \exp(-i\pi\beta x')(-i)^r + E_3(x', y') \exp(+i\pi\beta x')(i)^r] \times J_r(\pi\beta M x') \sum_{m=-\infty}^{+\infty} \exp\left[-i2\pi m\left(px' + \frac{rp}{p}\right)\right] \times \sum_{n=-\infty}^{+\infty} \exp[-i2\pi n(qy' + sx')], \tag{8.11}$$

having combined the final two series of (8.10).

The summations over $m$ and $n$ in (8.11) may be converted to sums of $\delta$ functions in the following manner: Consider the series

$$\sum_{n=-\infty}^{+\infty} \exp[\pm in(2\pi\Delta)] = \lim_{N \to \infty} \sum_{n=-N}^{+N} \exp[\pm in(2\pi\Delta)] = \lim_{N \to \infty} \left\{1 + 2 \sum_{n=1}^N \cos[n(2\pi\Delta)]\right\}$$

or, using the known sum of the series of cosines,

$$\sum_{n=-\infty}^{+\infty} \exp[\pm in(2\pi\Delta)] = \lim_{N \to \infty} \frac{\sin(N+1)\pi\Delta}{\sin(\pi\Delta)}, \tag{8.12}$$

in which the denominator is zero for $\pi\Delta = n\pi$, where $n = 0, \pm 1, \pm 2, \dots$. For each of these values of $\Delta$ the right-hand side of (8.12) defines a $\delta$ function. We thus have

$$\sum_{n=-\infty}^{+\infty} \exp[\pm in(2\pi\Delta)] = \sum_{n=-\infty}^{+\infty} \delta(\Delta - n), \tag{8.13}$$

which may now be used for the summations over $m$ and $n$ in (8.11).

Using (8.13) in (8.11) gives

$$\hat{r}_{00}(x', y') = E_1(x', y') \sum_{m=-\infty}^{+\infty} \delta(px' - m)$$

$$\times \sum_{n=-\infty}^{+\infty} \delta(qy' + sx' - n)$$

$$+ \sum_{r=-\infty}^{+\infty} |E_2(x', y') \exp\{-i\pi\beta x'\}(-i)^r$$

$$+ E_3(x', y') \exp\{+i\pi\beta x'\}(i)^r.$$

$$J_r(\pi\beta M x') \sum_{m=-\infty}^{+\infty} \delta\left(px' + \frac{rp}{P} - m\right) \sum_{n=-\infty}^{+\infty} \delta(qy' + sx' - n)$$

or, with the identity $\delta(az) = \delta(r)/|a|$,

$$\hat{r}_0(x', y') = E_1(x', y') \left(\frac{1}{pq}\right) \sum_{m=-\infty}^{+\infty} \delta\left(x' - \frac{m}{p}\right) \sum_{n=-\infty}^{+\infty}$$

$$\times \delta\left(y' + \frac{sx'}{q} - \frac{n}{q}\right) + \sum_{r=-\infty}^{+\infty} [E_2(x', y')$$

$$\times \exp(-i\pi\beta x')(-i)^r + E_3(x', y') \exp(+i\pi\beta x')(i)^r]$$

$$\times J_r(\pi\beta M x') \left(\frac{1}{pq}\right) \sum_{m=-\infty}^{+\infty} \delta\left(x' + \frac{r}{P} - \frac{m}{p}\right) \sum_{n=-\infty}^{+\infty}$$

$$\times \delta\left(y' + \frac{sx'}{q} - \frac{n}{q}\right), \tag{8.14}$$

which is the inverse Fourier transform of the reflection function for a disc with staggered tracks and pits length-modulated in accordance with (8.1) above.

The complex amplitude diffracted back to the point $(x,y)$ of the pupil is given by (3.6) with $r(x',y')$ now replaced by $\hat{r}(x',y')$, which is the inverse transform of

$$\hat{R}(u', v') = \hat{R}_0(u' - u, v' - v); \tag{8.15}$$

that is, the reflection function for the disc of Fig. 11 with the disc displaced by amounts $u$ and $v$ from the position in defining $\hat{R}_0(u', v')$. We thus have

$$\hat{r}(x', y') = \exp[-i2\pi(ux' + vy')]\hat{r}_0(x', y')$$

and (3.6) takes the form

$$a'(x, y) = \iint_{-\infty}^{+\infty} f(x - x', y - y') \exp[-i2\pi(ux' + vy')]$$

$$\times \hat{r}_0(x', y') dx' dy' \tag{8.16}$$

with $\hat{r}_0(x', y')$ given by (8.14).

Substitution from (8.14) in (8.16) gives integrals which may be evaluated using the sifting property of the $\delta$ function. This requires the replacement of $x'$ and $y'$ in the integrand by

$$x' = m/p - r/P, \quad y' = n/q - sx'/q,$$

or

$$x' = \hat{m}/p, \quad y' = \hat{n}/q, \tag{8.17}$$

where

$$\hat{m} = m - p(r/P), \quad \hat{n} = n - s(m/p - r/P) \tag{8.18}$$

with $r = 0$ for the first series in (8.14). If there is no stagger between tracks and no length modulation, that is, $s = M = 0$, (8.18) reduces to $\hat{m} = m$ and $\hat{n} = n$ with only the term $r = 0$ occurring in the second series of (8.14).

With the above notation we now find, using (8.14) in (8.16),

$$a'(x, y) = \sum_m \sum_n \exp\left\{-i2\pi\left[\left(\frac{\hat{m}}{p}\right)u + \left(\frac{\hat{n}}{q}\right)v\right]\right\}$$

$$\times \left(\frac{1}{pq}\right) E_1\left(\frac{\hat{m}}{p}, \frac{\hat{n}}{q}\right) f\left(x - \frac{\hat{m}}{p}, y - \frac{\hat{n}}{q}\right)$$

$$+ \sum_r \sum_m \sum_n \exp\left\{-i2\pi\left[\left(\frac{\hat{m}}{p}\right)u + \left(\frac{\hat{n}}{q}\right)v\right]\right\}\left(\frac{1}{pq}\right)$$

$$\times \left[E_2\left(\frac{\hat{m}}{p}, \frac{\hat{n}}{q}\right) \exp\left\{-i\pi\beta\frac{\hat{m}}{p}\right)(-i)^r \right.$$

$$+ E_3\left(\frac{\hat{m}}{p}, \frac{\hat{n}}{q}\right) \exp\left\{+i\pi\beta\frac{\hat{m}}{p}\right)(i)^r$$

$$\times J_r\left(\pi\beta M \frac{\hat{m}}{p}\right) f\left(x - \frac{\hat{m}}{p}, y - \frac{\hat{n}}{q}\right), \tag{8.19}$$

again with the understanding that $r = 0$ in the values of $\hat{m}, \hat{n}$ when used in the first of these series. Using the symbol $\delta_{mn} = 1$ for $m = n = 0$ and $\delta_{mn} = 0$ for other values of $m$ and $n$, we may combine the series in (8.19) to give

$$a'(x, y) = \sum_r \sum_m \sum_n \exp\left\{-i2\pi\left[\left(\frac{\hat{m}}{p}\right)u + \left(\frac{\hat{n}}{q}\right)v\right]\right\}\left(\frac{1}{pq}\right)$$

$$\times \left\{\delta_{mn} E_1\left(\frac{\hat{m}}{p}, \frac{\hat{n}}{q}\right) + \left[E_2\left(\frac{\hat{m}}{p}, \frac{\hat{n}}{q}\right) \exp\left\{-i\pi\beta\frac{\hat{m}}{p}\right)(-i)^r \right. \right.$$

$$\left. + E_3\left(\frac{\hat{m}}{p}, \frac{\hat{n}}{q}\right) \exp\left\{+i\pi\beta\frac{\hat{m}}{p}\right)(i)^r \right] J_r\left(\pi\beta M \frac{\hat{m}}{p}\right)$$

$$\times f\left(x - \frac{\hat{m}}{p}, y - \frac{\hat{n}}{q}\right), \tag{8.20}$$

with $r, m, n$ each taking the values $0, \pm 1, \pm 2, \ldots$. This reduces to (3.12) for the case $s = M = 0$.

We shall not here carry the analysis through completely, but merely note that the total light flux reaching the detector is given by

$$I(t) = \iint_{(x^2+y^2) \le t} |a'(x, y)|^2 dx dy \tag{8.21}$$

and that, as in (4.2) above, the time enters by way of a term

$$\exp\left[i2\pi\left(\frac{\hat{m}' - \hat{m}}{p}\right)u\right]$$

in the squared modulus of $a'(x, y)$; and this, as seen from (8.20), will have a sixfold summation, with indices $(\nu, m, n)$ and $(\nu', m', n')$. With $\hat{\nu} = (\hat{m} - \hat{m})$ corresponding to $\mu = m' - m$ in (4.1), the angular frequencies found in the detector signal will be given, as in (4.3), by

$$\omega_{\hat{\mu}}t = 2\pi(\hat{\mu}/p)u, \tag{8.22}$$

where

$$\hat{\mu} = \hat{m}' - \hat{m} = (m' - m) - p/P(r' - r)$$

from the defining formula (8.18). We now write

$$\mu = m' - m,$$

$$\rho = r' - r, \tag{8.23}$$

$$\hat{\mu} = (\mu - (p/P)\rho),$$

and (8.22) then becomes

$$\omega_{\hat{\mu}}t = 2\pi(\mu/p)u - 2\pi(\rho/P)u, \tag{8.24}$$

where $\mu$ has exactly the same significance as in (4.5) for the case of a simple periodic disc. In the same manner as in (4.3) above, (8.24) may be written as

$$\omega_{\hat{\mu}}t = \mu \left[ 2\pi \left( \frac{n' \sin\alpha'}{\lambda} \right) \frac{\omega a}{p} \right] t + \rho \left[ 2\pi \left( \frac{n' \sin\alpha'}{\lambda} \right) \frac{\omega a}{P} \right] t$$

using (3.7) for $u$. The reduced period $p$ is given by (4.4), and $P$ is given by

$$P = \left( \frac{n' \sin\alpha'}{\lambda} \right) \tilde{\xi}' \tag{8.25}$$

where $\tilde{\xi}'$ is the real-space period of the duty cycle of length modulation. We thus find

$$\omega_{\hat{\mu}} = \mu\omega_1 + \rho\tilde{\omega}_1 \tag{8.26}$$

where, as in (4.5)

$$\omega_1 = 2\pi(\omega a/\xi') \tag{8.27}$$

is the fundamental angular frequency corresponding to the center-to-center spacing of the pits, and

$$\tilde{\omega}_1 = 2\pi(\omega a/\tilde{\xi}') \tag{8.28}$$

is the fundamental angular frequency in $I(t)$ corresponding to the periodic modulation of the length of the pits.

As in the case of a simple periodic disc, it is found that $\mu$ takes on the values $\mu = 0, +1, +2, \ldots$ in the series for $I(t)$, whereas $\rho = (r' - r)$ may take the values $\rho = 0, \pm 1, \pm 2, \ldots$. The term $\mu = \rho = 0$ gives the dc component, whilst the terms $\rho = 0, \mu = +1, +2, \ldots$ give the fundamental and harmonic components corresponding to the center-to-center spacing of the pits. The terms having $\mu = 0, \rho \neq 0$ similarly give the fundamental and harmonic components corresponding to the periodic length modulation of the pits. When $\mu = 0$, it is found that the terms $\pm \rho$ combine such that there are effectively only the terms $\rho = +1, +2, \ldots$. When $\mu \neq 0$, we find that $\rho$ takes the values $\pm 1, \pm 2, \ldots$, so that there are sums and differences of the two basic sets of frequencies. These terms thus represent intermodulation between the two desired signals.

To find the amplitudes of any of the above terms fortunately only requires the evaluation of integrals of the form (3.15) obtained for the simple case. As may be seen from (8.20) and (8.21), the required integrals are

$$D(\hat{m}, \hat{n}; \hat{m}', \hat{n}') = \iint_{(x^2+y^2) \le 1} f\left(x - \frac{\hat{m}}{p}, y - \frac{\hat{n}}{q}\right) \times f^*\left(x - \frac{\hat{m}}{p}, y - \frac{\hat{n}'}{q}\right) dx \, dy \tag{8.29}$$

which is precisely the form (3.15), or (6.20), but with $\hat{m}, \hat{n}$ and $\hat{m}', \hat{n}'$ in place of $m, n$ and $m', n'$. With

$$\hat{\mu} = (\hat{m}' - \hat{m}) = \mu - (p/P)\rho \tag{8.30}$$

as in (8.23), and from (8.18)

$$\hat{\nu} = (\hat{n}' - \hat{n}) = (n' - n) - (s/p)[(m' - m) - (p/P)(r' - r)]$$

that is

$$\hat{\nu} = \nu - (s/p)[\mu - (p/P)\rho] \tag{8.31}$$

and using (8.18) for $m$ and $n$, the integral (8.29) takes the form

![Fig. 12](assets/img-11.jpeg)

FIG. 12. Disc with adjacent tracks of different period.

$$D(\hat{m}, \hat{n}; \hat{m} + \hat{\mu}, \hat{n} + \hat{\nu}) = \iint_{(x-\hat{m}/p)^2 + (y-\hat{n}/q)^2 \le 1} f(x,y)f^*\left(x - \frac{\hat{\mu}}{p}, y - \frac{\hat{\nu}}{q}\right) dx \, dy \tag{8.32}$$

as in (6.23); and, for any values of $\mu$ and $\rho$ in (8.30) and (8.31), $D(\hat{m}, \hat{n}; \hat{m} + \hat{\mu}, \hat{n} + \hat{\nu})$ may be evaluated using the same computer program as for the case of a simple periodic disc.

In addition to the above intermodulation terms there may be cross-talk between adjacent tracks. This arises from light diffracted by pits in the neighboring tracks on which the outer parts of the diffraction image falls. A high density of information on a disc demands that the tracks be as closely spaced as possible; and, for example, in the case illustrated in Fig. 12, not only do the outer edges of the Airy disc just fall on adjacent tracks, but parts of the surrounding diffraction ring fall on them. In Fig. 12, $A_1$ and $A_2$ are respectively the first and second dark rings of the Airy disc formed at $O'$. A simple way to study this effect is to calculate the amplitudes of the dc and ac components in the time-varying light flux $I(t)$ for the correct track spacing $q$, and then to calculate the same amplitudes for, say, track-spacings $2q, 3q, 4q$. The differences between the amplitudes for the spacing $q$ and a sufficiently greater spacing will then indicate the amount of cross-talk present.

The above calculations would assume the center-to-center spacings of the pits to be the same for all tracks, and a case of obvious interest is when the track being read and the two adjacent tracks have three different center-to-center spacings for the pits. In this case, illustrated schematically in Fig. 12, there might be expected to be spurious frequencies in the signal arising from cross-talk, rather than merely changes in the amplitudes and phases of those frequencies present in the absence of cross-talk.

The case of different periods on adjacent tracks may clearly be studied using the general formalism of Sec. III, provided the reflection coefficient of the disc may be represented by a Fourier series. It proves possible, as will be seen, to represent the reflection coefficient of the disc as the sum of three Fourier series, and in this manner to study the question of cross-talk between tracks having different periods.

The form of disc is now assumed to be as shown schematically in Fig. 12. The pits along tracks $n = 0, \pm 3, \pm 6, \ldots$ are assumed to be of identical form. The adjacent track $n = +1$ differs from that of $n = 0$, but is assumed to be identical with the tracks $n = \ldots -5, -2, +4; +7, \ldots$. Similarly, the track $n = -1$ is assumed to be different from both the tracks $n = 0$ and $n = +1$, but it is taken to be identical with the tracks $n = \ldots -7, -4, +2, +5, \ldots$. The center-to-center spacings of the pits along the tracks will be denoted as follows:

$$\text{tracks } (+1 + 3k) p_+,$$

$$\text{tracks } (0 + 3k) p_0, \tag{8.33}$$

$$\text{tracks } (-1 + 3k) p_-,$$

with $k$ taking the values $0, \pm 1, \pm 2, \ldots$. All tracks are taken to have the same separation $q$, where $q$ (as also $p_+, p_0, p_-$) is the reduced value.

If the tracks $(-1+k)$ and $(+1+k)$ of (8.33) are omitted, the remaining array of pits along the tracks $(0+k)$ is simply periodic, with reduced periods $p_0$ and $3q$ along the directions of $u'$ and $v'$ respectively. Let the corresponding reflection coefficient be denoted by $R_0^0(u', v')$ which may be written as the Fourier series

$$R_0^0(u', v') = \sum_{m_0} \sum_{n_0} R_{m_0 n_0}^0 \exp \left\{ i 2\pi \left[ \left( \frac{m_0}{p_0} \right) u' + \left( \frac{n_0}{3q} \right) v' \right] \right\} \tag{8.34}$$

with coefficients given by

$$R_{m_0 n_0}^0 = \left( \frac{1}{3qp_0} \right) \int_{-(p_0/2)}^{+(p_0/2)} \int_{-(q/2)}^{+(q/2)} R_0^0(u', v') \times \exp \left\{ -i 2\pi \left[ \left( \frac{m_0}{p_0} \right) u' + \left( \frac{n_0}{3q} \right) v' \right] \right\} du' dv', \tag{8.35}$$

the limits for $v'$ being $\pm q/2$, not $\pm 3q/2$, since $R_0^0(u', v') = 0$ for $q/2 < |v'| < 3q/2$. The coefficients (8.35) are equal to the corresponding coefficients for a simple periodic disc with track spacings equal to $3q$. They may therefore be calculated for any practical case as described in Sec. VI (A), above.

If we now omit tracks $(-1+k)$ and $(0+k)$, there will remain only the track $(+1+k)$, whose pits again form a simple periodic array, with periods $p_+$ and $3q$. Let the corresponding reflection function, with the origin at the center of the pit $m = 0$ of track $n = +1$, be denoted by $R_0^+(u', v')$, which may be written as a Fourier series similar to (8.34), namely

$$R_0(u', v') = \sum_{m_+} \sum_{n_+} R_{m_+, n_+}^+ \exp \left\{ i 2\pi \left[ \left( \frac{m_+}{p_+} \right) u' + \left( \frac{n_+}{3q} \right) v' \right] \right\} \tag{8.36}$$

with coefficients given by

$$R_{m+n+}^+ = \left( \frac{1}{3qp_+} \right) \int_{-(p_+/2)}^{+(p_+/2)} \int_{-(q/2)}^{+(q/2)} R_0^+(u', v') \times \exp \left\{ -i 2\pi \left[ \left( \frac{m_+}{p_+} \right) u' + \left( \frac{n_+}{3q} \right) v' \right] \right\} du' dv' \tag{8.37}$$

and, with the origin at the center of the pit $m = 0$ of track $n = 0$, the reflection function for the tracks $(+1+k)$ will be $R_0^+(u', v' - q)$.

In a similar manner the reflection function for the tracks $(-1+k)$ will be $R_0^-(u', v' + q)$, where

$$R_0^-(u', v') = \sum_{m_-} \sum_{n_-} R_{m_- n_-}^- \exp \left\{ i 2\pi \left[ \left( \frac{m_-}{p_-} \right) u' + \left( \frac{n_-}{3q} \right) v' \right] \right\} \tag{8.38}$$

is the reflection function for these tracks with the origin at the center of the pit $m = 0$ of track $n = -1$. The coefficients in (8.38) are given by

$$R_{m_- n_-}^- = \left( \frac{1}{3qp} \right) \int_{-(p_+/2)}^{+(p_+/2)} \int_{-(q/2)}^{+(q/2)} R_0^-(u', v') \times \exp \left\{ -i 2\pi \left[ \left( \frac{m_-}{p_-} \right) u' + \left( \frac{n_-}{3q} \right) v' \right] \right\} du' dv' \tag{8.39}$$

and these may again be calculated by the method of Sec. VI A, above.

The reflection function for the whole disc is now given by

$$R_0(u', v') = R_0^-(u', v' + q) + R_0^0(u', v') + R_0^+(u', v' - q) \tag{8.40}$$

or, using the series (8.39), (8.34), and (8.36), and grouping the terms having $m_- = m_0 = m_+ = m$ and $n_- = n_0 = n_+ = n$ together,

$$R_0(u', v') = \sum_m \sum_n \left\{ R_{mn}^- \exp \left( \frac{i 2\pi n}{3} \right) \times \exp \left\{ i 2\pi \left[ \left( \frac{m}{p_-} \right) u' + \left( \frac{n}{3q} \right) v' \right] \right\} + R_{mn}^0 \exp \left\{ i 2\pi \left[ \left( \frac{m}{p_0} \right) u' + \left( \frac{n}{3q} \right) v' \right] \right\} + R_{mn}^+ \exp \left\{ -\frac{i 2\pi n}{3} \right\} \exp \left\{ i 2\pi \left[ \left( \frac{m}{p_+} \right) u' + \left( \frac{n}{3q} \right) v' \right] \right\} \right\} \tag{8.41}$$

which is, of course, simply the sum of three Fourier series, and has the three different fundamental spatial frequencies $(1/p_-)$, $(1/p_0)$, and $(1/p_+)$ in the $u'$-direction, and a single fundamental spatial frequency $(1/3q)$ in the $v'$ direction.

The reflection function (8.41) corresponds to that of (3.9) for the case of a simple periodic disc. When the disc considered here is moved distances $u$ and $v$ along the $u'$ and $v'$ axes, the reflection coefficient is given by $R(u', v') = R_0(u' - u, v' - v)$, exactly as in (3.8) for the simple disc. The inverse Fourier transform of $R(u, v)$ is thus given by

$$r(x', y') = \sum_m \sum_n \exp \left\{ -i 2\pi \left[ \left( \frac{m}{p_-} \right) u + \left( \frac{n}{3q} \right) v \right] \right\} \times R_{mn}^- \exp \left( i \frac{2\pi n}{3} \right) \delta \left( x' - \frac{m}{p_-}, y' - \frac{n}{3q} \right) + \sum_m \sum_n \exp \left\{ -i 2\pi \left[ \left( \frac{m}{p_0} \right) u + \left( \frac{n}{3q} \right) v \right] \right\} \times R_{mn}^0 \delta \left( x' - \frac{m}{p_0}, y' - \frac{n}{3q} \right) + \sum_m \sum_n \exp \left\{ -i 2\pi \left[ \left( \frac{m}{p_+} \right) u + \left( \frac{n}{3q} \right) v \right] \right\} \times R_{mn}^+ \exp \left( -i \frac{2\pi n}{3} \right) \delta \left( x' - \frac{m}{p_+}, y' - \frac{n}{3q} \right) \tag{8.42}$$

corresponding to (3.11).

If $r(x', y')$ given by (8.42) is now substituted in the general formula (3.6), the complex amplitude diffracted back to the point $(x, y)$ of the pupil will be given by

$$\begin{array}{l} a ^ {\prime} (x, y) = \sum_ {m} \sum_ {n} \exp \left\{- i 2 \pi \left[ \left(\frac {m}{p _ {-}}\right) u + \left(\frac {n}{3 q}\right) v \right] \right\} \\ \times R _ {m n} ^ {-} \exp \left(i \frac {2 \pi n}{3}\right) f \left(x - \frac {m}{p _ {-}}, y - \frac {n}{3 q}\right) \\ + \sum_ {m} \sum_ {n} \exp \left\{- i 2 \pi \left[ \left(\frac {m}{p _ {0}}\right) u + \left(\frac {n}{3 q}\right) v \right] \right\} \\ \times R _ {m n} ^ {0} f \left(x - \frac {m}{p _ {0}}, y - \frac {n}{3 q}\right) \\ + \sum_ {m} \sum_ {n} \exp \left\{- i 2 \pi \left[ \left(\frac {m}{p _ {-}}\right) u + \left(\frac {n}{3 q}\right) v \right] \right\} \\ \times R _ {m n} ^ {+} \exp \left\{- i \frac {2 \pi n}{3}\right) f \left(x - \frac {m}{p _ {+}}, y - \frac {n}{3 q}\right), \tag {8.43} \\ \end{array}$$

corresponding to (3.12) for the case of a simple disc.

We shall again not carry the analysis through completely, but merely note that the total light flux reaching the detector is again given by (4.2) above, namely

$$I (t) = \iint_ {(x ^ {2} + y ^ {2}) \leq 1} | a ^ {\prime} (x, y) | ^ {2} d x d y, \tag {8.44}$$

with $a'(x,y)$ now given by (8.43). Clearly, there will be cross-talk terms with frequencies given by sums and differences of the frequencies associated with each of the three sets of tracks. The amplitudes of these cross-talk terms again only require the coefficients $R_{mn}^{-}, R_{mn}^{0}$ and $R_{mn}^{+}$, to be known and the evaluation of integrals of precisely the same form, namely $D(m,n;m',n')$ of (6.20), as those for the case of a simple periodic disc.

The method described here could clearly be extended to cases where more than the three tracks $n = 1, 0$, and $+1$, have different center-to-center spacings for the pits. This was not considered necessary in the present investigations because, for a diffraction image centered on the track $n = 0$, the central disc and first ring of the Airy diffraction pattern fall entirely within the circle $A_2$ of Fig. 12. Only a very small outer part of the second diffraction ring overlaps the inner halves of the pits of the tracks $n = \pm 2$, so that the particular forms of the pits in these tracks would not be expected to have any significant effect.

Although there would be no difficulty in principle to introducing "stagger" between adjacent tracks, this was also considered unnecessary; the pits $m = 0$ shown in Fig. 12 have no relative "stagger", but as the disc rotates and the pits $m \neq 0$ are read there are time-varying "staggers" between the track $n = 0$ and the two adjacent tracks. For this reason, it was felt that having relative "stagger" between the initial pits on the tracks would not make any material difference to the final numerical results.

It would again be possible, using the methods described in the first part of the present section, to treat the present case but with duty cycles of length modulation of the pits along each of the tracks $n = -1, 0$, and $+1$. The theory presents no difficulty, but there are then inevitably a very large number of different frequency components in the detected light flux $I(t)$, with a consequent considerable increase in the numerical work.

## IX. NUMERICAL RESULTS AND DISCUSSION

The above formulas have been programmed and used extensively to study the dependence of the performance of the read-out system on the different parameters. Results predicted by the analysis have shown good agreement with practical measurements. Only a small number of results will be quoted here, with emphasis being given to the influence of focus error and aberrations on the read-out signal.

The total light flux reaching the photodiode is given by the formula (4.10), namely

$$I (t) = A _ {0} + \sum_ {\mu = 1} ^ {\infty} | A _ {\mu} \cos (\omega_ {\mu} t) + B _ {\mu} \sin (\omega_ {\mu} t) | \tag {9.1}$$

with the coefficients $A_0, A_\mu$, and $B_\mu$, given as functions of the reduced tracking error $v$ by (5.47), (5.48), and (5.49). The angular temporal frequencies are given by

$$\omega_ {\mu} = \mu [ 2 \pi (\omega a / \xi^ {\prime}) ] \tag {9.2}$$

where $\omega$ is the angular velocity of the disc, $a$ is the radius of the track being read, and $\xi'$ is the real-space center-to-center separation of the pits. The dc component is given by $A_0$, and $(A_\mu^2 + B_\mu^2)^{1/2}$ is the amplitude of the component of frequency $\omega_\mu$; we shall denote this latter by

$$I _ {\mu} = (A _ {\mu} ^ {2} + B _ {\mu} ^ {2}) ^ {1 / 2} \tag {9.3}$$

in the figures. The real-space tracking error will be denoted by the same symbol $v$ which is used for the reduced-space value of this quantity in the analysis. In each of the figures the values used for the wavelength of the light and the numerical aperture of the objective were: $\lambda = 0.63 \mu m$ and $NA = 0.45$.

Figure 13 shows the variation of the amplitude $I_1$, of the fundamental in the read-out signal as a function of the tracking error for different amounts of nonuniformity of amplitude over that part of the incident laser beam which is accepted by the pupil of the objective. The quantity $\sigma$ is the parameter in (3.2) specifying the Gaussian variation of intensity across the incident laser beam. The more this is expanded before entering the objective, the smaller the decrease in intensity between the center and the edge of the pupil. The latter is given by $I_m = \exp(-\sigma)I_0$, as in (3.3), where $I_0$ is the intensity at the center. Thus, $\sigma = 2.50$ and $\sigma = 1.46$ correspond to $I_m = 0.08 I_0$ and $I_m = 0.23 I_0$ respectively. The case $\sigma = 0$, shown for comparison, is that of uniform intensity, $I_m = I_0$. In the curves of subsequent figures the value $\sigma = 1.46$ has been employed.

![Fig. 13](assets/img-12.jpeg)

FIG. 13. Influence of nonuniformity of amplitude on the read-out signal.

![Fig. 14](assets/img-13.jpeg)

FIG. 14. Intermodulation between length-modulation and fundamental read-out frequencies. Curve A: full aperture, $\phi = \pi$; curve B: push-pull operation, $\phi = \pi/2$.

The curves of Fig. 13 are normalized to make $I_1 = 1$ when there is no tracking error, $v = 0$. The read-out signal decreases more rapidly the more uniform the intensity over the incident beam, and the spurious signals for larger tracking errors are also greater. This is consistent with the known fact that, with $I_m < I_0$, the central disc of the Airy pattern is slightly broadened but less and less energy appears in the surrounding diffraction rings.

The curves shown were calculated for a case in which the tracks adjacent to that being read have different pit spacings, $p_+$ and $p_-$, from that of the center track $p_0$. This is the notation of (8.33), and the formulas used were those of the analysis of Sec. VIII, leading to (8.43) and (8.44). Each pit was assumed to be of the form shown in Fig. 7; that is, having sloping walls and rounded ends, with $(1/2) \epsilon = 0.05 \mu m$. The width of each pit is $\gamma = 0.5 \mu m$ and the spacing between tracks is $q = 1.67 \mu m$. The read-out signal shown, $I_1$, is the fundamental of the temporal frequency corresponding to the pit spacing $p_0$ of the center track. The marks $n = 0$ and $n = 1$ show respectively the positions of the center lines of the track being read and an adjacent track.

An important aspect of the problem studied here is that of intermodulation between the temporal frequencies associated with the center-to-center spacing $\xi'$ of the pits and those associated with the period $\xi'$ of the length modulation of the pits along the track. The study of this problem has been given in Sec. VIII above, where the length of the $m$th pit is given by

$$\beta_m = \beta[1 + M \cos(2\pi m p/P)], \tag{9.4}$$

where $\beta$ is the mean length of the pits, $M_\beta$ is the amplitude of length modulation, and $p$ and $P$ are the reduced values of $\xi'$ and $\xi'$ respectively. The form of disc is now as shown in Fig. 11, and the basic formulas for this case are those of (8.20) and (8.21) above.

The read-out signal now contains terms whose temporal frequencies are given by

$$\omega\hat{\mu} = \mu[2\pi(\omega a/\xi')] + \rho[2\pi(\omega a/\xi')] \tag{9.5}$$

as shown in (8.26), (8.27), and (8.28) above. In (9.5) the first term gives the temporal frequencies associated with the center-to-center spacing of the pits, and the second term gives those arising from the length modulation. The dominant intermodulation terms are the sum and difference frequencies $\mu = 1, \rho = \pm 1$, and the ratio $I_{1\pm 1}/I_1$ is a measure of the degree of intermodulation between the signals from the periods $\xi'$ and $\xi'$.

The ratio $I_{1\pm 1}/I_1$ is shown in Fig. 14 as a function of $\beta/p$, for the case of simple rectangular pits. The amplitude of length modulation is $M = 0.2$, and the other parameters have the values $p = 1.5 \mu m$, $q = 1.67 \mu m$, $P = 1000 p$, and $\gamma = 0.5 \mu m$. Curve A is for pits having a depth $\lambda/4$, giving a phase-difference $\phi = \pi$, and detecting all of the light diffracted back through the pupil of the objective. Curve B shows the case $\phi = \pi/2$, but employing a "push-pull" mode of operation, in which the light diffracted back to the objective is detected separately for the two halves of the pupil, and the two resulting signals are differenced.

The remaining diagrams, Figs. 15-18 show the effects of errors of focusing of the objective on the disc and of aberrations in the objective. Both focus error and aberrations will cause the diffraction image formed on the disc to be of greater size and will also modify the distribution of complex amplitude in it. The form of disc assumed in each of the figures is where adjacent tracks have slightly different center-to-center spacings for the pits. The pits are all assumed to have sloping walls and rounded ends. The lengths of the rectangular parts of the pits are assumed to be equal to half the center-to-center spacings.

![Fig. 15](assets/img-14.jpeg)

FIG. 15. Influence of focus error on the read-out signal.

![Fig. 16](assets/img-15.jpeg)

FIG. 16. Influence of coma on the read-out signal.

![Fig. 17](assets/img-16.jpeg)

FIG. 17. Influence of nonuniformity of amplitude on the read-out signal in the presence of coma.

![Fig. 18](assets/img-17.jpeg)

FIG. 18. Influence of focus error, coma, spherical aberration, and astigmatism on the read-out signal.

Since the tracks n = 1, 0, and +1, all have different center-to-center spacings they contribute different temporal frequencies to the total read-out signal. The signal, in each of these figures, is the amplitude of the fundamental frequency corresponding to the track n = 0 shown as a function of tracking error. Because of the different frequencies associated with the adjacent tracks, the change in the read-out signal for the track n = 0 with increasing tracking error is unaffected by the signals from the adjacent tracks, even when the tracking error is so large that the read-out spot falls on one of the adjacent tracks.

Figure 15 shows the effect of focus on the amplitude of the read-out signal I₁ as a function of tracking error. The form of the aberration function for this case is, in polar coordinates,

$$W(r, \phi) = W_{20}r^2, \tag{9.6}$$

where r = 1 is the periphery of the pupil. The Rayleigh criterion, and equally the Strehl criterion, for the ordinarily permissible focus error is |W₂₀| ≤ λ/4. The curves for W₂₀ = 0 and W₂₀ = ±λ/4, for the present case, show very little difference. By contrast, when W₂₀ reaches the value λ/2 there is an appreciable effect on the read-out signal.

Figure 16 shows the influence of primary (3rd-order) coma on the read-out signal. The aberration function now has the form

$$W(r, \phi) = W_{31}r^3 \cos\phi + W_{11}r \cos\phi \tag{9.7}$$

where $W_{11}$ corresponds to a transverse shift of the reference focus. The case shown in Fig. 16 is when $W_{21} = 0.63 \lambda$, which is when the Strehl intensity ratio has the value 0.8. The shift of focus $W_{11} = -0.42 \lambda$ brings one from the geometrical image point to the principal maximum in the diffraction pattern. Thus, in the figure, no tracking error ($v = 0$) is when this maximum is on the center of the track $n = 0$. It is seen that the effects of tracking error are asymmetrical, and they are very marked when the tracking error is to the same side as the "coma flare."

The nonuniformity of amplitude assumed in Fig. 16 is that corresponding to $\sigma = 1.46$, for which $I_m = 0.23 I_0$. It seemed useful to investigate whether the value $\sigma = 2.50$, for which $I_m = 0.08 I_0$, would reduce the effects of coma because of the smaller amplitude at the edge of the aperture, where the aberration has its maximum value. The curves of Fig. 17 show this comparison, in which a small but not very significant improvement is seen.

The curves of Fig. 18 show, for purposes of intercomparison, the separate effects of focus error, coma, spherical aberration, and astigmatism respectively. The magnitudes of the aberrations are in each case such as to give $\overline{W^2} \approx \lambda^2/200$ for the mean-square values. This, as Maréchal has shown, is the tolerance in aberration needed to ensure a value greater than or equal to 0.80 for the Strehl ratio. The aberration functions for the cases of focus error and of coma are precisely the same as used for the curves of Figs. 15 and 16 respectively. For spherical aberration the aberration function has the form

$$W(r, \phi) = W_{40}r^4 + W_{20}r^2 \tag{9.8}$$

with $W_{40} = -1\lambda$ and $W_{20} = +1\lambda$, the latter being the longitudinal shift from the paraxial image plane to the plane of best focus. For astigmatism, the aberration function is

$$W(r, \phi) = W_{22}r^2 \cos^2\phi, \tag{9.9}$$

which corresponds to the focus being chosen with the focal line perpendicular to the tracks. The coefficient has the value $W_{22} = 0.35\lambda$.

The above examples have considered only cases of primary (3rd-order) aberrations present separately, although the analysis is in no way restricted as to the form of complete aberration of the system. They, nevertheless, serve to show the high degree of correction of aberration and precision of focusing which are necessary if very high packing densities of information are to be achieved.

## ACKNOWLEDGMENTS

The analysis given here was checked by Dr. J. Braat, who also wrote all the computer programs and supplied the numerical results. I am also grateful to Philips Research Laboratories, Eindhoven, for agreeing to publication of this paper.

## REFERENCES

1. K. Compaan and P. Kramer, "The Philips VLP System," Philips Tech. Rev., 33, 178-180 (1973).
2. G. Bouwhuis and P. Burgstede, "The Optical Scanning System of the Philips VLP Record Player," Philips Tech. Rev., 33, 186-189 (1973).
3. H. H. Hopkins and Maria J. Izuel, Opt. Acta, 17, 157-182 (1970).
