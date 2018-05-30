# The Newspaper Headline
For the vast majority of cases, **if your chart works in v2 of React JSX Highcharts it should work in v3 without any required changes**.

_**Cheers from the crowd, until someone pipes up...**_

> What about the _minority_ of cases then?
### Dropped React 15 support
v3 is built on top of the new Context API added in [React 16.3](https://reactjs.org/blog/2018/03/29/react-v-16-3.html#official-context-api), using the fantastic [create-react-context](https://www.npmjs.com/package/create-react-context) polyfill for previous React 16 versions.

While polyfills for React 15 exist, I want to minimise the amount of use cases supported, at least until I get some help maintaining from the community :pray: 

### Updates to the Higher Order components (Providers)
React JSX Highcharts provides an advanced set of higher order components, that inject Highcharts functions into a component to allow them to interact with the chart instance

The vast amount of users don't seem to be using these advance features, so most users will be fine.

#### `provideChart` HOC changes
In v2, this HOC injected the props
> `get`, `update`, `addAxis`, `addSeries`, `setTitle`, `showLoading`, `hideLoading` `getChart` and `getChartType`

In **v3**, this HOC injects a **single** prop
> `getChart`

This is a _function_, **that returns an object**
```js
this.props.getChart();
// Which returns an object with props
```

Object Property | Description | v2 Equivalent
--- | --- | ---
`object` | The Highcharts chart instance | `this.props.getChart`
`type` | The type of chart, either 'chart' or 'stockChart' | `this.props.getChartType`
`get` | The [get](https://api.highcharts.com/class-reference/Highcharts.Chart#get) function | `this.props.get`
`addAxis` | The [addAxis](https://api.highcharts.com/class-reference/Highcharts.Chart#addAxis) function | `this.props.addAxis`
`addSeries` | The [addSeries](https://api.highcharts.com/class-reference/Highcharts.Chart#addSeries) function | `this.props.addSeries`
`setTitle` | The [setTitle](https://api.highcharts.com/class-reference/Highcharts.Chart#setTitle) function | `this.props.setTitle`
`showLoading` | The [showLoading](https://api.highcharts.com/class-reference/Highcharts.Chart#showLoading) function | `this.props.showLoading`
`hideLoading` | The [hideLoading](https://api.highcharts.com/class-reference/Highcharts.Chart#hideLoading) function | `this.props.hideLoading`


#### `provideAxis` HOC changes
In v2, this HOC injected the props
> `update`, `remove`, `addPlotBand`, `removePlotBand`, `addPlotLine`, `removePlotLine` `getExtremes`, `setExtremes`, `setTitle` and `getAxis`

In **v3**, this HOC injects a **single** prop
> `getAxis`

This is a _function_, **that returns an object**
```js
this.props.getAxis();
// Which returns an object with props
```

Object Property | Description | v2 Equivalent
--- | --- | ---
`object` | The Highcharts axis instance | `this.props.getAxis`
`id` | The axis ID string | _No equivalent_
`type` | The axis type string (`xAxis`, `yAxis`, `zAxis`) | _No equivalent_
`update` | The [update](https://api.highcharts.com/class-reference/Highcharts.Axis#update) function | `this.props.update`
`remove` | The [remove](https://api.highcharts.com/class-reference/Highcharts.Axis#remove) function | `this.props.remove`
`addPlotBand` | The [addPlotBand](https://api.highcharts.com/class-reference/Highcharts.Axis#addPlotBand) function | `this.props.addPlotBand`
`removePlotBand` | The [removePlotBand](https://api.highcharts.com/class-reference/Highcharts.Axis#removePlotBand) function | `this.props.removePlotBand`
`addPlotLine` | The [addPlotLine](https://api.highcharts.com/class-reference/Highcharts.Axis#addPlotLine) function | `this.props.addPlotLine`
`removePlotLine` | The [removePlotLine](https://api.highcharts.com/class-reference/Highcharts.Axis#removePlotLine) function | `this.props.removePlotLine`
`getExtremes` | The [getExtremes](https://api.highcharts.com/class-reference/Highcharts.Axis#getExtremes) function | `this.props.getExtremes`
`setExtremes` | The [setExtremes](https://api.highcharts.com/class-reference/Highcharts.Axis#setExtremes) function | `this.props.setExtremes`
`setTitle` | The [setTitle](https://api.highcharts.com/class-reference/Highcharts.Axis#setTitle) function | `this.props.setTitle`


#### `provideSeries` HOC changes
In v2, this HOC injected the props
> `update`, `remove`, `setData`, `setVisible` and `getSeries`

In **v3**, this HOC injects a **single** prop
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
`type` | The series type string | _No equivalent_
`update` | The [update](https://api.highcharts.com/class-reference/Highcharts.Series#update) function | `this.props.update`
`remove` | The [remove](https://api.highcharts.com/class-reference/Highcharts.Series#remove) function | `this.props.remove`
`setData` | The [addPlotBand](https://api.highcharts.com/class-reference/Highcharts.Series#setData) function | `this.props.setData`
`setVisible` | The [removePlotBand](https://api.highcharts.com/class-reference/Highcharts.Series#setVisible) function | `this.props.setVisible`
