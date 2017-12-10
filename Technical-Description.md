1 point: Project is well-documented (comments in code, wiki).


# Audience and Decision Context
1 point: I understand who the target audience and decision context is for this artifact.

Many people would love to get a dog someday, but it is an important and often life-changing decision. It requires considerations in lifestyle compatibility and financial responsibility. In order to inform people’s decision on getting a dog, our team conducted data analysis on dog benefits, factors of dog ownership, and dog breeds to develop a web-app that informs the user on whether they should get a dog and if so, what breeds are most and least compatible with them/their lifestyle. Our stakeholders are therefore potential dog owners, families of these owners or others affected by the dog's ownership, as well as dogs themselves. 

Our analysis and web app aim to help with making such a daunting decision easier. People who are thinking of adopting a dog may be worried about whether they are ready to take on the responsibility of having a dog. Some may not even know how hard taking care of a dog may be. However, having a dog has its benefits too. Dogs can bring happiness, aid feelings of loneliness, and encourage regular exercise for their owners with daily walks. Potential dog owners need to weigh the benefits with the responsibilities that come with owning a dog. Additionally, the owner must be aware that different breeds of dogs required different types of living arrangements and lifestyles. 

# Data/Variables
1 point: Dataset and variables (predictive, outcome) are described.
0.5 points: Data cleaning process is described.

