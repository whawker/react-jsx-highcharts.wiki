# Highcharts error #17

If this occurs you likely need to add an extra Highcharts module to support the requested series type, this is *usually* Highcharts more.

```js
import Highcharts from 'highcharts';
import addHighchartsMore from 'highcharts/highcharts-more';

addHighchartsMore(Highcharts);
```
[Example here](https://github.com/whawker/react-jsx-highcharts-examples/blob/a8635b2e6f337b6d333cd4917b4c1cac554ed851/src/Combo/Combo.js#L2-L11)

Alternatively it may be the Heatmap, Treemap, Sankey, [or one of these](https://github.com/highcharts/highcharts/tree/master/js/modules) extra modules.

```js
import Highcharts from 'highcharts';
import addHeatmapModule from 'highcharts/modules/heatmap';
import addTreemapModule from 'highcharts/modules/treemap';

addHeatmapModule(Highcharts);
addTreemapModule(Highcharts);
```
[Example here](https://github.com/whawker/react-jsx-highcharts-examples/blob/a8635b2e6f337b6d333cd4917b4c1cac554ed851/src/TreemapDrilldown/TreemapDrilldown.js#L2-L13)