**Uncaught TypeError: stockChart is not a function**

You are probably importing High*charts* rather than High*stock*. Change you Highcharts import to...

```js
import Highcharts from 'highcharts/highstock';
```