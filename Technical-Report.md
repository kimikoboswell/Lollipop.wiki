## Analysis of Killings by Police in the U.S: What are the Racial Disparities and Which Region Has the Most?
### Project: **Lollipop**

##### Autumn Rausch
##### Kimiko Boswell
##### Tung Netmaneesuk
\
Info-201: Technical Foundations of Informatics  
The Information School  
University of Washington  
Autumn 2019  

### Introduction
##### Problem situation
As mentioned before, A widely discussed topic in the United States is the overwhelming amount of minorities, particularly African-Americans, who are victims of police violence. For decades, minorities have overwhelmingly been subject to police brutality, with the number of killings only increasing in recent years. The direct stakeholders are the victims of police violence and potential future victims. It is also the police force who is under the public's eye. The indirect stakeholders are the families of current and future victims, who may carry the emotional burden of the loss. Additionally, it extends to include the government and the general public's faith in the fairness and equity of the law enforcement services. In regards to generational ripple, the way we treat this data and react to the existence of bias within law enforcement, especially when it concerns the lives of citizens, will determine the outcome for people from these groups in the future. If we look at this data and ignore our findings, we may potentially leave future generations of victimized groups in danger.
##### What is the problem?
The problem is that there may be racial disparities amongst the victims of police violence, and those disparities may be greater depending on what region the shooting takes place.
##### Why does it matter?
It is necessary that we address the atrocity that is biased police violence. If we have substantial data that proves the existence of racial bias within law enforcement, we must address the problem, especially if the problem concerns the death of human beings. This issue regards the lives of human beings, which should be enough of an explanation as to why it matters.

##### How will it be addressed?
We will analyze both datasets and sort the shootings according to factors such as race, age, and location. Then, we will define the different regions of the U.S. and filter and count the number of shootings that took place within each region, paying mind to the factors we analyzed at the start. We will display this information on an interactive map, so that the user may easily access these results and draw conclusions.

### Research questions
1. What is the racial breakdown of police shooting victims?
2. Is there a disparity between races killed by police?
3. Which region has the highest amount of shootings?
4. Which region has the highest amount of shootings per race?

### Information Visualizations

Each data in the data set of police shootings is categorized into state or region based on where the shooting occurred. In order to display the amount of death per race, grouped bar chart is selected to visualize each region on the x-axis while each group contains all races with legend showing colors associated to each race. However, the amount of shootings per region is better displayed with map visualization. Therefore, map is selected to display amount of death in each state/region with the size of circle indicating how vastly affected each state/region is. Each circle is accompanied with labels displaying text information for easier and clearer understanding of each factor.

![Bar graph grouped into 4 groups according to regions in the US. The graph displays amount of death for each race at the violence of police shootings](images/raceGraph.jpg)  
*Figure 1.* The graph above shows amount of people deaths at the gun violence by police officers according to their race. The bar graphs are grouped into 4 groups by the region where the shooting happened.

![Map of the US displaying amount of death occurred in each state. The amount of death depicts the size of each circle](images/deathMap.jpg)  
*Figure 2.* Amount of death in each state is displayed in the size of circle with the center in their own state. The size of each circle is determined by amount of deaths times by 1 mile.

### Technical Description of Shiny Application

We built the Shiny app utilizing R studio. We created individual pages by assigning the panels to variables. After making each individual page, we used navbarPage() to create the website itself. We loaded our data as a .csv file. We utilized shiny, shinythemes, lubridate, dplyr, ggplot2, leaflet, and colourpicker. We put the code in a ui.r file under our lollipop directory. Any data used went into a separate file called "data". The questions we ask in our website are "what is police brutality to you (the user)" and also what the breakdown of police shootings by race is.

### Conclusion
This project gave us an opportunity to work on our coding and teamwork skills. With that said, it definitely had it's up and downs.
##### Strengths

 * We were able to divide tasks based on what each of us was good on. Tung was very helpful with visualization creation. Autumn worked extensively to create a functioning website. Kimiko went through and filled in the back end of the report, as well as update the proposal and wrote the technical report.
 * Despite having very different schedules, we all managed to meet and finish our assigned tasks.

##### Weaknesses

 * Our original dataset and thesis were faulty and we had to play a game of catch up, trying to find a new dataset.
 * We all had different schedules, and it was hard to find times were we could all meet.
 * Creating a substantial visualization was hard because we were missing information to make the type of visualization we wanted to make at first.

##### Lessons

 We learned quite a bit from doing this project. We learned how data can be hard to manipulate, and how it is important to find datasets that fit our overall plan. We also learned the importance of communicating when merging, especially if on the same branch. Finally, we learned the importance of consistent communication to make sure everyone is getting their part done and that no question remains unasked.

