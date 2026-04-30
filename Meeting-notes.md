# 23-04-2026

## Progress This Week

- writing and plotting

## Blockers & Challenges

-

## Questions for Supervisor

1. how to refer to code, sometimes I do in-line snippets, sometimes nothing. i guess codebase is also part of hand-in? should I link to the files directly via github link?
2. boxplot: median vs. mean, what's the dif?


## Next Steps & Action Items

-  how to write an [abstract](https://www.nature.com/documents/nature-summary-paragraph.pdf)
-  binplot: 600 + col for the last entries instead of excluding

---

*Notes from meeting:*

- 
---

# 23-04-2026

## Progress This Week

- 2D histogram done
- + interactive heatmap 
- menu / no menu work, requires selenium setup
  - all entries have `googleMapsUri`
  - selenium checks if the menu field is there

## Blockers & Challenges

- menu / no menu work, requires selenium setup
  - all entries have `googleMapsUri`
  - selenium checks if the menu field is there
- timebox: 2 hours to see if it is feasible, otherwise future work

## Questions for Supervisor

1. report length? 
   1. no official requirements due to diverse projects
   2. 10 - 15 - 20 pages

## Next Steps & Action Items

1. kepler.gl: easy to use and makes nice
2. response from request: if the response contains the menu-link, we can use it. otherwise wait for future work
---

*Notes from meeting:*

- https://byudvikling.kk.dk/klima/klimaplan possible to use for introduction / background

---

# 15-04-2026

## Progress This Week

- Removed `TEMPORARILY_CLOSED` restaurants from the DF in order to not plot them
- Plotted the restaurants using plotly express
- Streamlit

## Blockers & Challenges

- 

## Questions for Supervisor

1. 

## Next Steps & Action Items

---

*Notes from meeting:*

- step 1: understand the shape of data
  - plot probability / count / frac (40%) on y-axis
    - x-axis
    - main type top 20
    - price range + sum
    - menu / no menu
    - pdf / images / html / ?
  - plot correlation between has_menu (y-axis) and other features
    - price label
    - average rating
  - visit each link and see what's there
    - how many even have the field
    - how many pdfs
    - htmls
- depending on what the menu data looks like we'll attack it differently
  - html: BS
  - pdf / image: LLM's
- draft of the report ready in 2 weeks
  - will take ~2 days to read it
  - i need time to implement the things
- change the scatterplot to 2D histogram 

---

# 18-03-2026

## Progress This Week

- Ran the script with `CPH_BOUNDS` and stored a stats report, in total it took 15m 37s for main thread
  - limit = 10
  - limit = 20
  - diff = 28 restaurants
- Trying to understand the data. 65 columns, figured out their relevance (low - medium - high)
- Report

## Blockers & Challenges

- 

## Questions for Supervisor

1. My idea: the final project is the collection of CPH data + data sheet, published on Kaggle (similar to DITW)
2. Claude Code
   1. less knowledge about your code
   2. might get worse at reading and writing code
   3. follow itu genAI guidelines
3. copilot.itu.dk

## Other

1. Research Assistant?
   1. depend what you want to do
   2. seems you have mental resilient
   3. phd is alot of breaking
   4. find a great supervisor that can teach you and nice to you on a personal level
   5. closed calls: project is defined
   6. open calls: define your own phd project
      1. itu 3 and dasya 10
2. 

## Next Steps & Action Items

- plot lat/lon of the data points, and some information
  - main type
  - price range
  - closed/operational

---

*Notes from meeting:*

- before moving on, plot lat/lon of the data points, and some information
  - main type
  - price range
  - closed/operational
- what about menu link, some restaurants might not have it
- step 1: following the URI and opening menus/seeing them
- step 2: analyzing those menus might be the tough part
  - maybe figure out, how many images, how many pdfs, how many websites etc.

---

# 11-03-2026

## Progress This Week

- `maxResultCount`: Specifies the maximum number of place results to return. Must be between 1 and 20 (default) inclusive.
- maybe in combination with [Places Aggregated](https://developers.google.com/maps/documentation/places-aggregate)?
  - returns 2648 entries when searching for restaurants in copenhagen
- quick search on https://datacvr.virk.dk/ shows that there are 4.235 restaurants that are registered in CPH (1668 companies + 2567 p-enheder, which fx. can be a sub-company (cofoco chain -> cofoco restaurants))
- created a `quadtree` data structure file which i have tested on a mini area of vesterbro
  - it successfully fetches 31 restaurants in that area and the aggrergated API does the same
  - implementation builds a quadtree and iteratively searches further down that tree until the response from the api call is < 20

## Blockers & Challenges

- API key is not valid
  - got new API key, works
- can only fetch 20 places at a time $2648 / 20 = 133$ calls

### Solutions

- probably need to use a KD tree / quad tree ? 

## Questions for Supervisor


## Next Steps & Action Items

- scale up to CPH and see how it performs

---

*Notes from meeting:*

- i'm doing good, on the right path and self-driven so all is good
- people complaining about no menu avail

---

# 04-03-2026

## Progress This Week

- Initial setup for Google Maps API
- More research / existing work

## Blockers & Challenges

- 

## Questions for Supervisor

1. Do you have a preferred report structure? I found [this template](https://github.itu.dk/bapl/itu_thesis_template) + Sune Lehman's guide. But I was thinking about trying our typst
   1. use whatever you prefer
2. Usage of AI / LLM
   1. disclose what you used AI for
   2. be careful for litterature review!

## Next Steps & Action Items

- maybe open street maps ?
- LAST resort: have to do selenium

---

*Notes from meeting:*

- how expensive is it to make the calls
  - the first 5000 calls are free so no worries
- make calls for EVERYTHING it's fine, we'll clean data later
- % reviews + opening hours


---


# 27-02-2026

## Progress This Week

- Preliminary Project Statement
- Gantt diagram

## Blockers & Challenges

- 


## Questions for Supervisor

1. Scope of the project: My preliminary project
 statement feels more like research project + master thesis. What's the scope? Is it too big?
  - Scope for this project is to understand if this is even feasible. Is it even possible or what? Look at doing it for a tiny part of CPH and try to link it to a Co2 consumption production data, for example of Vesterbro and then that is it.
  - Understanding what the menus that are out there look like. Some might be PDFs, some might be scrapeable, some restaurants don't even have menu links on their API
  - can open up many topics
2. Project is very hands-on, difficult to understand the academia/"research" aspect of it.
  - Academia aspect: IPCC, past reports say that there is big potential in changing consumption patterns. One way is to shift our behaviour from consuming meat to consuming more veggies. This can (easily) be studied from shopping behaviour, but it's unclear to understand what people go and eat when they eat out. Also getting access to restaurants servings is difficult. Leveraging this data can give us an idea of what is out there f.x. analyze vegetarian area in rich / poor areas etc. 
3. Litterature review / existing research: [PRISMA Reporting Guidelines](https://www.prisma-statement.org/)
  - No need to do this; can do it. The goal of the research project is to give more time for master thesis. You can use it for anything, litterature review, smaller scale project, no "one best" research project.

### Other takes

1. Restaurant project: there isn't really anything very similar to this out there, and that is also a good gap to fill. this can be documented
2. climate change production patterns in different countries, poor / rich etc. hans't seen anything. fx. personal carbon footprint inequality, [aticle here](https://www.nature.com/articles/s41558-024-02130-y)

> max burger has one of them and we can compare our estimate to their estimate, or look at discussion 

> flavour network based on recipes, also a way of doing it by looking into that. [article here](https://www.nature.com/articles/srep00196.pdf)

## Next Steps & Action Items

- get familiar with domain, fx. look into [IPCC](https://www.ipcc.ch/) 
- get familiar with API
- setup initial report structure


---

*Notes from meeting:*

---

# XX-04-2026

## Progress This Week

- 

## Blockers & Challenges

- 

## Questions for Supervisor

1. 

## Next Steps & Action Items

---

*Notes from meeting:*

---
