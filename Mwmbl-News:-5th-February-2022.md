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

## Help needed!

How you can help:
 - [Crawl the web](https://addons.mozilla.org/en-GB/firefox/addon/mwmbl-web-crawler/)
 - [Donate some money](https://opencollective.com/mwmbl) towards
   hosting costs and supporting our volunteers
 - Give feedback/suggestions
 - Help out with development of the engine itself