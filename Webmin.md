# Instalação do Webmin no Ubuntu Server 14.04

Os comandos abaixo devem ser rodados como root então começamos com o

```
sudo -i
```

Caso não tenha colocado o ssh na instalação, então instale-o manualmente

```
apt-get install -y openssh-server
```

Instale os pré-requisitos pro webmin
```
aptitude install bind9 perl libnet-ssleay-perl openssl libauthen-pam-perl libpam-runtime libio-pty-perl libmd5-perl
```

Instalação do crudini caso seja necessário
```
apt-get install -y crudini
```

Edite o arquivo interfaces colocando a interface de rede corretamente
```
nano /etc/network/interfaces
```


Edite o arquivo sysctl.conf descomentando net.ipv4.ip_forward=1
```
cp /etc/sysctl.conf /etc/sysctl.conf.bak && sudo nano /etc/sysctl.conf
```


Edite o arquivo sources.list para colocar o repositorio do webmin
```
nano /etc/apt/sources.list
```

deb http://download.webmin.com/download/repository sarge contrib


Registre o webmin e instale
```
wget -q http://www.webmin.com/jcameron-key.asc -O- | sudo apt-key add -
apt-get update
apt-get install webmin
```