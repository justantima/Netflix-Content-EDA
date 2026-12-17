# Netflix Movies and TV Shows – Exploratory Data Analysis

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Netflix Movies and TV Shows dataset.

The objective is to explore Netflix's content catalogue, identify patterns and distributions, and understand different characteristics of movies and TV shows through data analysis and visualization.

## Objectives

- Understand the structure of the Netflix dataset.
- Identify and examine missing values and duplicate records.
- Analyse the distribution of movies and TV shows.
- Explore release years, content ratings, genres, and countries.
- Examine movie durations and TV show seasons.
- Analyse Netflix content addition trends over time.
- Present findings through meaningful visualizations.

## Dataset

**Source:** [Netflix Movies and TV Shows – Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)

The dataset contains information about Netflix titles, including:

- Show ID
- Content type
- Title
- Director
- Cast
- Country
- Date added
- Release year
- Rating
- Duration
- Genre
- Description

The CSV dataset is not included in this repository. Download it from the source above and place `netflix_titles.csv` inside the `Dataset/` folder.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
Netflix-Content-EDA/
├── Dataset/
│   └── README.md
├── Notebooks/
│   └── netflix_eda.ipynb
├── Visualizations/
│   ├── content_types.png
│   ├── release_years.png
│   ├── content_ratings.png
│   ├── top_genres.png
│   ├── top_countries.png
│   ├── movie_durations.png
│   ├── tv_show_seasons.png
│   ├── yearly_additions.png
│   └── monthly_additions.png
├── requirements.txt
├── README.md
└── .gitignore
```

## Analysis Performed

### 1. Data Inspection

- Examined dataset dimensions and column names.
- Checked data types and statistical summaries.
- Reviewed the overall structure of the dataset.

### 2. Data Cleaning

- Identified missing values.
- Calculated missing value percentages.
- Examined and removed exact duplicate records.
- Cleaned unnecessary whitespace from text columns.
- Converted the date column into a datetime format.
- Prepared a cleaned dataset for further analysis.

### 3. Exploratory Data Analysis

- Compared the distribution of movies and TV shows.
- Analysed release-year distributions.
- Examined content ratings.
- Identified frequently occurring genres.
- Analysed country-wise content distribution.
- Explored movie durations.
- Examined the number of seasons in TV shows.

### 4. Content Addition Trends

- Extracted year and month information from the date-added column.
- Analysed yearly content additions.
- Examined monthly content additions.
- Visualized content addition trends over time.

## Visualizations

The project includes visualizations covering:

- Movies vs TV Shows
- Distribution of release years
- Content ratings
- Top 10 genres
- Top 10 countries
- Movie durations
- TV show seasons
- Yearly content additions
- Monthly content additions

The generated charts are stored in the `Visualizations/` folder.

## Key Findings

The Exploratory Data Analysis of the Netflix dataset revealed the following observations:

- **Content distribution:** The dataset contains 6,131 movies and 2,676 TV shows, showing that movies represent the larger share of the catalogue.
- **Release-year pattern:** 2018 is the most frequently occurring release year, with 1,147 titles.
- **Popular genres:** International Movies is the most frequent genre with 2,752 entries, followed by Dramas (2,427) and Comedies (1,674).
- **Country distribution:** The United States leads with 3,689 titles, followed by India (1,046), the United Kingdom (804), Canada (445), and France (393).
- **Content ratings:** TV-MA is the most common content rating with 3,207 titles, followed by TV-14 (2,160) and TV-PG (863).
- **Movie duration:** The median movie duration is 98 minutes.
- **TV show seasons:** Most TV shows have one season (1,793 titles), followed by two seasons (425) and three seasons (199).
- **Content addition trends:** 2019 recorded the highest number of content additions, with 2,016 titles. July was the month with the highest number of additions, with 827 titles.

These findings highlight the distribution, diversity, and content patterns within the Netflix catalogue represented by the dataset.

## How to Run the Project

Follow these steps to run the project locally:

1. Clone this repository:

   ```bash
   git clone <your-github-repository-url>
   ```

2. Navigate to the project directory:

   ```bash
   cd Netflix-Content-EDA
   ```

3. Create and activate a virtual environment if needed.

4. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

5. Download the dataset from the Kaggle source mentioned above.

6. Place `netflix_titles.csv` inside the `Dataset/` directory.

7. Open `Notebooks/netflix_eda.ipynb` in VS Code or Jupyter Notebook.

8. Run the notebook cells in order.

## Conclusion

This project demonstrates the use of Python-based data analysis techniques to explore and understand the Netflix Movies and TV Shows dataset.

Through data inspection, cleaning, exploratory analysis, and visualization, the project identifies patterns in content types, release years, genres, countries, ratings, durations, and content addition trends.

It also provides practical experience in working with real-world datasets and communicating analytical observations through visualizations.

## Scope

This repository focuses exclusively on Exploratory Data Analysis. It does not include machine learning models, predictive systems, dashboards, or web application development.