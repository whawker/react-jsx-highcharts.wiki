> ⚠️ This documentation refers to features that were deprecated in version 4

React JSX Highcharts and Highstock (prior to version 4) support using [Immutable.js](https://facebook.github.io/immutable-js) data structures as series data. *N.B.* [Reasons to use Immutable structures](https://facebook.github.io/react/docs/optimizing-performance.html#using-immutable-data-structures)

There is no extra configuration required, simply pass the Immutable structure via the `data` prop as you would normally.

```jsx
const lostNumbers = Immutable.List([4, 8, 15, 16, 23, 42]);

return (
  <HighchartsChart>
    // omitted

    <YAxis id="my-axis">
      <SplineSeries id="immutable-example" data={lostNumbers} />
    </YAxis>
  </HighchartsChart>
);
```

