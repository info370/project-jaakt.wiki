1 point: Project is well-documented (comments in code, wiki).


# Audience and Decision Context
1 point: I understand who the target audience and decision context is for this artifact.

Our team conducted data analysis on dog benefits, factors of dog ownership, and dog breeds to develop a web-app that informs the user on whether they should get a dog and if so, what breeds are most and least compatible with them/their lifestyle. Our stakeholders are therefore potential dog owners, families of these owners or others affected by the dog's ownership, as well as dogs themselves.
## Todo: expand

# Data/Variables
1 point: Dataset and variables (predictive, outcome) are described.
0.5 points: Data cleaning process is described.

Our data was taken from many sources. Our breed data that is used for our suggestion functionality was scraped from DogTime, a website that has profile pages for many common dog breeds. We scraped information about the personality, preferences and characteristics of all the dog breeds on the site. Additionally, we used research studies and meta analyses in order to create an accurate weighting system for dog ownership factors. 

26 characteristics rated on a scale of 1-5
200 breeds in total (there’s actually 201, but one of them missed a trait)

Last part of our script checked for any messy data. There was only one:
Korean Jindo Dog missing 'Tendency To Bark Or Howl'
Total breed count: 201
Total messy breed count: 1
Usable breed count: 200

So we left out Korean Jindo Dog from our analysis and app (picture is Korean Jindo dog)

## Todo: describe dataset and variables in greater detail
## Todo: describe data cleaning process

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
