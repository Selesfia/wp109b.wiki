<p><a href="httphttps://www.facebook.com/ccckmit/videos/10158997110611893/">Week14 Live</a></p>
<p><a href="https://gitlab.com/ccc109/wp/-/tree/master/11-app/markdown">mark down</a></p>
<p><a href="https://gitlab.com/ccc109/wp/-/tree/master/11-app/blog">blog</a></p>
<p><a href="https://gitlab.com/ccc109/wp/-/blob/master/08-canvas/03-event/mouseMove.html">Mouse Event</a></p>

```
Mouse Event
<!DOCTYPE HTML>
<html>
  <head>
    <style>
      body {
        margin: 0px;
        padding: 0px;
      }
      canvas {
        border: 1px solid #aaaaaa;
      }
    </style>
  </head>
  <body>
    <canvas id="myCanvas" width="578" height="200"></canvas>
    <script>
      function writeMessage(canvas, message) {
        var context = canvas.getContext('2d');
        context.clearRect(0, 0, canvas.width, canvas.height);
        context.font = '18pt Calibri';
        context.fillStyle = 'black';
        context.fillText(message, 10, 25);
      }
      function getMousePos(canvas, evt) {
        var rect = canvas.getBoundingClientRect();
        return {
          x: evt.clientX - rect.left,
          y: evt.clientY - rect.top
        };
      }
      var canvas = document.getElementById('myCanvas');
      var context = canvas.getContext('2d');

      canvas.addEventListener('mousemove', function(evt) {
        var mousePos = getMousePos(canvas, evt);
        var message = 'Mouse position: ' + mousePos.x + ',' + mousePos.y;
        writeMessage(canvas, message);
      }, false);
    </script>
  </body>
</html>
```

Source : facebook, gitlab