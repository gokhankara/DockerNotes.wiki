# Kurulumlar
## Centos Kurulumu

## Docker Kurulumu
> curl -fsSL https://get.docker.com/ | sh

> usermod -aG docker root

> systemctl start docker && systemctl enable docker

> docker version

> docker info
## MySQL Kurulumu
> docker pull mysql:latest

> docker run --name **my-own-mysql** -e MYSQL_ROOT_PASSWORD=**mypass123** -d mysql:latest
** Docker pull etmeden de yukarıdaki run komutu ile pull sağlanmaktadır.

> docker exec -it **my-own-mysql** bash

> mysql --user=**root** --password=**mypass123**

## PhpMyAdmin

> docker pull phpmyadmin/phpmyadmin:latest

> docker run --name **my-own-phpmyadmin** -d --link **my-own-mysql:db** -p 8081:80 phpmyadmin

- The parameters --name and -d have been explained in the previous section.
- The option --link provides access to another container running in the host. In our case the container is the one created in the previous section, called my-own-mysql and the resource accessed is the MySQL db.
- The mapping between the host ports and the container ports is done using the option -p followed by the port number of the host (8081) that will be redirected to the port number of the container (80, where the ngix server with the phpMyAdmin web app is installed).
- Finally, the docker run command needs the image used to create the container, so we will use the phpmyadmin image just pulled from docker hub.

## Wordpress Kurulumu

> docker pull wordpress:latest

> docker run **-e WORDPRESS_DB_USER=_wpuser_** **-e WORDPRESS_DB_PASSWORD=_PASSWORD2_** **-e WORDPRESS_DB_NAME=_wordpress_db_** -p 8081:80 -v /opt/wordpress/html:/var/www/html --link wordpressdb:mysql --name wpcontainer -d wordpress

Detaylı bilgi için [tıklayınız](https://thenewstack.io/docker-makes-deploying-wordpress-is-easier-than-ever/)
## NginX Kurulumu

## Portainer Kurulumu
> docker pull portainer/portainer

> docker volume create portainer_data

> docker run -d -p 8000:8000 -p 9443:9443 --name portainer \
    --restart=always \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v portainer_data:/data \
    cr.portainer.io/portainer/portainer-ce:2.9.3

### Portainer Password Reset
> docker stop "id-portainer-container"

> docker run --rm -v portainer_data:/data portainer/helper-reset-password

> docker start "id-portainer-container"


## minIO Kurulumu
> docker pull minio/minio

> docker run \
  -p 9000:9000 \
  -p 9001:9001 \
  -e "MINIO_ROOT_USER=AKIAIOSFODNN7EXAMPLE" \
  -e "MINIO_ROOT_PASSWORD=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY" \
  quay.io/minio/minio server /data --console-address ":9001"

# Hata Durumları

## Docker Komutları
> docker images

image listesini verir.

> docker ps

Çalışmasını sürdüren container listesini verir.

> docker ps -a

Container'ların çalışma geçmişi verir.

> docker run -d <**YOUR_DOCKER_IMAGE_NAME**>

Belirtilen image'ı çalıştırır. -d ile background'da çalışmasını sağlar.

> docker exec -it **CONTAINER-ID** /bin/bash

Oluşturulan container'ın içine girilmesi

> exit 

container consol modundan çıkılır.

> docker stop CONTAINER-ID

Aktif Container’i durdurmak için

> docker rm CONTAINER-ID

Durdurulan Container’i silmek

## Docker Erişim Hatası

Sunucu'ya Putty üzerinden ssh ile eriştikten sonra docker ile erişim yapmak istenildiğinde aşağıdaki gibi hata verebiliyor. 

Hata: 
**Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get http://%2Fvar%2Frun%2Fdocker.sock/v1.40/containers/json: dial unix /var/run/docker.sock: connect: permission denied**

Çözüm:
**sudo chmod 666 /var/run/docker.sock**

# Yol Haritası
* [Asp.Net Core Uygulaması Docker’da Deploy Etme İşlemi(Dockerize an ASP.NET Core Application)](https://medium.com/devopsturkiye/asp-net-core-uygulamas%C4%B1-dockerda-deploy-etme-i%CC%87%C5%9Flemi-ba54fe2a8758)
* [Docker Compose](https://www.mobilhanem.com/docker-compose-ile-birden-fazla-container-yonetimi/)