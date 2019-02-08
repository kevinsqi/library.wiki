# JSConf Hawaii 2019

## 1. Kyle Oba - "HI && AI"

Talked about facial recognition art project run at a museum.

Face feature detection: kylemcdonald.github.io/cv-examples/FaceTracking

Can compare similarity of, say, humans, to arbitrary art pieces - by running deep convnet on image, stripping out final labeling layer, taking the multidimensional vector and doing PCA analysis to turn it into a comparison in 2D space.

## 2. Visnu - "How to cheat at life with Javascript, computer vision, and augmented reality"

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

**TODO**: Find source code

## 3. James Halliday - "Offline P2P mapping"

Peer to peer mapping tool for indiginous groups. Had considerations for places with scarce internet and decentralized infrastructure.

## 4. Andres Cuervo - "The immersive web in 2019"

Survey of VR and AR technologies

* "Progressive WebXR" - equivalent to progressive enhancement, for AR + VR.
* A-frame
* React 360
* 8th Wall (WebAR)
* WebXR device API spec came out recently

## 5. Olivia Jack - "The browser as a modular, networked video synthesizer"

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

## 6. Anna Watt - "Collaborative remote design working sessions"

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


## 7. Willian Martins - "Back to the future of JS II: Beyond what we can foresee"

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
* 