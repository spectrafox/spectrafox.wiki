# Frota Resonance

This fit model is suited to fit resonances with a Frota lineshape.  
[H.O. Frota, Phys. Rev. B 45, 1096 (1992)](http://journals.aps.org/prb/abstract/10.1103/PhysRevB.45.1096)

For instance, such resonances occur in interference processes, such as the Kondo effect in scanning tunneling spectroscopy.
Notice: Delivers usually a better fit than the [Fano lineshape](FitModel_Fano).

Generalized Frota lineshape:
[S. Frank and D. Jacob, Phys. Rev. B 92, 235127 (2015)](http://journals.aps.org/prb/abstract/10.1103/PhysRevB.92.235127)

[[images/Frota_Formula.gif]]

Parameters:
- *y_0*: offset in *y* direction
- *x_center*: center of the resonance
- *A*: amplitude
- *Gamma*: width of the resonance
- *m*: linear background
- *phi*: lineshape factor