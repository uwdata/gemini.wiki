# _Gemini_: A Grammar and Recommender System for Animated Transitions
_Gemini_ provides a declarative high-level grammar for the animated transitions and recommendations for the given transitions (= the start and end visualizations). We designed the Gemini grammar to be:

- __Expressive__ so that people/systems can easily try various animation designs.
- __Systematically Generatable__ to enable systems (or program) to animate.
- __Readable & Re-usable__ to facilitate editing/writing the animations.

## Playground with Some Examples!
- https://uwdata.github.io/gemini-editor/

***
## Overview of Gemini
```js
// First, make sure that Vega/Vega-Lite/Vega-Embed and Gemini are imported.

let anim = await gemini.animate(
  sVis, // a Vega spec (JSON) of the start visualization
  eVis, // a Vega spec (JSON) of the end visualization
  gemSpec // a Gemini spec (JSON) 
);
//The start visualization should be embedded in the SVG format to play the animation.
await vegaEmbed(targetElm, sVis, {renderer: "svg"});
await anim.play(targetElm);
```

### The Gemini Grammar
```js
{
  "timeline": block,
  "staggerings": [ ... ],
  "enumerators": [ ... ],
  "totalDuration": __number__ // optional
}
```

### [Timeline & Block](timeline-&-block)

Gemini conducts the animation by following the `timeline`. It takes a block, which is a group of synchronized/concatenated steps or a single step.

### [Step](step)

Steps compose the whole transitions. Each of them represents the _change_ of the graphic _component_ (e.g., axis, legends, and data marks) with _timing_ (e.g., duration, delay).

### [Staggering](staggering)

Gemini allows controlling the timing of the individual marks by the staggering technique. It can be used to limit the number of changing marks to reduce the overlaps between them or to group the movements of the marks by data fields.

### [Enumerator](enumerator)

Gemini can repeat some part of the timeline with enumerated filtering values by specifying the enumerator.

## [Recommendation](recommendation)
```js
const recommendations = gemini.recommend(
  sVis, 
  eVis, 
  options
);

console.log(recommendations.gemSpecs)
```
Leveraging the declarative-ness of the Gemini grammar, Gemini recommend animation designs for a given transition (start and end Vega visualizations) and user-specified options. The recommendation is a set of Gemini specifications so that animation authors can start their authoring by taking and customizing one of the recommendations.
