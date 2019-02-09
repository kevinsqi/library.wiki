# JSConf Hawaii 2019

## Kyle Oba - "HI && AI"

Talked about facial recognition art project run at a museum.

Face feature detection: kylemcdonald.github.io/cv-examples/FaceTracking

Can compare similarity of, say, humans, to arbitrary art pieces - by running deep convnet on image, stripping out final labeling layer, taking the multidimensional vector and doing PCA analysis to turn it into a comparison in 2D space.

## Visnu - "How to cheat at life with Javascript, computer vision, and augmented reality"

Solve SET using computer vision.

* Convert to B&W, and use thresholding.
* Use "contours" to do shape detection. Uses algorithm "moor neighborhood tracing", which acts like an ant.
* Identify card points
* Do perspective transform (npm library)
* Do white balance by choosing top + bottom of card to be "white point" for calibrating white balance
* Detect color: extract hues
* Detect number: figuring out width of contours
* **Detect shape: get bounding box of contour, then figure out what percentage of bbox is filled by contour. Refine by using % of convex hull instead of bbox.**
* Redraw identified sets on source image

**Live demo: [http://set.visnup.com](http://set.visnup.com)**

**Blog**: [https://beta.observablehq.com/@visnup/cheat](https://beta.observablehq.com/@visnup/cheat)

**TODO**: Read blog and try running?


## James Halliday - "Offline P2P mapping"

Peer to peer mapping tool for indiginous groups. Had considerations for places with scarce internet and decentralized infrastructure.

## Andres Cuervo - "The immersive web in 2019"

Survey of VR and AR technologies

* "Progressive WebXR" - equivalent to progressive enhancement, for AR + VR.
* A-frame
* React 360
* 8th Wall (WebAR)
* WebXR device API spec came out recently

## Olivia Jack - "The browser as a modular, networked video synthesizer"

[https://hydra-editor.glitch.me](https://hydra-editor.glitch.me)

WebRTC is a broser protocol for streaming video, audio, and data directly between clients.

Live coding signal transformations, e.g.:

```
osc(100, 0.1, 1.2)
  .rotate(0, 0.1)
  .kaleid()
  .pixelate()
  .out()
```

Uses WebGL and shader.

Then have multiple channels/inputs (webcam, browser window, canvas element), and combine them.

Using feedback/recursion to create a fractal:

```
shape()
   .add(o0, 0.9)
   .repeat(2, 2)
	.out()
```

Fluid-like webcam video:

```
s0.initCam()
src(s0)
	.blend(o0)
	.modulate(o0, 0.01)
	.out()
```

## Anna Watt - "Collaborative remote design working sessions"

Best practices for collaborative remote design sessions.

* "New In Town - Confronting Gentrification" Erica Dee talk
* Use "working session" instead of "meeting".
* Use "Mural" tool instead of photos of whiteboards.
* Test prototypes made in Sketch/Invision on Zoom. Can also use Optimal Workshop.
* Have remote users be able to control the camera, and have camera face the whiteboard.

Tips & best practices

1. Make remote working an option for everyone
2. Always turn on the video camera
3. Have as much visibility as if you were in the office
4. Create a team working agreement

bit.ly/remote-tips


## Willian Martins - "Back to the future of JS II: Beyond what we can foresee"

**Pattern matching**

```js
const shapes = [
	{ type: 'square', color: 'red', ...},
	...
]

shapes.forEach((obj) => {
  case (obj) {
    when { type: 'circle' } -> {
    	console.info('circle was found')
    }
  }
}
```

**Function composition**

```
function createBento() {
  const rice = getCookedRice();
  const sashimi = addFish(rice);
  const bento = addToBento(sashimi);
  return bento;
}
```

Can use _.flow, rambda, or self written func.

With pipeline operator:

```
function createBento() {
	return getCookedRice
	  |> addFish
	  |> addToBento
}
```

With additional params:

```
function createBento() {
	return getCookedRice
	  |> ((fish) => addFish(fish, somethingElse)
	  |> addToBento
}
```

**JS cold start**

JS lifecycle: start-up phase (download, parse, compile), runtime phase, teardown phase (GC)

The cold start-up problem: crucial for application perceived performance. Parsing + compilation can take up 30% of main thread time

Proposal: Binary AST. A new over-the-wire format for JS. Based on a binary encoding of a simplified custom AST. JS file goes through webpack/rollup/babel etc, and gets compiled to `.binjs` file.

Proof of concept with SpyderMonkey - creating full AST was twice as fast as plain JS.


## Shawn Wang (swyx) - "I can babel macros (and so can you!)"

Growing a language (talk)

* Change rules
* Add vocabulary

Is there a third way?

Double declaration problem with GraphQL usage of data vs declaration of gql strings. Solve it with a babel plugin!

Explore ASTs with https://astexplorer.net

Can build up the graphql query string by diving into AST that represents the react JSX and the data that it uses.

Demonstrated the babel blade plugin live in babeljs.io/repl

Problems with using babel plugins:

* Implicit global scope
* Unpredictable conflicts with other plugins
* Needs config

**Solution: babel macros**. babel-plugin-macros, and merged into create-react-app. Fixes the babel issues by importing the macro instead of having global plugin.

Examples of babel macros at awesome-babel-macros.

Babel macros is an example of **compile-time execution**: disappears by the time it ships to the user.

Big trend of compile-time optimization.

swyx.io/jsconfhi

## Brie Bunge - "Adopting typescript at scale"

How they brought typescript to Airbnb.

**TODO**: get slides, really good

Migrating at scale: have to migrate

* 2 million+ lines of JS
* 100+ internal npm packages

Typescript proposal:

Frontend working group evaluates proposals and tradeoffs.

Airbnb uses graphql+apollo which autogenerates typescript types.

Concerns:

* Do we need to convert dependencies first? Use `.d.ts` declaration files. They also created @airbnb-types/* scope for internal DefinitelyTyped clone.
* How many bugs can typescript help prevent? Study showed 15% of bugs can be prevented with typescript. Brie read through 6 months of postmortems. Goes through great example of missing event passed through handler. Found that **38% of bugs were preventable with Typescript according to postmortem analysis**.
* Do teams want to use typescript? Created pilot teams to try it out. 90% said yes they wanted to keep using it.

After, surveyed frontenders and got 75% yes vote.

Phases: pilot, then beta, then general availability.

**Migration strategies**

Original strategy: JS + TS hybrid. File-by-file migration, they can run side by side.

```
type $TSFixMe = any;
function greeter(name: $TSFixMe) { ... }
```

Can use `//@ts-ignore` as well.

Kept propTypes so folks could get runtime checks. Derived typescript types.

Revised strategy: All-in TS

Convert all files to `.tsx`, using TSFixMe and ts-ignore.

Advantages:

* Type-by-type is easier than file-by-file
* Files are easier to review when there's no filename change
* Consistent mental model - don't need to know when types can be used

How to migrate all your code? Use codemods! Facebook jscodeshift.

Wrote a codemod to do JS to TS conversion: **TS migrate**

Key takeaways:

* Gather evidence and support
* Gradually introduce change
* Provide a migration path

## 9. Lin Clark and Till Schneidereit - "A cartoon quest: new adventures for webassembly"

Webassembly is not feature complete yet. There are a lot of "skills" to be unlocked.

Webassembly uses linear memory model (something like JS arrays) to allow pointers/C++ memory.

Unlock: **heavyweight applications**.

* Make use of multithreading, SIMD (single instruction multiple data), wasm64 (64 bit addressing).
* Loadtime improvements: streaming compilation (compile as it's being downloaded), tiered compilation (optimizing compiler runs in background), implicit HTTP caching (pulls out compiled code instead of source code).

Unlock: Small interop modules. Code with heavy computation is a good candidate for WASM rewrites. Things needed still:

* Fast calls between JS <-> wasm
* Easy & fast data exchange between JS and wasm. Can only pass numbers, not more complex objects.
* ES module integration - can't currently import .wasm modules
* Toolchain integration - can we use npm and webpack?
* Backwards compatibility with older browsers - wasm2js tool

Unlock: compile-to-JS languages + web frameworks. Need high level language features:

* GC integration. Example: how it'd integrate with React? Has prototype working, but still needs to go through proposal.
* Exception handling
* Debugging support for wasm
* Tail calls

Utility of HTTP links - (1) portability, having source code run across all platforms, and (2) security through sandboxing. Webassembly allows expanding these two concepts outside of the web. Node didn't choose the sandbox security model.

Webassembly removes the need to know the compile target in advance - compile once.

POSIX for webassembly? CDNs are moving from serving static files to running customers' code. Webassembly gives them sandboxing + speed + scale. Blockchain, IoT, game engines. Standardized runtime API for file access, etc.

Why not use POSIX and be done with it? Then you don't get the sandbox security model. Auditability is important - you should be able to read a library and tell what it would be able to do to your machine. This is 
incredibly hard with POSIX.

**Meta note**: using illustrations with small captions is great.


## Matteo Collina - "Bubble up your node.js I/O"

Slides: https://mcollina.github.io/bubble-up-your-node-io/

How to debug async activity? An application with a lot of concurrent requests?

* NodeJS event loop: nodejs.org/en/docs/guides/event-loop-timers-and-nexttick/
* The hardest concept in node is to know when a chunk of code is executing relative to another.

The asynchronous context problem:

* There is no concept of asynchronous context in JS (unlike closures' context in JS)
* Without context, how can we track when events happen? async_hooks

How to visualize async activity? Bubbles. Uses NearForm's bubbleprof tool to visualize.

## Stanimira Vlaeva - "Embedding V8 in the real world"

How they're embedding V8 in the nativescript project.

**TODO**: "A crash course in JIT compilers by Lin Clark"

Nativescript runtime, APIs on top of Android + iOS. Embeds V8. An android app contains JS, nativescript, and V8. 

On application launch: V8 init, callback setup, and then android activity.

`new java.lang.Object`: creates android java obj in Nativescript runtime. Then creates a proxy object in the JS world.

JNI - java native interface. Bridges gap between V8 and Android Dalvik. Allows the two VMs to send instructions back and forth.

Java strings != JS strings. Marshalling service - convert data from Java world to JS world. Java objects are proxied to special JS objects. 

Multithreading. 


## Crystal Martin - "Javascript is AsynchroWAT?"

## Jenn Creighton - "What Tamagotchis can teach you about ES6 generators"

Created a web version of a Tamogotchi using svg/canvas.

Animate the bouncing up and down using setTimeout. But you want to do something after it's done - run another animation. First shows a promise-based version of this. Problem: can't interrupt/pause the animation for user input.

Generators can be used to pause the code.

```javascript
function* count() {
	yield 1;
	yield;
	yield 3;
}

var generator = count():

generator.next(); // => { value: 1, done: false };
generator.next(); // => { value: undefined, done: false };
generator.next(); // => { value: 3, done: false };
generator.next(); // => { value: undefined, done: true };
```

Can pass values to next(): `const num = yield;`


```javascript
function* forever(num) {
	while (true) {
		num = yield 2 + num;
	}
}
```

```
function* outer() {
	yield 1;
	yield* inner(); 
	yield 2;
}
function* inner() {
	yield "a";
	yield "b":
}

outer.next() // 1
outer.next() // "a"
outer.next() // "b"
outer.next() // 2
```

Coroutines are a general control structure whereby control flow is cooperatively passed between two routines.

Allows thinking sequentially about async code.

```
function idle() {
	yield* bounce;
	yield* moveLeft;
	yield* moveRight;
}
```

Showed how to write game loop with generators/coroutines with event handling.

Code: https://github.com/jcreighton/tamogotchi

**TODO**: learn more about coroutines

## Konstantin Raev - "Hitting perf goals for the biggest react native app at facebook"

Goal: making Facebook Marketplace load faster.

Uses pre-built react native binaries - no 30 minute compiles.

Hiring is easier with react native. Less than 5% marketplace engs are Android/iOS devs, others are JS devs.

Performance of react-native apps:

* For every 100ms improvement, 0.3% engagement growth and 0.6% drop in abandons

Benchmarking on average android device. Started at 3.5s Goal: 1s.

Startup performance principles: measure, see if it's part of the critical path, if not async it (?)

Find slow bits with chrome devtools perf tools.

Techniques for making it faster:

* Fetch network data in parallel with RN startup
  * Problem with using Graphql: can't do network requests before react native is started up, because the Graphql client is written in JS.
* Update JS VM
  * Use latest JSC
* Optimize bundle
  * Problem with having a single bundle file: unpacking, disk IO. React native actually uses separate JS files nad uses RAM bundles to only fetch needed files.
  * Inline requires: if a component does something expensive on initialization, can use old `require` to pull it in. Can use `transform: { inlineRequres: true }` to do this automatically.
* Optimize react code
  * Avoid multiple render() calls, delay unnecessary initialization, use less component layers
* Optimize for perception
  * Delay heavy components. RN doesn't have react-fiber yet which helps prioritize work. Use `-onInitialLoadLayout()` callback, which executes `setTimeout(() => this.setState({ renderExpensiveHeader: true }, 0)`.
  * Create lightweight version within 200ms, load the heavy view in background, destroy lightweight view with a fadeout animation.


## Emily Kearney - "Navigating Unconscious Bias"

Good things:

* She told us her own biases when looking at an image of two people at a monitor, felt more relatable instead of judgmental
* Did a cartoon example
* Had realistic types of good responses, not all harsh
* Non judgemental, science based approach

## Trish Ang - "How to fail at accessibility"

At Slack, accessbility bugs are broken functionality and product blockers.

Testing accessibility categories:

* Color constrast
  * Info is understandable and perceivable
  * Use color contrast analyzers
* UI zoom
  * Slack designers provide mockups for all levels of zoom
* Keyboard interaction
  * Keyboard only navigation using tab/enter/shift/tab/esc
  * Slack's keyboard shortcuts command panel
  * Blue focus ring
* Screenreader support
  * On mac, Accessibility -> Enable VoiceOver, to see what its like
  * Plays an example of a screenreader reading Facebook (interesting!)

Building for accessible experiences:

* Provide clean, semantic HTML with aria labels
* For a combobox, need to nest the text input under a `<Select>` along with the possible options
  * Can use e.g. aria-activedescendant to specify hierarchy

How to prevent bugs with process:

* Did a color audit to reduce 136 -> 16 colors, and added a color linter to prevent one-off colors
* Centralized component library which is accessible by default
* Consider accessibility as early on as possible in the process
* Has internal QA team, and uses 3rd party "Ultra testing" to conduct audits



## Garth Henson - "Where did all my servers go?"

An intro to serverless application architecture.

* IaaS = "assemble before deploying", AWS EC2
* SaaS = "buy don't deploy", Stripe, Mailchimp, etc
* Serverless FaaS = AWS lambda, google cloud functions, etc
* Serverless BaaS = Google firebase, dynamodb, etc
* PaaS = ...

Benefits:

* Cost is key driver of serverless adoption. Pay-per-use billing.
* Built to scale
* Reliability - depends on the provider's SLA

> "The most common currency to pay for benefits is complxity."

Things we need to be aware of:

* Handling eventual consistency
  * When you put an object into an S3 bucket, it might not be ready to read right away. Needs to replicate across regions, etc. Now this has to be manually managed in application.
* Handling asynchronicity
* Latency
* Fault tolerance
* Managing APIs and messaging schemas
* Rolling upgrades

Need to evaluate ROI to determine if serverless is worth it.

**Serverless toolbox (AWS):**

* Route 53 - DNS resolution
* API gateway - authorization, API registration and definition
* Lambda function - reusable stateless single responsibility business logic. 5mb request payload limit.
* Amazon S3 - object store, eventual consistency
* DynamoDB - fast flexible noSQL
* SQS - fully managed message queuing

Example: add oauth-style authentication to an existing API. Used API gateway.


## Thais Correia - "GraphQL, the domain way"

Domain-driven development, five strategies:

1. Finding the important parts of the problem
  * Example: solving the problem of 20% of interviewers canceling in less than 24 hours, and coordinators booking other interviewers last minute. Should try to fix the latter.
2. Creating a model that solves that problem
  * 
	    type Interview {
	    	id: String!
	    	candidate: Candidate
	    	endTime: DateTime!
	    	interviewer: Interviewer!
	    	invite: InterviewInvite!
	    	status: InterviewStatusEnum!
	    	...
	    }
	* Different from database model in that it needs to think about the needs of the frontend. Avoid just replicating the DB schema. For instance, instead of returning foreign key ids, return nested objects (interviews array).
3. Collaborate to improve your initial model
  * Talk to domain experts - e.g. recruiters in this case
  * Only use 1 word for a specific concept
  * Stay away from overloaded technical terms (like service, manager, etc)
  * Create and maintain a glossary of terms
  * Use shared language terms everywhere
  * Periodically refactor codebase to reflect terminology
4. Separate domain logic from infrastructure logic
5. Document changes


## Jessica Lord - "Building up the electron project: team and community engineering"

Started in 2015 with atom-shell, which allowed targeting all platforms. atom-shell had one maintainer with bus factor of 1. Then VScode built on top of atom-shell, so they decided to rename atom-shell -> Electron. (an electron is part of an atom yoooo)

Jessica asked to focus on Electron, but was denied. She persisted and got to spend her full time on Electron.

First things first: documentation

* Static sites FTW - see JAMstack. Single source of truth - docs live in the repo. **Created markdown styleguide**.
* Get people up and running quickly with Electron.
* Didn't want to create `electron init` scaffolding like `rails init`, because it's too overwhelming and too prescribed. Instead, did Electron Quick Start, which you clone/install/run.
* Prioritize the education of devs who didn't yet realize what they can do. Created Electron API demos app, which showed what you can do with Electron with sample code. Diagrammed folder structure with how files relate.

Electron community and userland. Slack had different needs than Atom, contributed back?

Community engineering = how people understand and experience a system. Putting new developers first.

Simplest explanation of electrion: jlord.us/essential-electron