##### Future Work
 There is a lot of potential for our work to be used in the future by us or by someone else. We simply highlighted aspects of Police Brutality within the U.S. for one year. Someone could analyze it for multiple years and maybe pull a conclusion about the fluctuation in police brutality rates. They could then take it a step further by adding the real-world context to explain the fluctuations in police shootings.

### Appendix 1: Breakdown of Data Table


| Column Name             | Description                                                                                  | Data Type    | Measurement Type |
|-------------------------|----------------------------------------------------------------------------------------------|--------------|------------------|
| name                    | This column contains victim's name                                                           | Text         | qualitative      |
| date                    | This column contains the date which the victim died                                          | Date         | quantitative     |
| manner_of_death         | This column briefly explains how the victim died                                             | Text         | qualitative      |
| armed                   | This column states whether the victim was armed and with what                                | Text         | qualitative      |
| age                     | This column contains the victim's age                                                        | Numeric      | quantitative     |
| gender                  | This column contains the gender of the victim                                                | Logical      | qualitative      |
| race                    | This column contains the race of the victim                                                  | Logical      | qualitative      |
| city                    | This column contains the city where the victim was killed                                    | Text         | qualitative      |
| state                   | This column contains the state where the victim was killed                                   | Text         | qualitative      |
| signs_of_mental_illness | This column explains whether the victim had a mental illness                                 | Logical      | qualitative      |
| threat_level            | This column explains the threat that the victim gave                                         | Text         | qualitative      |
| flee                    | This column describes whether the victim was fleeing or not and how                          | Logical/Text | qualitative      |
| body_camera             | This column answers whether a body camera was present on the cop at the time of the shooting | Logical      | qualitative      |  

### Appendix 2: Reflections

**Autumn Rausch**

Freshman studying Informatics, and Criminology

From this project, I realized one of the numerous observations. The first is, there are more unarmed police killings than I ever thought imaginable. The second is the race disparity is quite large. Police brutality is a serious issue that has even more serious outcomes. The most satisfactory part of the project was seeing all of our current ideas come to life through shiny. One of the most unsatisfactory run-ins was a simple grammatical error throwing off the whole page of code created. For the future this project opened a gateway to creativity. With every new task, we grow as creators, inventors, and coders.

**Kimiko Boswell**

Senior studying International Studies, Immigration, and Informatics

After doing this assignment, I learned how to effectively create a website using shiny and utilize data sources to come to conclusions. I was really frustrated with the merging process, but it felt so satisfying when the website worked and I got to see all the hard work me and especially my teammates put in. In regards to the data, I was surprised by the outcome of our question. To see such a large amount of police violence in my home state (California) was very alarming. Although I understand that there are more police forces and residents in California in most states, I still think it is saddening to see such a presence of police violence in that area."),

**Tung Netmaneesuk**

Junior studying Psychology

This project has shown me the surprising amount of police shootings in each state. However, if compared to the proportion of the population, I believe the size of visualizations data has shown could be in reverse. The lack of complete data sets and data verification has thrown me off of my plan several times. Fortunately, there are other resources/packages that I could incorporate into making the data more complete and usable. I find the visualizations to be very pleasing when it finally works. In the future, I wish to find more data sets such as population by race, age, gender for each state, region, and country. With all those information, we could visualize more accurate visualizations of incidents and answer better to our research questions. Having participated in this project, I have learned so much more in structuring the code as a coder, as well as debugging the language that does not have quite an explicit debugger like others. As a creator, I learned of many other data sets that I could combine with the current one to form a larger database of visualizations for all relevant information.  

### Appendix 3: Use of Envisioning Cards
In regards to Envisioning Cards, we mainly used the envisioning cards in creating questions to consider in our work.
For example, the **Generational Ripple** helped us to think of the impact our work could have on future generations. It could make police more aware of their actions and potential biases when starting their careers. It could help policymakers understand that there is a necessity to address police violence. The **Direct Stakeholders** and **Indirect Stakeholders**  helped us to identify who is involved in this issue, and who is affected by this topic the most. The **Consider Children** was a fresh reminder of the real-life implications of our actions and how sensitive this data is. If a seven-year-old were interacting with this data, how do we even begin to explain what they are seeing in a way that isn't too traumatizing for them?

### References  
[1] Flowers, A. (2015). *Police Killings.* Retrieved from https://github.com/fivethirtyeight/data/blob/master/police-killings/police_killings.csv  
[2] Edwards, F., Lee, H., & Esposito, M. (2019, August 5). *Risk of being killed by police use of force in the United States by age, race–ethnicity, and sex.* Retrieved from https://www.pnas.org/content/116/34/16793   
[3] Siyangwe, S., (2018).*Mapping Police Violence* Retrieved from https://mappingpoliceviolence.org/
