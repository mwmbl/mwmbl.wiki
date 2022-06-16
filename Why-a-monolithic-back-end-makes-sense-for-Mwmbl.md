One of the main advantages of implementing a service using microservices is that you can easily scale up and down the compute and storage capacities for each service as necessary. This can lead to more efficient use of resources. The downside is that there is additional overhead in communication between the services.

In the case of Mwmbl, we plan to process _a lot_ of data. Our medium term goal is to crawl and index 1 billion pages. We currently have the following components:
 - Distributed crawler clients (Firefox extension)
 - Crawler API to control crawling and collect data for indexing (FastAPI and Postgresql on a Hetzner cloud server). This stores the batches of crawled pages in Backblaze (similar to S3).
 - Indexer (currently run manually on a local machine)
 - Search back-end (FastAPI on Google Cloud Run)
 - Search front-end (static vanilla JS web site on GitHub pages)

Our current goal is to be able to get a page that has been crawled by one of our volunteer's Firefox extension available in search, ideally fairly quickly. We need to automate the manual indexing step.

The obvious solution is just to automate the indexing step on a new server.
