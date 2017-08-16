React JSX Highcharts provides multiple components for all the different series types. However these are only convenient helper components for `<Series />`

**Note** Requires an [[id prop|id-props-(important!)]]

**Note** In the vast majority of cases, a series should be wrapped in an [[Axis|Axes]] component.

Currently React JSX Highcharts provides...
`AreaRangeSeries`, `AreaSeries`, `AreaSplineRangeSeries`, `AreaSplineSeries`, `BarSeries`, `BoxPlotSeries`, `BubbleSeries`, `CandlestickSeries`, `ColumnRangeSeries`, `ColumnSeries`, `ErrorBarSeries`, `FlagSeries`, `FunnelSeries`, `LineSeries`, `OHLCSeries`, `PieSeries`, `PolygonSeries`, `PyramidSeries`, `ScatterSeries`, `SeriesProvider`, `SplineSeries`, `TreemapSeries` and `WaterfallSeries`. 

If you find the series component you need is missing you can use the `Series` directly `<Series type="someType" id="a" />`

#### Example
```jsx
<YAxis id="number">
  <YAxis.Title>My Axis Title</YAxis.Title>
  <AreaSeries id="my-area" data={areaData} />
  <LineSeries id="my-line" data={lineData} />
  <SplineSeries id="my-spline" data={splineData} /> 
</YAxis>
```

### Updating a series
React JSX Highcharts attempts to be intelligent about which series update method it uses, only using the expensive [`Series.update`](http://api.highcharts.com/highcharts/Series.update) when no other alternative is available.

For example:
* When the `data` prop is modified, the [`setData`](http://api.highcharts.com/highcharts/Series.setData) method is used
* When the `visible` prop is modified, the [`setVisible`](http://api.highcharts.com/highcharts/Series.setVisible) method is used

**Note** be aware that as your `data` object is passed by reference, **you must clone** your data before modifying it, otherwise React will think it has not changed, and will not re-render.

#### Example - adding a data point and cloning
```js
const addDataPoint = (data, pointToAdd) => {
  const newData = data.slice(0); // Clone data array
  newData.push(pointToAdd);
  return newData;
};
```