(work in progress)

[Flot](http://www.flotcharts.org/) is a canvas-based JavaScript charting library.  OpenEyes includes a FlotChart widget intended to allow easy creation of charts with a consistent UX.

The intent is for the widget to provide reasonable out-of-the-box behaviour for any charts within OpenEyes, which can then be extended for specific purposes.  Therefore features should only be added directly to the widget if it is likely that multiple charts will need to make use of them.

The widget makes a number of assumptions about charts within OpenEyes which may need to be adjusted as requirements change:

 * Charts have one X axis, which may be time-based
 * Charts may have multiple Y axes, which are not time-based
 * Zooming and panning is provided on the X axis only


Initialising the chart widget
-----------------------------

A chart is created from within a controller or view as follows:

```php
<?php

$chart = $this->createWidget('FlotChart', array('chart_id' => $chart_id, 'legend_id' => $legend_id));
```

`chart_id` and `legend_id` are the IDs of placeholder elements (probably `<div>`s) that will contain the chart and the legend respectively.  `legend_id` is optional, if it is excluded no legend will be displayed.


Adding points
-------------

```php
<?php

$chart->addPoint($series_name, $x, $y, $label);
```

Each data series has a name which will appear in the legend.  If the name is unrecognised a new data series will be created automatically.

Note that for time series charts, `$x` is specified as a JavaScript timestamp (milliseconds since the Unix epoch).  `Helper::mysqlDate2JsTimestamp` can be used to generate these values.

Each point can optionally have a label, if given it will be displayed as a tooltip when hovering over the point.


Configuring axes
----------------

```php
<?php

$chart->configureXAxis($config);
$chart->configureYAxis($axis_name, $config);
```

These methods are idempotent, if it's convenient to call them multiple times you can do so.

If using multiple Y axes, each must have a unique name.  The name is used to connect data series to the axis, and is displayed as a label underneath it.

The following config options apply to the X axis only:

 * `mode`: set to 'time' for a time series plot
 * `panRange`: (min, max) pair giving the range over which the chart can be panned and zoomed

The following config options apply to Y axes only:

 * `side`: 'left' or 'right' to specify where the axis should be drawn

The following config options apply to either kind of axis:

 * `min`, `max`: Minimum and maximum values shown on the chart, derived from the data if not given
  * Note that for the X axis these values only specify what is shown when initially rendering the graph, use `panRange` above to control the full range
 * `ticks`: An array of (value, label) pairs for the ticks to draw on the axis, generated automatically if not given

Additionally any of the options [supported by Flot](https://github.com/flot/flot/blob/master/API.md#customizing-the-axes) may be used.


Configuring data series
-----------------------

Data series are implicitly created when you add points, but you can also explicitly create and configure them (note that the series will appear in order of creation on the legend).

```php
<?php

$chart->configureSeries($series_name, $config);
```

This method is also idempotent.  If you don't know in advance what data series will appear on your chart it can be convenient to call it each time you add a point.

The following config options are available:

 * `yaxis`: The name of the Y axis that this series is connected to (note that this differs from raw Flot, which uses axis numbers)


Additionally any of the options [supported by Flot](https://github.com/flot/flot/blob/master/API.md#customizing-the-data-series) may be used.  You are likely to use these options if you wish to change the default rendering of the series (lines and points).


Rendering the chart
-------------------

If there may not be any data on the chart, you can check by calling the `hasData` method before rendering.

Finally, to render the chart within a view:

```php
<?= $chart->run(); ?>
```

Other methods
-------------

The widget contains various other utility methods, see the class's API doc for details.
