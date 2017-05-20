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
Resposta esperada
```
PING ubuntu.com (82.211.81.166) 56(84) bytes of data.
64 bytes from signey.ubuntu.com (82.211.81.166): icmp_seq=1 ttl=43 time=99.9 ms
64 bytes from signey.ubuntu.com (82.211.81.166): icmp_seq=2 ttl=43 time=109 ms
64 bytes from signey.ubuntu.com (82.211.81.166): icmp_seq=3 ttl=43 time=100 ms

--- ubuntu.com ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2001ms
rtt min/avg/max/mdev = 99.982/103.450/109.419/4.254 ms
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
E repita os passos iguais do caso 1 para reiniciar o serviço e testar o ping de internet.

# Configurando a rede interna
Esse tutorial visa uma rede interna cabeada
Se quiser usar wireless ou fazer uma bridge cabeada wireless vá para
https://help.ubuntu.com/community/Router
e lá tem as instruções

Seguindo com o caso cabeado você ainda vai ter que editar o /etc/network/interfaces colocando agora as configurações do eth1
Abaixo um exemplo de configuração de eth1
```
# Set up the internal wired network
#
# Don't forget to change eth1 to the proper name of the internal
# wired network interface if applicable.
#
auto eth1
iface eth1 inet static
    address 192.168.0.1
    network 192.168.0.0
    netmask 255.255.255.0
    broadcast 192.168.0.255
```
# Script muito legal que configura basicamente o NAT para utilização

Primeiramente usamos a linha de comando para setar duas váriaveis que serão utilizadas no script, que você pode opcionalmente colocar dentro do script. EXTIF é a interface externa INTIF é a interface interna.
```
EXTIF="eth0"
INTIF="eth1"
```
