React JSX Highcharts provides multiple components for all the different series types. However these are only convenient helper components for `<Series />`

**Note** Requires an [[id prop|id-props-(important!)]]

**Note** In the vast majority of cases, a series should be wrapped in an [[Axis|Axes]] component.

Currently React JSX Highcharts provides...
`AreaRangeSeries`, `AreaSeries`, `AreaSplineRangeSeries`, `AreaSplineSeries`, `BarSeries`, `BoxPlotSeries`, `BubbleSeries`, `CandlestickSeries`, `ColumnRangeSeries`, `ColumnSeries`, `ErrorBarSeries`, `FlagSeries`, `FunnelSeries`, `LineSeries`, `OHLCSeries`, `PieSeries`, `PolygonSeries`, `PyramidSeries`, `ScatterSeries`, `SeriesProvider`, `SplineSeries` and `WaterfallSeries`. 

If you find the series component you need is missing you can use the `Series` directly `<Series type="someType" id="a" />`

### Navigator series (Highstock)
React JSX Highcharts provides a helper component for rendering a series in the navigator - `<Navigator.Series />`

**Note** Requires a **`seriesId`** prop, which refers to the Series `id`

#### Example
```jsx
<YAxis id="price">
  <YAxis.Title>Price</YAxis.Title>
  <AreaSplineSeries id="profit" name="Profit" data={data} />
</YAxis>

<Navigator>
  <Navigator.Series seriesId="profit" />
</Navigator>
```