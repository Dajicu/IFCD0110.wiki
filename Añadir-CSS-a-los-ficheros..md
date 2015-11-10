**1ª forma**

_NO debe usarse_

```html
<!doctype html>
<html>

<head>
<title>Page Title</title>
</head>
<body style="color:#FF0000">
Hola Mundo
</body>
</html>
```

**2ª forma**
_Se usa en raras ocasiones, cuando nuestra web consta de una sola página._

```html
<!doctype html>
<html>

<head>
<title>Page Title</title>
<style>body {color: red;}</style>
</head>
<body>
Hola Mundo
</body>
</html>
```

**3ª forma**
_Uso correcto para incrustar CSS_

```html
<!doctype html>
<html>

<head>
<title>Page Title</title>
<link rel="stylesheet" href="micss.css">
</head>
<body>
Hola Mundo
</body>
</html>
```

micss.css hace referencia a un archivo .css en el que tendremos todo el estilo de la página web.