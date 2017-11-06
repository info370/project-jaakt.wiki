# Section 1: Project Description

### What decision-making context will you support? What are some decisions in that context you might support? 
Our decision-making context is getting a dog. Some decisions in this context are what to name your dog, what to feed your dog, how often to walk your dog, where to walk your dog, whether to hire a dog-sitter, whether to hire a dog-walker, what dog parks to go to based on popularity or crowdedness, as well many other decision regarding the dog’s life and how it will be treated. 

### What is the decision you want to inform?
What should you name your dog if you want your dog’s name to be timeless?

### Who is making the decision you want to inform?
Dog owners

### Why does this decision matter to them?
Many dog owners treat their pets like their own children. Therefore, the name chosen for the dog holds a lot of value. Some dog names go into style, and others get old and outdated. Usually dogs are not with you for your whole life but are still very much an important and integral part of one’s life. It can be very important to some that the name they choose for their dog will always be a cool/memorable name. This choosen name is also what the dog will learn to respond to, and it’s something that the dog owner and other people will have to call it for the rest of its life. So a lot of though may go into this decision.

### What data will you work with? Please include background on who collected the data, where you accessed it, and any additional information we should know about how this data came to be.

https://data.seattle.gov/Community/Seattle-Pet-Licenses/jguv-t9rb Data provided by the City of Seattle Department of Finance and Administrative Services. This dataset contains active/current Seattle pet licenses, including animal type (species), pet's name, breed and the owner's ZIP code. Might need to make a public records request for previous years’ data.

https://github.com/Kaz-A/dog_names/  Collected by the NYC Department of Health, and is based on the 2015 results. Provided by a GitHub user because NYC does not release the raw data to the public unfortunately. This dataset lists dog’s name, breed, gender, age, and owner’s borough. The law is that every dog 4 months or older in New York City must be licensed.

### Who is affected by those decisions? Depending on the domain of your data, there may be a variety of audiences interested in using your analysis. You should hone in on one of these audiences.
Dog owners, veterinarians, friends of dog owners, dog sitters, and anyone else interacting with dogs. We are mainly focusing on new dog owners or caregivers who will be naming dogs. Other audiences would not be interested in using the tool as they do not have a dog to name. However they may decide to use it for fun. Animal shelters may also be able to benefit from this data, as it would help them choose a popular name so that the dog would be more adoptable. 

### How will your project support decisions? List out at least one decision your project will support for your audience. 
Our project will support the decision of naming your dog something timeless by analyzing and elucidating what makes names timeless, and offering scientifically-grounded timeless dog names based on dog name popularity throughout time. 

Sub-goals:
* How do you define a dog name to be timeless?
* How many years of data should we collect and does the years we choose affect our results?
* Should our results and analysis be location based? 
* Do dog name trends differ nation wide?
* Dealing with the gender of the dog, should we have two sets of analysis for each gender or assume gender neutral names?
* Dealing with the breed of dog, and how names for different dog types may differ?


# Section 2: Technical Description

### What will be the format of your final product (Shiny app, HTML page or slideshow compiled with KnitR, etc.)?

The final product of our project will be a Shiny Application, or some interactive web application that can showcase the finding and allows users to view our timeless name suggestions, and potentially filter the results by certain dog qualities (such as breed, size, gender). 

### Do you anticipate any specific data collection / data management challenges?
* For past dog name registration data, we might need to make a public records request in order to access the data.
* It may be challenging to collect consistent data when scraping various websites.
* Cleaning and joining data from multiple datasource may also be challenging.


### What new technical skills will need to learn in order to complete your project?
* If we build a Shiny Application, we will need to learn how to do that, but it shouldn’t be too challenging. 
* We also might need to research new methods of analysis/modeling based on our specific project needs. Such as the best or most appropriate way to define and calculate popularity/timelessness. 
* Beautiful Soup for scraping websites. Fairly easy to pick up if you have experience with Python.

### How will you conduct you analysis? Please include a detailed description of your intended modeling approach.
We will be analyzing dog name data, in order to identify and suggest timeless dog names. Time and dog name are two of the main inputs for understanding timelessness. By modeling dog name frequencies across time, we can figure out the most popular dog names for certain time periods, and the names that have remained popular for the longest time. 

Our analysis will also include other features of a dog, such as its breed, size and gender. We model the popular name trends for these factors, as well as the commonalities and differences between these factors. For example, we may find that certain names are more popular for large dogs but not for small dogs, or that certain names are more popular for certain breeds but not for others. Overall, our analysis aims to identify timeless dog names and the qualities that affect timelessness. Our end results should output timeless dog names suggestions, both overall and for specific categories of dogs. Our model could also potentially allow us to predict what modern names may become timeless in the future.

### What major challenges do you anticipate?
Getting data enough data to be year specific. By this I mean it will be hard to put a time on our data. Most of the websites have the ‘current’ standing and are vague on when the data was taken or published. Furthermore, the definition of timeless will be hard to determine. There may be other factors from just how frequent the name appears, but it will be hard to decide what is the most important. 


# Section 3: Logistics

### Plan
1. Gather data from sources (completed by Nov 12)
* Figuring out what websites to use
* Web scraping from sources
* Getting data from the government 
* Fill out requests if needed
2. Organize the data based on time and other features we want to analyze (completed by Nov 22)
* Figuring out what features are important/have access too 
* See if important features are available through all sources we use
* Sorting by gender and breed 
3. Review and analyze our data in order to identify trends for which names could be timeless (completed by Nov 30)
* Pick the features that we want to use when picking the name
4. Build an interface for our report (completed by Dec 10)
* Use Shiny App to build an interactive website 

### Define the division of responsibility between group members.

Akush has experience with web scraping and working with Shiny App. So we can help lead the data collection process and building the final interface. Trevor, Ari, Kathryn and Jillian will focus on the data cleaning and data analysis using R. 

### Identify "Risks" to your project and how you plan to mitigate them. 

* Not having enough data for each year 

To mitigate this, we will make sure we have enough time data overall and across dog breed, gender, location, etc. If we do not have enough data we may also choose to supplement our datasets with website data, as they seem to have more comprehensive data and can help fill in any missing information that our main datasets do not include. 
Websites with aggregated dog name information:
http://dogtime.com/dog-names (Top dog names, based on data from VPI pet insurance, the largest pet insurance company)
http://www.mans-best-friend.org.uk/puppy-dog-names-by-breed.htm (Dog Names and Breeds Site Index)
https://www.rover.com/blog/dog-names/ (Good link for city/location specific analysis)
http://www.dogbreedplus.com/dog_names/dog_names_by_breed.htm (Good for breed analysis)

* Getting access to data

If we are unable to or are denied access to prior years data through a public request, then we can mitigate this problem by collecting our data from other datasets that don't need access approval, such scraping online websites or using public datasets.

* Access to clean data

To mitigate this, we will need to make sure the datasets that we use have all of the necessary fields that we need (breed, year, gender, etc.), the data values not missing and have some consistent formatting. Without this it will be very difficult to join our data and accurately perform our data analysis. However, if our data is not in the format that we need it to be, then we will take the necessary steps in tower to make it clean, and take into account how unclean data may affect our analysis and adapt it accordingly. 