---
status: done
---

# Tell me about a challenging project you worked on? #

Yeah, actually there is one challenging task that comes to my mind.

When I was a Technical Lead of the ticket-selling system I stumbled across
a seat-reservation problem. Addressing to each seat in certain event in the database
was too slow. Second problem was a lack of space. For each event we should duplicate
every seat, which had become a problem for large halls. After investigation
I found out an elegant solution in competitive programming. Bit sets. This approach
compressed data 8 times, which allowed putting hot events in cash (Redis). And it
also decreased time response, firstly because bit operations are very fast, secondly
all this we did in cash.
