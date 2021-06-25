<a href="https://www.facebook.com/ccckmit/videos/10158950224166893/">Week11 Live</a>
<p><a href="https://www.w3schools.com/html/html5_draganddrop.asp">Drag & Drop</a></p>
<p><a href="https://www.w3schools.com/html/html5_webstorage.asp">Web Storage</a></p>

```
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <style>
input { width:30px }      
    </style>
  </head>
  <body>
<script>
  function calculate() {
    var a = document.getElementById('a')
    var op = document.getElementById('op')
    var b = document.getElementById('b')
    var result = document.getElementById('result')
    result.innerText = eval(a.value + op.value + b.value)
  }
</script>    
    <input id="a" type="text" value="3"/>
    <select id="op">
      <option value="+">+</option>
      <option value="-">-</option>
      <option value="*" selected>*</option>
      <option value="/">/</option>
    </select>
<!--    <input id="op" type="text" value="*"/>-->
    <input id="b" type="text" value="5"/>
     = <label id="result"></label><br/><br/>
    <button onclick="calculate()">計算</button>
  </body>
</html>
```

```
<!DOCTYPE html>
<html>
<head>
<script>
function showTime() {
    var today=new Date();
    var h=today.getHours();
    var m=today.getMinutes();
    var s=today.getSeconds();
    document.getElementById('time').innerHTML = h+":"+m+":"+s;
    setTimeout(showTime,1000);
}
</script>
</head>

<body onload="showTime()">

<div id="time"></div>

</body>
</html>
```

Source : facebook, gitlab, github, w3schools