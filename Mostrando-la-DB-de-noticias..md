# Cuerpo general de página html

```html
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<meta http-equiv="X-UA-Compatible" content="IE=edge">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<title>Document</title>
</head>
<body>
	
</body>
</html>
```

## Puede ocupar la extensión de HTML para usar el snippet HTML que crea una plantilla.

![snippet](https://raw.githubusercontent.com/mergutm/databasecourse_utm/main/images/snipHTML.png)



# Conexión a la BD

## Agregar el siguiente código dentro del `<body>`:
Colocar los datos necesarios para la conexión

```php

<?php
function abrir_conex() 
{
	define("DB_HOST", "localhost");
	define("DB_USER", "usuario");
	define("DB_PASSWORD", "pass");
	define("DB_DATABASE", "noticias");

	$con = mysqli_connect(DB_HOST, DB_USER, DB_PASSWORD, DB_DATABASE) or die("Some error occurred during connection " . mysqli_error($con));
	//echo "success";
	return $con;
}
?>
```

## Código hasta el momento:

```php

<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<meta http-equiv="X-UA-Compatible" content="IE=edge">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<title>Document</title>
</head>
<body>
	<?php
	
	
		function abrir_conex() 
		{
			//$con = mysqli_connect("localhost","root","tut$2022@UTM","tutorias") or die("Some error occurred during connection " . mysqli_error($con));
			define("DB_HOST", "localhost");
			define("DB_USER", "root");
			define("DB_PASSWORD", "tut\$2022@UTM");
			define("DB_DATABASE", "tutorias");

			$con = mysqli_connect(DB_HOST, DB_USER, DB_PASSWORD, DB_DATABASE) or die("Some error occurred during connection " . mysqli_error($con));
			//deshabilitar una vez probada la conexion
                        echo "success";
			return $con;
		}
                $conexion = abrir_conex();

	
	?>


</body>
</html>

```