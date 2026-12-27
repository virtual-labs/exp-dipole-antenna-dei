## Theory


### 1. The center-fed dipole

A straight dipole consists of two equal conducting arms excited at the center. In this experiment the wire lies along the z-axis. Its total tip-to-tip length is $L$, its radius is $a$, and each arm has length $L/2$. The wire extends from $z=-L/2$ to $z=+L/2$.

An alternating source drives current along the wire. The resulting time-varying electric and magnetic fields carry energy away from the antenna. The direction of strongest radiation depends on how the fields from different parts of the wire combine.

### 2. Electrical length and resonance

For frequency $f$ in hertz, the free-space wavelength and wave number are

$$
\lambda=\frac{c}{f}, \qquad k=\frac{2\pi}{\lambda},
$$

where $c=299\,792\,458$ m/s. The electrical length in radians is $kL$. A physical length of $\lambda/2$ corresponds to $kL=\pi$.

The antenna presents a complex input impedance at its feed.

$$
Z_{\mathrm{in}}=R_{\mathrm{in}}+jX_{\mathrm{in}}.
$$

The real part represents power radiated and dissipated. The experiment assumes a perfect electric conductor (PEC), so conductor loss is zero. The imaginary part describes the net reactive behavior at the feed.

- $X_{\mathrm{in}}<0$ indicates capacitive behavior.
- $X_{\mathrm{in}}=0$ defines the resonance used in this experiment.
- $X_{\mathrm{in}}>0$ indicates inductive behavior.

The finite radius and electric fields near the wire ends influence resonance. The first resonant length is usually somewhat shorter than $\lambda/2$. The simulator reports the shortening ratio

$$
s=\frac{L_{\mathrm{res}}}{\lambda/2}.
$$

At 3 GHz, $\lambda/2$ is approximately 49.965 mm. With a radius of 0.5 mm the model gives $L_{\mathrm{res}}\approx46.193$ mm. Thus $s\approx0.9245$, corresponding to a reduction of about 7.55%.

**Design Mode** finds a length that gives zero reactance at the selected frequency. **Analysis Mode** evaluates an existing antenna. A frequency sweep also holds its physical dimensions fixed. As frequency increases, the wavelength decreases and the same wire becomes electrically longer.

### 3. Current distribution

Near the first resonance, the current magnitude is large near the center and approaches zero at the open tips. A useful thin-wire approximation for visualizing the envelope is

$$
|I(z)|\propto\left|\sin\left[k\left(\frac{L}{2}-|z|\right)\right]\right|,
\qquad -L/2\le z\le L/2.
$$

This approximation helps explain the shape. The simulator uses a precomputed complex current distribution, which also represents phase variation along the wire. The maximum can move away from the feed for electrically longer wires.

For a complex current phasor $\tilde I(z)$, the instantaneous signed current is

$$
i(z,t)=\mathrm{Re}\left[\tilde{I}(z)e^{j2\pi ft}\right].
$$

Advancing the phase by 180° reverses the signed current at every position while leaving its magnitude envelope unchanged. The animation slows this variation for observation.

### 4. Radiation patterns and beamwidth

The polar angle $\theta$ is measured from the positive z-axis. The azimuth angle $\phi$ is measured around that axis. For the half-wave-like dipole in this experiment, radiation is strongest broadside to the wire and has nulls along its axis.

| View | Plane or direction | Expected shape near first resonance |
|---|---|---|
| E-plane | A vertical plane containing the wire | Two opposite lobes with axial nulls |
| H-plane | Horizontal plane at $\theta=90^\circ$ | Circle with constant response in azimuth |
| 3D pattern | All directions | Ring-shaped maximum around the wire axis |

The circular H-plane indicates omnidirectional radiation in azimuth. An isotropic radiator would have the same intensity in every direction, including along the z-axis.

If $F$ denotes normalized far-field magnitude, normalized power $P_n$ and its relative level in decibels are

$$
P_n=F^2,\qquad P_{\mathrm{dB}}=10\log_{10}P_n=20\log_{10}F.
$$

