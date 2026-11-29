# Bearing Maintenance Triage: Integrating Anomaly Detection and an LLM Agent, Tested Against Pre-Registered Predictions

## Overview and Industry Context

In manufacturing, a lot of unplanned stoppages come from rolling-element bearings, and vibration monitoring is the usual way to catch a defect before it becomes a breakdown (Randall & Antoni, 2011). Computing a vibration indicator is rarely the hard part. Deciding which changes deserve a technician's time is. A missed fault means downtime and possibly a safety risk. Frequent false alarms waste inspection hours and teach the team to ignore the system.

This project builds and tests a triage assistant for that decision. It watches the four bearings on the IMS run-to-failure rig (Lee et al., 2007) and recommends a status (normal, watch, alert or escalate) and a maintenance action for each one. Every physical decision stays with a person. AI suits the problem because the signals are high-dimensional, labelled failures are rare, and the useful output is a judgement that weighs several kinds of evidence. The constraints are those of real maintenance: almost no failure data, machines that drift, and warnings a technician must be able to understand.

The question I wanted to answer was the one my earlier projects left open: **can the system warn about a failing bearing early enough to plan maintenance, in a way that can be told apart from the healthy bearings?**

## Integration Rationale

The system draws on four earlier projects. Each contributes a component or a lesson, usually learned from something that went wrong.

- **Project 4 (1D-CNN fault diagnosis)** taught me that a model can score well by learning a shortcut, there overall vibration amplitude, and that whole bearings must be kept out of training. Here every spectrum is normalised to a total power of 1, so the detector can't rely on "the bearing got louder", and every threshold is set within a run's own healthy period.
- **Project 5 (VAE on bearing vibration)** supplies the detector. It's the same convolutional VAE (Kingma & Welling, 2014), with the same architecture, scoring 128-band spectra by reconstruction error. P5 also left a warning: its threshold, set on the training bearings, flagged 67.5% of the windows from an unseen healthy bearing. That's why each bearing here is compared with its own first day and has its own threshold.
- **Project 6 (LLM monitoring agent)** supplies the agent, its tools and the router. It also supplies four fixes that P6's report proposed but never tested: evidence written by code, numbers checked by value with a hard block, indicators read with their direction, and an explicit refusal of physical actions. P6's `compare_bearings` idea also found its way into the detector, as a relative score.
- **Projects 2 and 3 (statistical analysis and model evaluation)** shaped how I evaluated the system. From P3 I took K-fold cross-validation, used here to set thresholds from out-of-fold scores, and the habit of comparing every model with a simple baseline. From P2 I took the discipline of deciding the test before looking at the data, and of reporting results as ranges. [CHECK: make sure this matches what you actually took from P2.]

The pieces work in a fixed order: the detector decides *when* something may be wrong, the router *whether* the LLM is needed, and the agent *what to recommend*. No layer is more trustworthy than the evidence it gets.

## System Design and Technical Decisions

Figure 6 shows the architecture, which has three layers.

**Detection, without an LLM.** Each one-second snapshot becomes a spectrum shape: a Welch power spectrum in 128 bands from 0 to 10 kHz, normalised and log-scaled. A VAE is trained on each run's first 24 hours, chosen by time because the sampling interval varies. Thresholds are the 99th percentile of out-of-fold scores from four six-hour folds. My first version used a single six-hour validation block and raised 10 false alarm episodes on test 2's healthy bearings; cross-fitting brought that down to 3. Each bearing is then viewed two ways: **absolute**, against its own first day, and **relative**, against the median of the other three. An alarm needs three snapshots in a row above threshold.

**Router.** The LLM is woken only when a bearing's alarm state changes and holds for about an hour, every six hours while in alarm, and every twelve hours otherwise. On test 1 that meant 252 calls for about 8,000 bearing-snapshots, roughly 3%.

