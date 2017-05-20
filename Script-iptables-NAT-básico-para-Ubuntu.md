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
Normalmente a recomendação é desligar o serviço Network Manager e o comando para isso é
```
systemctl disable NetworkManager
```
Para checar se o serviço está rodando
```
systemctl is-active NetworkManager
```

E desabilitado na inicialização
```
systemctl is-enable NetworkManager
```

Uma vez que está desligado, você terá que setar as suas interfaces manualmente

# Caso 1 - internet chega no eth0 com IP fixo
Comece com o caso onde sua internet chega no eth0 sem DHCP, e que você tem que setar manualmente o IP, o gateway e o DNS.

Então primeiro você editará o arquivo /etc/network/interfaces da seguinte maneira
```
# Set up the local loopback interface
auto lo
iface lo inet loopback

# Set up the External interface
#
# For every xxx.xxx.xxx.xxx, enter the numeric address given to you
# by your Internet provider. Don't forget to change eth0 to the proper
# name of the external interface if applicable.
#
auto eth0
iface eth0 inet static
    address xxx.xxx.xxx.xxx
    netmask xxx.xxx.xxx.xxx
    gateway xxx.xxx.xxx.xxx
```

E o arquivo /etc/resolv.conf da seguinte maneira
```
nameserver xxx.xxx.xxx.xxx
nameserver xxx.xxx.xxx.xxx
```
Salve os arquivos e teste se a internet está funcionando
```
sudo /etc/init.d/networking restart
```
Ou seu equivalente
```
sudo systemctl restart networking
```

E esses comandos ajudaram a testar se as configurações do serviço de rede estão ok
```
systemctl is-active networking
```
Resposta esperada
```
active
```
systemctl is-enabled networking
```
Resposta esperada
```
enabled
```
Por fim pigue o site do ubuntu (pelo nome para testar já o DNS também)
ping -c 3 -W 10 ubuntu.com
```
# Caso 2 - internet chega no eth0 com IP setado por dhcp
Esse caso é mais fácil e então basta o arquivo /etc/network/interfaces ficar assim:
```
# interfaces(5) file used by ifup(8) and ifdown(8)
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet dhcp
```