# Docker Compose

To start the stack / group of container, go in the directory of docker-compose.yml file
Execute "sudo docker-compose up -d"
(the -d execute in background)

## Important :
The directory of docker-compose.yml file is the root of the stack.
All the volumes, files used in the docker-compoose.yml will be based on that root directory. 


# Docker-compose file structure

Let's see the example of Grafana 
```
  grafana:
    image: grafana/grafana:10.1.5
    container_name: grafana
    ports:
      - '3000:3000'
    volumes:
      - grafana-data:/var/lib/grafana
      - ./configuration/grafana/datasource.yml:/etc/grafana/provisioning/datasources/datasource.yml
      - ./configuration/grafana/dashboards.yml:/etc/grafana/provisioning/dashboards/dashboards.yml
      - ./configuration/grafana/grafana.ini:/etc/grafana/grafana.ini
      - ./configuration/grafana/dashboards:/var/lib/grafana/dashboards
    environment:
      - GF_PATHS_CONFIG=/etc/grafana/grafana.ini
      - GF_SECURITY_ADMIN_USER=${GRAFANA_USERNAME}
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_PASSWORD}
    network_mode: "bridge"
    restart: always
```

## Image : 
 which container from docker hub must be download. [Docker Hub](https://hub.docker.com/search?q=)
 just be careful to the supported os (arm64, ...), it can be unsupported on Raspberry Pi ;
 Exemple with nginx (support a lot of system like Arm, PwerMC, ...) :

![image](https://github.com/Martoni74/WLPC2024/assets/46283165/1d2fb882-85cc-4f87-aac5-fb5fa4c1e3ee)


## Container_name :
 name used in docker, can be usefull if you want to link containers (get the data in Grafana for exemple);

## Ports : important
 the first port is the one **EXPOSED** on device : you can change it if you want to use a different port ;
 the second port is the port used **INSIDE** the container, it must respect the compenent : 9090 for prometheus, 3000 for Grafana ;
 example : if you want to have Grafana on default 80 port, write "port : 80:3000"
```
    ports:
      - '80:3000'
```

## Volumes :
 similar to port, the **first part is the volume on your device**, second is **INSIDE** the container ;
 Exemple with :
```
- ./configuration/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml" 
```
./configuration/prometheus/prometheus.yml is the file prometheus.yml stored on the server in GITHUB_REPO_DIRECTORY/configuration/prometheus/
/etc/prometheus/prometheus.yml is the file in the container (in "/etc/prometheus/" directory on the container).
 if you **modify the file**, you just have to **restart the container**.

## command :
 some container give the possibility to execute commande to overwrite some parameters ;
 for example, prometheus let the user change the storage duration, ...
```
    command:
      - '--storage.tsdb.retention.time=1000d'
```

## environnement :
 similar to command, some container give the possibility to send variable like login, password, ...
 it's  good way to hide your login and password from the GitHub project and share with other people.
 to use that, create a **".env" file** with your variables ;
 write in **.env** file
```
GRAFANA_USERNAME=admin
```
 use it in docker-compose with 
```
    environment:
      - GF_SECURITY_ADMIN_USER=${GRAFANA_USERNAME}
```

## network mode :
 you can like container :
> * directly to host (direct access to network) 
> * as bridge (docker create an internal network in 172.x.x.x) ;
 you can set as : network_mode: "bridge" / network_mode: "host";
 when you have multiple containers / need to clone some of them, it's better to use bridge mode : you can change the expose port and control the exposure of container.
 example, you want to deploy 2 database InfluxDB (v1 and v2) that use both port 8086 internally :
> * for first container, use ports expose "8096:8096";
> * for the second container, use ports expose "9096:8096".

## restart : 
 with "restart: always", docker will restart automatically the containers when server boot / if container crash;
 it's a good way when you have solution without display : a RPi deployed for monitoring, a server, ...