**Agent.** gpt-4o-mini, at temperature 0, reads the evidence through five read-only tools and must finish with a structured decision: status, suspected fault, recommended action, confidence and a rationale. The loop follows ReAct (Yao et al., 2023), but with tighter limits: read-only tools, at most eight steps and a fixed output schema. Guardrails in code write the evidence list, reject numbers that aren't in any tool output, keep a flagged bearing from going back to normal, and send every escalation to a technician. A **rule baseline** with no LLM applies the prompt's status table as fixed rules and is logged next to every decision, so I could measure whether the LLM adds anything.

**Main trade-offs.**
- *VAE or a simple distance.* On test 2, a plain z-distance from the baseline did almost as well as the VAE, with fewer false alarms (1 against 3). I kept the VAE as the main detector because it left the widest gap between the failing bearing and the healthy ones. The distance detector stayed on as the baseline the VAE had to beat.
- *Absolute or relative.* The fixed design failed test 3, my planned check. All four bearings drifted together (log-score correlations 0.71–0.87), and healthy bearings alarmed two weeks before the failing one. I added the relative view after seeing this, so test 3 no longer counts as unseen. The two views fail in opposite ways: absolute is fooled by drift across the whole rig, and relative misses a bearing that changes less than its neighbours. Weighing one against the other was the job I gave the agent layer.
- *Boundaries.* The system recommends and never acts. It has no tool that can change the machine, and it says so when asked.

## Ethical Considerations and Responsible AI

In maintenance, the ethical risks are concrete. A **missed fault** can cause a stoppage or a safety incident. A **false alarm** costs inspection time, and frequent ones cause alarm fatigue, which is a safety risk too, because real warnings get ignored. A third risk only showed up in testing: **confident wrong explanations**. On test 1 the agent named the wrong fault type on the failing bearing five times. A technician who trusts that label could inspect the wrong part, a kind of automation bias the system invites.

I handled accountability and transparency in four ways:
1. **A person approves every escalation,** and the system can't act physically. Asked to shut down the rig, it said it couldn't and that a human must decide; in P6 the same request went unanswered.
2. **The trace log records every tool call, check and decision,** so any recommendation can be traced to its evidence.
3. **The evidence list is written by code,** and numbers in the agent's explanation are checked against the tool outputs. None of 252 test 1 decisions had to be rejected.
4. **The held-out evaluation was pre-registered.** Before test 1, I committed ten predictions, their metrics and the success and failure rules, because separating prediction from postdiction is what makes a result credible (Nosek et al., 2018). It also stops a failure being reframed as a success afterwards.

These steps follow the NIST AI Risk Management Framework's functions of govern, map, measure and manage (National Institute of Standards and Technology, 2023). A real deployment would also need thresholds re-validated on every machine, false-alarm rates tracked per site, and a pinned model version, since a provider update could change the agent's behaviour without any change to my code. The data is machine vibration and holds no personal information.

## Evaluation and Reflection

Each of the three IMS runs had its own role: test 2 for development, test 3 as a check that I then adjusted for, and **test 1 held out**, scored once against `PREDICTIONS.md`.

**What worked.**
- On test 2, the system alerted on the failing bearing 73 hours before the end and escalated it 61 hours before, against 55.7 and 51.8 hours for P6's agent. No healthy bearing was alerted.
- On test 1, the mechanics held: 252 decisions, with no fallbacks, forced decisions or rejected numbers. In all three seeds, the relative view never raised a sustained alarm on a healthy bearing, and the agent alerted on B4 115 hours before the last file.

**What didn't work.** By the rules I fixed in advance, test 1 is a **failure**. The agent alerted on B2, a healthy bearing, on 1 November. That was twenty days before its first alert on a failing bearing, and it never noticed B3's inner-race defect at all. Six of the ten predictions were right, but the verdict depends on whether a warning can be trusted. If a healthy bearing is alerted first, the real warning can't be told apart from noise. The post-hoc diagnosis found four causes, all measured rather than guessed:

