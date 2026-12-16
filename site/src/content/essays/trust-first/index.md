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
we could show. We’d come up with a bit of metaprogramming to handle currency conversion. Magic
conversion. It was quite a pleasing thing to get working.

Phil Tolton, in Montreal, wasn’t going to let us ship it. I flew out to talk to him. I meant to
talk him into letting us keep the trick.

Phil was thinking about the developer who came after us. That person could write an entirely
ordinary-looking line of code and mix up currencies without realizing it. Nothing had to go
wrong with our demo for that to be true. By the time I left Montreal I was thinking about how
long we’d be asking other people to live with our cleverness.

Phil’s a good friend now.

<!-- prettier-ignore -->
:::changed{since="rev-01"}
When I broke the invites, I wanted them to leave me enough room to put it right. When Phil
objected, I wanted him to hear me out. I hadn’t bought the plane ticket to hear _him_ out.

We talk about giving people more responsibility once they’ve earned our trust. Fair enough.
But what are they supposed to earn it with if all we leave them are the decisions we’d have
made for them? I’d given the people at Shopify a good reason to doubt my judgment. They left
me with a decision that required it.

I want to be able to tell you that something can’t go out as it is, and leave you with the
question of what would make it good enough. I want you to be able to tell me the same thing
when I’m rather pleased with what I’ve built. That’s a dearer sort of trust than I used to
think. There’s always a moment when I could spare myself the trouble and make the decision
for both of us.
:::

We built the next prototype. There would be dozens of prototypes and some fairly involved arguments
about exchange rates before we shipped. In the version we shipped, the amount in the shop’s currency
and the amount in the customer’s were kept together, with room for the older code that still expected
one. We called it MoneyBag. It took us less than a year.

The work had stayed with us. Our first answer hadn’t.
