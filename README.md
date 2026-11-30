# Using Movie Data to Guide Content Promotion

**BAN 6003: Data Management and Analytics Integration**

**Project Title: Movie Promotion and Audience Rating Prediction**

## Team Members

- Diego Mendez
- Alexia Davila
- Shwe Sein

## Project Overview

This project examines how historical movie characteristics and audience ratings can be used to identify movies worth considering for promotional campaigns. The goal is to develop a structured approach that helps marketing teams prioritize movies rather than selecting titles without supporting data.

The project integrates data preparation, SQL validation, predictive modeling, and generative AI to support business recommendations.

## Start Here

Open the final project notebook:

`notebooks/movie_promotion_analysis.ipynb`

The notebook includes:

- Business problem and project objectives
- Data loading and profiling
- Data cleaning and integration
- Analytical base table construction
- Feature engineering and target definition
- Predictive modeling and evaluation
- Promotional candidate rankings
- Gemini AI-generated recommendations
- Data dictionary and output exports
- DuckDB SQL validation
- Final interpretation, ethics, and recommendations
- AI use disclosure

## Data

The curated CSV files are located in the `data/` folder.

| File | Description |
|---|---|
| movies_metadata.csv | Movie characteristics and metadata |
| ratings.csv | Individual audience ratings |
| links.csv | Movie identifiers across databases |
| credits_curated.csv | Director and cast information |
| keywords_curated.csv | Keywords associated with movies |

The ratings dataset contains individual rating events rather than one record per movie. Ratings were aggregated by movieId before being merged into the movie-level analytical base table.

The final ABT contains 9,082 movies and 32 columns, with one row per movie. Of these movies, 1,300 met the minimum requirement of 20 audience ratings and were eligible for predictive modeling.

A movie was classified as highly rated if its average user rating was at least 3.75 and it met the minimum rating requirement.

See `data/README.md` for additional information about the original datasets.

## SQL with DuckDB

DuckDB was used to independently validate the final analytical base table.

The SQL validation confirmed:

- Total movies: 9,082
- Unique movie IDs: 9,082
- Movies eligible for predictive modeling: 1,300

These results matched the counts obtained through pandas.

## Working Environment

### GitHub Codespaces

1. Open the project repository in GitHub.
2. Select Code and open a GitHub Codespace.
3. Wait for the environment to initialize.
4. Install the project dependencies if necessary:

   `python -m pip install -r requirements.txt`

5. Open `notebooks/movie_promotion_analysis.ipynb`.
6. Select the Python kernel.
7. Run the notebook cells from top to bottom.

### Local Environment

Clone or download the repository and open it in Visual Studio Code.

From the repository root, run:

`conda activate base`

`python -m pip install -r requirements.txt`

`code .`

Open the final notebook and select the appropriate Python kernel.

On the UTSA campus network, GitHub Codespaces may not connect. The local environment can be used as an alternative.

## Gemini API Setup

The recommendation layer uses Google Gemini through the google-genai Python library.

To reproduce the AI-generated recommendations:

1. Obtain a personal Gemini API key through Google AI Studio.
2. Run the notebook until reaching the Gemini integration section.
3. Enter
