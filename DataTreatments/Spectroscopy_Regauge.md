# Regauge dI/dV Spectroscopy Data to the Numeric Derivative of the Current

Regauging dI/dV data is one of the core features of SpectraFox,
and one of the reasons for its initial development.

In scanning tunneling spectroscopy one is interested in the conductance of the sample,
so in the change of the current with a change of the bias (dI/dV).
A calculation via the numeric derivative of the current-versus-bias signal would
be prone to noise. Therefore one uses a lockin amplifier to record this signal.
This enhances the signal quality significantly.

The disadvantage of this technique is the lost physical dimension of the data.
The output of the amplifier is just a single voltage. SpectraFox is able
to reconstruct the real physical dimensions with the following tool:

[[images/RegaugeToNumericDerivative.png]]

In the tool you have to select in \(A\) the current recorded together with the dI/dV-signal of the lockin amplifier.
The current will get smoothed in \(B\), and then the numeric derivative is calculated.
If the current signal is very noisy, the smoothing may need a larger averaging window.
The dI/dV-signal of the lockin amplifier \(C\) is then fitted by a quick least square fit to the
numerically derived current. It is assumed, that the lockin amplifier adds an offset to the data \(*y0* in D\),
and stretches the data by a linear factor \(*m* in D\). The output can **and should** be checked in \(E\).
A quick check may be done in linear current-versus-voltage areas, where the order of magnitude on dividing the current
by the voltage should match with the corresponding regauged value in \(E\).