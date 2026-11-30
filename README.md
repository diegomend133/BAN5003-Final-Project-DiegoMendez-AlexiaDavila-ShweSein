# Using Movie Data to Guide Content Promotion

**BAN 6003: Data Management and Analytics Integration**  

**Project Team:** Diego Mendez, Alexia Davila, and Shwe Sein

## Project Summary
This project uses movie metadata and historical audience ratings to identify movie characteristics associated with higher audience ratings and support data-driven content promotion decisions. 
The dataset contains 9,082 movies and 99,810 individual audience ratings.
Of the 1,300 movies with at least 20 ratings, 217 (16.7%) received an average audience rating of 4.0 or higher.
The unit of analysis is one movie, identified by a unique movieId. 

## Installation

To reproduce this analysis, clone the repository and open the project directory.

```bash
git clone https://github.com/diegomend133/BAN5003-Final-Project-DiegoMendez-AlexiaDavila-ShweSein.git
cd BAN5003-Final-Project-DiegoMendez-AlexiaDavila-ShweSein
```

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment in GitHub Codespaces, macOS, or Linux:

```bash
source .venv/bin/activate
```

For Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install the required dependencies:

```bash
python -m pip install -r requirements.txt
```

Open the project in VS Code or GitHub Codespaces and select the virtual environment as the Python notebook kernel.

## Data Loading

The project uses five curated CSV files located in the `data/` directory:

| File | Description |
|---|---|
| `movies_metadata.csv` | Movie characteristics and metadata |
| `ratings.csv` | Individual audience ratings |
| `credits_curated.csv` | Director and cast information |
| `keywords_curated.csv` | Movie-related keywords |
| `links.csv` | Movie identifier mappings |

The datasets are loaded into pandas DataFrames using Python. Audience ratings are aggregated by `movieId` before merging to maintain one row per movie.

Data validation includes checking for missing identifiers, duplicate keys, and matching records across datasets before constructing the analytical base table (ABT).

## Running the Analysis

Open the following Jupyter notebook:

`notebooks/movie_promotion_analysis.ipynb`

Select the Python virtual environment created during installation as the notebook kernel.

Run the notebook cells from top to bottom. The current analysis includes the following steps:

1. Load movie metadata and audience ratings.
2. Load credits, keywords, and movie identifier mappings.
3. Validate data quality, missing identifiers, duplicate keys, and matching records.
4. Aggregate audience ratings at the movie level.

The remaining ABT construction, SQL validation, and final analytical steps will be documented once the notebook is complete.

### SQL Validation

DuckDB is used for SQL-based data validation and analysis.

Final SQL queries and execution instructions will be documented once the analysis is complete.

## Where Results Live

The following table connects the preliminary project findings to the notebook cells that produced them.

| Finding | Result | Notebook Location |
|---|---:|---|
| Total movies | 9,082 | Code Cell 1 |
| Total audience ratings | 99,810 | Code Cell 1 |
| Duplicate movie IDs | 0 | Code Cell 2 |
| Missing movie IDs | 0 | Code Cell 2 |
| Movies with audience ratings | 9,025 | Code Cell 3 |
| Movies with at least 20 ratings | 1,300 | Code Cell 4 |
| Movies meeting high-rating criteria | 217 | Code Cell 4 |
| Percentage meeting high-rating criteria | 16.7% | Calculated from Code Cell 4 |

### Repository Organization

- `notebooks/`: Project analysis notebook.
- `data/`: Source datasets.
- `outputs/`: Final analytical outputs.
- `reports/`: Exported HTML report and supporting report files.

### Expected Output Files

- `outputs/movies_final_abt.csv`: Final movie-level analytical base table.
- `outputs/movies_data_dictionary.csv`: Definitions of the variables included in the final ABT.

Additional findings, analytical outputs, and their corresponding notebook locations will be documented once the final analysis is complete.

## Export the HTML Report

Run all notebook cells and save the completed notebook before exporting the HTML report.

From the repository root, run:

```bash
jupyter nbconvert --to html --output-dir reports notebooks/movie_promotion_analysis.ipynb
```

This creates `reports/movie_promotion_analysis.html`, which contains the analysis, visualizations, and notebook outputs.

## Final Submission

Submit your GitHub repository link through Canvas.

Your final repository should include:

- final notebook `.ipynb`
- HTML report exported from the notebook (in `reports/`)
- final ABT: `outputs/movies_final_abt.csv`
- data dictionary: `outputs/movies_data_dictionary.csv`
- model metrics or structured analysis outputs
- presentation or recording, according to Canvas instructions

If your repository is private, make sure the instructor has access before submitting the link.

## Academic Integrity and AI Use

- Your commit history will be reviewed. Commit and push regularly as you work. Do not upload everything in one large commit at the end.
- At the end of your final notebook, include a markdown cell titled **AI use disclosure**. State which AI tools you used and what you used them for, or write "None".
- You may be asked to explain any part of your code or analysis.
