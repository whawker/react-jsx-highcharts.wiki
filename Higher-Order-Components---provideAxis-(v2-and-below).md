# `provideAxis` (v2 and below)
**Note** A component wrapped with this HOC must be rendered with an `axisId` prop - referring to the `id` of the axis you wish to interact with.

This HOC injects the following props:
* `getAxis` - Returns the Highcharts axis instance
* `getChart` - Returns the Highcharts chart instance
* `get` - The [`Chart.get`](http://api.highcharts.com/highcharts/Chart.get) method, properly scoped to the chart instance

It also exposes Highcharts Axis methods directly **properly scoped to the *axis* instance**
* `update` - The [`Axis.update`](http://api.highcharts.com/highcharts/Axis.update) method
* `remove` - The [`Axis.remove`](http://api.highcharts.com/highcharts/Axis.remove) method
* `getExtremes` - The [`Axis.getExtremes`](http://api.highcharts.com/highcharts/Axis.getExtremes) method
* `setExtremes` - The [`Axis.setExtremes`](http://api.highcharts.com/highcharts/Axis.setExtremes) method
* `addPlotBand` - The [`Axis.addPlotBand`](http://api.highcharts.com/highcharts/Axis.addPlotBand) method
* `addPlotLine` - The [`Axis.addPlotLine`](http://api.highcharts.com/highcharts/Axis.addPlotLine) method
* `removePlotBand` - The [`Axis.removePlotBand`](http://api.highcharts.com/highcharts/Axis.removePlotBand) method
* `removePlotLine` - The [`Axis.removePlotLine`](http://api.highcharts.com/highcharts/Axis.removePlotLine) method
