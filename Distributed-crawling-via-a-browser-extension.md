The idea for a distributed crawler is very simple. It is based on the assumption that the space of pages to crawl is so large, that two crawlers crawling at random are very unlikely to crawl the same page.

Each crawler will crawl independently and maintain its own list of URLs to crawl, extracted from pages it has already crawled. The crawler will be implemented as a browser extension that can be installed by volunteers.

The crawler is also responsible for preprocessing the page data, extracting the useful text from the page and the title. These will be batched up and sent periodically to a central server. The role of the central server is to simply store these batches in S3 for indexing.

Output
------

The batches will contain compressed lists of URLs, titles and extracts.

Design
------

The extension will store intermediate crawl information in the [extension local storage](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/storage/local). We only have get and set operations available. The total amount of space is 5Mb by default, although we can request unlimited storage, we shouldn't need it for now.

We will maintain two lists in local storage:
 - A list of URLs to be crawled
 - A list of (URL, title, extract) triples to be sent to the Mwmbl central server

