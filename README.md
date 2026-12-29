# How tight is too tight? The Combine Hoop drill and the NFL pass rush

![Turn paths compared: a 2.1-yard radius at the Combine Hoop and a 5.7-yard radius on an NFL rush](assets/hoop-cover.png)

Our entry for the [NFL Big Data Bowl 2027](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027), University Track. It tests whether bend in the Combine's Hoop drill carries over to NFL edge rushes and the pressure that follows.

## What we found

1. **NFL turns are wider than the Hoop.** Only 42 of 7,332 edge rushes in 2025 turned as tightly and forcefully.
2. **The Hoop's link to pressure didn't hold up.** The correlation was 0.27 in 2023–25, then 0.04 in a 2026 test we locked before opening the data.
3. **Fast, wide turns went with more pressure than slow, tight ones.** Speed or open lanes may explain it, so we don't claim the turn causes the pressure.

## Where to look

- **Writeup:** [read it here](writeup.md). The [Kaggle page](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/writeups/new-writeup-1798142105251) was not visible to other visitors as of December 29, 2026.
- **Notebook:** [on Kaggle, with output](https://www.kaggle.com/code/kane25/nfl-big-data-bowl-2027-combine-tracking) or [the code here](notebook.ipynb)
- **Film:** [YouTube, 3:31](https://www.youtube.com/watch?v=QP2IbBVWNrw)

## Run the notebook

The easiest way is to open it on Kaggle and choose Copy & Edit. You need to join the competition first to use its data.

To run it on your own machine:

1. Join the competition, download its data and put the CSV files in `data/`.
2. Download [our small extract of public data](https://www.kaggle.com/datasets/kane25/hoop-drill-notebook-extract) and put its files in `data/external/`.
3. Install the packages: `pip install jupyter duckdb numpy scipy matplotlib`
4. Open `notebook.ipynb` and run every cell.

Some notebook comments name other files "in our repository". Those are in our private working repository. The notebook includes the code for the results it computes.

## Data and license

This repository holds no competition data. The competition rules don't allow it to be shared here.

The notebook code is under the [Apache License 2.0](LICENSE). The writeup and figures are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The outside data comes from Pro Football Reference and nflverse and stays under its owners' terms.

Not affiliated with or endorsed by the NFL.
