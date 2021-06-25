<p><a href="https://www.facebook.com/ccckmit/videos/10158918972941893/">Week9 Live</a></p>
<p><a href="https://www.w3schools.com/js/js_functions.asp">JS Function</a></p>

```
function isPrime(n) {
  for (var i=2; i<n; i++) {
    if (n%i === 0)
      return false;
  }
  return true;
}

console.log("isPrime(33)="+isPrime(33));
console.log("isPrime(17)="+isPrime(17));

for (var p=1; p<=100; p++) {
  if (isPrime(p))
    console.log("isPrime("+p+")");
}
```

<p>## fptr</p>

```
function add(a,b) {
    return a+b;
}

console.log('add(3,5)=', add(3,5))

var f = add
console.log('f(4,9)=', f(4,9))

var sub = function (a,b) {
    return a-b;
}

console.log('sub(10,3)=', sub(10,3))
```

<p>Source : gitlab, facebook, w3schools</p>



