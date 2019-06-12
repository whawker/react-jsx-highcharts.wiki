# `provideChart`

This HOC injects a **single** prop
> `getChart`

This is a _function_, **that returns an object**
```js
this.props.getChart();
// Which returns an object with props
```

Object Property | Description
--- | ---
`object` | The Highcharts chart instance
`type` | The type of chart, either 'chart' or 'stockChart'
`get` | The [get](https://api.highcharts.com/class-reference/Highcharts.Chart#get) function
`addAxis` | The [addAxis](https://api.highcharts.com/class-reference/Highcharts.Chart#addAxis) function
`addSeries` | The [addSeries](https://api.highcharts.com/class-reference/Highcharts.Chart#addSeries) function
`setTitle` | The [setTitle](https://api.highcharts.com/class-reference/Highcharts.Chart#setTitle) function
`showLoading` | The [showLoading](https://api.highcharts.com/class-reference/Highcharts.Chart#showLoading) function
`hideLoading` | The [hideLoading](https://api.highcharts.com/class-reference/Highcharts.Chart#hideLoading) function
`setSize`  | (Added 3.6.0) The [setSize](https://api.highcharts.com/class-reference/Highcharts.Chart#setSize) function

The functions are bound to the chart instance, to maintain default Highcharts behaviour
