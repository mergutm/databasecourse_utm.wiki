# Esqueleto de la página de login

* `<form action="checklogin.php">` permite que la lógica del login sea llevada a cabo en `checklogin.php`
* Se ocupa una tabla para organizar el contenido de los componententes del formulario.

```html

<!DOCTYPE html>
<html lang="es">
<head>
	<meta charset="UTF-8">
	<meta http-equiv="X-UA-Compatible" content="IE=edge">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<title>Peliculas</title>
</head>
<body>
	

	<form action="checklogin.php">

		<table>
			<tr><td><label for="correo">Correo:</label></td></tr>
			<tr><td><input type="text" id="correo" name="correo"></td></tr>
			<tr><td><label for="password">Password:</label></td></tr>
			<tr><td><input type="text" id="password" name="password"></td></tr>
			<tr><td><input type="submit" value="Conectar"></td></tr>
		</table>

	</form>
</body>
</html>

```
Se debe obtener un resultado similar al siguiente

![login00](https://raw.githubusercontent.com/mergutm/databasecourse_utm/main/images/login00.png)

Al introducir datos al formulario, y enviar la info, deberá aparecer una url como la siguiente:

```js
http://192.100.170.152/prueba2/checklogin.php?correo=correo%40prueba.com&password=contrasena
```


