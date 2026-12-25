## Research statement – detecting mooring-line degradation from a few sensors

Question: How could early degradation of a mooring line, such as a gradual loss of stiffness, be detected in a floating offshore wind turbine using only a few sensors on the tower and platform while wind and wave conditions keep changing?
A mooring line cannot be watched directly, but its stiffness shapes how the whole platform moves. When a line loses stiffness, the restoring force in its direction weakens. The platform then drifts further for the same wind thrust, and its slow horizontal motions (surge, sway and yaw) oscillate at slightly longer periods. Changing weather also moves these quantities, often by more than early damage does. My approach is therefore to predict how the healthy system should respond to the measured conditions, and to look for changes that the conditions cannot explain, with physics telling me where to look.

1 Methods

I would combine three layers, each covering a weakness of the others.
Layer 1: features with a physical meaning. From a platform motion unit (accelerations and angular rates), a GNSS position sensor and a tower accelerometer, I would compute features over windows of 30–60 minutes. The windows must be long because slow-drift motions have periods of a minute or more. The features would be:
the mean platform offset and yaw angle;
the low-frequency spectra of surge, sway and yaw;
natural frequencies and damping, estimated by operational modal analysis such as stochastic subspace identification.
These features are the ones a stiffness change should move. They also stay interpretable when something goes wrong.
Layer 2: a healthy-response model that accounts for conditions. I would learn a mapping from the environmental and operating inputs to the expected value of each feature. The inputs are wind speed and direction, significant wave height, peak period, wave direction, rotor thrust (estimated from power, pitch and rotor speed), and water level. A Gaussian process or a small neural network with uncertainty would give an expected value and a confidence band for each feature. The quantity to monitor is the normalised residual: observed minus expected, divided by the predicted spread. A physics prior keeps the model honest outside the training data: for example, mean offset should grow roughly with thrust divided by stiffness.
Layer 3: tracking stiffness itself, and deciding. In parallel, I would fit a reduced-order model of the horizontal platform dynamics, with one restoring stiffness per line direction. An unscented Kalman filter would track the stiffnesses as slowly varying states, as digital-twin work on floating turbines already does for structural states (Branlard et al., 2024). A sequential change test (CUSUM) on the residuals and on the estimated stiffnesses would raise an alert only after the evidence accumulates, with the false-alarm rate fixed in advance.
One extra test uses geometry. One degraded line weakens restoring in one direction only, while weather changes affect every direction. Comparing residuals across directions, or against neighbouring turbines in the same farm, cancels much of the shared environmental effect. In my MSc work on bearing monitoring, comparing each bearing with the others on the same shaft removed drift that every sensor shared. That is the same idea applied to a different structure.

2 Data

Three kinds of data, used in order of increasing realism:
Simulation (main training and stress-testing). Coupled simulations, for example OpenFAST with MoorDyn, over a grid of wind and sea states. Each case would be run healthy and with stiffness reduced in one line by small to moderate amounts, either step changes or slow ramps. The output would be only the signals a real turbine has: platform motions, tower acceleration and operating data. Simulation is the only place where the true degradation is known exactly, so it lets me measure the smallest loss each method can detect.
Wave-basin tests. Model-scale tests, such as those your group has already used to verify digital twins, with a line deliberately softened, for example with a spring element. These add real sensor noise and model error while keeping control of conditions.
Field data. At least one year of healthy operation from a full-scale turbine, covering seasons and storms, together with metocean data (a wave buoy or hindcast) and operator records of inspections and line replacements. A long healthy baseline matters more than clever models: the detector can only judge conditions it has seen.

3 Validation

The main risk is fooling myself, so the test design comes before the results.
Hold out conditions, not just samples. Train on some sea states and wind directions, and test on others never seen, including the most severe ones. Hold out degradation sizes and the line that degrades as well. A random split of simulation windows would leak conditions between training and testing and overstate performance.
Measure what an operator needs. For each method: the smallest stiffness loss detected, the time from onset to alert, and the false alarms per year on healthy data at that setting. The first two are reported as curves against the third, not as a single accuracy figure.
Compare with simple baselines. Every model is compared with plain thresholds on mean offset and on natural period. A complex model that cannot beat them has not earned its place.
Fix the rules first. Before scoring basin or field data, I would write down the predictions, the alert threshold and what counts as success, and commit them with a timestamp. In my MSc capstone this protocol showed that a system which looked good on development data failed on held-out data, and it let me report that honestly.
Check that the physics agrees. When the filter reports lower stiffness in one direction, the mean offset and natural period in that direction should have changed in the expected way. An alert that does not hang together physically is a warning sign in itself.

4 What could cause the approach to fail

Look-alike changes. Marine growth, tide and current, ballast changes or a new controller setting can shift offsets and natural periods much as stiffness loss does. Logging these, and checking whether the change is direction-specific, reduces this risk but does not remove it.
Too little signal. In a redundant mooring system, a small loss in one line may move the platform’s response less than normal scatter does. Some degradation will be undetectable from tower and platform sensors alone, and the work should state that limit rather than hide it.
Slow estimates. Slow-drift features need long windows, so detection takes hours to days. That suits gradual degradation, but not a sudden line failure.

Gap between simulation and reality. A model trained mostly on simulation can learn the simulator’s habits. The basin and field stages exist to expose this, and physics-based features travel better between them than raw signals do.
Sensor faults. A drifting GNSS sensor or a misaligned motion unit could look like platform drift. Redundant sensors and checks against the physical model are the defence.

Weather outside the baseline. Conditions not covered by the healthy baseline, such as a rare storm direction, produce large residuals for the wrong reason. The model’s uncertainty band should widen there, and alerts should be held back.
The parts not fitting together. From my own work, an approach can fail where its components meet rather than inside any one of them. Mismatched persistence rules between alerting and evaluation caused my capstone’s first false alarm. I would test the full chain end to end, not only each model.

#### Reference

Branlard, E., et al. (2024). A digital twin solution for floating offshore wind turbines validated using a full-scale prototype. Wind Energy Science, 9, 1–24. https://doi.org/10.5194/wes-9-1-2024
