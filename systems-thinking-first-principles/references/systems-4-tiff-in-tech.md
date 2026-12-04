# systems-4 — cross-cutting principles

- Systems thinking asks three questions before any change: what is connected, what causes what, and where are the feedback loops? Then: "what happens next if I fix this?" *(Tiff In Tech)*
- Optimising one node without modelling the network causes system-level failures (Facebook's 2018 "meaningful interactions" ranking change and polarisation). *(Tiff In Tech)*
- AI is a system, not a model: data sources, feedback loops and incentives decide behaviour (watch-time-optimised recommenders drifting to extreme content). *(Tiff In Tech)*

## Tiff In Tech — Why Systems Thinking Is the Most Powerful Tech Skill (https://www.youtube.com/watch?v=hMarCPjGEuw)
**Core idea: the scarce tech skill is seeing how code, pipelines, products, user behaviour and business strategy connect, and predicting the ripple of a change before shipping it.**
- Mental model: a forest, not a tree. Asking "how do I grow this tree faster?" ignores water cycle, soil and animals; cutting one section changes the whole forest. Software works the same way.
- Engineering examples given: a clever cache that speeds one path but causes stale data, wrong analytics or a new bottleneck at the database or load balancer; a fintech query optimisation that shaves latency and opens an exploit users find before you do; SolarWinds as a supply-chain (system) breach rather than one weak password; recommenders optimising watch time and drifting to extreme content.
- Business framing: most products are cross-functional, so engineers who can "see around corners" are the ones trusted with bigger decisions; failed climate-tech pilots usually fail because the surrounding system (grid, storage, logistics) wasn't aligned, not because the core tech was bad.
- How to build the skill, per the video: (1) learn to diagram: causal loop diagrams, stock-and-flow models, architecture maps; (2) study systems in action by reverse-engineering platforms (how Uber balances supply and demand in real time; how Netflix chooses which thumbnail you see); (3) adopt thinking tools: second-order consequences, feedback loops, bottlenecks versus constraints.
- Limits: a short motivational overview with no method depth; pairs well with Meadows, Sterman and Goldratt in the other files. (note: the Facebook change it dates to 2020 was announced in January 2018; the "studies show" ranking claim is unsourced.)
- Relevance to Sam: before shipping a Trameter cache, ranking change or Drive Button pipeline tweak, sketch the loop it sits in (supplier API → cache → price shown → booking → supplier rate limits) and ask what the second-order effect is; reverse-engineering Uber/Netflix-style systems is exactly the companion `system-design-first-principles` work.
