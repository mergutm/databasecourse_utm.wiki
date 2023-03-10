# Crear un usuario con permisos de administrador.

## Crear un usuario nuevo

```bash
adduser admin
```



```bash
# cat /etc/passwd | grep admin
```


Ejemplo de Salida esperada
```
$ cat /etc/passwd
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
sys:x:3:3:sys:/dev:/usr/sbin/nologin
sync:x:4:65534:sync:/bin:/bin/sync
```



## Mas detalles del usuario usando comandos

```bash
id admin
```

```bash
groups admin
```


## agregar el usuario al grupo **sudo **

```bash
 usermod -aG sudo admin
```

### Probar la cuenta entrando con los datos del nuevo usuario:



```bash
su -  admin
```


