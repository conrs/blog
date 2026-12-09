---
layout: post
title: "The software industry was built on a capability gap that no longer exists"
image: /assets/images/2026_12_02-capability-gap.jpg
show-image: true
---

The software industry took off because most people couldn't make software.

Everyone had a computer, but most of us couldn't figure out how to get it to do what we wanted. So we paid someone who could. Vendors, agencies, SaaS, roadmaps and ticket queues all grew out of that.

Now the computer understands us. So why do we still need them?

<!--more-->

## Then

Software was hard to write and easy to copy. So for fifty years the winning move was to spread the cost of writing it over as many people as possible.

That one fact explains most of what the industry looks like:

- **Building for the median**: No single customer could pay for the code, so you built one product for the middle of the market. People with specific needs weren't served, unless they happened to be enterprises that could pay for custom work.
- **Winner take all**: Whoever spread the cost widest could charge the least, so markets consolidated and venture money poured in to buy the scale first.
- **Seats and subscriptions**: You rented a share of someone else's fixed cost, and of the work to keep it running.

Then the internal rules, the ones every software org runs on:

- **Roadmaps and ticket queues** exist to ration engineering time, because engineering time was the scarce thing.
- **"Buy, don't build"** was good advice because building was slow and risky, and engineering time was scarce.
- **Protecting engineers' focus**: Sprints, batched requests, meeting-free days and PMs who stand between engineers and everyone else exist because writing code took long stretches of uninterrupted thought (Paul Graham's ["maker's schedule"](https://paulgraham.com/makersschedule.html)).

All of these rules assume writing software is slow and expensive.

## Now

The fixed cost of writing software has collapsed, and you don't have to take my word for it.

Base44 was built by one founder with $10,000 to $20,000 of his own money, mostly on model API bills. Wix bought it for $80 million in cash six months later ([TechCrunch](https://techcrunch.com/2025/06/18/6-month-old-solo-owned-vibe-coder-base44-sells-to-wix-for-80m-cash/)). <del class="edit" title="Removed Dec 7, 2026">Pieter Levels built a browser flight simulator with AI tools and it hit $1 million in annual revenue in 17 days ([levels.io](https://levels.io/fly-pieter-com-vibecoded-flight-simulator)).</del> Garry Tan said that for about a quarter of Y Combinator's Winter 2025 batch, 95% of the code was written by AI ([CNBC](https://cnbc.com/amp/2025/03/15/y-combinator-startups-are-fastest-growing-in-fund-history-because-of-ai.html)). Inside companies, Warp [says](https://www.youtube.com/watch?v=LL0YmIyBKSU) its cost per merged pull request fell from about $80 to $15 to $20.

When the fixed cost collapses, so does the scale you need to justify it. For a lot of software, that scale is now one person, and one person doesn't need most of what makes software hard: concurrency, huge amounts of data, and edge cases across millions of users. Kevin Roose, who doesn't code, [built himself an app](https://www.nytimes.com/2025/02/27/technology/personaltech/vibecoding-ai-software-programming.html) to suggest what to pack in his kid's lunch. <ins class="edit" title="Added Dec 7, 2026">A class of fifth graders [vibe coded a working Braille tool](https://www.geekwire.com/2026/these-fifth-graders-vibe-coded-a-real-world-braille-tool-and-wowed-their-microsoft-teacher/).</ins> The Verge calls it [the personal software revolution](https://www.theverge.com/tech/928905/vibe-code-personal-software-revolution). Robin Sloan wrote that [an app can be a home-cooked meal](https://www.robinsloan.com/notes/home-cooked-app/) back in 2020, but he had to be a programmer to cook. Now you don't.

Personally, I still write this blog, but now I can try other formats too, despite having no talent for video or animation. [Slopfeld](https://play.betacade.com/g/mattflix) is a sitcom I make with AI, with its own characters and episodes, and it plays on [Mattflix](https://play.betacade.com/g/mattflix?tv=1), a streaming service I built for my household. I also built an assistant that runs on my phone, alerts for when a stock bounces, and small tools around my own mail and calendar. None of them would exist as a product. The only test now is whether it brings me joy, because trying something no longer costs much time or money.

Bespoke used to mean rich. Tailored suits, custom software on enterprise budgets. Now it's for anyone who can describe what they want.

## So where's the transformation?

Software got cheap, but most of us still act like it's expensive. We removed the limitation and kept the rules.

Eliyahu Goldratt wrote about this in 2000, in *Necessary but Not Sufficient*, a business novel about an ERP company whose customers bought powerful software and saw almost no benefit. His rule: technology brings benefits if, and only if, it diminishes a limitation. And it only pays off once you drop the rules you built to live with that limitation.

Look at how big companies are handling it, and most of the argument is about the tool, not the rules. Some mandate AI from the top: Shopify made "reflexive AI usage" [a baseline expectation](https://x.com/tobi/status/1909251946235437514), and Duolingo [went "AI-first"](https://fortune.com/2025/08/18/duolingo-ceo-admits-controversial-ai-memo-did-not-give-enough-context-insists-company-never-laid-off-full-time-employees/). At Meta, an employee's [token-usage leaderboard](https://fortune.com/2026/04/09/meta-killed-employee-ai-token-dashboard/) caught on until the company shut it down. Some ban it: Goldman Sachs [restricted some AI tools](https://www.bloomberg.com/news/articles/2026-11-02/goldman-restricts-traders-and-bankers-from-using-some-ai-tools) for its traders and bankers. Kevin Mannix makes the case that [AI adoption is an org design problem](https://cottageindustry.ai/p/ai-adoption-is-an-org-design-problem), not a tooling one, and I agree. Mandating the tool while keeping the old rules gets you the old results, faster and more stressed.

The review queue is the obvious example. Code review was built for a world where code was scarce and every line was expensive. Point AI at that process and you don't get a faster team. You get a flood of pull requests and reviewers who are now the bottleneck.

## Old rules, new rules

Goldratt's next question is which rules to use now. In Theory of Constraints terms, removing one bottleneck exposes the next, so each old rule gets replaced by one built around what's hard now:

- **Ration engineering time → ration attention**: The roadmap and the ticket queue kept engineers busy on the right things. Now the scarce thing is whoever has to read, decide and approve. Usually that's the person who was already the busiest.
- **Write the spec, then build → build, then learn**: A working version is now cheaper than a spec. Make three and see which one people use. Cheap code makes bad ideas cheap too, so taste matters more, not less.
- **Review every line → check it works for people**: You can ship ten versions in a week. Whether anyone likes them takes real users and real feedback, not a longer review queue.
- **Buy, don't build → build what fits, share what must be shared**: When everyone builds their own tool, the hard part is getting them to work together: whose version wins, where the data lives, who decides. The old shared product hid that coordination problem.

## What we still need them for

The configurable product for everyone loses its long tail to software made for one. Why put up with forty settings pages when you can have the thing that just does what you need?

What stays is software where scale is the point, not just a way to spread the cost of writing it. Networks, where the value is the other people. Shared data. Standards and coordination, the things everyone has to agree on. Trust. Distribution. Scale on the demand side still wins. Scale on the supply side mostly stopped mattering.

The same goes for businesses. Selling "we can build it" is a shrinking market. Selling "we know it works" or "we'll get everyone on the same page" isn't.

That's the bet I'm making with Betacade. When anyone can make a game, finding out whether people actually enjoy it becomes the hard part.

## Your rules

The software industry isn't ending. But the reason it took off is gone.

So ask Goldratt's question of your own team: what limitation did AI just remove, and which of your rules only existed because of it?

**Discussion:** [Hacker News](https://news.ycombinator.com/item?id=50750056)

**Also featured in:** [TLDR Tech](https://tldr.tech/tech/2026-12-08), [TLDR IT](https://tldr.tech/it/2026-12-04) and [Ace of Spades HQ's Daily Tech News](http://ace.mu.nu/archives/422456.php)

<div class="update" id="edits" markdown="1">
*Update, Dec 7, 2026: An earlier version said Pieter Levels' flight simulator hit "$1 million in annual revenue in 17 days." That was a launch spike annualized into a yearly figure, and it has since faded, so it didn't support the point. Thanks to the [Hacker News commenters](https://news.ycombinator.com/item?id=50750056) who called it out. I've removed it and added a better example.*

<p><a class="show" href="#edits">Show the edits in the post</a><a class="hide" href="#edits-hidden">Hide the edits</a></p>

<details class="history">
<summary>Edit history</summary>
<p><strong>Dec 7, 2026</strong>, in "Now":</p>
<p class="diff"><del>- Pieter Levels built a browser flight simulator with AI tools and it hit $1 million in annual revenue in 17 days (<a href="https://levels.io/fly-pieter-com-vibecoded-flight-simulator">levels.io</a>).</del></p>
<p class="diff"><ins>+ A class of fifth graders <a href="https://www.geekwire.com/2026/these-fifth-graders-vibe-coded-a-real-world-braille-tool-and-wowed-their-microsoft-teacher/">vibe coded a working Braille tool</a>.</ins></p>
</details>
</div>
