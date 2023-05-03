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



# Check login

## Crear el archivo `util.php` con el código de la función para conectarse a la BD.


```php
<?php 

function abrir_conex() 
{ 
    define("DB_HOST", "localhost");
    define("DB_USER", "admin");
    define("DB_PASSWORD", "password");
    define("DB_DATABASE", "peliculas");
    $con = mysqli_connect(DB_HOST, DB_USER, DB_PASSWORD, DB_DATABASE) or die("Some error occurred during connection " . mysqli_error($con));
    return $con;
}
?>
```



## Contenido inicial de checklogin.php


```php
<?php
include("util.php");
$con = abrir_conex() ;

// se muestra el contenido de la variable $_GET
print_r($_GET);

if(isset($_GET['correo']) && isset($_GET['password'])) 
{	
    $correo=$_GET["correo"];
    $password=$_GET["password"];
    echo $correo. " ". $password;
}

?>
```

### Probando el envio de los datos.

Al enviar datos para autentificarse, se deben mostrar los valores introducidos.
```
success  
Array ( [correo] => correo@prueba.com [password] => contrasena ) correo@prueba.com contrasena
```

* success  si se tiene habilitado el mensaje de éxito al conectarse a la BD.
* `Array ( [correo] => correo@prueba.com [password] => contrasena )` es el valor generado por `print_r`.

Considerando los datos enviados a la página `checklogin.php`:

```js
http://192.100.170.152/prueba2/checklogin.php?correo=correo%40prueba.com&password=contrasena
```


# Validación de identidad

El siguiente código permite leer de la BD el correo y password recibidos, si concuerdan con los datos almacenados en la BD, se procede al ingreso a la página `principal.php`


```php
<?php
include("util.php");

$con = abrir_conex() ;
$debug = FALSE;
//$debug = TRUE;

if($debug){
    print_r($_GET);
}

if(isset($_GET['correo']) && isset($_GET['password'])) 
{	
    $correo=$_GET["correo"];
    $password=$_GET["password"];
    
    if($debug){
        echo $correo. " ". $password;
    }

    //consulta para validar los datos del usuario
    $sql = "SELECT correo, nombre, password FROM Usuarios WHERE correo = '$correo' AND password = '$password'";

    $query = mysqli_query($con,$sql) or die('Consulta fallida 2: ' . mysqli_error($sql));
    
                
    if($row= mysqli_fetch_array($query))
    {
    
        print_r($row);
        if ($debug) 
        {
            echo "Creating session <br>";
        }

            //crear una sesión
            ini_set('session.gc_maxlifetime', 6*3600);
            session_set_cookie_params(6*3600); 
            session_start();
            session_name($row['nombre']."login");
        
            $_SESSION["UAccess"]= date("Y-n-j H:i:s");
            $_SESSION['autentica']="TRUE";
            $_SESSION['correo']="$correo";        
            $_SESSION['nombre']=$row['nombre'];
        
            if ($debug){
                echo "Conecting using db data<br>";       
                echo $_SESSION['nombre'] . "<br>" ;       
                //print_r($row);
            }  
            // ir a página de inicio
            if (! $debug){
                header("Location: principal.php");      
            }
    
    }else{                
        //enviar error a la página de login 
        header("Location: index.php?error=1"); 
        if ($debug){
            echo "Tu usuario o contrase&ntilde;a es inv&aacute;lido";
        }
    }    

}
else
{
    header("Location: index.php?error=1"); 
}


?>
```


## Página principal

La página `principal.php` puede tener el siguiente contenido:

```php
<?php
    include("util.php");
    // si hay datos en la sesión, continua y genera el contenido
    if (isset($_SESSION['autentica'])  && isset($_SESSION['correo'])){
        //    Usuario actual
        $correo = $_SESSION['correo'];
        $nombre = $_SESSION['nombre'];
                
        page_header();
        navbar($nombre);        
    }
    else{
        // no hay datos de sesión, debe irse a la página de autentificación.
        header("Location: index.php?error=1"); 
    }
?>

```

### Funciones auxiliares
`util.php` puede ser utilizado como un repositorio de funciones para uso general.

Agregar el siguiente código a `util.php`

```php

function page_header(){
    echo "<!DOCTYPE html>
    <html lang='es'>
    <head>
        <meta charset='UTF-8'>
        <meta http-equiv='X-UA-Compatible' content='IE=edge'>
        <meta name='viewport' content='width=device-width, initial-scale=1.0'>
        <title>Peliculas</title>
    
        <link href='https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/css/bootstrap.min.css' rel='stylesheet' integrity='sha384-EVSTQN3/azprG1Anm3QDgpJLIm9Nao0Yz1ztcQTwFspd3yD65VohhpuuCOmLASjC' crossorigin='anonymous'>
        <link rel='stylesheet' href='https://cdnjs.cloudflare.com/ajax/libs/font-awesome/4.7.0/css/font-awesome.min.css'>
    
    </head>
    <body style='background-color: #eee'>
    ";

}

function navbar($usuario){

    echo "<nav class='navbar navbar-dark bg-dark'>
    <div class='container-fluid'>
      <span class='navbar-brand mb-0 h1'>Usuario: $usuario</span>
    </div>
    </nav>";
}
```




## Probando la autentificación 

En caso de éxito al autentificarse, deberá aparecer en la página de principal.php contenido como el siguiente:


![login01](https://raw.githubusercontent.com/mergutm/databasecourse_utm/main/images/autentificado.png)

