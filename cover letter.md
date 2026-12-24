
Dear Dr. Abaei,

I am applying for the Doctoral Researcher position in Physics-Enhanced Machine Learning for Floating Offshore Wind Digital Twins. I could start on 28 January 2027, the date in the advertisement.

The project asks how to spot early damage in a part you can't measure directly, using a few sensors placed elsewhere on the structure, while the operating conditions keep changing. I have spent the past year on a much smaller version of that problem, and I would like to spend my doctorate on the real one.

I trained as a mechanical engineer (BEng, Technological University Thanlyin, 2019). The courses I liked most were mechanical vibrations and machine dynamics. I am now finishing an MSc in Artificial Intelligence at Woolf University (December 2026, GPA 3.9/4.0). For my capstone I built a monitoring system for the IMS run-to-failure bearing dataset. It turns each vibration snapshot into a Welch spectrum and envelope features. A convolutional variational autoencoder in PyTorch, trained only on each run's first healthy day, scores the spectra. An LLM agent then recommends a maintenance action, which a person has to approve. Before scoring the held-out run, I wrote down my predictions and the rules for pass and fail, and committed them.

The system failed that test, and working out why taught me more than the rest of the project. On one run, all four bearings drifted together. A detector that compared each bearing only with its own first day raised false alarms on the healthy ones. So I added a second view that compares each bearing with the others on the same shaft. On the held-out run, that kept the healthy bearings from ever reaching a sustained alarm, but it also missed one of the two real defects. I think separating damage from changing conditions is the hard part of mooring-line monitoring too, only with waves and wind in place of a shared shaft. I am now writing this work up as a paper.

I also have over six years of industry experience. I started as a data analyst at Dai-ichi Life Insurance Myanmar, then led an AI engineering team at ROM Dynamics from 2022 to 2025. Most recently I was a senior AI engineer on Korean commercial projects with BluedragonVN and MakinaRocks. In those jobs I learned to build Python systems that keep working on messy real data, and to explain the results to people who aren't specialists.

Thank you for reading my application. I would be glad to talk about the project and how my background fits it.

Yours sincerely,

Min Khaung Min Lwin
