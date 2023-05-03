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

# Inclusión de bootstrap para el estilo de la página





```html

<!DOCTYPE html>
<html lang="es">
<head>
	<meta charset="UTF-8">
	<meta http-equiv="X-UA-Compatible" content="IE=edge">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<title>Peliculas</title>

	<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-EVSTQN3/azprG1Anm3QDgpJLIm9Nao0Yz1ztcQTwFspd3yD65VohhpuuCOmLASjC" crossorigin="anonymous">

</head>
<body style="background-color: #eee"	>
	<br>
	<br>
	<br>
	<div class="container" >
		<div class="row bg-white">
			<div class="col col-lg-2 col-md-1 col-sm-12 my-5"></div>
			<div class="col col-lg-4 col-md-5 col-sm-12" > 
				<img src="https://raw.githubusercontent.com/mergutm/databasecourse_utm/main/images/login_logo.png" style="max-width: 100%; height: auto;">
			</div>
			<div class="col col-lg-4 col-md-5 col-sm-12">
				<form action="checklogin.php">
					
					<table class="my-5 bg-ligth">
						<tr><td><label for="correo">Correo:</label></td></tr>
						<tr><td><input type="text" id="correo" name="correo"></td></tr>
						<tr><td><label for="password">Password:</label></td></tr>
						<tr><td><input type="text" id="password" name="password"></td></tr>
						<tr><td><input type="submit" value="Conectar"></td></tr>
					</table>

				</form>
			</div>
		</div>
	</div>
</body>
</html>

```
## Agregando título, ancho de la imagen de login y margenes internos (padding).


```html

	<div class="container" >
		<div class="row bg-white">
			<div class="col col-lg-2 col-md-1 col-sm-12 my-5"></div>
			<div class="col col-lg-4 col-md-5 col-sm-12" > 
				<img src="https://raw.githubusercontent.com/mergutm/databasecourse_utm/main/images/login_logo.png" style="max-width: 80%; height: auto;">
			</div>
			<div class="col col-lg-4 col-md-5 col-sm-12">
				<form action="checklogin.php">					
					<table class="my-5 bg-ligth">
						<tr><td class="py-2"><h1 class="display-6">Ingresa tus datos</h1> </td></tr>
						<tr><td class="py-2"><label for="correo">Correo:</label></td></tr>
						<tr><td class="py-2"><input type="text" id="correo" name="correo"></td></tr>
						<tr><td class="py-2"><label for="password">Password:</label></td></tr>
						<tr><td class="py-2"><input type="text" id="password" name="password"></td></tr>
						<tr><td class="py-2"><input type="submit" value="Conectar"></td></tr>
					</table>

				</form>
			</div>
		</div>
	</div> 
```


![login01](https://raw.githubusercontent.com/mergutm/databasecourse_utm/main/images/login01.png)