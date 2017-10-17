React JSX Highcharts exposes powerful [Higher Order Components](https://facebook.github.io/react/docs/higher-order-components.html) that allow you to create your own components that interact with the chart instance.

These are:
* `withHighcharts`
* `provideChart`
* `provideAxis`
* `provideSeries`

These components inject functions into your component via props, that allow you to interact with the Highcharts chart instance directly.

### `withHighcharts` (version 2.0.0+)
This is the only required HOC for normal usage, this is used to inject the Highcharts global into your chart. This allows you to modify the Highcharts global with custom functionality, or use a specific import path for Highcharts - for instance to use Highcharts in "styled mode" ([example](https://whawker.github.io/react-jsx-highcharts/examples/StyleByCSS/index.html))

This HOC can be used at the component level, or the application root to provide your Chart components with a Highcharts object to interact with.

#### Example 1 - Component Level
```jsx
import { withHighcharts, HighchartsChart, Chart, /* etc... */ } from 'react-jsx-highcharts';
import Highcharts from 'highcharts/js/highcharts'; // Highcharts styled mode

const MyChart = ({ data }) => (
  <HighchartsChart>
    <Chart />
    // etc
  </HighchartsChart>
);
export default withHighcharts(MyChart, Highcharts);
```

#### Example 2 - At application root
```jsx
import { withHighcharts } from 'react-jsx-highcharts';
import Highcharts from 'highcharts/highstock'; // Highstock

const App = () => (
  <div>
    <Header />
    // etc
  </div>
);
export default withHighcharts(App, Highcharts);
```

This HOC injects the following props:
* `getHighcharts` - Returns the Highcharts global, provided via with `withHighcharts`.

### `provideChart`
This HOC injects the following props:
* `getChart` - Returns the Highcharts chart instance
* `getChartType` - Returns `chart` or `stockChart` depending on the whether the chart is a Highcharts chart, or Highstock chart

It also exposes Highcharts Chart methods directly **properly scoped to the chart instance**
* `get` - The [`Chart.get`](http://api.highcharts.com/highcharts/Chart.get) method
* `update` - The [`Chart.update`](http://api.highcharts.com/highcharts/Chart.update) method
* `addAxis` - The [`Chart.addAxis`](http://api.highcharts.com/highcharts/Chart.addAxis) method
* `addSeries` - The [`Chart.addSeries`](http://api.highcharts.com/highcharts/Chart.addSeries) method
* `setTitle` - The [`Chart.setTitle`](http://api.highcharts.com/highcharts/Chart.setTitle) method

### `provideAxis`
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

### `provideSeries`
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

#### Example
See the [Custom Components example](https://whawker.github.io/react-jsx-highcharts/examples/CustomComponent/index.html) - taking note of the last line `provideAxis(DateRangePickers)`