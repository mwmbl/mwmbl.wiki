So much has happened since I originally posted [Mwmbl](https://mwmbl.org) on Hacker News back on 26th December 2021. This is a summary of our major achievements since then. It is also a request for your help to propel Mwmbl to the next level and make it a search engine worth using!

_Disclaimer: the search results are still rubbish! This is mainly because we have a **very** small index (about 120,000 pages). Help us [crawl the web](https://addons.mozilla.org/en-GB/firefox/addon/mwmbl-web-crawler/) to make it better! Once we have a decent number of pages, ranking will become a priority._

## Community

Mwmbl is now a real community:
 - We have 16 members on our [Matrix chat server](https://matrix.to/#/#mwmbl:matrix.org). Although the community is small, it is active, with over 2,000 messages sent since the beginning of the year.
 - Five contributors contributing to over 20 closed pull requests across all our repositories
 - Over 30 issues created

## Achievements

We have built:
 - A beautiful new front end, designed and implemented by [Colin Espinas](https://github.com/orgs/mwmbl/people/ColinEspinas). This is now in its own repo at https://github.com/mwmbl/front-end and hosted on GitHub pages.
 - Our own distributed web crawler, implemented as a [Firefox extension](https://addons.mozilla.org/en-GB/firefox/addon/mwmbl-web-crawler/) and central server. Repos are at https://github.com/mwmbl/crawler-extension and https://github.com/mwmbl/crawler-server.
 - A new search index roughly three times as big as the one released on 26th December last year, but built solely from data crawled using our own crawler.
 - An evaluation framework that evaluates against Bing results as a gold standard at https://github.com/mwmbl/rankeval.

## Financials

 - We are now accepting donations through the [Open Source Collective](https://opencollective.com/mwmbl)
 - Current income from donations is $5 a month
 - Total costs for hosting from 26th December 2021 to date have been £0.52 (I am planning a separate post on how we manage to keep costs so low)
[[/images/financials-feb-2022.png]]

## Learnings

### People care about the idea

The reaction to my post on Hacker News was clear evidence that the idea of a non-profit search engine resonated with many people. And some people care enough about the idea to devote significant amounts of time to helping make it work.

### Common Crawl data is costly to use

We started off using [Common Crawl](https://commoncrawl.org/) data since it was readily available. However there is so much of it, that filtering and preprocessing it for our use case proved to be a significant cost. Because of the way it is implemented, retrieving a specific page from Common Crawl's S3 repository is fairly slow, of a comparable order of time to retrieving the original page itself. This was the motivation to switching to our own crawler.

The Mwmbl crawler leverages our volunteers' spare compute capacity and bandwidth to retrieve and preprocess pages. Because the preprocessing is performed on the volunteer's computer, it saves us considerable computing costs, and also reduces the amount our volunteers upload to our server since they only send an extract from each page.

### Building our crawler on Chrome is going to be difficult

Google have recently changed their policy to require all new extensions in the Chrome store to be using [manifest v3](https://developer.chrome.com/docs/extensions/mv3/intro/). From my current research and experiments so far, it is not possible to have continuously running background tasks in this new framework, without some kind of visual feedback for the user, such as an open tab.

### Our current limiting factor is how much we've crawled, not ranking

We've been mainly focusing on crawling, without paying much attention to ranking, although commenters on our last HN submission rightly pointed out that there was plenty of room for improvement there. To try and quantify this, we built an evaluation framework that compares our results to a "gold standard" extracted from Bing results (at some point we would like to have a community built gold standard).

To get a handle on how much crawling vs ranking was contributing to our performance, we evaluated an "oracle" ranker that knew the correct order for pages in the gold standard, but only returned them if they were in our index. In December 2021, our [NDCG score](https://en.wikipedia.org/wiki/Discounted_cumulative_gain#Normalized_DCG) using the oracle was 0.05; now it is 0.1. This is the upper bound on what we could achieve if we have perfect ranking - a good indication that our focus should probably still be on crawling right now.


## Help needed!

How you can help:
 - [Crawl the web](https://addons.mozilla.org/en-GB/firefox/addon/mwmbl-web-crawler/)
 - [Donate some money](https://opencollective.com/mwmbl) towards
   hosting costs and supporting our volunteers
 - Give feedback/suggestions

Some issues you may be able to contribute to:
 - [Building a bigger evaluation dataset](https://github.com/mwmbl/rankeval/issues/1)
 - [Fix our Opensearch implementation](https://github.com/mwmbl/mwmbl/issues/2)
 - [Automate rebuilding index](https://github.com/mwmbl/mwmbl/issues/43)
 - [Automate building the crawler extension](https://github.com/mwmbl/crawler-extension/issues/5)
 - [Get the crawler working on Chrome](https://github.com/mwmbl/crawler-extension/issues/9)
 - [Design a colour scheme](https://github.com/mwmbl/mwmbl/issues/44)