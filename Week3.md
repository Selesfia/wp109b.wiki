# HTML Styles - CSS

<p>Cascading Style Sheets (CSS) is used to format the layout of a webpage.</p>
<p>With CSS, you can control the color, font, the size of text, the spacing between elements, how elements are positioned and laid out, what background</p> <p>images or background colors are to be used, different displays for different devices and screen sizes, and much more!</p>

<p>CSS can be added to HTML documents in 3 ways:</p>
<p>Inline - by using the style attribute inside HTML elements</p>
<p>Internal - by using a <style> element in the <head> section</p>
<p>External - by using a <link> element to link to an external CSS file</p>

Inline CSS
```
<h1 style="color:blue;">A Blue Heading</h>
<p style="color:red;">A red paragraph.</p>
```
Internal CSS
```
<!DOCTYPE html>
<html>
<head>
<style>
body {background-color:blue;}
h1   {color: blue;}
p    {color: red;}
</style>
</head>
<body>

<h1>This is a heading</h1>
<p>This is a paragraph.</p>

</body>
</html>
```

External CSS
```
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="styles.css">
</head>
<body>

<h1>This is a heading</h1>
<p>This is a paragraph.</p>

</body>
</html>

"styles.css":
body {
  background-color:blue;
}
h1 {
  color: blue;
}
p {
  color: red;
}
```

<p>The CSS color property defines the text color to be used.<br>
The CSS font-family property defines the font to be used.<br>
The CSS font-size property defines the text size to be used.<br>
CSS padding property defines a padding (space) between the text and the border.<br>
The CSS margin property defines a margin (space) outside the border.<br></p>