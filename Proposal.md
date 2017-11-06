# Section 1: Project Description

### What decision-making context will you support? What are some decisions in that context you might support? 
Our decision-making context is getting a dog. Some decisions in this context are what to name your dog, what to feed your dog, how often to walk your dog, where to walk your dog, whether to hire a dog-sitter, whether to hire a dog-walker, what dog parks to go to based on popularity or crowdedness, as well many other decision regarding the dog’s life and how it will be treated. 

### What is the decision you want to inform?
What should you name your dog if you want your dog’s name to be timeless?

### Who is making the decision you want to inform?
Dog owners

### Why does this decision matter to them?
Many dog owners treat their pets like their own children. Therefore, the name chosen for the dog holds a lot of value. Some dog names go into style, and others get old and outdated. Usually dogs are not with you for your whole life but are still very much an important and integral part of one’s life. It can be very important to some that the name they choose for their dog will always be a cool/memorable name. This choosen name is also what the dog will learn to respond to, and it’s something that the dog owner and other people will have to call it for the rest of its life. That is why this decision can matter quite a bit to the dog owner.

### What data will you work with? Please include background on who collected the data, where you accessed it, and any additional information we should know about how this data came to be.
* Ari: (Here’s where we decide if we wanna stay with Seattle data, or use nation-wide data or whatever)
* Akash: (I think we should go nation-wide since we’d have more data)
* https://data.seattle.gov/Community/Seattle-Pet-Licenses/jguv-t9rb Data provided by the City of Seattle Department of Finance and Administrative Services. This dataset contains active/current Seattle pet licenses, including animal type (species), pet's name, breed and the owner's ZIP code. Might need to make a public records request for previous years’ data.
* https://github.com/Kaz-A/dog_names/ Or we can go with NYC data. Collected by the NYC Department of Health, and is based on the 2015 results. Provided by a GitHub user because NYC does not release the raw data to the public unfortunately. This dataset lists dog’s name, breed, gender, age, and owner’s borough. The law is that every dog 4 months or older in New York City must be licensed.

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

The final product of our project will be a Shiny Application, or some interactive web application that can show our findings and allow viewers to see the timeless name recommendations. 

### Do you anticipate any specific data collection / data management challenges?
* For past dog name registration data, we might need to make a public records request in order to access the data.
* It may be challenging to collect consistent data when scraping various websites.
* Cleaning and joining data from multiple datasource may also be challenging.


### What new technical skills will need to learn in order to complete your project?
* If we build a shiny app, we will need to learn how to do that, but it shouldn’t be too challenging. 
* We also might need to research new methods of analysis/modeling based on our specific project needs.
* Beautiful Soup for scraping websites. Fairly easy to pick up if you have experience with Python.

### How will you conduct you analysis? Please include a detailed description of your intended modeling approach.
We will conduct our analysis by analyzing years of dog name data, overall and for specific categories of dogs. We will produce top dog names for various years for dogs of different sizes, breeds, gender, etc. Analyzing the popularity of top dog names over the years to see which ones have remained popular for the longest time (with some measurement of timelessness which we will have to decide upon), will reveal to us which names are timeless. We will also conduct analysis to figure out what timeless names might have in common, which could potentially allow us to predict what modern names may become timeless. 

### What major challenges do you anticipate?
Getting data enough data to be year specific. By this I mean it will be hard to put a time on our data. Most of the websites have the ‘current’ standing and are vague on when the data was taken or published. Furthermore, the definition of timeless will be hard to determine. There may be other factors from just how frequent the name appears, but it will be hard to decide what is the most important. 


# Section 3: Logistics

### Plan
1. Gather data from sources 
* Figuring out what websites to use
* Web scraping from sources
* Getting data from the government 
* Fill out requests if needed
2. Organize the data based on time and other features we want to analyze
* Figuring out what features are important/have access too 
* See if important features are available through all sources we use
* Sorting by gender and breed
3. Review and analyze our data in order to identify trends for which names could be timeless
* Pick the features that we want to use when picking the name
4. Building an interface for our report
* Use Shiny App to build an interactive website 

### Define the division of responsibility between group members.
Akash: (I can do the webscraping and help out with the shiny app, I built one last year for my INFO 201 project so I have some experience {but low key forgot everything})

### Identify 1-3 "risks" to your project and how you plan to mitigate them. That is, what things do you think might turn out to be more difficult than planned? And how will you mitigate these risks?

Risks:

Enough data from each year 

* Make sure we have enough data for each breed we want to analyze each year 
* Can mitigate by using websites 
* They seem to have more breed data

Getting access to data

* We have to make a public records request to get access to prior years data 
* Can mitigate if we don’t get it by using online websites for our data

Access to clean data

* We need to make sure the data we choose is clean and has consistent formatting for breeds of dogs and names so we are able to group categories together.
* Missing information might make analyzing data difficult depending on the quantity of it.