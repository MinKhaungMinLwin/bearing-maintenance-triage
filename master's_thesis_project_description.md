Description of Master’s thesis project

Min Khaung Min Lwin · MSc in Artificial Intelligence, Woolf University (delivered with Udacity), 2026

Project: Bearing Maintenance Triage. An unsupervised early-warning system for rolling-element bearing faults, with an LLM agent that reviews alarms, evaluated against predictions written before the held-out test was opened.
Problem and data. Machines rarely come with labelled failures, so a monitor must learn what healthy looks like and flag drift early without false alarms. I used the IMS bearing run-to-failure dataset (NASA): three tests, four bearings each. Test 2 was for development, test 3 for adjustment, and test 1 was held out

Method. Each vibration snapshot becomes a 128-band Welch spectrum, normalised for loudness. A convolutional variational autoencoder (8-dimensional latent, 48,961 parameters) learns each run’s first 24 hours as healthy, with cross-fitted alarm thresholds. A router decides when to call an LLM agent (gpt-4o-mini with guardrails), which runs envelope analysis at the bearing defect frequencies to name the likely fault and decide whether to alert.

Evaluation and results. I wrote ten predictions (P1–P10) before opening test 1.
- Test 2: first alert on the failing bearing 73 h before the end, none on the three healthy bearings; guardrails made 7 of 66 decisions stricter and none more lenient.
- Test 3: 162 false alarm episodes, against 73 for a simple distance baseline.
- Test 1 (held out): 6 of 10 predictions held and the failing bearing was flagged 115 h before the end, but a healthy bearing was flagged first, so I scored the test as a failure.

What I learned. I traced the failure to four causes: an alarm persistence rule that did not fit the flickering alarms on a healthy bearing, the agent anchoring on its own earlier decisions, one failing bearing that never showed in the expected frequency band, and a roller defect that appeared at other defect frequencies. Comparing each bearing with the others did not remove the shared drift and produced more false alarms, which showed me that the operating conditions need their own model.

The mooring problem has the same shape: few sensors, changing conditions and no labelled failures. I would bring the same discipline (simple baselines, held-out conditions, predictions written before testing) and add hydrodynamics and state estimation. Code: https://github.com/MinKhaungMinLwin/bearing-maintenance-triage. A paper on this work is in preparation.
