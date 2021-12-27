# Kurulumlar
## Centos Kurulumu

## Docker Kurulumu
> curl -fsSL https://get.docker.com/ | sh

> usermod -aG docker root

> systemctl start docker && systemctl enable docker

> docker version

> docker info
## MySQL Kurulumu

## Wordpress Kurulumu

## NginX Kurulumu

## Portainer Kurulumu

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

## Docker Erişim Hatası

Sunucu'ya Putty üzerinden ssh ile eriştikten sonra docker ile erişim yapmak istenildiğinde aşağıdaki gibi hata verebiliyor. 

Hata: 
**Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get http://%2Fvar%2Frun%2Fdocker.sock/v1.40/containers/json: dial unix /var/run/docker.sock: connect: permission denied**

Çözüm:
**sudo chmod 666 /var/run/docker.sock**