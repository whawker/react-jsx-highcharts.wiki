# `provideSeries`
**Note** A component wrapped with this HOC must be rendered with a `seriesId` prop - referring to the `id` of the series you wish to interact with.

This HOC injects a **single** prop
> `getSeries`

This is a _function_, **that returns an object**
```js
this.props.getSeries();
// Which returns an object with props
```

Object Property | Description | v2 Equivalent
--- | --- | ---
`object` | The Highcharts series instance | `this.props.getSeries`
`id` | The series ID string | _No equivalent_
`update` | The [update](https://api.highcharts.com/class-reference/Highcharts.Series#update) function | `this.props.update`
`remove` | The [remove](https://api.highcharts.com/class-reference/Highcharts.Series#remove) function | `this.props.remove`
`setData` | The [addPlotBand](https://api.highcharts.com/class-reference/Highcharts.Series#setData) function | `this.props.setData`
`setVisible` | The [removePlotBand](https://api.highcharts.com/class-reference/Highcharts.Series#setVisible) function | `this.props.setVisible`

The functions are bound to the series instance, to maintain default Highcharts behaviour