# `provideAxis`
**Note** A component wrapped with this HOC must be rendered with an `axisId` prop - referring to the `id` of the axis you wish to interact with.

This HOC injects a **single** prop
> `getAxis`

This is a _function_, **that returns an object**
```js
this.props.getAxis();
// Which returns an object with props
```

Object Property | Description
--- | ---
`object` | The Highcharts axis instance
`id` | The axis ID string
`type` | The axis type string (`xAxis`, `yAxis`, `zAxis`)
`update` | The [update](https://api.highcharts.com/class-reference/Highcharts.Axis#update) function
`remove` | The [remove](https://api.highcharts.com/class-reference/Highcharts.Axis#remove) function
`addPlotBand` | The [addPlotBand](https://api.highcharts.com/class-reference/Highcharts.Axis#addPlotBand) function
`removePlotBand` | The [removePlotBand](https://api.highcharts.com/class-reference/Highcharts.Axis#removePlotBand) function
`addPlotLine` | The [addPlotLine](https://api.highcharts.com/class-reference/Highcharts.Axis#addPlotLine) function
`removePlotLine` | The [removePlotLine](https://api.highcharts.com/class-reference/Highcharts.Axis#removePlotLine) function
`getExtremes` | The [getExtremes](https://api.highcharts.com/class-reference/Highcharts.Axis#getExtremes) function
`setExtremes` | The [setExtremes](https://api.highcharts.com/class-reference/Highcharts.Axis#setExtremes) function
`setTitle` | The [setTitle](https://api.highcharts.com/class-reference/Highcharts.Axis#setTitle) function

The functions are bound to the axis instance, to maintain default Highcharts behaviour