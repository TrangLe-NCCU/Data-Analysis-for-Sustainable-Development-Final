# Traveling Towards Sustainability: Can Tourism Growth Redistribute Income among Residents in Vietnam?

## Project Description
<p align="justify">
This project looks into the implication of inequality reduction of tourism activities in Vietnam, a developing nation that is dependent on service sector and tourism. Public data from National Statistics Office of Vietnam were analyzed using fixed-effects with four (4) main models, as a result, the analysis revealed that tourism revenue, especially domestic tourism, had significant potential in decrease income inequality.
</p>

## Getting Started

<p align="justify">
This project includes:<em> (1) Readme file containing the analysis (.md), (2) Research paper with graphs and regression tables (.pdf), (3) Data file in Excel and STATA format (.xlsx, .dta), (4) STATA script file (.do).</em>
</p>

## File Structure

<p align="justify">
The Readme file is a briefing of the project, divided into two main part: Analysis and Results. For the full analysis together with regression results, it can be referred to in the (2) Research paper.
</p>

## Analysis

### 1. Introduction

<p align="justify">
Tourism is a complex industry that connect various different industries and sectors in the economy together in their supply chain, such as accommodation, food-and-beverage, transportation, agriculture, and more. Due to this interconnectedness, tourism contribute in generating employment for the economy, as well as distributing new opportunities among individuals, regions, and even nationals. However, whether tourism activities could equally distribute its revenue and positive outcomes among the society, or inversely worsen the inequality gap, is still up to academic debate. A number of tourists destinations, such as the Maldives or Bali, Indonesia, were advertised to foreign visitors with beautiful nature resources and luxurious resorts; but these ideal “escapism” were mostly and brutally built on the cheap exploitation of the local residents and communities while upper-level stakeholders or non-native conglomerates continuously expand their wealth. Therefore, the consensus on the possibility of “Pro-poor Tourism” concept have not been reached yet, as due to the complexity of the industry. With that being said, the interpretation of tourism impacts could be highly volatile depending on the context and the utilized measurements.

<p align="justify">
The Socialist Republic of Vietnam represents an interesting case study to explore the socio-economic impacts of tourism. Aforementioned, Vietnam has undergone rapid commercial transformation, and during then that tourism had emerged as a pillar of the national economy. As documented in the annual report from the National Statistics Office of Vietnam (NSO) (2026), the service sector, including TH industry, have contributed nearly 30% of Vietnam's national GDP in 2025. Simultaneously, Vietnamese government is actively promoting innovative and novel tourism initiatives to foster sustainability and rural development, including community-based ecotourism, agricultural tourism, and local food/gastronomy tourism. Despite this, concerns regarding the distribution of tourism-generated wealth across Vietnam's regions remained relevant, yet underexplored empirically. Specifically, whether the rapid expansion of tourism services actually minimize the income gaps for the general population, or instead only deplete the lower-income strata to enrich large corporate developers and urban commercial elites. Furthermore, in the case that tourism increased inequal wealth distribution, then could the encouragement of microbusiness participation in the tourism activities create a reverse effect. Guided by these concerns, this project asked the questions of whether provinces with more prominent tourism activities would have lower inequality measurement, as well as if provinces with higher tourism growth and more microbusinesses would result in lower inequality.

### 2. Literature Review and Hypotheses

#### A. Tourism and Poverty Alleviation Effect

<p align="justify">
The United Nations (UN) had already acknowledged the connection between tourism activity and poverty alleviation in the 7th session of Commission on Sustainable Development in 1999, this was further reinforced by the associated World Tourism Organization (UNWTO). The UNWTO had released two major books in regards of this topic, providing the instructions and suggested frameworks for nations to promote poverty eradication as one of the major objectives for sustainable tourism development (UNWTO, 2010). Nevertheless, the equalizing effect of tourism on socio-economic issues is still an ongoing debate among economics and tourism researchers (Zhang, 2021). If only looking at the values increase in GDP growth or job generation, one might assume that tourism and its derivatives were beneficial. However, poverty and other socio-economic phenomena are multidimensional, therefore, TH is not a one-size-fit-all solution; more importantly, it might even worsen the issues caused by wealth concentration, class inequality, or environmental degradation (Scheyvens & Hughes, 2019). Even though there has been a number of empirical evidence of successful cases of pro-poor tourism in some regions of Africa, Southeast Asia, or Latin America (UNWTO, 2002), its scalability and sustainability might be restricted due to the embedded structural barriers such as market accessibility (e.g. high entry barrier, credit accessibility, oligopolies), weak institutional design (Harrison, 2008; Nguyen et al., 2024, as cited in Shah, 2026), as well as unequal capacity between destinations and stakeholders (Nguyen & Funck, 2019; Truong, 2018).

