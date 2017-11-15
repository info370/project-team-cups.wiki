## Decision Context   
### Intro   
Welcome to the Emerald City. With more than 1,100 new residents per week, it’s safe to say that Seattle is experiencing unprecedented growth. A burgeoning tech economy, nearby industrial centers, desirable cultural hubs, and a transit system to link them all together is a captivating draw for many potential newcomers. 

There are several aspects of this growth that are very beneficial for current and future residents; more jobs along the economic spectrum and general investment in neighborhoods have the potential to increase the wellbeing of many Seattleites. However, with this influx comes some deleterious consequences as well - mostly in regards to increases in cost of living. Rental rates have increased by an astounding fifty seven percent over six years. While median household income has only risen by approximately twenty percent over the same period (American Community Survey.) However, a closer look at demographic shifts from 2010 - 2014 produced by Redfin in the following two graphics reveals that this increase is likely connected to the changes in number of households of different earnings.  
![graph](https://github.com/info370/project-team-cups/graph2.jpg)  
![map](https://github.com/info370/project-team-cups/map.jpg)
These increases are largely due to rising demand for housing, driving up property values. The reason for this is simple. With more people coming into the city with well paying jobs, the more property owners can ask of purchasers or renters in both residential and commercial buildings. However, the solutions are not so simple.   

### Historical Precedence
An important aspect of the housing debate revolves around the issue of zoning and land-use laws. These laws essentially regulate the ways in which property owners can ‘use’ their property. A common characteristic that zoning laws regulate is building height. If a city block has a restriction of 45 feet in its zoning code, then it would be illegal for a property owner on that block to construct a building any taller. Other common zoning regulations include parking requirements, lot coverage (how much of the lot can be covered by a building), setbacks (how far the building can be from the street), and even design elements. Within Seattle, two thirds of land is zoned “single family residential” meaning that only single houses can be built on lots of a certain minimum size. This places a huge limit on potential density.
There are few who wouldn’t call what’s happening with housing in Seattle a crisis. However, in taking one step from ascribing the problem to forming a potential solution many factions arise, generally based on political orientation. 
Some say that we need rent control, a set of policies that regulates the price that can be asked of renters based on income and cost of living. Others say that Seattle should relax zoning regulations on land so that demand can be met by constructing enough housing. There are issues presented by both arguments. With rent control, many argue that the issue of demand is not addressed. This perspective holds that developers will not have adequate incentive to build additional housing, however the desire to live in Seattle will still exist due to jobs and such, therefore those who wish to live in the city will instead opt to settle in outlying areas, increasing urban sprawl and traffic. Advocates of huge upzones are opposed because of the issue of displacement and destruction that comes with new development. If developing becomes increasingly profitable there is little stopping firms from purchasing land to develop higher density uses, changing houses to apartments and apartments to midrises. This trend threatens the community neighborhoods like the Central District which contains high concentrations of renters. It was shaped by exclusionary housing policies like redlining and racially restrictive covenants, and in response developed a robust set of assets serving the specific needs of the historically black community such as medical centers, parks, religious centers, and senior living homes. Mass upzoning would be the city’s rubber stamp on displacing communities from the very neighborhoods it forced them into generations ago.  

### Legal Precedence   
Facing this difficult issue, the Murray administration did what it is best known for, locking a bunch of people in a room until they come up with something the Mayor liked. Thus the Housing Affordability and Liveability Agenda (HALA) was born. This agenda is a set of 65 recommendations to the city government aimed at addressing the multifaceted issues contributing to the housing affordability crisis. Ultimately, it aims to facilitate construction of 50,000 new homes, of which 20,000 are affordable, by 2025. The top item on the agenda is Mandatory Housing Affordability (MHA), a policy that promises to bring an approach to housing policy that addresses both equity and growth. MHA has two main mechanisms. First, it induces growth by changing the zoning law in specific areas to allow for higher development capacity. Areas impacted by zoning will increase by at least 10’ of allowed height at a minimum, in certain neighborhoods like the University District, MHA adds over 100’ of allowed height. Second, it requires developers to contribute to affordable housing (hence the ‘A’ for affordability.) This is enacted requiring either a fee per square foot of new development OR setting aside a certain number of rent-restricted units based on the 60% Area Median Income (AMI). The City estimates that MHA will produce approximately 6,000 units of rent-restricted housing over the next 10 years.   

### Current State    
This has been enacted in several neighborhoods already such as the University District, Downtown Seattle, Lower Queen Anne, and the International District. This is expected to be applied to all of the ‘urban villages’ (major neighborhoods identified by the 1995 comprehensive plan) throughout the city, along with other commercial areas. Before much of this occurs, the city will further analyze the impact of the zoning change by completing an Environmental Impact Statement (EIS). This identifies several different options for the city consider when it comes to applying this change. 
The main options are no-action (alternative 1) where the city stops all changes in zoning, an initial MHA zoning increase (alternative 2), an opportunity/displacement based MHA zoning (alternative 3), or a combination of the latter two (preferred alternative).    

To explain the opportunity/displacement further - this essentially identifies with urban villages have high or low opportunity, this would make an area more desirable due to access to transit, amenities, jobs, etc. It also identifies urban villages that have high or low risk of displacement, which would make an area less resilient to increased property values due to the higher proportion of renters. Based on a matrix of high versus low opportunity and displacement risk, a new zoning map takes into account. The following graphics, provided in EIS, shows the estimated 20 year growth scenarios under each alternative in terms of total housing and income restricted housing.    

![graph](https://github.com/info370/project-team-cups/graph1.jpg)  

The ultimate decision makers are the Seattle City Council and the Mayor. There are currently nine members of the City Council, representing seven voting districts as well as two at-large members representing the whole city. Generally, the members of the Council have been favorable of MHA, passing each proposal unanimously - although amendments generally are more contested. Jenny Durkhan, the mayor-elect has also stated her support of MHA and HALA throughout her time in the campaign trail. The same goes for newly elected Theresa Mosqueda in the City Council. It is clear that the general MHA policy will continue to be implemented. The question isn’t whether or not these upzones will be implemented, but rather what form they will take when it reaches the Mayor’s desk.   

### Our Question
Our team has decided to dive deeper into the economic impacts of each alternative. We are especially interested in the relationship between zoning and property value. It’s unclear as of now how these combinations of increased development capacity and affordable housing requirements will impact areas across the city.  

> Our question is: How will each alternative in the EIS impact property values in Seattle’s neighborhoods over the next 5 years?   

We’ll be analyzing data for permits from Department of Construction and Permitting, data for property value from King County Assessor's Office, data for current zoning from office of Planning and Development, data for changes in zoning from City of Seattle HALA committee and office of Planning and Development, and data from Redfin for the median family income in each of the zones.  
## Technical Description   
Our final product will be a Shiny app, with the goal of informing the city council on the impact their decision of upzoning a particular neighborhood in terms of property value. We plan on including either an interactive map of Seattle, allowing the user to click on specific neighborhoods and view information regarding if the area has been upzoned. If the area has not yet been upzoned, we will display information regarding the impacts of each MHA alternative. We will gather this information based on our modeling on neighborhoods that have already been upzoned.   

Currently, we define the impacts of zoning changes as changes in property value, as our decision context scopes the analysis of the impact of each EIS zoning alternative to property value analysis. This data can be found through utilizing the Zillow and Redfin API by comparing neighborhood property values before and after upzoning, then modeling the information we find to be able to generalize to other neighborhoods. We do not seek to make specific recommendations, but seek to provide the decision maker with the necessary depth of information to make an informed decision.
As of now, the GIS and zoning data can be found through the City of Seattle, but our first challenge is extracting the zoning data from the arcGIS map. I anticipate that we will have to use web scraping and data cleaning for this project, and while we have gone over these in class, these are fairly new skills that we will need to solidify throughout our project. We will have to deal with new libraries and becoming acquainted with the capabilities of those libraries for our data wrangling purposes.  

As we plan how conduct our analysis, modeling will be a challenge as well as a new technical skill that we will be improving on. We will model the data based on data of zoning change and the impacts of zoning changes. Modeling the opportunity/displacement matrix could be done through Bayesian modeling.
Some of the major challenges that we anticipate is combining all the data and cleaning it to only have relevant data, as well as clearly drawing the line between each milestones. In our project plan, we anticipated in dividing the project into four checkpoints and logistically figuring out if we accomplished our goals for each section might be a difficult call. In addition, with our limited knowledge with data wrangling and data modeling, another challenge might be finding the right data modeling to represent our data.  

## Project Plan:  
Check-ins : Fridays 12PM  

### Week 7 Midpoint Check (11/17) - Research & Data Wrangling  
Nathan:  
* continue doing research on housing regulations and history  
* find more data sources with up to date data on Seattle housing  

Zhanna:  
* Find and wrangle more data sources with up to date data on Seattle housing  
* Design final artifact  

Joycie:  
* Create more concrete tasks for project plan  
* Brainstorm design for final artifact  

Jenny:  
* Brainstorm design for final artifact  
* Define what parameters we should include in the analysis and work with team to integrate them into the design  

### Week 8.5 Evaluation (11/24) Initial Development   
Nathan:  
* Create descriptions for each of the neighborhood pages  
* Reach out to policy makers  
* Build visual for a parameter for each neighborhood     

Zhanna:  
* Find and wrangle more data sources with up to date data on Seattle housing  
* Build main page of artifact  
* Build visual for a parameter for each neighborhood  

Joycie:  
* Find and wrangle more data sources with up to date data on Seattle housing  
* Build functional drop down that links to each neighborhood  
* Build visual for a parameter for each neighborhood  

Jenny:   
* Find and wrangle more data sources with up to date data on Seattle housing  
* Build visual for a parameter for each neighborhood   

### Final deliverable Check (12/1) Final Development + Presentation Prep
Nathan: 
* Reach out to policy makers    
* QA Testing   
* Build and find resources for “Click for more” function  
 
Zhanna:
* Integrate map into main page   
* Complete and connect visuals to respective neighborhoods   
* QA Testing   

Joycie:
* Integrate map into main page   
* Complete and connect visuals to respective neighborhoods  
* QA Testing   

Jenny:   
* Create project pitch and presentation   
* QA Testing   

### Final Presentation (12/4 & 12/6)  

## Future Plans:   
With the limited time that we have for this project, we plan on using the Shiny app in developing our most viable product (MVP) with a dropdown list of the different zones in the City of Seattle, then making it more interactive and visually appealing with more time. In our MVP, the page will initially be a dropdown list of the different zones/neighborhoods in Seattle. By clicking on one of the options, the user will be able to see a detailed breakdown of the specific neighborhood - showing impacts of each alternative as well as relevant current characteristics from census data. With more time to develop, we plan on creating an interactive map of the City of Seattle, where hovering over a particular zone in the map will open a hover text box to indicate how much that area has up-zoned by (if any). By clicking on that area, or clicking “click for more information” in the text box, it will open a new page that would include more detailed information regarding the zone and the four alternative decision options and how each would affect that particular area.   

Our goal with this project is to inform policy makers, residents and other stakeholders on how each of the different alternatives in the EIS decision would affect that particular zone - focusing on the next 5 years. By contacting our local policy makers and showing them this data, we hope to impact their decision in making the right choice between the four alternatives of (1) no-action, (2) initial MHA zoning increase (3) opportunity/displacement based MHA zoning, or (4) combination of the latter two.   

## Potential Risks:
**Not enough data to fully conduct our research**   

**Mitigation:** If we don’t have enough data related to our research question, we could change our research question slightly to gear it towards a different decision maker. i.e. if our decision makers are the home buyers and we can’t find the data for average mortgage payment, then we could change our direction towards trying to find data for small business owners and how much rent they pay on average in Seattle and how that compares to the raises in minimum house price  

**Data sources we found are too broad**  

**Mitigation:** Scope our research question down to be more specific and find more data sources to support the redefined research question  

## Revision Process: 
After reviewing feedback from both our peers and our instructors, we defined 5 high level points that accurately summarized the feedback we received. We also added descriptions and details on each of these high level points. After this, we brainstormed and documented how we would implement each of the points. We decided to incorporate all of the feedback we received because we felt that they were all valid points that would make our project better. 
