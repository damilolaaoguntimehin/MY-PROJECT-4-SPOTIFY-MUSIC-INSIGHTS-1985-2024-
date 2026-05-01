SPOTIFY MUSIC INSIGHTS(1985–2024)

An in-depth analysis of the numbers behind music's biggest hits, hottest spots, and rising stars.

INTRODUCTION

Spotify streaming data tells a powerful story about how music trends evolve over time - shaped by changing listener preferences, artists, digital platforms, and global reach.

In this project, I used Microsoft Excel to analyze Spotify streaming dataset from 1985 to 2024, with the aim of uncovering trends across genres, artists, countries, danceability, and release years.

The primary objective of this analysis is to:

Identify top‑performing genres and artists

Identify countries that dominate the total streams

Identify genres that attract the highest average streams 

Identify artists showing the strongest total streaming impact

Analyze how music characteristics like danceability vary by genre

Track historical trends in total streams by release year

DATA METHODOLOGY

Dataset:  Spotify streaming records (artist, country, genre, year, streams, danceability metrics).

Approach in Excel:  - Pivot Tables for aggregation (sum/average by genre, country, year, artist) 

Dashboards with slicers for interactive exploration 

Calculated metrics such as average streams and danceability by genre

DATA STORY

The dataset consists of aggregated Spotify streaming metrics, structured around:

Artists, Genres, Countries, Release years, Danceability, Total and average streams (in billions)

Each row represents a combination of musical attributes with corresponding stream counts, genre popularity, artist impact, and regional tastes over time.

DATA SPLITTING AND PREPROCESSING

To ensure analytical accuracy using Excel:

I cleaned and standardized categorical labels (genre names, artist names, countries) 

I ensured numeric fields (streams, danceability) were stored as numbers

I derived the time-based segmentation using the release year and categorized the values into dependent(total streams(in billions),Bpm ,Danceability, Energy, Valence, Acousticness) and independent values(artist, artist country, primary genre, explicit and the datasetpart). This ensured the dashboard surfaces clear, decision‑ready insights rather than raw figures.

PRE-ANALYSIS (Early Patterns) 

Before deeper interpretation, the dataset suggested a strong concentration of total streams in a few countries, genre performance varies not only by total volume, but also by average stream impact and the danceability patterns show that "popular" genres do not always match "most danceable" averages. This brought about the potential questions:

 - What is the total market size of top songs and which countries/artists dominate?
 
 - Which genres and audio features correlate with higher streams?
 
 -  How has the composition of top hits changed by release year?
 
 - How concentrated are streams among top artists, countries, and genres?
   
IN ANALYSIS OBSERVATIONS(What the dashboard revealed)

Total Streams:

The total Streams for the past 39 years is 252.46B

Genre Performance: 

- Pop / Dancehall leads with 4.9 billion average streams while Emo Rap was the least with 3.11 billion. This suggests that the songs with strong rhythm and energy tend to do better.
  
Country Contribution:

 - The USA dominates with the highest total streams at 56.84%(≈125.86 billion streams) while the lowest contribution was the USA / UK combined category at 2.96%.
 
This highlights a strong concentration of Spotify streaming activity within the U.S. market

Danceability Insights:

- The K‑Pop / Pop had the highest danceable genre with an average danceability score of 0.86 while the Pop/R&B and Soul/R&B are lowest at 0.78.
  
This suggests that the dance-focused genres have stronger beats.

Streaming Trends Over Time:

 - The best Release Year was 2019, recording 39.27 billion streams while the weakest release year is 1985 with 1.52 billion streams.
 
This shows how much streaming grew in the late 2010s vs. the CD/records era.

Artist Performance:

- Ed Sheeran leads with 15.62B streams while Olivia Rodrigo is the least among the top entries with 4.82B streams.
  
This suggests that the artists with long careers and lots of songs get more total streams.

Total Streams by Genre:

- Overall streaming volume is led by Pop at 43.97B streams while Pop Rock is lowest at 12.8B streams.
  
This shows Pop is still the most successful genre globally.

POST ANALYSIS INSIGHTS

This analysis validates a key hypothesis:- No one leads in every streaming category.

The post analysis insights revealed that:

- Global streaming is highly concentrated in top genres and regions
  
- Pop dominates by total streams (volume leadership) while Pop/Dancehall leads by average streams (impact efficiency).
  
- Top streaming years and artists benefit from how huge Spotify is now and how music gets released
  
 - High danceability doesn't mean high streaming numbers.
 
 - Older artists have way more total streams than new stars.
 
RECOMMENDATIONS

- To get more streams per release, music labels should prioritize genres like Pop and Dancehall.
  
- Prioritize US listeners and target it first in campaigns as they account for over half (56.84%) of total streams.
  
- Emerging artists can reach more fans by making danceable songs and mixing genres.
  
- For higher dance engagement, K-pop and Pop are great examples as they score 0.86 for danceability. They should be used as a guide for dance-forward tracks.
- 
- For the release timing, The 2019 spike of 39.27B suggests newer releases seem to stream best although newer data is needed to validate this.
- 
IN CONCLUSION

This Spotify Music Insights Dashboard turns raw streaming numbers into useful strategy. It shows which genres lead and how listening has changed over time, giving a clear, data-backed look at music trends.

This taught me how Excel-based analytics and dashboards can turn streaming data into meaningful insights across multiple dimensions (genre, country, year, danceability, and artist performance).

This Spotify dataset (as used for this project) is sourced from Kaggle and can be accessed here

<img width="1318" height="614" alt="PROJECT 4-SPOTIFY MUSIC DASHBOARD" src="https://github.com/user-attachments/assets/bd8ee996-caf2-454d-94aa-550f93498109" />