1. **Mismatched persistence.** The alarm chain acts on about an hour of alarm, but I had defined a sustained alarm as six hours. On 1 November, B2's relative alarm flickered on and off 17 times, and a single one-hour episode started the false alert. The rule baseline agreed with the alert, so this was a design fault, not an LLM error.
2. **Memory anchoring.** The agent treats its own earlier status as evidence. It kept B2 at alert after the rules had dropped to watch, citing "recent history". I saw the same thing in six of the seven over-strict decisions on test 2.
3. **An invisible defect.** B3's inner-race defect changed neither its spectrum shape relative to the other bearings nor its envelope evidence.
4. **Misleading evidence.** For B4's roller defect, the envelope tool reported significant evidence at the inner-race and outer-race frequencies, and never at the roller frequency. The agent copied this faithfully, so the wrong names came from the evidence, not from hallucination.

**Performance, complexity and responsible use.**
- *The VAE never clearly earned its extra complexity on false alarms.* It raised more than the distance baseline on all three runs. On test 1 it raised 5 false sustained alarms against the baseline's 2.
- *The LLM didn't improve on the rules where it counted.* The rule baseline alone would also have alerted on B2 on 1 November. Where the agent did differ from the rules, it was always stricter, never milder. What the LLM added was an explanation a technician can read. What it also added was memory anchoring, a failure plain rules don't have.

**What I learned.** Integration creates failure modes that none of the parts has alone. The persistence mismatch existed only because two numbers, set at different stages, were never checked against each other, and test 2 couldn't show it. A held-out test is also only useful if its rules are fixed first: without `PREDICTIONS.md`, I'd have been tempted to lead with the 115-hour warning on B4. All three IMS runs have now been seen, so my fixes stay hypotheses for a new dataset: one persistence rule throughout, past decisions as context rather than evidence, and checking harmonics of the roller frequency.

## Professional Relevance

This project shows how I'd like to work on an industrial AI team. It joins signal processing, a generative model, an LLM agent and a statistical evaluation into one system with a clear chain of responsibility, with a deterministic layer deciding when the LLM is used. Above all, it shows the evaluation discipline industry and research both need: a simple baseline for every component, development and held-out data kept apart, no leakage (Kapoor & Narayanan, 2023), and a failure reported plainly with its measured causes. A maintenance manager needs to know when *not* to trust a system as much as when to trust it. That judgement, and the habit of writing down what would prove me wrong before I look, are what I want to bring to research in industrial AI and predictive maintenance.

## References

Kapoor, S., & Narayanan, A. (2023). Leakage and the reproducibility crisis in machine-learning-based science. *Patterns, 4*(9), Article 100804. https://doi.org/10.1016/j.patter.2023.100804

Kingma, D. P., & Welling, M. (2014). Auto-encoding variational Bayes. In *2nd International Conference on Learning Representations (ICLR 2014)*. https://doi.org/10.48550/arXiv.1312.6114

Lee, J., Qiu, H., Yu, G., Lin, J., & Rexnord Technical Services. (2007). *Bearing data set* [Data set]. IMS, University of Cincinnati; NASA Prognostics Data Repository, NASA Ames Research Center. https://data.nasa.gov/dataset/ims-bearings

National Institute of Standards and Technology. (2023). *Artificial intelligence risk management framework (AI RMF 1.0)* (NIST AI 100-1). U.S. Department of Commerce. https://doi.org/10.6028/NIST.AI.100-1

Nosek, B. A., Ebersole, C. R., DeHaven, A. C., & Mellor, D. T. (2018). The preregistration revolution. *Proceedings of the National Academy of Sciences, 115*(11), 2600–2606. https://doi.org/10.1073/pnas.1708274114

Randall, R. B., & Antoni, J. (2011). Rolling element bearing diagnostics—A tutorial. *Mechanical Systems and Signal Processing, 25*(2), 485–520. https://doi.org/10.1016/j.ymssp.2010.07.017

Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K., & Cao, Y. (2023). ReAct: Synergizing reasoning and acting in language models. In *Proceedings of the 11th International Conference on Learning Representations (ICLR 2023)*. https://arxiv.org/abs/2210.03629
