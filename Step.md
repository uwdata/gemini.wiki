# Step

```js
let step = {
  "component": { ... }, 
  "change": { ... }, //default: change all from the start state to the end state)
  "timing": { ... }, 
  "enumerator": enumeratorName //optional
}
```
Steps are units composing the whole transitions. Each of them represents the _change_ of the graphic _component_ (e.g., axis, legends, and data marks) with _timing_ (e.g., duration, delay). 

A step can specify [`enumerator`](enumerator) to repeat with new filtering values. It takes `name` (string) of the corresponding enumerator of `enumerators`. 

## Component
```js
let step = {
  "component": { "__marktype__": "name"}, //or a string
  ...
}
```
Steps refer to the graphic elements through `component`. It takes an object which has a key as the role of the referring mark (e.g., `"mark"`, `"axis"`, `"legend"`), and its value as the unique name of the mark, which corresponds to the name of each Vega component.

There are two special components: _view_ (`{component: "view"}`) and _pause_ (`{component: "pause"}`). View is to control the size of the view, and pause is a dummy that do nothing but spends time to give a pause between steps.


## Change

```js
let step = {
  ...
  "change": {
    "data": { ... },
    "encode": { ... },
    "scale": { ... },
    "marktype": true, // or false
    "signal": [ ... ]
  }

}
```

| Property  | Type | Description |
| ------ | ----------- | ------ |
| `data` | Object | See [Data](#data) Subsection |
| `encode` | Object | See [Encode](#encode) Subsection |
| `scale`| Object / Bool / Array | See [Scale](#scale) Subsection |
| `marktype`| Bool | Change the marktype of the components. Unspecified `marktype` will use the default (`true`) values.  |
| `signal`| Bool / Array | Change the signals used in the encoding of the marks. `false` will change none of the signals. `true` is the default which will change every signal. |

| `sameDomain` | Bool | _(Only work with `axis` components.)_ `true`/`false` indicates that the domain unit of the axis will be the same/different. If the domain unit is the same, the axis will be animated to change its scale gradually. If not, it will be animated by fading out and in. |

### Data

```js
let data = {
  "keys": [ "field1", "field2", ... ],
  "enter": true, // default: true
  "exit": true, // default: true
  "update": true, // default: true
}
// when using the defaults, it is the same as the below:
data = [ "field1", "field2", ... ]
```
_(Only work with `mark` components.)_ Control the data changes of mark components. When data change, Gemini join the corresponding data sets and return into three sets (same as D3): enter (inserted data), exit (removed data), and update.

| Property  | Type | Description |
| ------ | ----------- | ------ |
| `keys` | String[] | Unless the data are aggregated, grouped by (like line charts), it requires keys joining old and new data as an array of data fields. The default is: aggregated/grouped -> the groupby fields, otherwise -> index.|
| `enter`/`exit`/`update` | Bool | `true` (default) allows `enter`/`exit`/`update`. `false` ignores it.  |


### Encode
```js
let encode ={
  "update": {
    "x": { ... },
    ...
  },
  "enter": { ... },
  "exit": { ... }
}
```

`encode` allows to _(manually)_ set the encoding of the graphic objects for the enter/exit/update data. Each selection can take an encode object (same as Vega [marks](https://vega.github.io/vega/docs/marks/#mark-encoding-sets), [axes](https://vega.github.io/vega/docs/axes/) and [legends](https://vega.github.io/vega/docs/legends/)) which specifies the following visual property of the corresponding marks. If unspecified, it will interpolate the properties to the end visualization. If `false` is assigned, it will apply the encoding of the start visualization.

Only `enter` set can take `initial` property to manually set the initial value of the newly entered data. If it is not specified, Gemini will use default initial values.

Here is an example step that interpolates the newly introduced marks' `x` attribute from 0 to its final values while fading in (increasing `opacity` by the default).
```js
let step = {
  "component": {"mark": "a_mark"},
  "change": {
    "data": ["id"],
    "encode": {
      "enter": {
        "initial": {"x": {"value": 0}}
      }
    }
  }
}
```
#### Default Values
- `update`: The defaults are the values from the start and the end visualizations.
- `enter`, `end`: The default are the same as the `update` except for `opacity`. The `exit.opacity` and `enter.initial.opacity` is `{"value": 0}`.

### Scale

Change the scales of the marks. It takes the names of the scales to change. `false` will prevent the change. `true` is the default that will change all the scales that are applied.

## Timing

```js
let step = {
  ...
  "timing": {
    "duration": ...,
    "delay": ...,
    "staggering": ...,
    "ease": ...
  }
}
```

| Property  | Type | Description |
| ------ | ----------- | ------ |
| `duration` | Number / Object | _(Required)_ The duration of the step. It can be a number (milliseconds) or an object specifying the ratio to `totalDuration` in the root. (e.g., `{"ratio": 0.3}`) |
| `delay` | Number / Object | The duration of the step. It can be a number (milliseconds) or an object specifying the ratio to `totalDuration` in the root. (e.g., `{"ratio": 0.3}`) Default is 0.|
| `ease` | String | Name of the ease function. The default is `"cubic"`. (see https://github.com/d3/d3-ease) |
| `staggering` | String | Stagger the changes of the marks. It takes `name` (string) of the corresponding staggering object in `staggerings`. |

