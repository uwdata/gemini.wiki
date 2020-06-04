*This wiki is outdated so some of the content may not be aligned with the latest version of Gemini. @yhoonkim will update as soon as I finish his general exam.*

# _Gemini_: A Grammar and Recommender System for Animated Transitions
_Gemini_  is a declarative high-level grammar of animated transitions between Vega/Vega-Lite visualizations. Gemini is designed to be:

- __Expressive__ so that people/systems can easily try various animation designs.
- __Readable & Re-usable__ to facilitate editing/writing the animations.
- __Systematically Generatable__ to enable systems (or program) to animate.

## Related Tools of Animated Transitions
- D3: less declarative, higher expressivity, lower-level
- ggAnimate: less declarative, lower expressivity (fixed-encoding)
- dataClip: declarative (template-based), lower expressivity (template-based)

*Gemini wants to be higher-level than D3 while keeping more expressiveness than ggAnimate or dataClip.


## Playground with Some Examples!
- https://yhoonkim.github.io/gemini/editor/


***
## Overview of Gemini
```js
gemini.animate(
  sVis, // a Vega spec (JSON) of the start visualization
  eVis, // a Vega spec (JSON) of the end visualization
  {
    "timeline": block,
    "staggerings": [staggering, ...],
    "enumerators": [enumerator, ...]
  }
);
```

### `sVis` and `eVis`

Gemini animates the transitions between two Vega visualizations (`sVis` and `eVis`) provided by the first two arguments. All the differences are automatically derived from comparing these two visualizations.

### [Timeline](timeline)

Gemini conducts the animation by following `timeline`. It takes a block, which is a group of syncrhonized/concatenated steps or a single step.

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
Leveraging the declarativeness of Gemini grammar, the current version of Gemini library provides a basic animation design recommendation feature. It returns a set of Gemini specifications for the animated transition between the start and the end. You can start your animation design by taking and customizing one of the recommendations.
