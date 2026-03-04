📊 Netflix 1990s Movies – Exploratory Data Analysis
📌 Project Overview

This project performs Exploratory Data Analysis on the netflix_data.csv dataset to analyze movies released during the 1990s decade.

The objectives are:

Identify the most frequent movie duration in the 1990s.

Count the number of short Action movies released during the 1990s.

For this project, the 1990s decade is defined as:

1990 ≤ release_year ≤ 1999

A movie is classified as short if:

duration < 90 minutes
📂 Dataset

File used:

netflix_data.csv

Typical relevant columns used in this analysis:

title

type

genre

release_year

duration

Only entries where:

type == "Movie"

were considered.

🔎 Methodology
Step 1: Filter Movies from the 1990s

Selected rows where:

type == "Movie"

release_year between 1990 and 1999

Step 2: Most Frequent Movie Duration

Extracted the duration column for 1990s movies.

Computed the mode (most frequently occurring value).

Saved this value as:

duration = <most_frequent_value>

Since duration distributions may vary slightly, the result is considered approximate.

Step 3: Count Short Action Movies

Filtered movies where:

genre == "Action"

duration < 90

release_year between 1990 and 1999

Counted the number of such movies.

Saved this value as:

short_movie_count = <count_value>
📈 Exploratory Insights

During EDA, the following were explored:

Distribution of movie durations in the 1990s

Frequency of genres

Duration trends across years

Proportion of short vs long movies

Genre-specific duration patterns

This helped validate:

Whether the mode duration makes practical sense

Whether short Action films were common in the decade

🧠 Key Results

After performing the analysis:

duration = <calculated_mode_duration>
short_movie_count = <calculated_count>

(Replace placeholders with your computed values.)

🛠 Technologies Used

Python

Pandas

Matplotlib

Seaborn

Jupyter Notebook

▶️ How to Run

Place netflix_data.csv in the project directory.

Run the analysis script or Jupyter notebook.

Ensure required packages are installed:

pip install pandas matplotlib seaborn
📌 Future Exploration Ideas

You can extend this project by:

Comparing duration trends across decades

Analyzing genre evolution over time

Studying rating vs duration patterns

Building a predictive model for movie duration

Performing clustering on movie metadata

🎯 Learning Outcome

This project demonstrates:

Data filtering and cleaning

Mode calculation and aggregation

Conditional counting

Basic exploratory data analysis

Practical dataset slicing by decade and genre
