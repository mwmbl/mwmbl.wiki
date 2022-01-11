It is part of our vision that the Mwmbl community will (partially) curate search results. This document sets out one proposal for how this might work.

Voting on results
-----------------

The results page will have up and down arrows similar to Stack Overflow that allow users to vote on the results. We may also want an option to flag results, e.g. for spam, illegal content etc.
 - The semantics of an upvote is "I think this page is relevant to the query and provides good quality content"
 - The semantics of a downvote is "I think this page is irrelevant to the query OR provides bad quality content"

Aggregating votes
-----------------

The hope is that we can distinguish pages that are generally bad quality because they will be downvoted across all queries. "Good" pages are ones that are good for some queries (not necessarily all).

For any given (query, page) pair we will have the following values:
 - Number of times the page has been upvoted and downvoted for the query
 - Number of times the associated domain has been upvoted and downvoted for the query
 - Number of times the page has been upvoted and downvoted in general
 - Number of times the associated domain has been upvoted and downvoted in general

Thus we will have a total of 8 values for each page. These also need to be combined with relevance scores from the retrieval engine. We can probably start off with some heuristics for combining these scores, and use ML at a later point.


