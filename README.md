# Project-3-Sentiment-Analysis-GTA-VI

Project Overview:
This project analyzes the audience sentiment of the new Grand Theft Auto VI game with comments collected from two official trailers. 

Research Question:
What's the percentage of YouTube comments that are positive, negative, or neutral according to TextBlob's default sentiment analyzer?


Tools and Libraries used:
Python, Jupyter Notebook, YouTube Data API v3, Pandas, TextBlob, NLTK, Matplotlib.


Dataset:
200 total comments were collected using Youtube's API v3. After initial cleaning, 198 comments were left over and used to continue with sentiment analysis.


Results:
Positive(TextBlob): 26%               Positive(NaiveBayes): 61%
Negative(TextBlob): 15%               Negative(NaiveBayes): 38%
Neutral(TextBlob): 57%


Repository Files:
README.md - Project info
project3_sentiment_analysis.ipynb


Data Sources:
https://www.youtube.com/watch?v=rz1B4B2yBZY
https://www.youtube.com/watch?v=QdBZY2fkU-0
