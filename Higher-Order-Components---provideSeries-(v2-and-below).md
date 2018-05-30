# `provideSeries` (v2 and below)
**Note** A component wrapped with this HOC must be rendered with a `seriesId` prop - referring to the `id` of the series you wish to interact with.

This HOC injects the following props:
* `getSeries` - Returns the Highcharts series instance
* `getChart` - Returns the Highcharts chart instance
* `get` - The [`Chart.get`](http://api.highcharts.com/highcharts/Chart.get) method, properly scoped to the chart instance

It also exposes Highcharts Series methods directly **properly scoped to the *series* instance**
* `update` - The [`Series.update`](http://api.highcharts.com/highcharts/Series.update) method
* `remove` - The [`Series.remove`](http://api.highcharts.com/highcharts/Series.remove) method
* `setData` - The [`Series.setData`](http://api.highcharts.com/highcharts/Series.setData) method
* `setVisible` - The [`Series.setVisible`](http://api.highcharts.com/highcharts/Series.setVisible) method
