## Procedure

1. Open the **Design and Characterization of Dipole Antenna** simulation. Review **Concept** and **Why 50 Ω?**, then select **Design and Simulation**.

2. In **Design Parameters**, keep **Design Mode** selected. Set the frequency to 3 GHz, wire radius to 0.5 mm, and reference impedance (Z₀) to 50 Ω. Click **Run Simulation** to calculate the resonant length.

3. Examine **3D View**, **Side View**, and **Cross-section** under **Geometry Preview**. Identify the two arms and the centre feed. Drag the 3D view to rotate the antenna.

4. Click **View results and plots**. Record the total length (L), input impedance (Zᵢₙ), S₁₁ in dB, VSWR, directivity, and realized gain. Expand **Additional results** and compare L with the ideal half-wave length (λ/2). Note the individual arm length and E-plane half-power beamwidth (HPBW).

5. Open **Current Distribution** under **Results & Analysis**. Select **Magnitude envelope** and locate the current maximum and minima. Select **Instantaneous current** and click **Play** to observe how the current changes over one cycle.

6. Open **Radiation Patterns** and select **2D Patterns**. Compare the E-plane and H-plane plots using **Normalized power**, **Normalized field magnitude**, and **Relative power (dB)**. Sketch both patterns and mark the half-power points on the E-plane plot.

7. Select **3D Pattern** and rotate the plot. Identify the directions of maximum radiation and the nulls relative to the dipole axis.

8. Open **Frequency Response**. Set the start frequency to 2.4 GHz, stop frequency to 3.6 GHz, and number of samples to 401. Click **Run Frequency Sweep**.

9. Open **S11** and record the minimum S₁₁ and its frequency. In **Input Impedance**, locate the frequency at which reactance crosses zero. Examine **VSWR** and **Gain and Directivity**. Compare the frequencies of zero reactance, minimum S₁₁, and maximum realized gain.

10. In **Frequency characterization**, record the lower and upper −10 dB crossings. Subtract the lower frequency from the upper frequency and convert the difference from GHz to MHz. Compare it with the displayed absolute impedance bandwidth and note the fractional bandwidth.

11. Switch to **Analysis Mode**. Check that **Total dipole length** matches L from Step 4. Keep the length, wire radius, and Z₀ fixed. Run the simulation at 2.7, 3.0, and 3.3 GHz. Record resistance, reactance, S₁₁, and VSWR at each frequency. Observe how the sign of reactance changes across resonance.

12. Return to 3 GHz, change Z₀ to 75 Ω, and click **Run Simulation**. Compare the input impedance, S₁₁, VSWR, and realized gain with the 50 Ω results at 3 GHz. Explain why changing the reference impedance affects the match even when the antenna geometry stays the same.

**Notes:**

- Record the results before changing modes or antenna inputs. Click **Run Simulation** after each change.
- If a −10 dB crossing is missing, record the reported bandwidth status or bound. Click **Use recommended sweep** to adjust the range and run the sweep again.
- The simulation models an ideal conducting dipole in free space. The current animation illustrates the RF cycle in slow motion.
