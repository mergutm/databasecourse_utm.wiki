Para conectarse a una base de datos, puede ocupar la función mysql_

```php
<?php
   $con = mysqli_connect("localhost","root","password","nombre_BD") or die("Some error occurred during connection " . mysqli_error($con));
?>
```
Una forma más práctica es crear una función que regrese una variable para conectarse a la Base de datos, por ejemplo

```php
<?php

  function abrir_conex()
  {
        //define permite declarar constantes que serán usadas durante la conexión
        define("DB_HOST", "localhost"); //servidor
        define("DB_USER", "usuario");
        define("DB_PASSWORD", "password");
        define("DB_DATABASE", "base de datos");

        //llamada para conexion
        $con = mysqli_connect(DB_HOST, DB_USER, DB_PASSWORD, DB_DATABASE) or die("Some error occurred during connection " . mysqli_error($con));
        //echo "success";
        //variable para controlar la conexión
        return $con;
  }
?>

```


* Se crea una conexión (llamando a la función).
* se hace una consulta
* y se piden los datos

```php
   $con = abrir_conex();
   $sql = "select * from carreras";
   //habilitar el código para ver la consulta
   // echo "$sql<br>";
   $result1 = mysqli_query($con,$sql) or die('Consulta fallida proyectos: ' . mysqli_error($con));
```
