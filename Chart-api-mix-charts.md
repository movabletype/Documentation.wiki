If you want to draw both the bar and line chart, use a ```type``` parameter with ```easel.mix```.


<pre><code>

  $(function(){
    var data = [
      {
        x: '2013-04',
        y: '123',
        y1: '90'
      },
      {
        x: '2013-05',
        y: '235',
        y1: '128'
      },
      {
        x: '2013-06',
        y: '76',
        y1: '283'
      }
    ];
    var config = {
      data: data,
      type: 'easel.mix',
      autoResize: true,
      yLength: 2,
      mix: [{
          type: "bar",
          yLength: 1
      }, {
          type: "motionLine",
          yLength: 1,
          lineWidth: 8
      }]
    }
    var range = {
      dataType: 'general',
      length: 3
    }
    new MT.ChartAPI.Graph(config, range).trigger('APPEND_TO', $('#graph'));
  })
</code></pre>

[[https://raw.github.com/movabletype/Documentation/master/assets/Chart-API-dev/images/chart-api-mix-chart.png]]