<p align="justify">
Even so, many researchers still maintain positive views and expectations for tourism in mitigating poverty. Shah (2026), in their review of the tourism-poverty dyad in literature, concluded that with suitable public strategy, proper model adaptation and interventions that tourism activities could amplify its equalizing effects. With similar expectations, Llorca-Rodriguez and colleagues (2020) examined the roles of domestic and international tourism activities towards poverty reduction in 60 nations, and found that both types decreased absolute poverty; especially, domestic tourism had had a stronger pro-poor effect compared to the inbound tourism. Similar conclusion was also reached in Paramati and Nguyen (2024), where both indicators of incoming and domestic tourism reduced income inequality in Asia-Pacific economies. Nevertheless, as far as the author’s own knowledge, the measurement of tourists income power over local residents has not yet been explored as an indicator for estimating the tourism-inequality relationship. Therefore, to further test the conclusion of previous studies on the differences between inbound and domestic tourism activities, foreign and local tourist spending power were utilized. The hypotheses H1 and H2 aim to verified whether the stronger spending power of tourism would return a lower Gini coefficient values, align with the findings of Llorca-Rodriguez and colleagues (2020). In addition to that, the equalizing strength between the two forms of tourism was also tested to verified if domestic tourist spending would provide better economic support for the local community, in accordance with the conclusion of Winters and colleagues (2013, as cited in Llorca-Rodriguez et al., 2020).

<strong>H1: Higher tourist spending power is associated with a lower provincial Gini coefficient.</strong>

<strong>H2: Provinces with higher domestic tourist spending have a lower Gini than provinces with higher foreign tourist spending.</strong>

<strong>H3: Higher tourism income per capita is associated with a lower Gini.</strong>
</p>

#### B. Engaging the Local Microbusiness and Informal Business in Tourism

<p align="justify">
The OECD (2005, as cited in Gherhes et al., 2016) defined microbusiness as having zero to nine employees, thus highlighting the owner-manager centric characteristic of these entrepreneurship, that is, the business depends entirely on the owner’s capital, ambition, and efforts. With limited human resources, the smaller-scale enterprises might face limitations in marketing, networking, and business planning, therefore restrain business growth (Gherhes et al., 2016).
<p align="justify">
In previous study on the impacts of tourism on the developing nations, it was implied that with the appropriate institutional policy and support that these activities could greatly improve the income inequality gap and thus promote the sustainable growth of nation, especially when integrating more SMEs and local business to compete with international conglomerates (Alam & Paramati, 2016). In addition to that, the consumption of local food within the travel experience greatly contribute to the destination economy, alongside with generating supplementary values such as cultural identity, promotion, social links and more, to promote the sustainable growth within the community (Apak & Gürbüz, 2023; Balderas-Cejudo et al., 2025; Sims, 2009). However, under the traditional model of tourism that was often capital-based, entrepreneurs and destinations with limited resources were often overshadowed by larger established company, thus in contrast amplified the social inequality if without proper interventions (Nguyen & Funck, 2019). Regardless, study on the tourism poverty alleviation policy and initiatives often mentioned the significant effect of including the local smaller-scale business in the community. Liang and Bao (2018) study on the China’s Targeted Poverty Alleviation by Tourism Development policy recommended that government should encourage broader inclusion of local business into tourism, especially in providing more learning opportunity and improve technology so as to make the policy more effective. Within the same logic, Truong and colleagues (2014) research on the perspective of poor people in Sapa, Vietnam regarding the poverty alleviation effect of tourism also highlighted the necessity in encouraging local entrepreneurs in participating in tourism activities.

