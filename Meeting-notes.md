# 14-09-2026

## Progress This Week

- Prompt Engineering
- Manual runs: 20 restaurants. overall results (3 tries, 2 models)
  - correct: ~0.7%
  - suboptimal: ~0.08%
  - incorrect: ~0.22
  - overall, claude did better at finding correct results while copilot has more incorrect results and no suboptimal
- Considering TDD instead of trial and error? but it costs
  - `promptfoo` and `deepeval`

## Blockers & Challenges

- 

## Questions for Supervisor

1. Writing from research project, how much to re-use?
2. My goal is to hand-in pre-christmas, is that doable

## Next Steps & Action Items

- Try to see if we can get menu information in structured JSON from the menu links we have now
- Dishes or ingredient level?
- LLM Gateway: run it for 400 restaurants -- 3 models

---

*Notes from meeting:*

---


# 09-09-2026

## Progress This Week

- Worked on a bit of prompt engineering + reading up on the topic
- Collected data using my prompt, and using the mini-box
- Used [AI Models Directory](https://llmgateway.io/models?view=table&filters=1&webSearch=true&vision=true&sortField=provider&sortDir=asc&category=reasoning) to figure out what LLMs to choose
- Read article about flavour networks
- [What's on the menu? project](https://clickhouse.com/docs/get-started/sample-datasets/menus)

## Blockers & Challenges

- I really need a plan with some deadlines
- Since menu data is so unavailable, thinking about just building a platform where we can systematically collect it
  - Have restaurants upload images of their current menu
- How to evaluate LLMs response? When do I know that a menu is correct or not?
- Already hit API usage limit. Managed to get from 5 models, wanted 7

## Questions for Supervisor

1. How can I know how "well" LLM's respond?
2. "Inter-annotator agreement" such as Krippendorff’s Alpha ?
3. why is prompt repeated N times? is it to see if responses are the same or to check for hallucination or what?
4. Maybe it would be better to just ask for getting the data in the same structured format? Because right now I just get a link to a possible menu, which can be HTML PDF JPG etc., and getting it from there to structured is a complicated process
5. 

## Next Steps & Action Items

- Pick one model and use it, or two
- next week: settle on prompt
- try for all of CPH
- C40s: https://www.c40.org/ 
- data ready in 1 month!

1. Extract the menu and save it
2. Extract ingredients from the menus
3. Use two models, have them do the same work, see if they agree

- Avoid japanese, chinese and arabic restaurants. Focus on european / USA

---

*Notes from meeting:*

---

# 12-08-2026

> Meeting discussing changing topic for the thesis to digitalization of archive data set from the National Museum of the Faroe Islands.

> Wolt has a `getMenu` API

---

## The problem

- The National Museum of the Faroe Islands (Tjóðsavnið) had a large bird count across the whole country in 1981. 
- Most of the content has been scanned and is available in digital form, but not *everything*.
  - The counts are
- Not *everything* is digitalized but they claim that it is easy to scan the final documents
  - Probably possible to work around without all the data ?
- Making the data easily accessible to humans would be a good outcome.
- Storing them in a digital system/program with lookups + visualization of the points

## The uncertainty

- Is it "computer sciency" enough? Myself I believe it is interesting and would give value to the National Museum, but I'm uncertain that it would "demonstrate my skills" well enough
- Kaggle


- Comparing OCR models across the data
- Visual models vs. OCR


- LLM Gateway: aggregator, use one api and then each of them calls different 
- https://www.nature.com/articles/srep00196


# 06-05-2026

## Progress This Week

- report report report

## Blockers & Challenges

- 

## Questions for Supervisor

1. seems weird w/o conclusion, but is this okay? heh
2. methods & material / data
  
From Google's Terms of Service

> 3.2.3 Restrictions Against Misusing the Services.

> (a) No Scraping. Customer will not export, extract, or otherwise scrape Google Maps Content for use outside the Services. For example, Customer will not: (i) pre-fetch, index, store, reshare, or rehost Google Maps Content outside the services; (ii) bulk download Google Maps tiles, Street View images, geocodes, directions, distance matrix results, roads information, places information, elevation values, and time zone details; (iii) copy and save business names, addresses, or user reviews; or (iv) use Google Maps Content with text-to-speech services.

## Next Steps & Action Items

- query: includedTypes = restaurants
- example of a restaurant: 
- more meat on the discussion part, ask critical questions. maybe bing?
- breakpoints at the moment, needs to be more like "one single story"
  
## Exam

- Oral exam, Michele
- 40 mins from enter until done
- Prepare a presentation with slides, 10-12 minutes is a good point, above 15 will be cut off
- We'll have a discussion

---

*Notes from meeting:*

---

# 30-04-2026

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

# XX-09-2026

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
