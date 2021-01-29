Welcome to the Soft-Power-MPPT wiki!

# FAQ

This is the place to enter your experiences...

**Q** What is the shunt rating?

**A** External shunts will usually be marked with the Amp rating, typically at 75mV.

A module might have a rating, eg an INA3221 has a maximum Vshunt of 163.8mV with an R100 shunt Resistor.
Calculate Amp rating with V=IR or V/R=I. 0.1638V / 0.1Ω = 1.6A The INA3221 is Rated at 1.6A.


**Q** How do I measure the R010 (10Ω) Shunt Resistor with my cheap multimeter?

**A** Put a low, medium and high amperage (within module capacity) across the shunt and measure the mV then calculate with V=IR or V/I=R. (Cheap multimeters can't measure very low Ohms.)

eg A measurement of 51mV at 5A is 0.051V / 5A = .010Ω, or a R010 shunt resistor. Average a few readings and enter a calibration factor if required.
