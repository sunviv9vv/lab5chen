# Lab 5 — Did It Work?

Name: Xinwei Chen  
Group: KM-42

Analysis of the synthetic Kestrel campaign: delivery, spike response, lost-bid incrementality, app cuts, novelty and search halo.

## Run

Open `lab5.ipynb` in Google Colab or Kaggle and choose **Run all**. The setup cell installs the dependencies and downloads version 3 of `shkarupylomaxim/adtech-lab4-tv-audiences` with kagglehub. Enable Internet in Kaggle; authenticate with your own Kaggle account if the service requests it. No credentials or data files belong in this repository.

For local Jupyter, install `requirements.txt`. Optionally set `LAB5_DATA` to an existing extracted version-3 dataset directory. Otherwise the notebook downloads the data automatically.

## Methods

Panel persons are R/L; the clean purchase survey defines adults, and 3+ pairs defines heavy buyers. Spot exposures use start-inclusive/end-exclusive sessions, broadcast-day daily weights and October monthly average weights for reach. CTV sample impressions and cost are expanded by 150; household reach is unexpanded. All cross-source time comparisons use UTC.

Spike attribution uses minutes -30 to -1 and +1 to +15, retaining negative estimates. Lost-bid comparisons use Welch tests and the prescribed normal interval for the rate difference divided by control rate. Novelty counts visits per 100 homes from first request, with incomplete late follow-up noted explicitly. The optional bonus is omitted.

## Submission

Replace Xinwei Chen and KM-42 here and in the first notebook cell. Keep all saved notebook outputs. Upload these repository files, not the source data. Dataset source: https://www.kaggle.com/datasets/shkarupylomaxim/adtech-lab4-tv-audiences (version 3; synthetic, CC BY-SA 4.0).