<strong>H4: Higher tourism income with microbusiness is associated with a lower Gini.</strong>
</p>

### 3. Methodology

#### A. Data Collection and Key Variables

<p align="justify">
All data for this study were collected from the National Statistics Office of Vietnam (NSO) website, together with the national annual reports. The period of the data ranged from 2018 to 2025, this short period of study time was due to the limited availability of the main dependent variables, which is the provincial GINI coefficient. In addition to that, the data of year 2025 were largely unavailable, which might be due to delay in website update.
<p align="justify">
In order to study the poverty alleviation effect of tourism, this study utilize the GINI coefficient as the dependent variable to operationalize the concept of income inequality and poverty in the social context of each province. The independent variables were operationalized tourism activities of each province via the indicators of tourism revenues. The first indicator represented the power of tourism spending over local resident, calculated by the divider of average daily tourist spending over the average daily spending of provincial residents, furthermore, due to the immense gap between domestic and foreign tourists, this indicator was separated into (1) Domestic Tourist Spending Power, and (2) Foreign Tourist Spending Power. Another indicators was the Annual Revenue from TH by Province, by Provincial Capita, as well as the Active Microbusiness by Province. Due to the significant disparity between the scale of Gini coefficient and the listed measurements, they were transformed and normalized by taking their natural logarithm values 
</p>

#### B. Method Description

<p align="justify">
In order to explore the answer, this project utilized the quantitative model of fixed-effects regression to study if there exist across all 63 provinces of the nation the linear correlations between provincial GINI coefficient and two indicators of tourism activities: (1) Average Tourism Spending, and (2) Average Annual Revenue from TH. In addition to that, the GINI coefficient’s interaction with tourism revenue and local microbusiness was also examined to identify potential equalizing effects from encouraging micro-scale business participation in the industry. From these inquiries, this paper aims to verify the tourism-inequality conflict under the context of Vietnam’s economy, where tourism is often regarded as the fastest exit out of poverty.
</p>

## Results

<p><em>(The full result can be referred to in the (2) Research Paper)</em></p>

<p align="justify">
The results only partially support the first hypothesis that regions with higher tourist spending power would have lower Gini coefficient, due to the model of foreign tourist spending returned volatile results of insignificant strength. Nevertheless, the returned values of domestic tourist spending power provided moderately strong evidence that their spending could contribute to the decrease of income inequality in the province. Furthermore, the Kuznets curve hypothesis was also established with strong evidence that with strong enough spending power, the income inequality would decrease as the spending became increased. This thus simultaneously supported the second hypothesis that higher domestic tourist spending would associate with lower Gini coefficient values than foreign tourist spending. 
<p align="justify">
Total TH income and TH income per capita did not provide significant support for the negative correlation with Gini coefficient in the linear model as expected in the third hypothesis. However, they shown strong evidence in the full quadratic model that, under a certain threshold, the higher revenue from tourism by provinces would be associated with lower Gini coefficient. Even so, continuous growth after the equilibrium point of tourism revenue could potentially reverse it equalizing effect into deepening the income gap.
<p align="justify">
Lastly, the inclusion of microbusiness illustrated its relatively significant negative correlation with the Gini coefficient. This results, however, failed to support the fourth and last hypothesis, that the interaction terms would be associated with lower income inequality. Nonetheless, the findings did confirmed that the inclusion and development of microbusiness in the TH industry have potential to mitigate the income gaps in provincial socio-economic situation
</p>

## References

Alam, Md. S., & Paramati, S. R. (2016). The impact of tourism on income inequality in developing economies: Does Kuznets curve hypothesis exist?.<i> Annals of Tourism Research, 61,</i> 111–126. https://doi.org/10.1016/j.annals.2016.09.008

Apak, Ö. C., & Gürbüz, A. (2023). The Effect Of Local Food Consumption Of Domestic Tourists On Sustainable Tourism.<i> Journal Of Retailing And Consumer Services, 71,</i> 103192. https://doi.org/10.1016/j.jretconser.2022.103192

