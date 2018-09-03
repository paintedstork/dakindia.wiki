These visualisations created using eBird data are based on the methods followed in a paper that appeared in Current Science on the digitally accessible knowledge of birds of India.

[Digital Accessible Knowledge of the birds of India: characterizing gaps in time and space by A. Townsend Peterson, R. Suresh Kumar, Manoj V. Nair and Gautam Talukdar](http://www.currentscience.ac.in/Volumes/115/01/0035.pdf)

This paper evaluated Digital Accessible Knowledge on occurrence of Indian bird species. More
than 2 million primary occurrence records from across India were obtained from the Global Biodiversity
Information Facility and eBird. These were processed into maps of inventory completeness
across the country both prior to 1980 and after 2000, in an attempt to develop evaluations of faunal
change resulting from global climate change. They found good coverage of the country by well-inventoried
areas after 2000, but almost no coverage prior to 1980. 

In these scripts, the same logic to used to find well-sampled grids, run with a resolution of 0.5 degree, on the latest eBird data (maps generated with data upto May 2018). Four distinct eras were used to assess the completeness of eBird inventory in space and time. 

# FOUR DISTINCT ERAS
* 1800-1980: Listing of birds nearly unknown. Random observations and collecting specimens being the usual strategy. 
* 1980-2000: A few monitoring programs with focus on listing started, some locally, a couple of them nationally.
* 2000-2010: Knowledge available digitally in different sources, and can potentially be processed to upload into eBird
* 2010-2018 (May): India adopted eBird after 2014.


Disclaimer: The code has not been reviewed by the authors of the article and hence any errors, in understanding or in the scripts, is not surprising and should just be solved. 


# Number of records
### 1800-1980: 
![](https://github.com/paintedstork/dakindia/blob/master/No_Records_1800_1980.png)
### 1980-2000: 
![](https://github.com/paintedstork/dakindia/blob/master/No_Records_1980_2000.png)
### 2000-2010: 
![](https://github.com/paintedstork/dakindia/blob/master/No_Records_2000_2010.png)
### 2010-2018: 
![](https://github.com/paintedstork/dakindia/blob/master/No_Records_2010_2018.png)

# Well-sampled Grids
### 1800-1980: 
![](https://github.com/paintedstork/dakindia/blob/master/Well_Sampled_1800_1980.png)
### 1980-2000: 
![](https://github.com/paintedstork/dakindia/blob/master/Well_Sampled_1980_2000.png)
### 2000-2010: 
![](https://github.com/paintedstork/dakindia/blob/master/Well_Sampled_2000_2010.png)
### 2010-2018: 
![](https://github.com/paintedstork/dakindia/blob/master/Well_Sampled_2010_2018.png)

## Appendix: Methods
* What are well-sampled grids/cells ?
As per Peterson et al. (2018) [See the reference for details of methodology]
Calculate the number of records available (m) for each grid cell, the number of species known (Sobs) from each grid cell (i.e. the set of species for which actual records exist from the grid cell), and the numbers of species known from one (Q1) and two (Q2) daily records (i.e. species that are known from the grid cell from a record on a single day or on exactly two days) from each grid cell. From these quantities, calculate the expected number of species using the following equation
[TBC]

Calculated inventory completeness using the following equation
[TBC]

Well-sampled grids are the ones with
C > 0.9
m > 200
m > 2 * Chao2
