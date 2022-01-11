It is part of our vision that the Mwmbl community will (partially) curate search results. This document sets out one proposal for how this might work.

Voting on results
-----------------

The results page will have up and down arrows similar to Stack Overflow that allow users to vote on the results. We may also want an option to flag results, e.g. for spam, illegal content etc.
 - The semantics of an upvote is "I think this page is relevant to the query and provides good quality content"
 - The semantics of a downvote is "I think this page is irrelevant to the query OR provides bad quality content"

Alternative voting UX
---------------------

The results on the page will be movable, and also have an "X" to remove them. This allows users to rank them in their preferred order and remove irrelevant results, giving us much more detailed feedback on results pages than simple up/down votes.

Aggregating votes
-----------------

The hope is that we can distinguish pages that are generally bad quality because they will be downvoted across all queries. "Good" pages are ones that are good for some queries (not necessarily all).

For any given (query, page) pair we will have the following values:
 - Number of times the page has been upvoted and downvoted for the query
 - Number of times the associated domain has been upvoted and downvoted for the query
 - Number of times the page has been upvoted and downvoted in general
 - Number of times the associated domain has been upvoted and downvoted in general

Thus we will have a total of 8 values for each page. These also need to be combined with relevance scores from the retrieval engine. We can probably start off with some heuristics for combining these scores, and use ML at a later point.

User reputation
---------------

User reputation is proposed as a tool to prevent spam. Votes from users with high reputation are given more weight in the ranking than votes from users with low reputation.

The idea is that users that are the first to identify a good or bad result should be rewarded. We cannot reward users for following previous users' votes since that is easy to game/automate.

Instead, the *first* user that votes in accordance with the eventual majority is rewarded. So if a page is upvoted once by user 1, and then downvoted by user 2, user 1 will be rewarded if the eventual score of the page is "good" and user 2 will be rewarded if the eventual score is "bad". All other users will not get any reward. Users that cast a lot of first votes at random should also be penalized to prevent spamming.
