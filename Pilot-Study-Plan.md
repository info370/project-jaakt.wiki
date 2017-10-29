# Dog Names
For our pilot study we will be analyzing 2015 dog name data for NYC. NYC is a large city split into boroughs, and will give us some insight on dog name lengths, variation across breeds, and overall dog name popularity. Of course, since this data is just for NYC it doesn't represent all dog names, it will still help us determine whether some of our assumptions carry significance. This information will inform us of what factors to focus on in our final study. For example, if we find that breed has a significant effect on name popularity for a dog, or the length of a name has an effect on its popularity, we will have a better idea of how to inform people deciding what to name their dog.

We are using data from https://github.com/Kaz-A/dog_names/ which came from the NYC Department of Health results in 2015. The file `dogNames.csv` contains 111,650 entries with the following columns: `AnimalName`, `AnimalGender`, `AgeAsOf2015`, `BreedName`, and `Borough`.

The dataset isn't perfect for our needs and needs to be cleaned before we can perform an R analysis on it. We used Trifacta Wrangler to identify missing and invalid values. The cleaning process went as follows:

1. We removed all entries where `AnimalName == 'NAME NOT PROVIDED'` and where `AnimalName == 'UNKNOWN'`, since our focus is on exploring trends in names.
2. We removed all entries where `AnimalGender == 'NULL'` and `AnimalGender` is missing entirely, because we may want to explore questions related to gender. There are only 8 entries like this, so removing them does not affect our analysis significantly.
3. We removed all entries where `AgeAsOf2015 == 'NULL'`, because we may want to explore questions related to age as well. There is only one entry like this.

The cleaned dataset resulted in 106,373 entries.

We will conduct R analysis of the data, to find how popular names vary with breed and gender. We will also look at general name popularity trends. 


# Music

For our pilot study we will be analyzing the Top 100 Songs from 1940-2016. We will be studying the lyrics of these songs and identifying the occurrences per year of a word. This will help us understand the relationship between lyrics and popular music trends. For example, if we see that there are certain words that occur frequently within songs of a specific year or a period of years, then it demonstrates that musical preferences/tastes of a population are influenced by lyrical similarity. We can use this assumption and apply it to individuals, in order to recommend songs to them using lyrical similarity. The visualization that we build will also help us identify connections between songs based on common words, as well as time.

We are using data from http://billboardtop100of.com. Which includes a comprehensive list of a year's Top 100 Songs according to Billboard Magazine. This was combined with data from Lyrics Wikia, to get the lyrics of the songs.

We will use Python to do our data analysis and build the visualizations. 

Assumptions made about the data:
- All songs have lyrics.
- Song names and artist’s names are accurate and formatted properly.
- The songs we look at represent the year as a whole.

Irregularities found while testing:
- Years 2013, 1940, 1942, 1943, 1944 were formatted differently so had trouble scraping it properly
- Certain years had no lyrics for songs with 1941 being the most at 53 song lyrics missing
   - Skews data since we are only looking at 47 songs per year now
   - We take this into account when building the graph