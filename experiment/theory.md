Introduction and Model Dimensions
In this tutorial you will learn how to simulate planar devices. As a typical example for a planar device,
you will analyze a Stripline. The following explanations on how to model and analyze this device can
be applied to other planar devices, as well.
Geometric Construction Steps
This tutorial will take you step by step through the construction of your model, and relevant screen
shots will be provided so that you can double-check your entries along the way. Download the given
link of emGine Environment. Go to emGine in the program file and double click to open the
simulator.<br>
Objective<br>
To design the Dipole Antenna at 3 GHz<br>
1.	Calculate the length and width of Dipole Antena at 3 GHz <br>
To simulate the Dipole Antenna<br>
1.	Specify the Dipole Antenna  parameter<br>
2.	Define the geometric modal<br>
3.	Define the material data and boundary condition<br>
4.	Run the simulation<br>
5.	Analyze the simulation results.<br>
Theory<br>
Dipole antenna is one of the simplest but more widely used types of antenna. A dipole antenna considered as straight collinear wire with a small space between them as shown in fir 1. These wire are  conducting wires normally of equal length. The most important thing to notice about a dipole antenna is that it has two parts, hence the term “Di” considered in its name. The space between two wires is used to apply a radio frequency voltage in an antenna. This dipole antenna is invented  in 1886 by a German physicist Heinrich Hertz. Its radiation pattern is Omni directional in the H-plane, which is required by many applications including mobile communications.
 
Figure1: Dipole Antenna
 
Half Wavelength Dipole Antenna: the term half wavelength of dipole antenna means that the length of the dipole antenna is equal to the half of the wavelength at any operating frequency.
Characteristics of Half Wavelength Dipole Antenna:
All dipoles are resonant near half wavelength (due to the non-zero radius, the resonant length is slightly shorter than λ/2), but not  at one wavelength.
The flatter (larger radius) the dipole, the broader the bandwidth
Its directivity (2.15 dBi) is reasonable – larger than short dipole although smaller than that of the full wavelength dipole.
The antenna is longer than a short dipole but much shorter than the full wavelength dipole, hence it is a good tradeoff between the directivity and the size.
The input impedance is not sensitive to  the radius  and is about 73 Ω, which is well matched with a standard transmission line of characteristic impedance 75 Ω or 50 Ω (with VSWR < 2). This is probably the most important and unique reason.
The wavelength of the antenna is given by:
 
Since the preferred dipole antenna is half wavelength dipole antenna hence the length of the antenna is
 
Question - Half Wavelength Dipole Antenna means that
 
	the length of the dipole antenna is equal to the wavelength at any operating frequency	
	the length of the dipole antenna is equal to the half of the wavelength at any operating frequency	
	the length of the dipole antenna is equal to the double of the wavelength at any operating frequency.	
	the length of the dipole antenna is equal to the one and half of the wavelength at any operating frequency.	
Question - Size of Half Wavelength Dipole Antenna is
 
	shorter than a short dipole but much longer than the full wavelength dipole	
	longer than a short dipole but much shorter than the full wavelength dipole	
	equal to the full wave length dipole	
	none of these	
Question - Directivity of Half Wavelength Dipole Antenna is
 
	larger than short dipole although smaller than that of the full wavelength dipole	
	shorter than short dipole although larger than that of the full wavelength dipole	
	not defined	
	none of these	
Question - The wavelength of the antenna is given by
 
	c/f	
	f/c	
	cf	
	none of these	
Question - Calculate the length of of Half Wavelength Dipole Antenna which is radiating at frequency 6 GHz.
 
	100 mm	
	50 mm	
	25 mm	
	12.5 mm	

