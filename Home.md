rcloud.dcplot is a library for running [dc.js](https://github.com/dc-js/dc.js) in [RCloud](https://github.com/att/rcloud). It uses [dcplot.js](https://github.com/att/dcplot.js).

## How do I?

#### Set the fonts/size?

Inject custom css rules into your notebook by adding assets named `rcloud-*.css`. Take a look at dc.css (or use the elements browser of your browser) to see what is customizable.

#### Change the placement/layout of the charts in the page?

dc.js adds the class `dc-chart` to the element you pass as the root. Then it sets `float: left` in dc.css. As of rcloud.dcplot 0.4, you will be able to change this through custom css rules.
