# Research statement: detecting mooring-line degradation from a few sensors

**Question:** How could early degradation of a mooring line, such as a gradual loss of stiffness, be detected in a floating offshore wind turbine using only a few sensors on the tower and platform while wind and wave conditions keep changing?

A mooring line is hard to watch directly, but it affects how the whole platform moves. If a line gets softer, the platform is pushed further by the same wind, and its slow motions (surge, sway and yaw) take slightly longer to go back and forth. The trouble is that the weather changes the same things, often by more than early damage does. So I would first learn how the healthy platform responds to given conditions, and then look for changes that the conditions don't explain.

What "loss of stiffness" means depends on the mooring. Lines degrade through corrosion, wear, fatigue or, in synthetic ropes, creep. A catenary chain holds the platform mostly through its weight, so losing steel matters more than a change in elasticity. In a taut line, the axial stiffness does most of the work. I would settle this for the chosen design first, because it decides which signals should move.

## 1. Methods

I would use three layers.

**Layer 1: features with a physical meaning.** The sensors would be a motion unit on the platform, a GNSS receiver and an accelerometer on the tower. From these I would compute:

- the mean platform offset and yaw angle;
- the low-frequency spectra of surge, sway and yaw;
- natural frequencies and damping, using operational modal analysis such as stochastic subspace identification.

Time resolution is a real limit here. If the surge period is around 110 seconds, a one-hour window resolves its frequency to about 3%. A 5% drop in total stiffness moves that frequency by only about 2.5%, and damage in a single line may change the total by less. One window can't show that, so I would combine estimates from many windows in similar conditions.

**Layer 2: a model of the healthy response.** A Gaussian process, or a small neural network with uncertainty, would predict each feature from the wind, the waves, the water level and the rotor thrust (estimated from power, pitch and rotor speed). What I monitor is the difference between measured and predicted, divided by the predicted spread. I would build simple physics into the model, for example that mean offset grows roughly with thrust divided by stiffness, so that it behaves sensibly where data is thin.

The wave inputs need care, because the turbine itself has no wave sensor. I would start with hindcast data or a nearby buoy, then test how much is lost if the sea state is estimated from the platform's own motion.

**Layer 3: tracking the stiffness and deciding.** Alongside this, I would fit a reduced-order model of the platform's horizontal motion with one stiffness parameter per line, and let an unscented Kalman filter track those parameters as they slowly change. Kalman filters have already been used in a digital twin of a full-scale floating turbine to estimate structural states and tower loads (Branlard et al., 2024). A CUSUM test on the residuals and the stiffness estimates would raise an alert only once enough evidence has built up.

The filter can't always tell the lines apart. When the wind holds the platform to one side, the slack line hardly affects the motion, so the data says little about it. I would check which lines can be estimated in which wind directions, and update a line's estimate only when it can be.

Direction also helps to separate damage from weather. Wind and waves are directional too, so one odd day in one direction proves little. A loss that stays with the same line across many wind and wave directions is much harder to blame on the weather. In a wind farm, neighbouring turbines give another comparison. I tried a similar idea in my MSc capstone on bearing monitoring, where I compared each bearing with the others on the same shaft. On the held-out run no healthy bearing reached a sustained alarm in that comparison, but it also missed one of the two defects. I would use it as one piece of evidence and not rely on it alone.

## 2. Data

- **Simulation.** Coupled simulations, for example OpenFAST with MoorDyn, over many wind and sea states. Each case would be run healthy and with one line weakened, either suddenly or slowly. The detector would see only the signals a real turbine has. Because I know the true damage here, I can measure the smallest loss each method finds.
- **Wave-basin tests.** A scale model with one line softened on purpose, for example with a spring. This adds real sensor noise and modelling error while the conditions stay under control.
- **Field data.** At least a year from a full-scale turbine, covering all seasons and some storms, with metocean data and the operator's records of inspections and line replacements. I think a long healthy record will matter more than a clever model, since the detector can only judge conditions it has seen.

## 3. Validation

It would be easy to fool myself on this problem, so I would design the tests before looking at results.

- **Hold out whole conditions.** I would train on some sea states and wind directions and test on others, including the most severe. I would also hold out some damage levels and one of the lines. Splitting simulation windows at random would put nearly the same conditions in both sets and make the results look better than they are.
- **Report what an operator needs.** That is the smallest loss detected and the time from onset to alert, each plotted against the number of false alarms per year. One year from one turbine can't prove a very low false-alarm rate, and I would say so.
- **Compare with something simple.** Every model has to beat plain thresholds on mean offset and natural period. If it can't, I would use the thresholds.
- **Write the rules down first.** Before scoring basin or field data, I would commit my predictions, the alert threshold and what counts as success. I did this in my capstone. The system looked good on the development data and failed on the held-out run, and because the rules were already fixed I had to call it a failure.
- **Check the physics.** If the filter says a line has softened, the offset and period in that direction should have changed to match. If they haven't, I wouldn't trust the alert.

## 4. What could cause the approach to fail

- **Other changes that look like damage.** Marine growth, tide, current, ballast or a new controller setting can all shift the offset and the periods. Logging them and checking direction helps, but some cases will stay unclear.
- **Too little signal.** With several lines sharing the load, a small loss in one may be lost in normal scatter. Some damage probably can't be found from the tower and platform alone, and finding that limit would be a useful result in itself.
- **A baseline that isn't healthy.** If a line is already degrading in the first year, the model learns the damage as normal. An inspection at the start and a comparison with the design model would reduce this risk.
- **Slow detection.** Averaging many windows takes days or weeks. That is fine for gradual damage but no use for a line that suddenly breaks.
- **Simulation is not the sea.** A model trained mostly on simulation can learn the simulator's habits. The basin and field stages are there to catch this.
- **Sensor faults.** A drifting GNSS signal or a badly aligned motion unit can look like a moving platform, so I would want some redundancy and a check against the physical model.
- **Weather the model hasn't seen.** A rare storm direction gives large residuals for the wrong reason. The uncertainty should widen there, and alerts should wait.
- **Parts that don't fit together.** In my capstone, the first false alert came from two parts of the system using different rules for how long an alarm had to last. Each part worked as designed. I would test the whole chain together from early on.

## Reference

Branlard, E., Jonkman, J., Brown, C., & Zhang, J. (2024). A digital twin solution for floating offshore wind turbines validated using a full-scale prototype. *Wind Energy Science, 9*, 1–24. https://doi.org/10.5194/wes-9-1-2024
