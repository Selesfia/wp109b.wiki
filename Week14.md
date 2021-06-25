<p><a href="https://gitlab.com/ccc109/wp/-/tree/master/11-app/markdown">mark down</a></p>
<p><a href="https://gitlab.com/ccc109/wp/-/tree/master/11-app/blog">blog</a></p>
<p><a href="https://gitlab.com/ccc109/wp/-/blob/master/08-canvas/03-event/mouseMove.html">Mouse Event</a></p>
<p>https://l.facebook.com/l.php?u=https%3A%2F%2Fgithub.com%2Fsysprog21%2Fcserv%3Ffbclid%3DIwAR1eFG6YbsQMqCnNTAJ8dGKiGlSCidtxQLnaMiRDZ7E-dbmO4a9sgT6EQ88&h=AT083nrUKHAX0fQBoIZFM7pbAgSH3RILpPLM4AGIU2yJe2Gk_g6glM0jiGjiO4wRwBbwhXkDd9lygpAkYEPTUGSvGv4_WNUg_T34Nnp3npcpZ4dw87cDgfLV4GgPm55UAhbP&__tn__=H-y-R&c[0]=AT0bpLyt7cIzuRJjKZc5jtECH1t4i5K7zRjkIdKioIWCxKn1a1Tg9oBcTnHhpF3IPFZczqaEoUkV2DkkyjizV-jKPymp-UTwORaYdrR7-arfUrDl-DAtFO22OloTZajuscTtifvgxSMr1fUpVzB_Zz1sIGTqfR8AlrjFiWeu2Y_65IZ8LlcyVIP9kizmBtJyp3bn</p>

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