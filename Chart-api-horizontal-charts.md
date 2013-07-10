If you want to draw a horizontal bar chart, use a ```type``` parameter with ```css.horizontalBar``` (or ```css.ratioHorizontalBar```).


<pre><code>

  $(function(){
    var data = [
      {
        x: '2013-04',
        y: '123',
      },
      {
        x: '2013-05',
        y: '235',
      },
      {
        x: '2013-06',
        y: '76',
      }
    ];
    var config = {
      data: data,
      type: 'css.horizontalBar',
      autoResize: true,
      yLength: 1
    }
    var range = {
      dataType: 'general',
      length: 3
    }
    new MT.ChartAPI.Graph(config, range).trigger('APPEND_TO', $('#graph'));
  })
</code></pre>

[[https://raw.github.com/movabletype/Documentation/master/assets/Chart-API-dev/images/chart-api-horizontal-bar-chart.png]]