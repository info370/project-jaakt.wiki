Through our exploratory data analysis using these sample datasets we were able to identify some trends and patterns within the data, clarify some of our uncertainties regarding our decision context, and gain new insight. We can use these findings to help inform the way in which we design and approach our study moving forward. 

# Dog Names

Overall, this pilot study using NYC dog data helped us form a better understanding of popular dog names and its relationship to naming choice. We were able to identify popular dog names, analyze how the top names differed between gender, borough(location) and dog breed, as well as find other common name characteristics across the NYC dogs. Now we are more familiar of some of the qualities and contexts that may influence a dog owner's naming choice. 

### Name Length

We found that the average length of a dog name is 4 characters. Which confirms one of our assumptions that dog owners prefer shorter names. 
		
### Top 10 Names 

**Overall**
1. BELLA (1195)		
2. MAX (1153)	
3. CHARLIE (856)	
4. COCO (852)			
5. ROCKY (823)	
6. LOLA (795)			
7. LUCKY (723)			
8. LUCY (710)			
9. BUDDY (676)			
10. DAISY (649)			

**Female**
1. BELLA (1193)
2. LOLA	(791)		
3. LUCY	(706)		
4. DAISY (649)		
5. COCO	(599)		
6. PRINCESS (598)		
7. MOLLY (517)		
8. CHLOE (462)		
9. LUNA	(428)		
10. MAGGIE (392)	

**Male**
1. MAX	(1135)		
2. ROCKY (810)		
3. CHARLIE (758)		
4. BUDDY (671)		
5. LUCKY (609)		
6. TEDDY (474)		
7. TOBY	(442)		
8. JACK	(420)		
9. OLIVER (366)		
10. MILO (350)	

When separating top dog names by gender, we found name popularity distribution is fairly similar between genders. The top male and female name had roughly ~1100 occurrences, and the following top 9 names also had similar number of occurrences for both male and females. This finding shows us that although popular dog names differ between gender, the use of popular names is applied to both. This supports our assumption that there are dog owners that use common/popular dog names when naming their dog.

### Top Names by Borough
**Bronx**
1. MAX (149)
2. BELLA (146)
3. ROCKY (141)

**Brooklyn**
1. BELLA (285)
2. MAX (271)
3. CHARLIE (201)

**Manhattan**
1. LUCY (348)
2. CHARLIE (347)
3. LOLA (310)

**Queens**
1. BELLA (290)
2. MAX (290)
3. ROCKY (239)

**Staten Island**
1. BELLA (182)
2. MAX (134)
3. ROCKY (125)

### Average Name Length per Borough
(Rounded to nearest whole number)

**Bronx**: 3 characters

**Brooklyn**: 4

**Manhattan**: 4

**Queens**: 4

**Staten Island**: 3

When we separated top dog names by borough, we found that the top 2 names for Bronx, Brooklyn, Queens and Staten Islands were all BELLA and MAX. This indicates that popular names trends tend to stay consistent across locations. However, for Manhattan the top two names were LUCY and CHARLIE. This finding demonstrates that location does still have some influence on name choice. 

### Breed

When we separated top dog names by breed, we found quite a bit of variation between breeds. For example, the most popular name for Yorkshire Terriers was COCO and for Malteses it was BELLA. While these names are different, they both occur in the Top 10 most popular names. Which indicates that popular name trends still tend to be applied across all dog breeds. However, we also identified certain breeds whose top name was not included in the Top 10 most popular names. For example, the most popular name for shih tzus was OREO, and the most popular name for American Pit Bull Terrier/Pit Bull was BLUE. This indicates that dogs owners of certain breeds of dogs tend to prefer less common names. Overall, these findings shows us that dog breed does have an influence on name choice. 

### Findings regarding the Dataset

We had to do some initial cleaning of the data in order to begin our analysis. This was mostly related to data values that were NULL, not provided or unknown. This is something we need to keep in mind when collecting or finding datasets for our actual study. We will want to make sure that all necessary fields, such as gender, breed, location, age, and any other quality about the dog that we want to study is included and the data is formatted properly. We also need to consider the fact that certain trends or patterns in relation to that field may be lost or skewed, since some data is missing. 


# Music
For our research study in music, we analyzed the repetition of words in Billboard Top 100 songs for each year from 1949-2016. We wrote script that was able to visualize this data in a bar chart that displays the number of times that songs repeat a given phrase or word and provides more specific information about the song which contains the most repetition of that word throughout the our chosen time period. Our script can be used to look up any word, however some of the words that we chose to initially analyze for this pilot study were "twerk", "happy" and phone.

Our pilot research allowed us to create this tool which will subsequently be used to analyze whichever words or phrases we wish to proceed with.

*Twerk*
![twerk](https://github.com/info370/project-jaakt/blob/master/twerk.png?raw=true)

*Happy*
![happy](https://github.com/info370/project-jaakt/blob/master/happy.png?raw=true)

*Phone*
![phone](https://github.com/info370/project-jaakt/blob/master/phone.png?raw=true)

We found with these three word searches that modern slang, such as "twerk" is used almost exclusively in contemporary popular music, with the usage only beginning in the early 2000s. Another more common word throughout history, "happy" was more evenly distributed across time than others. Almost every year had a song with repetition of "happy", although certain songs, such as "Don't Worry, Be Happy" by Bobby McFerrin had a high repetition of it that surpassed other years considerably. Another trend we observed was the use of "phone" in popular songs. This distribution is skewed to the right, with higher frequencies occurring in the 1990s and 2000s. This may be because this is when mobile phones became much more available to consumers, however, would require more digging. Overall, these findings indicate a relationship between lyrical similarity and popular music, and will help us find connections between songs based on common words, as well as time. 

### Findings regarding the Dataset

We noticed a few irregularities and inconsistencies in the formatting of the data. For example, Years 2013, 1940, 1942, 1943, 1944 were formatted differently, which lead to some trouble when scraping the data. This finding demonstrates that data that is compiled across many years and scraped from different sources may lead to data integration and consolidation issues. Moving forwards, we will have to keep this in mind during the data selection, scraping and analysis process of our final study.

We also noticed that some years had songs that did not have lyrics. 1941 had the most, with 53 song lyrics missing. We will need to take into account how missing lyric data may impact our models or visualizations. For example, in our pilot study this caused the data to be skewed. So the years with less songs per year had to be adjusted when building the graphs. Secondly, this finding contradicts our initial assumption that all songs have lyrics. This will affect our study as it means we will not be able to recommend some songs based on lyrical similarity. We may need to explore other song qualities and relationships, in order to connect these songs on something other than lyrics.