The data used for our breed suggestion functionality was scraped from [DogTime](http://dogtime.com/dog-breeds), a website that has profile pages for many common dog breeds. Each breed profile has a list of 26 characteristics rated on a scale of 1 to 5, where 1 means that characteristic is not representative of that breed and 5 means that characteristic is very representative of that breed. These characteristics fell under five categories: adaptability, all-around friendliness, health grooming, trainability, and exercise needs.

We wrote a [python script](https://github.com/info370/project-jaakt/blob/master/doganalysis/dogtime_data/dogtime-breed-scraper.py) with [BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/) that scrapes the profile page of every dog breed for their characteristics and ratings, as well as information on their life span. The results are then saved to a [CSV file](https://github.com/info370/project-jaakt/blob/master/doganalysis/dogtime_data/Breed_Information_DogTime.csv). Our script also checks for breeds with missing information and prints to the console what was missing. 

200 out of 201 breeds were successfully scraped. The [Korean Jindo Dog](http://dogtime.com/dog-breeds/jindo) was missing the characteristic “Tendency To Bark Or Howl”. Therefore, we left out the Korean Jindo Dog from our analysis. And though "Life Span" could have been further "cleaned" by extracting out, for example, a minimum life span, a maximum life span, and an average, we decided to disregard this piece of the data for the purposes of our research and web app. The resulting CSV was clean, ready for further analysis in R and implementation into a Shiny app.

In order to create a weighting system for dog ownership factors, we used research studies and meta analyses. We came up with 9 weights: emotional/mental health, physical health, allergies, is of old age, is a child, housing, living alone, living with others, and income.

These studies were: 

[A meta-analysis by the Department of Psychology at Northern Arizona University](http://patastherapeutas.org/wp-content/uploads/2015/07/Depressa%CC%83oMetaAnalise.pdf) of five studies showed AAA (animal-assisted activities) and AAT (animal-assisted therapy) improved depression. They report a statistically significant and medium aggregate effect size.

[A study conducted by two researchers from Miami University and Saint Louis University](https://www.apa.org/pubs/journals/releases/psp-101-6-1239.pdf) found that pet owners had greater self-esteem, greater levels of exercise and physical fitness, and tended to be less lonely than non-owners. In Table 2, they list the mean differences between pet owners and non-owners on well-being, as well as other factors, but we only considered those that fell under the categories of emotional/mental health and physical health.

[A meta-analysis from Purdue University reviewed dog ownership and physical activity](https://docs.lib.purdue.edu/cgi/viewcontent.cgi?article=1011&context=nursingpubs) across 17 studies between 1996 and 2010. Their results indicated that dog ownership was consistently associated with higher levels of physical activity than non-dog owners. They report a statistically significant and small to medium aggregate effect size. They calculated a point estimate for random effects meta-analysis to be a standardized mean difference between dog owners and non-dog owners of 0.26.

[physical health and living situation](https://www.nature.com/articles/s41598-017-16118-6) 

[on housing](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5482437/)

[on housing](http://onlinelibrary.wiley.com/wol1/doi/10.1111/j.1398-9995.2008.01790.x/abstract)

[old age](https://www.ncbi.nlm.nih.gov/pubmed/17700250/) 

[children's lower risk of asthma](https://jamanetwork.com/journals/jamapediatrics/fullarticle/2467334?resultClick=3) 

[on allergies](http://onlinelibrary.wiley.com/wol1/doi/10.1111/j.1398-9995.2008.01790.x/abstract) 

[on income](http://onlinelibrary.wiley.com/wol1/doi/10.1111/j.1398-9995.2008.01790.x/abstract) 

## Todo: finish describing studies used for weights

# Method
0.5 point: Team justifies use of method for supporting the decision.
Extra credit (up to 1 point): Team used a method not taught in class to improve their analysis and justified their choice to use this method

For our breed selection functionality, we used R script that was embedded into a shiny app to show the top three and bottom three suggested dog breeds in real time for users. What this means is that the list starts as the dogs that are easiest and hardest to take care of before being filtered by user input. Each question that a user answered filtered the dog data and sorted it by the traits stored in our dog data tables. These were measured on a scale of 1-5 and contained traits such as how well they withstand extreme weather and how easily trained they are. 

For our suggestion functionality that tells a user whether or not they should get a dog, we created a weighting system based on the idea of creating a centralized unit to show the benefits and detriments of owning a dog. This was necessary, as there was no direct way to compare the benefits of adopting a dog within a certain age range and emotional support. To accomplish this, we had to look to outside resources in order to find a way to compare so many different units together. Initially, we thought that the t/z values of the meta analyses we used would suffice, but these statistical measurements meant nothing without units.

## To Do: Talk about the specifics of finding weights (technical details)

### Initial Approach

**1. Decided on Factors related to dog ownership**

**1. Assigned Weights to factor based on domain knowledge and initial research**

**Factor(input): Weight**
* 	Emotional/Mental Health: +1.5
* 	Physical Health: +1.5
* 	Allergies: -5
* 	Age (old): + 2
* 	Age (child): 0
* 	Housing (house): 1
* 	Prior Owner (yes): 1
* 	Income (significantly below avg cost of dog): -5
* 	Income (below avg cost of dog): -3
* 	Income (significantly above avg cost of dog): +5
* 	Income (above avg cost of dog): +3

### Second Approach

**1. Through our research we consolidated a list of outcome effects from various meta-analysis**

**2. Converted all outcome effect to a common unit (cohens d)**  
* HR = OR --> cohens
  + We assumed we can treat HR as an OR then converted it to a cohens	
* OR → cohens 
* T-value(df) → cohens 
* OR → cohens

**3. Categorized each outcome effect (row in table) to a dog ownership factor**

Example) Dog ownership benefits for old people and dog ownership benefits for children would belong to the age factor.

**4. Decided on the the value coefficients for each factor**

Proportionate to our initial weighting approach (based in domain knowledge)
* 	Allergies: 100
* 	Health: 50
* 	Income:  100
* 	Age: 60
* 	Housing: 30
* 	Prior Ownership: 30

**5. Calculated the weights for each outcome effect** (row in table)
	
	Weight = Outcome effect * SD * Value Coefficient

* assuming SD is normal (SD = 1)

**6. Calculated a single weight for each factor**

By averaging weights of rows that belong to that factor

**Factor(input): Weight**
* 	Emotional/Mental Benefit: +17.35419784
* 	Physical Health Benefit: +7.229100643
* 	Allergies (yes): -5.81
* 	Age (old): 15.816
* 	Age (child): 3.486
* 	Housing (house): 9.71
* 	Family (alone): 5.34
* 	Family (not alone): 3.845
* 	Income (below avg cost of dog): -27.25

### To Do: Final Approach (**Akash's method using distributions for SD)




# Analysis
4 point: Analysis is high quality and thorough.

Our algorithm successfully was able to recommend getting a dog based on a centralized score and also dynamically recommend dog breeds in real time. However, we are not certain of the accuracy of this function. For example, the Chow-Chow is almost always one of the bottom three suggested dogs in our output display. This may be caused by the fact that they are hard to take care of, but also alienates someone who would inherently have a preference for a Chow-Chow.

In terms of the most valuable weights, we found that allergies and income were two of the strongest predictors of if someone should get a dog.

## To Do: Add more technical details and analysis


# Assumptions & Limitations
0.5 point: Assumptions and limitations clearly discussed.

Our analysis was challenging because our data, on the benefits of dogs and factors affecting dog ownership, is inherently qualitative. Much of our data was aggregated data and factoids, so it was challenging to try to encompass all the factors and properly weigh them. We assigned weights based on research studies or other sources that used data to justify the statistical difference between dog owners and non-dog owners. This information was limited, especially when we were comparing certain factors such as how your income influences whether or not to get a dog. For these, we based our weights on other sources, although they were not supported by research, but were rather estimates made by professionals. Other factors in comparing dog ownership didn't have any data to justify a weight value. 

Another limitation is that even though our decision context can be informed with data, it is very subjective. One person’s experience with a dog will differ depending on a multitude of personal factors that our analysis does not cover. We attempted to utilize the most important personal factors in deciding whether or not to get a dog, however, this will vary from person to person, with each one having a different individual weight. Our algorithms are simply a general recommendation.

TODO: add limitation encompassing the analysis updates we made after presenting

# Potential Future Work
0.5 points: Potential future work is described.

If more research is conducted, perhaps on what dog breeds different personality types are most compatible with, or other data is available for us to closer encompass all factors of dog ownership, we would be able to provide more accurate/personalized results. Meta analysis comparing the difference between dog owners and non dog owners in relation to certain traits or living conditions are necessary in order to justify the weights we use in our algorithms.

To improve our recommendation algorithm, we would need further research on the benefits or detriments of owning a dog. We believed that while we selected some of the most important features like age, allergies and living condition, there are numerous other factors that have high influence on an individual's life when owning a dog, these just need to also be identified and statistically analyzed for our algorithm to be more accurate. As long as there is a statistically significant difference between dog owners and non-dog owners in relation to a single factor, that factor can be integrated into our algorithm. However, we would only aim to use factors that would have high weights in deciding whether or not to own a dog.

To improve dog breed suggestion, we would need to either find or collect additional data on all the dog breeds analyzed in our project. By discovering additional personality and behavior trends in different breeds we can incorporate more questions into our survey module in the web application so breed recommendations are more accurate. 

Greater sampling and testing of our survey would also make our algorithms stronger, to adjust our weights to be more accurate. Conducting several pilot studies prior to a large scale one would allow us to narrow down problems with our algorithm and increase accuracy. Despite this, the goal of our application would be to suggest a dog breed and ownership decision based on factual and scientific reasons. Personal preference would ideally play a role in a person selecting a dog breed, but the point of our application should be to suggest one that fits best with their lifestyle rather than one that they personally find most attractive, to make sure that the dog will be properly cared for. Preference should play a role in the algorithm in the future, but perhaps should be weighted less than other more important factors (unless research proves that a dog will be cared for better if its breed is more greatly preferred by their owner). 

A distribution of results could also be generated, based on data supporting the variety of dog ownership experiences for the same answers to our survey to gauge the effectiveness of it, in order to identify any potential issues for us to improve on in our recommendations.