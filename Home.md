# Kurulumlar
## Centos Kurulumu

## Docker Kurulumu

## MySQL Kurulumu

## Wordpress Kurulumu

## NginX Kurulumu

## Portainer Kurulumu

# Hata Durumları

## Docker Komutları
### docker images => image listesini verir.
### docker ps => Çalışmasını sürdüren container listesini verir.
### docker ps -a => Container'ların çalışma geçmişi verir.
## Docker Erişim Hatası
Sunucu'ya Putty üzerinden ssh ile eriştikten sonra docker ile erişim yapmak istenildiğinde aşağıdaki gibi hata verebiliyor. 

Hata: 
**Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get http://%2Fvar%2Frun%2Fdocker.sock/v1.40/containers/json: dial unix /var/run/docker.sock: connect: permission denied**

Çözüm:
**sudo chmod 666 /var/run/docker.sock**