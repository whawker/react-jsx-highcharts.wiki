# `provideChart` (v2 and below)
This HOC injects the following props:
* `getChart` - Returns the Highcharts chart instance
* `getChartType` - Returns `chart` or `stockChart` depending on the whether the chart is a Highcharts chart, or Highstock chart

It also exposes Highcharts Chart methods directly **properly scoped to the chart instance**
* `get` - The [`Chart.get`](http://api.highcharts.com/highcharts/Chart.get) method
* `update` - The [`Chart.update`](http://api.highcharts.com/highcharts/Chart.update) method
* `addAxis` - The [`Chart.addAxis`](http://api.highcharts.com/highcharts/Chart.addAxis) method
* `addSeries` - The [`Chart.addSeries`](http://api.highcharts.com/highcharts/Chart.addSeries) method
* `setTitle` - The [`Chart.setTitle`](http://api.highcharts.com/highcharts/Chart.setTitle) method
