# Questions
1. [I'd like to contribute, where do I begin?](#id-like-to-contribute-where-do-i-begin)
1. [How do I get an instance of the mwmbl server running via Docker?](#how-do-i-get-an-instance-of-the-mwmbl-server-running-via-docker)

# Answers

### I'd like to contribute, where do I begin?
There are many ways to contribute and we appreciate any contribution no matter how small.

TODO



### How do I get an instance of the mwmbl server running via Docker?
1. Create a new folder called data in the root of the repository.
1. Download the [index file](https://storage.googleapis.com/mwmbl/index.tinysearch) and place it the new data folder
1. `Run $ docker build . -t mwmbl`
1. `Run $ docker run -p 8080:8080 mwmbl`
