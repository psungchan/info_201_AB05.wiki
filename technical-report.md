# **info_201_AB05**

## **Project Code Names**
_**FoComp Save the Planet**_

## **Project Title**
_**Food Consumption and related Greenhouse Gas Emissions**_

## **Team Member Names**
- _**Bryan Phan**_ - Bphan23@uw.edu
- _**Sun Park**_ - sungcp@uw.edu
- _**Graeme Vissers**_ - gvissers@uw.edu
- _**Lauren Ng**_ - lng22@uw.edu

## **Affiliation**
_**Info-201 technical Foundations of Informatics The Information School
University of Washington
Autumn 2019**_

## **Problem Situation**
_**The food and agriculture sector contributes a significant portion of global greenhouse gas emissions. As greenhouse gas emissions has continued to proliferate, there has been an acceleration towards catastrophic global warming. The advocacy of convenience, coupled with the continual advancements in technology have allowed for a culture of complacency. It is an ethical issue to consume without recognition of one's impact. Despite this, a lack of financial motivation for both producers and consumers in the market will prevent change.**_

## **What Is The Problem?**
_**As the population of the world increases and food consumption habits remain stagnant, the amount of preventable greenhouse gases produced by the food and agriculture sector becomes staggering. Superfluous amounts of greenhouse gases are generated due to massive food waste, excessive consumption of livestock, and the conversion of non-agricultural lands to agricultural land[5] The extremely high consumption of red-meat in particular is a keystone issue. There are excessive inefficiencies throughout the chain of production due to red-meat consumption.**_

## **Why Does It Matter?**
_**The proliferation of gases will accelerate the progress towards the brink of disaster due to climate change. Global warming could radically change weather patterns, coastlines, and ultimately degrade the standard of living across the globe. The obvious impact of global warming would be a general increase in the mean temperature across the globe. This impact itself is very dangerous due to changes in precipitation, causing mass droughts and heatwaves in many areas. This would also lead to the rise in sea level, increase in hurricane intensity, and displacement along coastlines.**_

## **How It Will Be Addressed?**
_**A reduction in food waste and focusing on eating low on the food chain would be a necessary step towards sustainable living. A long term solution begins with a recognition and adaptation of the human diet, requiring a transition towards a largely plant-based diet with small allowances. A data-based analysis and clear visual approach would be a powerful method of promoting adoption by the general population. Simplicity and instructional guidance are key methods of changing population behavior.**_

## **2.0 Research Questions**
_**1. What is the status of our current food consumption with regards to environmental impact?**_

_**2. What is the optimal diet to reduce greenhouse gas emissions?**_

## **3.0 Possible Data Set**
#### **Dataset 1**
_**Systematic review of greenhouse gas emissions for different fresh food categories**_
https://reader.elsevier.com/reader/sd/pii/S0959652616303584?token=C1B9682ECFDECE53AECCB06CB4D6BEBC25A4050980D1CB8ED13C2C6C5D6D0D4D452BBE5DA18E8473B6D25EC6DF229AC9
_**This dataset provides a list of different types of food and each of their global warming
potentials (GWPs). A food's GWP is determined by the amount of carbon dioxide equivalents
it emits when consumed. The dataset contains information on flowers, grains, pulses, nuts, dairy,meat, fruits, and vegetables and is compiled in the aforementioned article by Stephen Clune, Enda Crossin, and Karli Verghese. There are numerous strengths to this, which includes “non-targetted usage”. This means it wasn’t targetted to any group and it was accessible to everyone. So there wasn’t just 1 intended usage of the data, it was applicable to many fields. 
No. Observations: 1732
No. Attributes: 10**_

#### ** Dataset 2**
_**Greenhouse gas emissions by sector**_
https://ourworldindata.org/co2-and-other-greenhouse-gas-emissions
_**Our World In Data provides a detailed and thorough analysis of total greenhouse gas (GHG)
emissions by-sector for nearly every country in the world between 1961 and 2014. We plan
to use this data as a way of visualizing emissions from agriculture for each country. GHG
emissions are calculated as CO2 equivalents. However, we must be skeptical when using this data since they take data from different datasets as well. Which might create some bias in the data, due to translation errors and changing of authors/publishers. 
No. Observations: 13953
No. Attributes: 12**_

## **4.0 Information Visualizations**
_**Visualizations presents an accessible way to display our data and gain a grasp on big data. For our research question, we believe that our message would be conveyed by displaying statistics of each country using color codes. And having a bar graph that would compare different diets.**_