Brozović, D., D' Auria, A., Tregua, M. & Camilleri, M.A. (2024). <i>The sustainability of food tourism for small enterprises: Conditions, challenges and opportunities</i>. In Camilleri, M. A. (Eds), Tourism Planning and Destination Marketing, Second Edition. 95-116. Emerald Publishing Limited. Leeds, United Kingdom. https://doi.org/10.1108/978-1-80455-888-120241005

Gherhes, C., Williams, N., Vorley, T., & Vasconcelos, A. C. (2016). Distinguishing micro-businesses from SMEs: A systematic review of growth constraints.<i> Journal of Small Business and Enterprise Development, 23</i>(4), 939–963. https://doi.org/10.1108/JSBED-05-2016-0075

Harrison, D. (2008). Pro-poor tourism: A critique. <i>Third World Quarterly, 29</i>(5), 851–868. https://doi. org/10.1080/01436590802105983

Liang, Z., & Bao, J. (2018). Targeted poverty alleviation in China: Segmenting small tourism entrepreneurs and effectively supporting them. <i>Journal of Sustainable Tourism, 26</i>(11), 1984–2001. https://doi.org/10.1080/09669582.2018.1526296

Llorca-Rodríguez, C. M., García-Fernández, R. M., & Casas-Jurado, A. C. (2020). Domestic versus inbound tourism in poverty reduction: Evidence from panel data.<i> Current Issues in Tourism, 23</i>(2), 197–216. https://doi.org/10.1080/13683500.2018.1494701

National Statistics Office of Vietnam (NSO) (2026).<i> Statistical Yearbook of Viet Nam 2025</i>. National Statistics Office of Vietnam (Eds). Economics - Finance Publishing House. Vietnam.

Nguyen, V. H., & Funck, C. (2019). Tourism’s Contribution to an Equal Income Distribution: Perspectives from Local Enterprises. <i>Tourism Planning & Development, 16</i>(6), 637–656. https://doi.org/10.1080/21568316.2018.1563564

Paramati, S. R., & Nguyen, T. P. T. (2024). The effects of national and international tourism on income inequality: Evidence from Asia-Pacific economies. <i>Equality, Diversity and Inclusion: An International Journal, 43</i>(1), 1–22. https://doi.org/10.1108/EDI-09-2022-0259

Scheyvens, R., & Hughes, E. (2019). Can tourism help to “end poverty in all its forms everywhere”? The challenge of tourism addressing SDG1. <i>Journal of Sustainable Tourism, 27</i>(7), 1–19. https:// doi.org/10.1080/09669582.2018.1551404

Sims, R. (2009). Food, Place And Authenticity: Local Food And The Sustainable Tourism Experience.<i> Journal Of Sustainable Tourism, 17</i>(3), 321–336. https://doi.org/10.1080/09669580802359293

Shah, I. A. (2026). Tourism and Poverty Alleviation: A Critical Review of Models, Multidimensional Impacts, and Inclusive Development Pathways. <i>Tourism Planning & Development, 23</i>(6), 1120–1140. https://doi.org/10.1080/21568316.2025.2573068

Truong, V. D. (2018). Tourism, poverty alleviation, and the informal economy: The street vendors of Hanoi, Vietnam. <i>Tourism Recreation Research, 43</i>(1), 52–67. https://doi.org/10.1080/02508281.2017.1370568

Truong, V. D., Hall, C. M., & Garry, T. (2014). Tourism and poverty alleviation: Perceptions and experiences of poor people in Sapa, Vietnam. <i>Journal of Sustainable Tourism, 22</i>(7), 1071–1089. https://doi.org/10.1080/09669582.2013.871019

World Tourism Organization (UNWTO) (Ed.). (2010). <i>Manual on Tourism and Poverty Alleviation – Practical Steps for Destinations</i>. World Tourism Organization (UNWTO). https://doi.org/10.18111/9789284413430

World Tourism Organization (UNWTO) (Ed.). (2002). <i>Tourism and Poverty Alleviation</i>. World Tourism Organization (UNWTO). https://doi.org/10.18111/9789284405497

Zhang, J. (2021). The effects of tourism on income inequality: A meta-analysis of econometrics studies.<i> Journal of Hospitality and Tourism Management, 48,</i> 312–321. https://doi.org/10.1016/j.jhtm.2021.07.009
