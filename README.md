📊 Netflix 1990s Movies – Exploratory Data Analysis
📌 Project Overview

This project performs Exploratory Data Analysis on the netflix_data.csv dataset to analyze movies released during the 1990s decade.

The objectives are:

#Identify the most frequent movie duration in the 1990s.

#Count the number of short Action movies released during the 1990s.


📂 Dataset

File used:netflix_data.csv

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


📈 Exploratory Insights

During EDA, the following were explored:

Distribution of movie durations in the 1990s,Frequency of genres,Duration trends across years,Proportion of short vs long movies,Genre-specific duration patterns
This helped validate:Whether the mode duration makes practical sense,Whether short Action films were common in the decade

🧠 Key Results

After performing the analysis:

duration = 100
short_movie_count = 7


🛠 Technologies Used

  Python,Pandas,Matplotlib.Seaborn.Jupyter Notebook


🎯 Learning Outcome

This project demonstrates:

  Data filtering and cleaning
  Mode calculation and aggregation
  Conditional counting
  Basic exploratory data analysis
  Practical dataset slicing by decade and genre
