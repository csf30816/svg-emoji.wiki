So you want SVG Emoji on your website? If the answer is yes then this page is for *you*! In order to use this you must have an HTML page with a `<html>` and a `<head>` tag. Luckily you only need one line of code for your website to be covered in Emojis!! "What is that code?" you are asking right now, or maybe "Get on with it!" so here it is:

```
<script src="https://csf30816.github.io/svg-emoji/src/emoji.js"></script>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
```

Although, if you have a big site you may want this:

```
<script src="https://csf30816.github.io/svg-emoji/src/slow-emoji.js"></script>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
```

The difference is that the version for slow sites repeats the function every second, although the normal script repeats itself every 300 milliseconds (less then half a second!).

You just put that in your `<head>` tag.

> Example: <br>
```
<html>
<head>
<script src="https://csf30816.github.io/svg-emoji/src/emoji.js"></script>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
<title>My site</title>
</head>
<body>
:D Yay! I have Emoji Power!!! :P
</body>
```