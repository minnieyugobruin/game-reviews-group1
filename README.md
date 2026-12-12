## COMM 158 Final Project — Group 1

## 1. Data Source

The data comes from the Play Market 2025 dataset available on Hugging Face. The course-provided sample contains 2,160 reviews from 18 mobile games across three genres: Puzzle, Simulation, and Strategy. The dataset includes review text, star ratings, helpful votes, and game information.

## 2. Instructions for Running the Notebook

1. Clone the private GitHub repository and open `notebooks/Comm158-FinalProject-Fall2026.ipynb` in Google Colab.
2. Follow Step 0 to mount Google Drive and establish the GitHub connection.
3. Run Steps 1–2 to configure the project directory and load the datasets.
4. Run Steps 3–4 to inspect, clean, and merge the data.
5. Run Steps 5–6 to perform statistical analysis and generate visualizations.
6. To reproduce Steps 7–9, add a personal Gemini API key to Colab Secrets under `GEMINI_DEFAULT_API_KEY`. Set `RUN_LIVE_GEMINI` to `True` when needed and follow the API request limits specified in the notebook.
7. The processed dataset is saved in `data/processed/`, and the analysis results and visualizations are saved in `results/`.

## 3. Team Contributions

### Member 1 — Abigail Wood

**Steps 3–4 and 7–8**

- Inspected, cleaned, and merged the datasets.
- Developed the sentiment scoring function using Gemini.
- Selected review samples and conducted sentiment analysis.
- Compared and interpreted sentiment results.

### Member 2 — Minnie Yu

**Steps 0–2 and 5–6, plus README**

- Set up the GitHub repository and organized the project structure.
- Configured the project environment and data-loading process.
- Performed statistical analysis using pandas and hierarchical indexing.
- Created grouped bar charts and interpreted the results.
- Resolved notebook merge conflicts and integrated team contributions.
- Prepared the README documentation.

### Member 3 — Ridhima Katare

**Step 9**

- Conducted theme discovery using Gemini.
- Developed a codebook for recurring review themes.
- Selected and classified review samples.
- Performed quantitative theme analysis and interpreted the results.
