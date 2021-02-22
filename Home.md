## Tools

Programming

* To try: whiteboard.systems for diagramming
* **Wireguard** for autoconnecting VPN
* **RequestBin** for having a test server for e.g. webhooks
* **Dash** for offline documentation
* **Open source documentation using [Docusaurus](https://docusaurus.io/)**. See [babel-blade](https://github.com/sw-yx/babel-blade) for usage example
* **[Mermaid](https://mermaidjs.github.io/mermaid-live-editor/)** for diagramming
* [mitmproxy]( https://mitmproxy.org/) - view all network traffic
* [termtosvg](https://github.com/nbedos/termtosvg) to record terminal sessions for presentations, instead of live coding 
* Nice [color picker](http://www.flatuicolorpicker.com/)
`
* Use [Carbon](https://carbon.now.sh/?bg=rgba(171,%20184,%20195,%201)&t=seti&l=auto&ds=true&wc=true&wa=true&pv=48px&ph=32px&ln=false) to create code screenshots
* Use ngrok to expose a localhost service to the public web

Services

* Localization: [Crowdin](https://crowdin.com/), [LocalizeJS](https://localizejs.com/), [Smartling](https://www.smartling.com/)

Collections

* https://github.com/cjbarber/ToolsOfTheTrade
* [Reddit thread](https://www.reddit.com/r/Entrepreneur/comments/9d5s9h/what_tools_or_services_are_you_using_and_love/)

## Testing

* Dependency injection allows easier testing, don't have to mock a complex structure
* Write tests, not too many, mostly integration: https://blog.kentcdodds.com/write-tests-not-too-many-mostly-integration-5e8c7fff591c
* Gary Bernhardt's "Boundaries": [blog post](https://medium.com/@kevin_qi/three-programming-talks-that-changed-the-way-i-think-116bcb6d198d)

## Talks & presentations

* [Preparing for a tech talk](https://overreacted.io/preparing-for-tech-talk-part-3-content/) by Dan Abramov - do a top-down pass with a bulleted outline, then do a bottom-up pass of slide details and focusing on the "high energy" part - a moment when the crucial idea is explained
* **[Gary Bernhardt - How to prepare a talk](https://www.deconstructconf.com/blog/how-to-prepare-a-talk)**
* Nerdwriter - various videos which have great talks supported by visual text/animation
* David Eagleman Senses talk - https://www.youtube.com/watch?v=4c1lqFXHvqI


## CS Theory

Compilers

* [Leetcode problems](https://gist.github.com/yangshun/f84ce5a1e759a9a998622c8d5e66611a)
* [Babel plugin handbook](https://github.com/jamiebuilds/babel-handbook/blob/master/translations/en/plugin-handbook.md)
* **[A Compiler From Scratch](https://www.destroyallsoftware.com/screencasts/catalog/a-compiler-from-scratch)** with [sample python implementation](https://github.com/tartley/compiler-from-scratch)
* [A prettier printer](https://homepages.inf.ed.ac.uk/wadler/papers/prettier/prettier.pdf)
* Simple babel examples like [transform-react-remove-prop-types](https://github.com/oliviertassinari/babel-plugin-transform-react-remove-prop-types/blob/master/src/index.js)
* [Super tiny compiler](https://github.com/jamiebuilds/the-super-tiny-compiler/blob/master/the-super-tiny-compiler.js)

Personal programming principles

* Repeat yourself if necessary
* Don't add too much abstraction/indirection
* Colocate all the things
* Flatten directory hierarchies for discoverability
* Error loudly
* Log/audit everything - track source events if possible. Data lake

## Startups

* TODO: investor metrics https://andrewchen.co/investor-metrics-deck/
* TODO: YC interview guide
  * https://www.atrium.co/blog/yc-interview-guide/
  * https://hackernoon.com/the-ultimate-guide-to-ycombinator-interview-preparation-8372628154c3
* WIP: [Modern Startup Financing](https://www.youtube.com/watch?v=9qWZALyGSmg)
  * Convertible securities == the right to get stock later
  * Investors care about valuation and dilution, and communication
  * Old way of series A financing - preferred stock financing (priced round)
* Real world system architectures: https://github.com/donnemartin/system-design-primer#real-world-architectures
* Analytics stacks: https://news.ycombinator.com/item?id=21513566
* NFX The Brief - a tool to create startup briefs for VCs https://thecompanybrief.com/
* NFX Signal - a tool to find and connect with VCs https://signal.nfx.com
* [Jared Friedman Advice for Hard Tech and Biotech](https://www.youtube.com/watch?v=C1DlZWfI6rk)
  * Prove market interest before building expensive product - this could be through getting LOIs (letters of intent) [14m10s]
  * Build what you can to prove yourself without building the actual product - can be smaller prototypes, etc
  * Don't try to raise 50m on your first go. Raise a bunch of seed, make progress and keep raising in increments.
* Creating your pitch deck https://drive.google.com/file/d/1Q_YWPvHBKP7f5VbcrYtGSYrgsbUrfGlc/view?ts=5d363f70
* Debugging your startup - https://www.atrium.co/blog/debugging-your-startup/
* [Find, Vet and Close the Best Product Managers](https://www.youtube.com/watch?v=MoQk-iHJjEE&feature=youtu.be&app=desktop)
* Startup school https://www.startupschool.org/library
* David Rusenko - Product market fit
  * Early most helpful tools are: 5-10 customer interviews, 3 UX testing sessions, metrics
  * UX testing tips at 23:22
  * Launch when you have minimum remarkable product - when you're better than what's out there. 
  * Prioritization: optimize for learning instead of by cost/benefit. If there's any task that would cause rewrite of the priority list.
  * How do I know when I have PMF? 29:20 - 3 key metrics. Recurring usage (1,7, 30 day etc). NPS (50+). Paying customer renewal - don't measure churn
* [Gustav Alstromer - How to get users and grow](https://www.youtube.com/watch?v=T9ikpoF2GH0)
  * If you don't have product market fit, don't do growth team yet
  * determining product market fit - first determine your one key metric. if it's retention, look at retention curve over time and see if it stabilizes or keeps dropping
  * everything is a funnel (eg referral program). measure each part of funnel
* Mark Zuckerberg - learn as fast as possible. Has sophisticated testing framework for many versions of site
* Michael Seibel - Building Product
  * find problems that are high frequency and high urgency 
  * find users that are desperate to use your product
  * do analytics to know what your users are doing - use mixpanel
  * build specs into the product features, need to measure from the outset and know what metrics you want to improve
  * brainstorming process - put everyone's idea on the board, eval easy/med/hard, reframe hard in easy way if possible, start from hard down and look at mixpanel to see which ones can move numbers
* [Peter Reinhardt on Product Market Fit at Segment](https://www.youtube.com/watch?v=l-vfn97QTr0) - prequalify sales leads with 6 criteria, validate hypothesis early with a landing page, listen deeply to customers problems
* Sam Altman's playbook: https://playbook.samaltman.com/
* Thoughtbot's playbook: https://thoughtbot.com/playbook

General business

* https://www.reddit.com/r/Entrepreneur/comments/b9erk0/300kyear_selling_framed_tweets/

## [[Design]]

* Try https://tailwindcss.com/
* Try react UI libraries from [this thread](https://www.reddit.com/r/reactjs/comments/9fhxj0/what_are_some_of_the_ui_libraries_you_used_for/) - Bulma, Reactstrap, Semantic UI
* Bootswatch for nice pre-built bootstrap 4 themes: https://bootswatch.com/


## System design and architecture

* [Seeding data in development DBs](https://dev.to/jaredsilver/how-do-you-populate-your-development-databases-e8e) - really good thread about different approaches (production snapshots vs. generating your own data)
* **[[Designing data-intensive applications]]**
* Dry runs - make it possible to preview an operation before committing to it
* Data lake, storing the original data and then transforming it
  * Audit logging - tracking all user actions in original sequence
* Using UUID "unguessable tokens", for sessions, temp reset links, etc
* Useful concept: using public/private key asymmetric encryption (ssh, https)
* Deploying software: https://zachholman.com/posts/deploying-software
* Open/closed principle, want to be able to "close" a class and just extend its behavior (e.g. Reconciliation class) https://en.wikipedia.org/wiki/Open/closed_principle
* Monolith first: https://news.ycombinator.com/item?id=14778685
* Monorepos: https://news.ycombinator.com/item?id=18855660, Spectrum is a [monorepo example](https://github.com/withspectrum/spectrum)

Devops & infrastructure

* [Operating a large, distributed system in a reliable way](https://blog.pragmaticengineer.com/operating-a-high-scale-distributed-system/) - covers monitoring, oncall, anomaly detection, failovers, outages, etc
* [Production-grade infrastructure checklist](https://blog.gruntwork.io/5-lessons-learned-from-writing-over-300-000-lines-of-infrastructure-code-36ba7fadeac1)

## Interviews

* [[User registration design interview]]
* Behavioral question: “If you wanted to make a large technical change that would impact the whole team, how would you try to get that done? An example could be like: migrating vanilla JS codebase to typescript, or refactoring an important part of the database schema.”
  * Look for: try to get team buy-in, write proposal detailing why it’s worth doing (technical cost, business value) & technical approach & gradual migration plan, share proposal and solicit feedback from team, and then maybe find ways to schedule the work to make it actually happen (work it into existing product initiatives?).

## [[Machine learning]]

[Statistics for Hackers - Jake Vanderplas](https://www.youtube.com/watch?v=Iq9DzN6mvYA)

* P value explanation excellent - null hypothesis is the "skeptic" view
* Figure out how to generate a distribution to be able to calculate how likely or outlier any result is  
* Shuffling to figure out test difference significant
* Bootstrap sampling
* 31:41 slide on further things to watch

## [[Completed articles]]

## Development

Web:

* [[Rails|Rails-Tips]] - [[Ubuntu setup|Rails-Setup]], [[VPS deployment|Deploying Rails to a VPS]]
* [[Python]] - [[Flask]]
* [[Postgres|Postgres-Tips]]
* [[Javascript]] - [[React]], [[React Libraries]], [[Redux]], [[Express]], [[Flow]], [[Typescript]]
* [[Docker]]
* [[ElasticSearch]]
* GraphQL - [[GraphQL Postgres talk]]
* [[HTML]]
* [[CSS]]

Web topics:

* [[SEO]]
* [[DNS]]
* [[Performance]]
* [[HTTPS]]

Programming:

* [[GIS]]

Mobile:

* [[iOS Development]] - [[iOS Learning]]
* [[Android Development]]

Tools:

* **[[Vim]]**
* **[[VSCode]]**
* [[Bash]]
* [[Chrome]]
* [[Git]]
* [[Sublime Text]]
* [[Sketch]]
* [[Photoshop|Photoshop-Tips]]

OS:

* [[MacOS]]
* [[Ubuntu|Ubuntu-Tips]]
* [[Windows]]

Hardware:

* [[Raspberry Pi]]