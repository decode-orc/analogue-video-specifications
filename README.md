# Analogue Video Specifications

[View the published documentation on GitHub Pages](https://decode-orc.github.io/analogue-video-specifications/)

This repository collects useful specification and technical reference material for analogue television systems and LaserDisc formats, with coverage across PAL and NTSC workflows and related studio, interface, and disc-format standards.

## Documentation site

The repository includes an MkDocs Material configuration and a Nix flake for local preview and GitHub Pages publishing.

### Local preview

If you have Nix with flakes enabled:

```sh
nix develop path:. -c mkdocs serve
```

To produce a local build instead of running the preview server:

```sh
nix develop path:. -c mkdocs build --strict
```

The generated site is written to `site/`.

### Publishing

GitHub Actions publishes the site to GitHub Pages on pushes to the `main` branch and also supports manual runs through the Actions tab.

## Available specifications

### Television and video formats

- [ITU-R BT.1700 - Characteristics of composite video signals for conventional analogue television systems](docs/video_formats/BT-1700-E/BT-1700-E.md)  
	Defines composite analogue colour video signal characteristics used in production and programme interchange. Covers NTSC, PAL, and SECAM systems.

- [ITU-R BT.470-6 - Conventional television systems](docs/video_formats/BT-470-6-1998/BT-470-6-1998.md)  
	Summarises the basic characteristics of established conventional broadcast television systems, including line counts, timing, bandwidth, and signal levels. Covers 525-line and 625-line monochrome and colour systems, including NTSC, PAL, and SECAM variants.

- [ITU-R BT.601-5 - Studio encoding parameters of digital television for standard 4:3 and wide-screen 16:9 aspect ratios](docs/video_formats/BT-601-5-1995/BT-601-5-1995.md)  
	Defines digital component studio encoding parameters and sampling structures for television production. Covers both 525-line and 625-line systems in 4:3 and 16:9 formats.

- [CCIR Report 624-4 - Characteristics of television systems](docs/video_formats/BT-624-4-1990/BT-624-4-1990.md)  
	Reference report listing the operating characteristics of conventional monochrome and colour television systems in use at the time. Covers 525-line and 625-line systems, including NTSC, PAL, and SECAM families.

- [EBU Tech. 3213-E - Standard for chromaticity tolerances for studio monitors](docs/video_formats/EBU-Tech-3213-E/EBU-Tech-3213-E.md)  
	Specifies monitor phosphor chromaticity targets and tolerances to maintain consistent colour reproduction in broadcast environments. Focuses on 625-line/50-field studio systems used with PAL and SECAM.

- [EBU Tech. 3280-E - Specification of interfaces for 625-line digital PAL signals](docs/video_formats/EBU-Tech-3280-E/EBU-Tech-3280-E.md)  
	Defines parallel and serial interfaces for interconnecting equipment handling composite digital PAL video. Covers 625-line digital PAL systems.

- [SMPTE 170M-2004 - Composite analog video signal - NTSC for studio applications](docs/video_formats/SMPTE-170M-2004/SMPTE-170M-2004.md)  
	Specifies the studio composite analogue NTSC signal, including timing, levels, encoding, and colorimetry. Covers 525-line, 59.94-field, 4:3 NTSC studio applications.

- [SMPTE 244M-2003 - Bit-parallel digital interface for NTSC composite video signals](docs/video_formats/SMPTE-244M-2003/SMPTE-244M-2003.md)  
	Defines a bit-parallel digital interface and sampling structure for encoded NTSC composite video. Covers 525-line, 59.94 Hz NTSC systems sampled at four times colour subcarrier frequency.

- [SMPTE 272M-1994 - Formatting AES/EBU audio and auxiliary data into digital video ancillary data space](docs/video_formats/SMPTE-272M-1994/SMPTE-272M-1994.md)  
	Defines how AES/EBU digital audio, auxiliary data, and associated control information are mapped into the ancillary data space of serial digital video. Covers embedding of up to 16 audio channels in component and composite SDI streams.

### Video metadata

- [ANSI/CTA-608-E S-2019 - Line 21 Data Services](docs/video_metadata/ANSI-CTA-608-E-S-2019/ANSI-CTA-608-E-S-2019.md)  
	Specifies Line 21 closed captioning, text, and Extended Data Services (XDS) data formats, signal characteristics, packet definitions, encoder/decoder behavior, and related regulatory and implementation guidance.

- [EBU Tech. 3209 - Performance specification of equipment for E.B.U. insertion signals](docs/video_metadata/EBU-Tech-3209/EBU-Tech-3209.md)  
	Specifies generation, insertion, and erasure performance requirements for E.B.U. insertion test signals used in 625-line television systems.

- [IEC 60461:2010 - Time and control code](docs/video_metadata/IEC-60461-2010-Time-and-control-code/IEC-60461-2010-Time-and-control-code.md)  
	Specifies time address, flag bits, binary groups, and linear and vertical interval transport structures for time and control code across television, film, and audio systems.

- [ITU-R BT.1439-1 - Measurement methods applicable in the analogue television studio and the overall analogue television system](docs/video_metadata/R-REC-BT-1439-1-2006/R-REC-BT-1439-1-2006.md)  
	Defines baseband video parameter terminology, test signals, and measurement methods for monitoring analogue television studio and transmission chain performance.

- [ITU-T J.63 - Insertion of test signals in the field-blanking interval of monochrome and colour television signals](docs/video_metadata/T-REC-J-63-1990/T-REC-J-63-1990.md)  
	Recommends insertion test-signal structures and timing for 625-line and 525-line systems to support operational measurements during programme transmission.

- [Vertical Interval Test Signals - NTSC and PAL definitions](docs/video_metadata/VITS/index.md)  
	Documents [NTSC](docs/video_metadata/VITS/NTSC-VITS.md) and [PAL](docs/video_metadata/VITS/PAL-VITS.md) VITS waveforms, including NTC-7, FCC, VIRS, ITU, and UK national insertion test signals. The waveform diagrams are generated from YAML definitions in `resources/definitions/vits/` using `scripts/generate-vits-diagrams`.

### Teletext

- [Broadcast Teletext Specification 1976 - Joint BBC/IBA/BREMA specification for the UK Teletext system](docs/teletext/BBC-Broadcast-Teletext-1976/BBC-Broadcast-Teletext-1976.md)  
	Defines the Teletext system broadcast in the UK by the BBC and the Independent Television networks, as used by the Ceefax and Oracle services. Covers the data-line waveform, bit rate and timing within the field-blanking interval, Hamming-coded magazine, page and row addressing, page-header control bits and transmission sequencing, and the page display model including the alphanumerics and graphics character sets, display and background colour, double height, boxing, flash, conceal, and hold graphics.

- [CEA-516 S-2013 - Joint EIA/CVCC Recommended Practice for Teletext: North American Basic Teletext Specification (NABTS)](docs/teletext/CEA-516_S-2013/CEA-516_S-2013.md)  
	Specifies NABTS, the teletext system for 525-line, 60-field M/NTSC television used in North America, structured to follow the seven layers of the OSI reference model. Covers vertical blanking interval and full-field data transmission, the 5.727272 Mbit/s NRZ data line with its clock synchronization sequence and framing code, the Hamming-protected Packet Prefix, Data Block and Suffix error-protection schemes, Data Group and Teletext Record structure, Record Types, Record Addressing and the Classification Sequence flags, the coding of Presentation Records via the North American PLPS and of Application Records via function descriptors, the teletext application functions (NEXT, MORE, BACK, Index, Option, Pause/Resume, Flash, Update, Alarm, captioning and Video Program Enhancement) and transmit macros, and the Fundamental Service Specification (FSS) that defines the minimum service-provider restrictions and receiver functionality.

- [ETSI EN 300 706 V1.2.1 - Enhanced Teletext specification](docs/teletext/ETSI-EN-300-706-2003/ETSI-EN-300-706-2003.md)  
	Specifies World System Teletext (CCIR System B) for 625-line, 50-field television systems, defining presentation Levels 1, 1.5, 2.5 and 3.5. Covers the data-line signalling and packet structure, odd parity, Hamming 8/4 and Hamming 24/18 error protection, page, magazine and service organisation, the coding of every packet type including X/26, X/27, X/28, M/29 and 8/30, spacing and non-spacing attributes, the colour map and side panels, objects, Dynamically Re-definable Character Sets (DRCS), the Latin, Cyrillic, Greek, Arabic and Hebrew character sets with their national option sub-sets, and the FLOF and TOP navigation systems.

- [FIPS PUB 121 - Videotex/Teletext Presentation Level Protocol Syntax (North American PLPS)](docs/teletext/FIPS-121/FIPS-121.md)  
	The North American Presentation Level Protocol Syntax, published jointly as ANSI X3.110-1983 and CSA T500-1983 and adopted for US Federal Government use as FIPS PUB 121. Defines the alphageometric data syntax used by NABTS teletext and by North American videotex services. Covers the code extension architecture in 7-bit and 8-bit environments, the primary and supplementary character sets, the Picture Description Instruction (PDI) set with its DOMAIN, TEXT, TEXTURE, SET COLOR, SELECT COLOR, BLINK, WAIT and RESET attribute controls and its POINT, LINE, ARC, RECTANGLE, POLYGON and INCREMENTAL drawing primitives, the mosaic, macro and Dynamically Redefinable Character Set (DRCS) G-sets, the C0 and C1 control sets, the full graphic character repertoire, and the conformance requirements and Service Reference Models for videotex and teletext.

- [ITU-R BT.653-3 - Teletext systems](docs/teletext/BT-653-3-1998/BT-653-3-1998.md)  
	Recommends four teletext systems (A, B, C and D) for use with the television systems of ITU-R BT.470, and describes them against a layered ISO reference model. Tabulates the essential elements of each system for both 625/50 and 525/60 television systems, including bit rate, data amplitude and positioning, framing and error protection, addressing and page classification, and lists the alphabet and character set repertoires along with the alphanumeric, mosaic, DRCS, geometric, photographic and musical source-coding modes.

- [ITU-T T.101 (11/1988) - International interworking for Videotex services](docs/teletext/ITU-T_T-101-1988-11/ITU-T_T-101-1988-11.md)  
	Reedition of CCITT Recommendation T.101 from Blue Book Fascicle VII.5, defining how Videotex services using the three incompatible terminal data syntaxes (DS I/CAPTAIN, DS II/NAPLPS and DS III/CEPT) interwork internationally. Covers gateway-to-gateway and terminal-to-host interworking configurations over PSTN, PSPDN, CSPDN and ISDN, the OSI layer profiles and X.29 application rules, the content architecture class and content portion attributes, and Annex A's Interworking Data Syntax (IDS) expressed in ASN.1 — a syntax-neutral presentation command set spanning alphanumeric, mosaic, DRCS, geometric, photographic, animation, segment, colour, macro, fill-pattern and music strings. Appendix I lists the eleven common text and mosaic character repertoires and Appendix II the default state tables for each source data syntax.

### LaserDisc and Laservision

- [BBC RD 1986/1 - Experiments with digitally mastered LaserVision optical discs](docs/laserdisc/BBC-Experiments_with_digitally_mastered_laservision_optical_discs-1986-01/BBC-Experiments_with_digitally_mastered_laservision_optical_discs-1986-01.md)  
	BBC Research Department report describing experiments in which digital data (an animated BBC 1 logo sequence and pseudo-random test data) was mastered directly onto a LaserVision disc as NRZ pits and replayed on a modified domestic player. Covers the mastering setup, replay equalisation and pre-amplifier modifications, measured packing density, error-burst statistics and Reed-Solomon correction overhead, and estimates achievable data rates (up to ~50 Mbit/s) and capacity (~9 Gbyte per side).

- [Bögels (1976) - System coding parameters, mechanics and electro-mechanics of the reflective video disc player](docs/laserdisc/System-Coding-Parameters-Mechanics-and-Electro-Mechanics-of-the-Reflective-Video-Disc-Player/System-Coding-Parameters-Mechanics-and-Electro-Mechanics-of-the-Reflective-Video-Disc-Player.md)  
	IEEE Transactions on Consumer Electronics paper from Philips explaining the choice of coding system for the reflective optical video disc. Covers direct FM encoding of composite NTSC video on an 8 MHz carrier with two FM audio carriers at 2.3 MHz and 2.8 MHz, the resulting spectrum, intermodulation and pit-asymmetry products, optical stylus MTF, noise, defocusing and crosstalk, disc surface contamination, and the focus, radial and tangential servo systems.

- [Bouwhuis and Braat (1978) - Video disk player optics](docs/laserdisc/AO-17-13-1993-Video-Disk-Player-Optics/AO-17-13-1993-Video-Disk-Player-Optics.md)  
	Applied Optics paper describing the readout optics of the Philips VLP player. Covers the relationship between numerical aperture, bandwidth, track density and playing time, the player transfer function, intermodulation, differential readout, alternative track formats, and methods for generating radial tracking and focus error signals.

- [Dil and Wesdorp (1979) - Control of pit geometry on video disks](docs/laserdisc/AO-18-18-3198-Control-of-Pit-Geometry-on-Video-Disks/AO-18-18-3198-Control-of-Pit-Geometry-on-Video-Disks.md)  
	Applied Optics paper describing optical techniques for measuring pit depth, width and wall slope on video disks throughout mastering and replication. Covers a resist development model, monitoring of diffracted spectral orders during development, and phase depth measurements on silver-coated masters.

- [Heemskerk (1978) - Noise in a video disk system: experiments with an (AlGa)As laser](docs/laserdisc/AO-17-13-2007-Noise-in-a-Video-Disk-System/AO-17-13-2007-Noise-in-a-Video-Disk-System.md)  
	Applied Optics paper investigating the noise sources in optical video disk readout. Compares light source, disk and receiver noise at different light levels, and demonstrates playback using an AlGaAs diode laser in place of the usual He-Ne laser, including self-coupled optical feedback detection.

- [Hopkins (1979) - Diffraction theory of laser read-out systems for optical video discs](docs/laserdisc/JOSA-69-1-4-Diffraction-Theory-of-Laser-Read-Out-Systems-for-Optical-Video-Discs/JOSA-69-1-4-Diffraction-Theory-of-Laser-Read-Out-Systems-for-Optical-Video-Discs.md)  
	Journal of the Optical Society of America paper giving a full scalar diffraction analysis of video disc read-out. Derives the fundamental and harmonics of the read-out signal, and treats tracking error, focus error, aberrations, crosstalk between adjacent tracks, and intermodulation between pit-spacing and pit-length modulation frequencies, with numerical results.

- [IEC 60856:1986 - Laservision PAL](docs/laserdisc/IEC-60856-1986-Laservision-PAL/IEC-60856-1986-Laservision-PAL.md)  
	Base mechanical, optical, and operational specification for prerecorded reflective optical videodiscs in the Laservision system. Covers 50 Hz, 625-line PAL-compatible LaserDisc media.

- [IEC 60856:1986 Amendment 1 - Laservision PAL](docs/laserdisc/IEC-60856-1986-Laservision-PAL-Amendment-1/IEC-60856-1986-Laservision-PAL-Amendment-1.md)  
	Adds push-pull radial differential tracking signal requirements to the PAL Laservision specification. Covers PAL LaserDisc tracking and measurement characteristics.

- [IEC 60856:1986 Amendment 2 - Laservision PAL](docs/laserdisc/IEC-60856-1986-Laservision-PAL-Amendment-2/IEC-60856-1986-Laservision-PAL-Amendment-2.md)  
	Updates PAL Laservision mechanical and optical requirements and adds provisions related to digital audio implementation. Covers PAL LaserDisc disc construction and extended format details.

- [IEC 60857:1986 - Laservision NTSC](docs/laserdisc/IEC-60857-1986-Laservision-NTSC/IEC-60857-1986-Laservision-NTSC.md)  
	Base mechanical, optical, and operational specification for prerecorded reflective optical videodiscs in the Laservision system. Covers 60 Hz, 525-line M/NTSC-compatible LaserDisc media.

- [IEC 60857:1986 Amendment 1 - Laservision NTSC](docs/laserdisc/IEC-60857-1986-Laservision-NTSC-Amendment-1/IEC-60857-1986-Laservision-NTSC-Amendment-1.md)  
	Adds push-pull radial differential tracking signal requirements to the NTSC Laservision specification. Covers NTSC LaserDisc tracking and measurement characteristics.

- [IEC 60857:1986 Amendment 2 - Laservision NTSC](docs/laserdisc/IEC-60857-1986-Laservision-NTSC-Amendment-2/IEC-60857-1986-Laservision-NTSC-Amendment-2.md)  
	Updates NTSC Laservision mechanical and optical requirements and adds provisions related to digital audio implementation. Covers NTSC LaserDisc disc construction and extended format details.

- [Isailović (1985) - Videodisc and Optical Memory Systems](docs/laserdisc/Videodisc-and-Optical-Memory-Systems/Videodisc-and-Optical-Memory-Systems.md)  
	Prentice-Hall textbook by Dr. Jordan Isailović covering the theory and technology of videodisc and optical data storage systems. Covers optical and capacitive disc recording and mastering, optical and capacitive pickup playback (including MTF compensation, time-base error and player servo systems), fundamentals of geometrical, wave and Fourier optics, videodisc channel noise and dropout characterization, and optical memories (recording media, antireflection structures and recording codes), with mathematical appendices and a full index.

- [Jacobs (1978) - Laser beam recording of video master disks](docs/laserdisc/AO-17-13-2001-Laser-Beam-Recording-of-Video-Master-Disks/AO-17-13-2001-Laser-Beam-Recording-of-Video-Master-Disks.md)  
	Applied Optics paper describing real-time mastering of video disks by exposing photoresist with an intensity-modulated laser beam. Covers the exposure and development process, standing waves, the laser beam recorder and its servo systems, substrate and photoresist technology, and test methods for pit geometry and duty cycle.

- [Kenney and Hoogendijk (1974) - Signal processing for a video disc system (VLP)](docs/laserdisc/Signal-Processing-for-a-Video-Disc-System-VLP/Signal-Processing-for-a-Video-Disc-System-VLP.md)  
	IEEE Transactions on Broadcast and Television Receivers paper describing the early Philips VLP NTSC crossband system, which preceded direct composite FM recording. Covers the recorded spectrum with separate 1.68 MHz colour carrier, pilot and FM audio carriers, record and playback signal processing, dropout correction, time-base colour correction, and the choice of colour carrier frequency.

- [Korpel (1978) - Simplified diffraction theory of the video disk](docs/laserdisc/AO-17-13-2037-Simplified-Diffraction-Theory-of-the-Video-Disk/AO-17-13-2037-Simplified-Diffraction-Theory-of-the-Video-Disk.md)  
	Applied Optics paper presenting a simplified, semiquantitative diffraction model of video disk readout that needs no computer solution. Covers central aperture and push-pull detection, MTF and pit-depth dependence, defocus, and tracking signals.

- [US 4,485,483 - FM stereophonic system incorporating companding of difference signal](docs/laserdisc/US4485483-2-FM-Stereophonic-System-Incorporating-Companding-of-Difference-Signal/us4485483.md)  
	Patent describing an FM stereophonic broadcasting system in which the L-R difference signal is compressed and carried on a quadrature-phased subcarrier alongside the conventional difference signal, then complementarily expanded at the receiver. Covers the composite baseband arrangement, transmitter and receiver block diagrams, and the resulting signal-to-noise and coverage improvements, while remaining compatible with existing monophonic and biphonic receivers.

- [Velzel (1978) - Laser beam reading of video records](docs/laserdisc/AO-17-13-2029-Laser-Beam-Reading-of-Video-Records/AO-17-13-2029-Laser-Beam-Reading-of-Video-Records.md)  
	Applied Optics paper applying the theory of imaging in partially coherent light to VLP disc readout. Derives expressions for the rf signal, modulation transfer, radial tracking signal, duty cycle modulation, intermodulation products, and crosstalk between tracks.

### Compact Disc

- [ECMA-130 - Data interchange on read-only 120 mm optical data disks (CD-ROM)](docs/efm/ECMA-130/ECMA-130.md)  
	Specifies the mechanical, physical, and optical characteristics of read-only 120 mm optical data disks (CD-ROM), together with the recording format: sector structure, EDC/ECC, CIRC error correction, scrambling, and eight-to-fourteen (EFM) channel coding.

- [IEC 60908:1999 - Audio recording: Compact disc digital audio system](docs/efm/IEC-60908-1999/IEC-60908-1999.md)  
	Specifies the compact disc digital audio system: disc mechanical and optical parameters, high-frequency and tracking signals, eight-to-fourteen modulation (EFM), CIRC error correction, and the subcode control and display system including CD Graphics and CD TEXT modes.

### VHS

- [SMPTE 32M-2004 - Video Recording — 1/2-in Type H — Cassette, Tape and Records](docs/vhs/SMPTE-32M-2004/markdown.md)  
	Specifies cassette, tape, and recording characteristics for Type H helical-scan ½-in VHS video tape recorders, including SP, LP, and EP modes, optional FM audio, compact video cassette dimensions, and high-performance type H parameters. Covers 525-line, 59.94-field NTSC systems.

- [JVC Video Technical Guide VTG82063](docs/vhs/JVC-Video-Technical-Guide-VTG82063/index.md)  
	Technical guide covering VHS and S-VHS format operation, recording and playback systems, mechanism descriptions, servo and signal processing circuits, tuner and audio sections, and related service reference material.
