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

In order to create a weighting system for dog ownership factors, we used research studies and meta analyses.

## Todo: describe studies used for weights

# Method
0.5 point: Team justifies use of method for supporting the decision.
Extra credit (up to 1 point): Team used a method not taught in class to improve their analysis and justified their choice to use this method


# Analysis
4 point: Analysis is high quality and thorough.

# Assumptions & Limitations
0.5 point: Assumptions and limitations clearly discussed.

Our analysis was challenging because our data, on the benefits of dogs and factors affecting dog ownership, is inherently qualitative. Much of our data was aggregated data and factoids, so it was challenging to try to encompass all the factors and properly weigh them. Another limitation is that even though our decision context can be informed with data, it is very subjective. One person’s experience with a dog will differ depending on a multitude of personal factors that our analysis does not cover.

# Potential Future Work
0.5 points: Potential future work is described.

If more research is conducted, perhaps on what dog breeds different personality types are most compatible with, or other data is available for us to closer encompass all factors of dog ownership, we would be able to provide more accurate/personalized results
this would involve more complex/customizable survey versions
Greater sampling and testing of our survey would also make it stronger, to adjust our weights to be more accurate
A distribution of results could also be generated, based on data supporting the variety of dog ownership experiences for the same answers to our survey
