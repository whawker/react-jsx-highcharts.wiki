For the features not currently "supported" by React JSX Highcharts, you can still pass them as props to the main `<HighchartsChart />` or `<HighchartsStockChart />`.

For example, there is no specific React component for [`plotOptions`](http://api.highcharts.com/highcharts/plotOptions) but you can pass a prop called `plotOptions` containing the appropriate JSON configuration to the Chart directly

```jsx
const plotOptions = {
  series: {
    dataLabels: {
      enabled: true,
      format: '<b>{point.name}</b> ({point.y:,.0f})',
      softConnector: true
    },
    center: ['40%', '50%'],
    neckWidth: '30%',
    neckHeight: '25%',
    width: '80%'
  }
};

<HighchartsChart plotOptions={plotOptions}>
  // etc
</HighchartsChart>
```

#### Supported configuration options (as React components)
##### Highcharts
* [`chart`](http://api.highcharts.com/highcharts/chart) via `<Chart />`
* [`credits`](http://api.highcharts.com/highcharts/credits) via `<Credits />`
* [`legend`](http://api.highcharts.com/highcharts/legend) via `<Legend />`
* [`series`](http://api.highcharts.com/highcharts/series) see [[Series|Series]]
* [`subtitle`](http://api.highcharts.com/highcharts/subtitle) via `<Subtitle />`
* [`title`](http://api.highcharts.com/highcharts/title) via `<Title />`
* [`tooltip`](http://api.highcharts.com/highcharts/tooltip) via `<Tooltip />`
* [`xAxis`](http://api.highcharts.com/highcharts/xAxis), [`yAxis`](http://api.highcharts.com/highcharts/yAxis) and [`zAxis`](http://api.highcharts.com/highcharts/zAxis) see [[Axes|Axes]]
* [`plotBands`](http://api.highcharts.com/highcharts/xAxis.plotBands) via `<PlotBand />` - must be a child of the appropriate axis
* [`plotLines`](http://api.highcharts.com/highcharts/xAxis.plotLines) via `<PlotLine />` - must be a child of the appropriate axis

##### Highstock
* All of the above plus....
* [`navigator`](http://api.highcharts.com/highstock/navigator) via `<Navigator />`
* [`rangeSelector`](http://api.highcharts.com/highstock/rangeSelector) via `<RangeSelector />`
* [`scrollbar`](http://api.highcharts.com/highstock/scrollbar) via `<Scrollbar />`

##### Highmaps
* [`chart`](http://api.highcharts.com/highmaps/chart) via `<Chart />`
* [`credits`](http://api.highcharts.com/highmaps/credits) via `<Credits />`
* [`legend`](http://api.highcharts.com/highmaps/legend) via `<Legend />`
* [`series`](http://api.highcharts.com/highmaps/series) see [[Series|Series]]
* [`subtitle`](http://api.highcharts.com/highmaps/subtitle) via `<Subtitle />`
* [`title`](http://api.highcharts.com/highmaps/title) via `<Title />`
* [`tooltip`](http://api.highcharts.com/highmaps/tooltip) via `<Tooltip />`
* [`mapNavigation`](http://api.highcharts.com/highmaps/mapNavigation) via `<MapNavigation>`
* [`mapNavigation`](http://api.highcharts.com/highmaps/mapNavigation) via `<MapNavigation>`
* [`xAxis`](http://api.highcharts.com/highmaps/xAxis) and [`yAxis`](http://api.highcharts.com/highmaps/yAxis) see [[Axes|Axes]]