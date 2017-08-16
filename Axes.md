React JSX Highcharts supports X, Y and Z axes via it's `<XAxis />`, `<YAxis />` and `<ZAxis />` components.

#### `<YAxis />`
**Note**: Requires an [[id prop|id-props-(important!)]]

Just like [Highcharts](http://api.highcharts.com/highcharts/yAxis.type), defaults to type `linear`, if no type provided.

#### `<XAxis />`
**Note**: Has a default `id` of `xAxis`

Has a different default `type` depending on chart context - the same behaviour has Highcharts/Highstock
* When contained in a `<HighchartsChart />`, defaults to type `linear`.
* When contained in a `<HighchartsStockChart/>`, defaults to type `datetime`.

#### `<ZAxis />`
**Note**: has a default `id` of `zAxis` that *cannot* be overridden (as you can only have one Z axis)

Just like [Highcharts](http://api.highcharts.com/highcharts/zAxis.type), defaults to type `linear`, if no type provided.

#### Axis Titles
Via the `<XAxis.Title />`, `<YAxis.Title />` and `<ZAxis.Title />` components.
These are helper components for passing [title configuration](http://api.highcharts.com/highcharts/xAxis.title), except the `text` prop is inferred from React's special `children` prop.

#### Note
Events are passed as *onEventName*, rather than passing an `events` object.

#### Example usage
```jsx
<XAxis onAfterSetExtremes={this.handleAfterSetExtremes}>
  <XAxis.Title>Time</XAxis.Title>
</XAxis>

<YAxis id="price">
  <YAxis.Title>Price</YAxis.Title>
  <AreaSplineSeries id="profit" name="Profit" data={data1} />
</YAxis>

<YAxis id="social" opposite>
  <YAxis.Title align="high" rotation={0}>Social Buzz</YAxis.Title>
  <SplineSeries id="twitter" name="Twitter mentions" data={data2} />
</YAxis>
```