At half power, $P_n=0.5$, $F=1/\sqrt{2}\approx0.707$ and the relative level is approximately −3.01 dB. An exact null corresponds to negative infinity in decibels. The polar display uses a finite −40 dB floor.

**Half-power beamwidth (HPBW)** is the angular separation between the half-power directions on either side of one maximum. For example, crossings at 50.736° and 129.264° give an E-plane HPBW of 78.528°. The uniform H-plane has no pair of half-power crossings, so the simulator reports HPBW as not applicable.

### 5. Matching, S11 and VSWR

The reference impedance $Z_0$ represents the real impedance of the system connected to the antenna. The default is 50 Ω. For a one-port antenna, the reflection coefficient and displayed S11 are

$$
\Gamma=\frac{Z_{\mathrm{in}}-Z_0}{Z_{\mathrm{in}}+Z_0},
\qquad S_{11,\mathrm{dB}}=20\log_{10}|\Gamma|.
$$

The reflected power fraction is $|\Gamma|^2$. The accepted power fraction is $1-|\Gamma|^2$. Return loss in decibels is the negative of the displayed S11 value.

$$
\mathrm{VSWR}=\frac{1+|\Gamma|}{1-|\Gamma|}.
$$

A perfect match requires $R_{\mathrm{in}}=Z_0$ and $X_{\mathrm{in}}=0$. Then $\Gamma=0$ and VSWR equals 1. Resonance alone only sets the reactance to zero.

**Worked example.** At the default 3 GHz resonance, $Z_{\mathrm{in}}\approx72.90+j0\ \Omega$. For a 50 Ω reference, $|\Gamma|\approx0.1863$, S11 is about −14.60 dB and VSWR is approximately 1.458. About 3.47% of incident power is reflected. Changing only the reference to 75 Ω reduces VSWR to approximately 1.029 because 75 Ω is closer to the input resistance. The antenna geometry and input impedance remain unchanged.

### 6. Directivity and realized gain

Directivity compares the maximum radiation intensity $U_{\max}$ with the average intensity over all directions. If $P_{\mathrm{rad}}$ is total radiated power, then

$$
D_{\max}=\frac{4\pi U_{\max}}{P_{\mathrm{rad}}},\qquad
D_{\mathrm{dBi}}=10\log_{10}D_{\max}.
$$

Gain includes radiation efficiency $\eta_{\mathrm{rad}}$. Realized gain also includes mismatch. In linear units,

$$
G=\eta_{\mathrm{rad}}D_{\max},\qquad
G_{\mathrm{realized}}=(1-|\Gamma|^2)G.
$$

Here $\eta_{\mathrm{rad}}=1$. At the default operating point the directivity is about 2.135 dBi and realized gain is about 1.981 dBi. The difference comes from reflected power.

### 7. Frequency response and impedance bandwidth

The frequency of zero reactance, the frequency of minimum S11 and the frequency of maximum realized gain can differ. Resistance varies with frequency as well as reactance. Realized gain also depends on the radiation pattern.

The −10 dB criterion corresponds to a reflected power fraction of 0.1. For the continuous matched interval between the lower and upper crossings $f_L$ and $f_H$,

$$
BW=f_H-f_L,\qquad f_c=\frac{f_H+f_L}{2},\qquad
FBW=\frac{BW}{f_c}\times100\%.
$$

The default sweep gives crossings near 2.815327 and 3.133188 GHz. The bandwidth is approximately 317.86 MHz and the fractional bandwidth is 10.69%. If a crossing lies outside the sweep, the available data may establish only a lower bound. The sweep edge cannot be assumed to be the crossing.

### 8. Scope of the simulation

The simulator interpolates precomputed method-of-moments (MoM) data for a straight, symmetric PEC wire in free space. The ideal source extends over a width of $2a$ at the center. The schematic feed symbol does not specify a physical gap.

The supported geometry satisfies $0.35\le L/\lambda\le0.65$, $10^{-4}\le a/\lambda\le0.01$ and $L/a\ge40$. These conditions must hold throughout a sweep. The interface also checks individual input ranges.

A practical feed, finite conductor losses and nearby objects can change the response. Impedance is particularly sensitive to the feed representation away from resonance. Use the results to study trends and compare designs within the model's range.
