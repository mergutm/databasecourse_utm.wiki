## YML file

Create file `docker-compose.yml`

```yml
version: '3'

services:
  myDB:
    image: postgres:15.3
    container_name: my-database
    restart: always
    ports:
      - 5432:5432
    environment:
      - POSTGRES_USER=alumno
      - POSTGRES_PASSWORD=123456
      - POSTGRES_DB=course-db
    volumes:
      - ./postgres:/var/lib/postgresql/data
  
  pdAdmin:
    image: dpage/pgadmin4
    container_name: pgadmin4
    restart: always
    depends_on:
      - myDB
    ports:
      - 8080:80
    environment:
      - PGADMIN_DEFAULT_EMAIL=alumno@google.com
      - PGADMIN_DEFAULT_PASSWORD=123456
    volumes:
      - ./pgadmin:/var/lib/pgadmin
      - ./pgadmin:/certs/server.cert
      - ./pgadmin:/certs/server.key
      - ./pgadmin:/pgadmin4/servers.json
```


## Levantar el servidor 
```
# docker compose up -d 
[+] Building 0.0s (0/ 0)                                                                                                                                                                                 
[+] Running 3/3
 ✔ Network docker_pgadmin_default  Created                                                                                                                                                         0.3s 
 ✔ Container my-database           Started                                                                                                                                                         2.4s 
 ✔ Container pgadmin4              Started                            
```

## Destruir el contenedor                                                                                                                              2.8s 
```
# docker compose down
```



# Problems with docker


### Create the docker group.


```bash 
sudo groupadd docker
```

### Add your user to the docker group.

```bash 
 sudo usermod -aG docker $USER
```

Log out and log back in so that your group membership is re-evaluated. If you're running Linux in a virtual machine, it may be necessary to restart the virtual machine for changes to take effect. You can also run the following command to activate the changes to groups:

```bash 
newgrp docker
 ```

### source
https://docs.docker.com/engine/install/linux-postinstall/

