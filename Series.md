React JSX Highcharts provides multiple components for all the different series types. However these are only convenient helper components for `<Series />`

**Note** For v1 and v2 users, this requires an [[id prop|id-props-(important!)]]

**Note** In the vast majority of cases, a series should be wrapped in an [[Axis|Axes]] component.

Currently React JSX Highcharts provides [these series types](https://github.com/whawker/react-jsx-highcharts/blob/48c9a04fb115b33597f8f93e4f77f295241aa48f/packages/react-jsx-highcharts/src/index.js#L27-L63)

React JSX *Highstock* provides all of the above, and [these additional types](https://github.com/whawker/react-jsx-highcharts/blob/48c9a04fb115b33597f8f93e4f77f295241aa48f/packages/react-jsx-highstock/src/index.js#L11-L14)

React JSX *Highmaps* provides these [map series types](https://github.com/whawker/react-jsx-highcharts/blob/48c9a04fb115b33597f8f93e4f77f295241aa48f/packages/react-jsx-highmaps/src/index.js#L26-L30)

If you find the series component you need is missing you can use the `Series` directly `<Series type="someType" />`

#### Example
```jsx
<YAxis>
  <YAxis.Title>My Axis Title</YAxis.Title>
  <AreaSeries data={areaData} />
  <LineSeries data={lineData} />
  <SplineSeries data={splineData} /> 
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