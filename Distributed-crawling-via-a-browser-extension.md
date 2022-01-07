The idea for a distributed crawler is very simple. It is based on the assumption that the space of pages to crawl is so large, that two crawlers crawling at random are very unlikely to crawl the same page.

Each crawler will crawl independently and maintain its own list of URLs to crawl, extracted from pages it has already crawled. The crawler will be implemented as a browser extension that can be installed by volunteers.

The crawler is also responsible for preprocessing the page data, extracting the useful text from the page and the title. These will be batched up and sent periodically to a central server. The role of the central server is to simply store these batches in S3 for indexing.

Output
------

The batches will contain compressed lists of URLs, titles and extracts.

Design
------

The extension will store intermediate crawl information in the [extension local storage](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/storage/local). We only have get and set operations available. The total amount of space is 5Mb by default, although we can request unlimited storage, we shouldn't need it for now.

We make use of a curated set of domains. Eventually these will be curated by the community. For now, they are those that have a high average score on Hacker News (known as HN top domains).

We will maintain two lists in local storage:
 - A list of URLs to be crawled
 - A list of (URL, title, extract) triples to be sent to the Mwmbl central server

Each time a new page is crawled:
 - The page to be crawled is chosen at random from the list of URLs to crawl
 - The body text is extracted using the [jusText](https://github.com/miso-belica/jusText) algorithm or similar
 - Links are extracted _from the body text only_. This will hopefully increase the quality of extracted links.
 - The (URL, title, extract) triple is appended to the list of triples
 - The newly crawled URL is removed from the list of URLs
 - If the domain of the URL belongs to the curated set of domains, then the newly extracted URLs are appended to the list of URLs to crawl. This means we can crawl domains outside the curated set, but only ones that are linked from a page within the curated set.
 - If the length of the URL list exceeds some limit, then the oldest URLs (at the beginning of the list) are removed to keep it within the limit

When the total number of triples exceeds some limit, they are sent to the Mwmbl server and the list is cleared.

### Possible variations

In addition to storing the URL, title and extract, we can also store the extracted URLs. This will help with implementing a variation of PageRank.

Spam Prevention
---------------

Spam prevention at Mwmbl is critical because without it, bad actors will harm the quality of our results for their own benefit. In order to benefit, they need two things to happen:
 - The page they wish to promote needs to be crawled by one of our distributed crawlers
 - The page needs to rank for the queries they care about

Thus the crawler provides the first line of defence against spam, with the ranking algorithm providing the second. It is likely that we will not be able to remove all spam, so we will rely on our community and mechanisms of trust to quickly identify spam and its sources, limiting exposure to it as much as possible.

### Phase one

In phase one, we will provide simple measures to mitigate spam, but accept that some spam will be crawled. We will rely on post-processing to identify spam that has been crawled, and may even keep the algorithms for detecting spam offline secret to help in the fight against it. The measures we take will be:
 - Limit the number of requests by IP address, storing IP addresses in memory only
 - Require each crawler to provide an ID generated locally by the crawler. We will store a cryptographic hash of this ID along with the batch in long term storage.
 - Verify the format of each batch to ensure it meets our criteria

Since all the data will be publicly available, there is a risk that an attacker may attempt to impersonate a reliable crawler. Storing the hash of the ID makes it harder for an attacker to fake their identity, since they will not know the original ID that generated the hash. This means that we can be reasonably sure that data labelled with the same hash originated from the same crawler. Thus the vast majority of crawl data will not be corrupted by spam.

We can identify reliable actors by analysing data stored against their hash. We can re-retrieve crawled URLs ourselves and do a comparison of the crawled data.

### Phase two

The second phase of spam prevention is done online, which means we can prevent spam being stored in long term storage.

This method is more involved and requires a centralised database. Crawlers are given a "crawler trust score" that depends on how long they have been crawling and how well their crawled data agrees with other trusted crawlers. URLs are assigned to crawlers by the central server. Each URL is assigned to at least two crawlers where at least one has a high trust score. Only data that is agreed between at least two crawlers is saved to long term storage.

