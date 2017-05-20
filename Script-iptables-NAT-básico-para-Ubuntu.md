# NAT e routing usando o sistema operacional Linux Ubuntu
Suponha uma configuração básica onde você tem um servidor com duas placas de rede e que você quer utilizar o Linux Ubuntu para fazer um NAT router com esse sistema operacional.


A placa de rede de onde a internet está vindo será a eth0
A placa de rede da rede interna será a eth1

Se o seu sistema for diferente use os comandos abaixo para conferir o nome de suas interfaces de rede
```
ip a
```
ou o equivalente
```
ip addr show
```
ou ainda
```
ifconfig
```

