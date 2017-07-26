#### The question is, do you need stock charts?

If no, use the `react-jsx-highcharts` package, this includes only Highcharts components. It has a peer dependency on `highcharts`.

If **yes**, use the `react-jsx-highstock` package, this includes **both** Highcharts components and Highstock components. It has a peer dependency on `highstock-release`.

`react-jsx-highstock` exposes everything in the `react-jsx-highcharts` package, so allow you to build both types of charts.