# The Gemini Grammar
_Gemini_ provides a declarative high-level grammar for the animated transitions. We designed the Gemini grammar to be:

- __Expressive__ so that people/systems can easily try various animation designs.
- __Systematically Generatable__ to enable systems (or program) to animate.
- __Readable & Re-usable__ to facilitate editing/writing the animations.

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
