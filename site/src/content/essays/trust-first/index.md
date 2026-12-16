---
title: Trust First
description: I broke account invites in my first year at Shopify. What stayed with me was what they asked me to do next.
categories:
  - Leadership
featured: true
feed: true
image: /assets/img/trust-first.jpg
versions:
  - id: rev-01
    date: 2022-12-23
    summary: First published.
    current: false
    description: Leading with trust first is the best way to build a team that is aligned, engaged, and productive.
  - id: rev-02
    date: 2026-12-10
    summary: Rebuilt around two Shopify stories about trust and judgment.
    current: true
    thenNow:
      then: I wrote about trust as something a team could build through increasingly
        personal conversations.
      now: I look for trust in what happens after someone breaks something.
      note: The original has useful ways to get people talking. The rewrite asks what
        makes someone willing to bring you bad news.
---

<!-- prettier-ignore -->
:::changed{since="rev-01"}
I broke Shopify in my first year, with an invitation.

When a merchant opens a new shop, the people who already buy from them ought to be able to
sign in on opening day. Our Plus merchants had too many customers to invite by hand. I’d been
working on getting the invitations out fast enough, and one of the things we did was raise
the limit on how quickly the requests could come in.

Then I got paged.

Oh fuck.

I wasn’t one to break things. A perfectionist millennial, if you like, though I’d have called
it being careful. The invites were coming through faster than the databases could take them.
The limit gave us a quick way to stop the damage. It did nothing for the merchant whose launch
now had an invitation problem again.

I was waiting for somebody senior to appear. Failing that, a new rule about whose permission
I’d need before I could go near the limit. I wouldn’t have had much to say against either.

What they wanted to know was how I thought I’d fix it. I was to come back when I could tell
them why I thought it would hold.

Nobody yelled. I went back to the invitations.
:::

In 2017 I put my hand up for multi-currency. People called it open-heart surgery. The shops
were, of course, still open.

Two years, people said. There were four or five of us, and in a couple of weeks we had something
we could show. We’d come up with a trick that let the code convert money without the developer
having to write out the conversion. A little metaprogramming and a great deal of apparent
simplicity. It was quite a pleasing thing to get working.

Phil Tolton, in Montreal, wasn’t going to let us ship it. I flew out to talk to him. I meant
to talk him into letting us keep the trick.

Take a hundred dollars. I have a shop in Canada and you’re buying from me in Ohio. My books
are in Canadian dollars; you paid in American. Now you’ve sent the thing back. The developer
writing your refund reaches for the total. A hundred. There’s nothing particularly suspicious
about a hundred.

Phil could see what we were leaving for that developer. We’d made the conversion look like
something you didn’t have to think about, when the currency was precisely what you needed to
think about. You could do the right arithmetic on the wrong money. It might look fine to the
next person who read the code, too.

By the time I left Montreal I was thinking about how long we’d be asking other people to
live with our cleverness.

Phil’s a good friend now.

<!-- prettier-ignore -->
:::changed{since="rev-01"}
We were the ones who built the next prototype. There would be dozens, and arguments about who
could make a little money out of the difference between two rates. What finally held up was
keeping two amounts together from the start: the amount in the shop’s currency and the amount
in the customer’s. MoneyBag, we called it. The older code could still read the amount it
expected while we worked our way through all the places that needed to know about the other one.

We shipped in under a year.
:::

I think about Montreal when I can see the trouble in somebody else’s work. I can stop it going
out. Then comes the part I’m rather more likely to get wrong. I can see a fix, too, and it’ll
take me nearly as long to explain it as it would to do it myself. _Let me take that off your
plate._ I can mean it kindly. I get to go home feeling useful. You get to go home wondering
what I’ll let you do next.

There are things I wouldn’t let you try twice on your own. Someone who knows payments inside
out can sit beside you, and sometimes the work really does have to go to somebody else. I owe
you a conversation in that case. You shouldn’t have to find out where you stand by seeing who
gets invited to the next meeting.

I’d like you to come find me before either of us knows there’s a problem. You have an order
in front of you and a number that looks wrong. I can send you away until you’re sure. That
will save me some time, including, quite possibly, the next time you see a number like it.

Or we can pull up the order. Maybe it’s a hundred Canadian dollars, exactly as it should be. I
don’t mind spending ten minutes finding that out with you.
