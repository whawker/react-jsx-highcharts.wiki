# Version 3 is here!

**Massive** thanks to @anajavi!

For the vast majority of cases, **if your chart works in v2 of React JSX Highcharts it should work in v3 without any required changes**.

What about the _minority_ of cases then?

## Breaking changes (for the minority)

### Dropped React 15 support
v3 is built on top of the new Context API added in [React 16.3](https://reactjs.org/blog/2018/03/29/react-v-16-3.html#official-context-api), using the fantastic [create-react-context](https://www.npmjs.com/package/create-react-context) polyfill for previous React 16 versions.

While polyfills for React 15 exist, I want to minimise the amount of use cases supported, at least until I get some help maintaining from the community :pray: 

### Updates to the Higher Order components (Providers)
This is an advanced feature, which few people use, but if this impacts you, [see the guide here](https://github.com/whawker/react-jsx-highcharts/wiki/Upgrading-from-2.x-to-3.x#updates-to-the-higher-order-components-providers)

## New features!

### `id` props are no longer required

Previously, every Axis, Series, Plot Band and Plot Line required a unique `id` prop. This is **no longer the case**, in the majority of cases, the ID can be omitted and a UUID will be used instead.

**Caveats**: For Highstock charts with a Navigator, it will be easier to provide your series with a known id, so you can simply refer to it, i.e. `<Navigator.Series seriesId="mySeries" />`

### Helpful error messages when an additional Highcharts module is required

In development environments, React JSX Highcharts will now raise helpful errors in the console. Letting you know which modules you likely need to add. For example...

![Helpful error messages](https://user-images.githubusercontent.com/2003804/40423872-bedb887c-5e8b-11e8-8c10-240af38c2b71.png)

**Caveats**: If you are using Highcharts styled mode, you'll need to import modules from the `/js/` folder i.e. `highcharts/js/highcharts-more`

### ES6 module builds

All credit here goes to @anajavi, thanks!!

This enables bundlers like Webpack to perform tree shaking, removing any parts of React JSX Highcharts you don't use in your application

### New logo

I'm not a designer, but I tried...

![React JSX Highcharts](https://user-images.githubusercontent.com/2003804/40681848-2d0f5ce2-6382-11e8-8ce9-cd49c409ad2e.png)