![food breakdown](https://blog.myfitnesspal.com/wp-content/uploads/2018/01/UACF-30GramsofProteinBreakfast-3.jpg)
_**Figure 1. This graphic display of how the breakfast item is broken down to describe how many grams of protein, calories, etc. is what we hope to do with one of our visualizations. We decided to have a few common food items/recipes at the center of our carbon emissions translation. Where the user pics a food, and we tell them how much  CO2 is produced. (Source: My Fitness Pal) [1]**_

![US consumption recommendation](https://www.ers.usda.gov/webdocs/charts/58333/food-availability_fig06-2-_450px.png?v=8730.8)
_Figure 2. This interactive graphic allows users to compare and contrast different years. In our project, we would like to implement something similar when comparing various diets against the amount of harm it does to our environment in the form of greenhouse gases. Whether it’s land usage, greenhouse gases, or water withdrawal, since each aspect has an important role in our ecosystem. (Source: USDA) [2]**_

#### **5.0 Technical description of Shiny application**
We loaded our data by using csv files and by putting them into dataframes. With API’s we had to source them to the different pages like for us we sourced our data_wrangling.R file by doing source("./data_wrangling.R"). Some major libraries we used were (dplyr), (plotly), (ggplot2), (leaflet), ("shiny"), and ("DT"). We organized our code by having multiple files to make the shiny app; files like my_ui.R, app.R, data_wrangling.R, analysis.R, my_server.R and more. We won’t be necessarily answering questions but instead the user will be able to select their meal choice and the products inside the meal will change. Also the user will be able to choose their graph choice, showing the comparison between the product and the GHG Emissions.

#### **6.0 Conclusion**
Our project aims to tackle the little known problem of how our diets have impacted our world. Of course, this problem is large, so we narrowed the scope to encompass just the United States and a few staples, since this will present more relevant information to our user group. This narrowed scope enables us to focus more on details and visualizations that would be more relatable. This is one of our strongest qualities which makes this project a useful product for the world. But some could also view it as a downfall since it’s only considering a single population. 
      Other than that, we feel like our visualizations and research were both very strong. I believe with a deeper understanding of R, we could analyze the data better to provide a more detailed and interactive visualizations, but where we are at is a good point for us. Some of the main lessons learned is that R is huge and there’s a lot to learn regarding data science. We only tackled the basics, but we were able to create a pretty cool project. I felt like this was the big takeaway, where we could do something in R without not too much knowledge. In the future, we hope to work more with different datasets and create more visualizations. Because it not only makes these datasets easily understandable but also brings awareness to the topics covered by the datasets. In regards to our project, we believe there is a lot to add and a lot more functionality that could be added on. Such as a recipe uploader to find the amount of greenhouse gas produced. Or a nutrition vs ghg visualization. 

#### **Acknowledgements**
We would like to thank Dr. David Hendry and the Teaching Staff, especially Jeeyoung Kim for teaching us how data science works and providing assistance throughout the quarter to learn the tools necessary to create our shiny application. We couldn’t have done it without you and are forever grateful for your talented teaching skills.  

#### ** Appendix 1: Data Dictionary ** 
Our data set consists of various variables that describe various foods. Many of these variables pertain to environmental impacts such as greenhouse gases, and water withdrawal. 
| Variable Name           | Description                                                              | Data Type        | Measurement Type | Data Set            |
|-------------------------|--------------------------------------------------------------------------|------------------|------------------|---------------------|
| Product                 | Name of the food product (ie: rice, tofu, apples)                        | string           | Nominal          | simple_ghg_food     |
| GHG Emissions           | The number of CO2 produced for every kilogram of the product.            | Number (decimal) | Interval         | simple_ghg_food     |
| Freshwater Withdrawals  | The number of waters, in liters needed for every kilogram of the product | Number (decimal) | Interval         | simple_ghg_food     |
| Food Type               | Type of food (broad, like beef, milk etc)                                | string           | Nominal          | GHG_Foods_Global    |
| Year of Study           | Year the study was done                                                  | Number (Integer) | Interval         | GHG_Foods_Global    |
| kg Co2-eq/kg produce    | Amount of Co2 produced in kg for every kg of produce made                | Number (decimal) | Interval         | GHG_Foods_Global    |
| reference               | Study the data is retrieved from                                         | string           | Interval         | GHG_Foods_Global    |
| product                 | Name of food product                                                     | string           | Interval         | recipe_calculations |
| Mass FU                 | Weight or size of product in (kg or L)                                   | Number (Integer) | Interval         | recipe_calculations |
| Product Emissions       | Kg of CO2                                                                | Number (Integer) | Interval         | recipe_calculations |
| Hamburger Total         | Breakdown of how much CO2 is utilized for each product                   | Number (decimal) | Interval         | recipe_calculations |
#### ** Appendix 2: Reflections ** 

##### Lauren: 
 From this project, I have learned the importance of having good visualizations to convey your ideas clearly. A data set can only do so much since it is very dense and contains too much information for the specific question at hand. A good visualization helps readers understand a single concept without having to do much research elsewhere. I have also learned why organization is important. Not only in terms of our own personal code, but also with team organization. This is important so we are not having to do overlapping work and have to solve the same problem twice. And also so we can work more efficiently. 
     In the future, I hope to utilize my knowledge of data science to demystify common beliefs with datasets. I found it really helpful with our project where we took a giant topic: how our food choices impact our environment. And focusing in on a specific area to get a clear answer through visualization. I think the work we have done using these visualizations really made our project special and there is nothing I’d change.  


##### Bryan: 
From this project, I learned how to work as a group on github by pulling and sharing our code/work with one another. I really like how each member could pull and add onto the code/work. I learned how to explain and show the data in more ways than one, by using bar graphs, interactive maps and more. I learned how to revise the data, to just focus on a certain country. For our dataset we had data for the U.S. and a bunch of other countries but chose to just focus on the U.S. so it would show better results for the viewers viewing our dataset. Some things I found satisfying was each group member having the opportunity to work on the project at the same time. Some things I found frustrating were the errors in code I had, I would be stuck on one error for a long time until I figured out how to fix it. In the future I would want to work on something I am more passionate about because for this group project I just agreed with the group. This project developed my identity as a coder, thinker, and innovator because it helped demonstrate all the things i learned this year in info 201. Helped me see the world of coding in R in a different way, learning to how to do important things that would benefit me in the future.


##### Graeme: 
 The project so far has been an effort of self-learning and using Shiny’s website to try and meet my goals. There are plenty of resources available in class and in the textbook, but the functionalities of the shiny app are so vast that it can’t be covered in a single chapter of a textbook or a lecture, so I have had to look online to figure out what I want to do. I’ve also learned how to set realistic expectations and adjust my expectations that weren’t realistic. My vision originally was to have a page with interactive pictures, but I’ve found that using pictures on Shiny app is very difficult so I’ve decided to temporarily change my goals. I enjoy how this project has given me the creativity to explore a topic that I have been personally curious about. As a practicing vegetarian I genuinely wonder if my efforts amount to anything substantial, or if there are more effective ways to act as a consumer besides cutting out meat. I would be curious to take this project further with more foods and potentially other consumer products.

##### Sun: 
I learned a lot of things during this process. The first, and most obvious skills, that I learned were technical. Through the process of this project, I became much more familiar with R, specifically graph and visualization packages, as well as the interfacing and sorting of data in a realistic scenario. I also learned a lot about how a website/server works on a high level, based on the structure of the simplified Shiny package. I also learned a lot about the subject matter, the impact and significance of our diet on the environment. I would like to have started the actual coding much earlier, as I had to leave for a competition and was unable to contribute as much, with the short turnaround from leaning Shiny to my departure. This project, and the difficulty in effective visualization helped me recognize my weakness, and subsequent desire to grow, as a communicator of data for good.


#### **Appendix 3: Use of Envisioning Cards** ;
We used the envisioning cards to make sure our project included all the criterias because with envisioning cards they have four criterias. The four criterias were stakeholders, time, values, and pervasiveness. It would be beneficial to include those four criterias for a more successful project, also it helps us view things we didn’t realize or think of before. For example, the envisioning card stakeholders “Non-targeted Use” made us realize how our new data would be used because not everyone has the same intentions of using the data for the same reasonings.

#### **References**
_**[1] Omar, Danielle. “This Is What a Breakfast with 30 Grams of Protein Looks Like.” Under Armour, 13 Aug. 2018, blog.myfitnesspal.com/30-grams-protein-looks-like-breakfast/.
[2] U.S. Diets Are out of Balance with Federal Recommendation, www.ers.usda.gov/data-products/chart-gallery/gallery/chart-detail/?chartId=58334.
[3] Greenhouse gas emissions by sector,**_
https://ourworldindata.org/co2-and-other-greenhouse-gas-emissions
_**[4] Systematic review of greenhouse gas emissions for different fresh food categories**_
https://reader.elsevier.com/reader/sd/pii/S0959652616303584?token=C1B9682ECFDECE53AECCB06CB4D6BEBC25A4050980D1CB8ED13C2C6C5D6D0D4D452BBE5DA18E8473B6D25EC6DF229AC9
_**[5] Eating meat has 'dire consequences for the planet, says report**_
https://www.nationalgeographic.com/environment/2019/01/commission-report-great-food-transformation-plant-diet-climate-change/

