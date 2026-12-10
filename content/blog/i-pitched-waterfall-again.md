---
title: "I pitched waterfall again and called it a software factory"
publishedAt: "2026-12-10"
summary: "A mock deck that argues for an agentic software factory using only the old arguments for waterfall, and what those arguments turned out to be worth the first time."
slug: "i-pitched-waterfall-again"
---

There's been a lot of talk lately about software factories, the idea that you put a set of specialised agents in a pipeline, feed a spec in at one end and get working software out at the other. I think it's a pretty bad idea, and the more I looked at the arguments for it, the more familiar they sounded, because they're basically the same arguments people used for the waterfall model.

Creating presentations has become my therapy for handling stupid ideas and trendy buzzwords without substance in software development, so I made a mock presentation to show that. It argues for an agentic software factory as convincingly as I could make it, using the classic waterfall arguments, and ends with "therefore, we are going with an agentic software factory". Then it turns around and goes through where each of those arguments broke the first time.

## How the deck works

The first part looks like a normal strategy deck from some transformation office. It opens with the software crisis: estimates slip, every team has its own process and nobody can tell the board when it will be done. Then it says other industries solved this a hundred years ago with assembly lines, and goes through the principles one at a time. Get the spec right before anything is built, clear phases with defined hand-offs, specialists who each do one thing, the spec as the single source of truth, fixed scope, date and cost, add capacity if you need it sooner, verify against the spec at the end, let the business sign off once and get out of the way, and give leadership full visibility through dashboards.

None of that needs any rewording to fit agents. The requirements analyst becomes a requirements agent, the programmers become coder agents running in parallel, the test phase becomes a test agent, and the Gantt chart looks exactly the same.

After the "therefore" slide the deck goes dark and shows the phase diagram from earlier again, the one with a requirements agent, architect agent, coder agent, test agent and release agent stepping down to the right. One by one the agent boxes turn back into what they were in 1970: requirements, design, implementation, verification and operations.

Winston Royce drew that diagram in his 1970 paper on managing large software projects, and the funny part is that he drew it as the version that fails. He called the straight sequence risky, because testing is the first time the system meets reality and whatever you find there sends you back to the start. His recommendations were to do a preliminary design, document it, build it twice, plan the testing and involve the customer the whole way. The name waterfall came later, from other people.

## The arguments, and what we learned

| What the deck argued | What we learned |
|---|---|
| Build software like a factory | Jack Reeves pointed out in 1992 that the source code is the design and the compiler is the factory, so an agent writing code is doing design work. |
| Get the specification right first | Requirements get discovered when working software meets users. A spec is a hypothesis until production says otherwise. |
| Clear phases and hand-offs | Every hand-off loses context, and an agent reading another agent's summary loses it the same way, just faster. |
| Specialists, each doing one thing | The decisions that matter sit between the roles, which is why cross-functional teams replaced phase specialists. |
| The spec is the single source of truth | Documents drift from the running system. What the system actually does shows up in production, in its telemetry. |
| Fixed scope, date and cost | Locking all three moved the risk to the end of the project, where it was most expensive to find. |
| Add capacity to go faster | Brooks's law from 1975 still holds. More producers means more coordination, integration and review. |
| Verify against the spec at the end | Passing the spec says nothing about whether the spec was right, and late testing finds problems when they cost the most. |
| The business signs off once | Without the customer in the loop teams built the wrong thing on time, and an agent factory can do that in much larger quantities. |
| Visibility for leadership | Tasks closed and PRs merged measure activity. The DORA research ties outcomes to lead time, deployment frequency, change failure rate and time to restore. |

Two of these are worth a bit more. Boehm's cost-of-change curve, where a defect found in production costs many times more than one found in requirements, is in the deck as an argument for a big up-front spec, which is how it was often used back then. The industry's actual answer to that curve was to find things out earlier with small batches and frequent releases, and a big spec is mostly a bet that you can find every defect by thinking before anything runs.

The other one is the dashboard. Ninety percent done has been a joke for decades, and agents make the activity numbers go up much faster than anything a user would notice, so a factory dashboard can look great for a long time while nothing useful reaches anyone.

## What I think we should do instead

What agents actually change is that code gets cheap and fast to produce, and that moves where the cost ends up. A wrong spec turns into a lot of wrong code quickly, review and understanding become the bottleneck, and the running system is the only reliable way to know that a change worked.

So I'd put agents inside a short feedback loop with small changes, where each change is deployed and observable in production and a named person owns what ships. The spec is something you check against telemetry, and the DORA metrics are how you tell whether it's going well.

Next I'm going to try the deck on a live audience and see how many slides it takes before people start smiling.
