# `provideSeries`
**Note** A component wrapped with this HOC must be rendered with a `seriesId` prop - referring to the `id` of the series you wish to interact with.

This HOC injects a **single** prop
> `getSeries`

This is a _function_, **that returns an object**
```js
this.props.getSeries();
// Which returns an object with props
```

Object Property | Description
--- | ---
`object` | The Highcharts series instance
`id` | The series ID string
`type` | The series type string
`update` | The [update](https://api.highcharts.com/class-reference/Highcharts.Series#update) function
`remove` | The [remove](https://api.highcharts.com/class-reference/Highcharts.Series#remove) function
`setData` | The [addPlotBand](https://api.highcharts.com/class-reference/Highcharts.Series#setData) function
`setVisible` | The [removePlotBand](https://api.highcharts.com/class-reference/Highcharts.Series#setVisible) function

The functions are bound to the series instance, to maintain default Highcharts behaviour