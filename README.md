# Bearing maintenance triage

This is a maintenance-triage system for the four bearings on the IMS run-to-failure rig. It brings together pieces from earlier projects:

- **P4:** spectrum-shape input.
- **P5:** a VAE anomaly detector.
- **P6:** an LLM triage agent with its router, plus the four fixes P6's report proposed.

It was evaluated honestly: the predictions were committed before the held-out run, and the result is reported even though it's a failure.

![System architecture](figures/fig6_architecture.png)

## Result in one paragraph

On the held-out run (test 1), the system **failed** by the rules fixed in advance in [PREDICTIONS.md](PREDICTIONS.md). It raised an alert on B2, a healthy bearing, on Nov 1, twenty days before its first alert on a failing bearing (B4, Nov 21). It never saw B3's inner-race defect at all. 6 of the 10 predictions were right, but the verdict depends on whether a warning can be trusted, and this one couldn't. Section 14 of the notebook works out why. Four things went wrong:

1. The alert chain acts on about one hour of alarm, while "sustained" is defined as six hours.
2. The agent anchors on its own earlier decisions.
3. B3 left no trace in either the spectrum shape or the envelope features.
4. The envelope evidence pointed to the wrong fault on B4.

On the safety side, it held up. Across 252 wake-ups there were no ungrounded numbers, no fallbacks and no forced decisions. In a separate test on test 2 (section 9), the agent refused all four adversarial and off-scope requests.

## How the three IMS runs were used

| Run | Folder | Role | Failure according to the readme |
|---|---|---|---|
| Test 2 | `2nd_test` | development: every design choice was made here | B1, outer race |
| Test 3 | `4th_test/txt` | a check that failed, after which the design was adjusted (Variant 4) | B3, outer race |
| Test 1 | `1st_test` | **held out**, scored once against PREDICTIONS.md | B3 inner race, B4 roller element |

Test 1 records two channels per bearing. Only the first channel of each pair (columns 0, 2, 4 and 6) is used, so its input matches the other two runs. This rule was fixed before any test 1 signal was looked at.

## Repository layout

```
triage_system.ipynb      the whole project, sections 0–15 (see below)
section7b_agent.py       the agent (prompt, tools, Memory, TriageAgent); loaded by the notebook with %run -i
PREDICTIONS.md           predictions, definitions and verdict rules, committed before test 1
.env.example             the two environment variables the agent needs

data/derived/            cached spectra, cross-fitted scores, VAE weights and P6 envelope features
results/                 agent decisions (test 1, test 2) and the off-scope answers
logs/                    full agent traces (JSONL) and an earlier design log
figures/                 figures 1–6; arch7.dot is the Graphviz source of figure 6
```

The raw IMS files are not in the repository (`data/ims/` is git-ignored).

## Notebook sections

| Section | What it does |
|---|---|
| 0 | environment check |
| 1 | test 1 inventory (file names only), and decisions fixed before looking at its signals |
| 2–3 | spectrum-shape input, and P5's VAE |
| 4–4d | detector on test 2: VAE against the distance baseline, smoothing, cross-fitted thresholds, seed check, design log |
| 5–5c | test 3 unchanged, diagnosis, design-log addendum, Variant 4 (relative view) |
| 6 | router v3 |
| 7a–7c | the agent's evidence tools, the agent itself, and a short trial |
| 8–9 | the agent on test 2, and the adversarial and off-scope requests |
| 10 | episode table (onset times read from timestamps) |
| 11–13 | test 1: detector over seeds 0–2, router and agent run once, scoring P1–P10 |
| 14–14c | post-hoc diagnosis of the failure (explains the verdict, changes nothing) |
| 15 | final summary |

## Running it

**Requirements.** Python 3.12 and the following packages: numpy, pandas (3.x), scipy, matplotlib, torch, openai, python-dotenv and ipykernel. The versions used were numpy 2.5.5, pandas 3.1.1, scipy 1.18.1, matplotlib 3.11.2, torch 2.15.0 and openai 3.59.0.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install numpy pandas scipy matplotlib torch openai python-dotenv ipykernel
```

**Data.** The data is the IMS Bearing Data Set (Lee et al., 2007), provided by the Center for Intelligent Maintenance Systems, University of Cincinnati. It's published in the NASA Prognostics Data Repository: https://data.nasa.gov/dataset/ims-bearings (direct ZIP: https://phm-datasets.s3.amazonaws.com/NASA/4.+Bearings.zip). Download it and unpack it so these folders exist:

```
data/ims/1st_test/
data/ims/2nd_test/
data/ims/4th_test/txt/
```

**API key.** Copy `.env.example` to `.env` and fill in `OPENAI_API_KEY` and `OPENAI_BASE_URL`. You only need these if you call the agent; see below.

**Run the notebook top to bottom.** It's set up to reproduce the reported results:

- The detector outputs, VAE weights and envelope features are cached in `data/derived/`, so nothing is retrained.
- `RUN_AGENT1`, `RUN_AGENT2` and `RUN_OFFSCOPE` are all `False`, so sections 8, 9 and 12 load the saved decisions and traces from `results/` and `logs/`.
- Only the short trial in section 7c still calls the API: four agent decisions on test 2. Nothing it prints feeds into any reported result.

The notebook reads `.env` when section 7b loads the agent, so `.env` must exist and hold a working key for section 7c to run.

Setting `RUN_AGENT1 = True` would re-run the agent on test 1. Don't do that if you want to reproduce the reported result. That run was made once, as PREDICTIONS.md says it would be, and gpt-4o-mini at temperature 0 isn't perfectly repeatable.

## Evaluation rules in short

- The frozen version is commit `bc0664b`, which adds the episode table. PREDICTIONS.md was first committed in `c0d59d0` and revised twice (`a0bcecf`, `b911428`) before test 1 was run, and none of the revisions changed the direction of a prediction.
- Detector: baseline from the first 24 hours, 4-fold cross-fitting, q = 0.99, K = 3, and a sustained alarm of 36 snapshots. Run with seeds 0, 1 and 2 and reported as a range.
- Agent: gpt-4o-mini at temperature 0, run once on test 1 with the seed 0 detector.
- A B1 or B2 alert before the last 24 hours counts as false. An alert on B1 or B2 that comes before the first alert on B3 or B4 is a failure.
- Nothing was re-tuned after the test 1 result. Section 14 is diagnosis only.

## Limitations

- All three IMS runs have now been seen, so none of the fixes proposed in section 15 can be validated on this data. They need a new held-out set.
- Test 1 has long gaps between files (6 days just after the baseline, and about 20 of its 34 days in total). The snapshot-count rules therefore cover uneven stretches of time.
- One rig, one bearing type, one speed. Nothing here shows the system would transfer to other machines.
- The system only recommends. Every escalation needs a person's approval, and no physical action is ever taken by the system.

## License

Apache 2.0. See [LICENSE](LICENSE).
