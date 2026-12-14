# Information Retrieval Course (Fall 2025)

## [Assignment 1 — Smithsonian Snapshots](Assignment1.ipynb)

### Task

Download and save files from the Smithsonian website. Extract text, links, and image addresses from Snapshot pages, analyze the text, and follow links to other Snapshot pages.

### How my solution works

I use each file’s web address to create a local filename so the file can be loaded again later. Beautiful Soup extracts links, image addresses, and readable text. I split the text into sentences and count how often each word appears. The crawler keeps track of visited pages and returns each page’s results as it goes.

## [Assignment 2 — Wikipedia Diversity Agent](Assignment2.ipynb)

### Task

Collect 5,000 Wikipedia articles using at most 6,500 requests. The goal is to find important articles that cover a wide range of topics.

### How my solution works

I search Wikipedia across many subjects and shuffle the results so pages from the same search are spread out. I follow some links from each saved article to discover more pages, checking the final page after redirects and skipping duplicates. Once the collection is ready, the notebook uses WikiRank to measure article importance and compares words, meanings, and categories to measure variety.
