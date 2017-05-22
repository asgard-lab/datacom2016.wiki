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
systemctl is-enabled NetworkManager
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
# Instale o serviço de DHCP
Instale o serviço de DHCP com o comando:
```
sudo apt-get install isc-dhcp-server
```

# Configurando o servidor DHCP
```
vim /etc/dhcp/dhcpd.conf 
```
E esse é um exemplo de um arquivo (supondo que sua rede seja dessa faixa)
```
option subnet-mask 255.255.0.0;
option broadcast-address 10.240.255.255;
option routers 10.240.0.1;
option domain-name "yoda.local";
option domain-name-servers ns1.yoda.local, ns2.yoda.local;

default-lease-time 600;
max-lease-time 7200;

subnet 10.240.0.0 netmask 255.255.0.0 {
range 10.240.0.2 10.240.255.254;
option domain-name-servers 8.8.8.8, 8.8.4.4;
option routers 10.240.0.1;
option broadcast-address 10.240.255.255;
}

```
Depois no arquivo /etc/default/isc-dhcp-server qual a interface irá servir DHCP
No meu caso com o nome da interface servidora DHCp era enp1s0f0 ficou
```
INTERFACESv4="enp1s0f0"
INTERFACESv6=""
```

# Script muito legal que configura basicamente o NAT para utilização

Primeiramente usamos a linha de comando para setar duas váriaveis que serão utilizadas no script, que você pode opcionalmente colocar dentro do script. EXTIF é a interface externa INTIF é a interface interna.
```
EXTIF="eth0"
INTIF="eth1"
```
Crie um arquivo, digamos nat.sh

```
touch nat.sh
```
Dê permissão de execução no script
```
chmod a+x nat.sh
```

Coloque o seguinte conteudo dentro do arquivo
```
echo -e "\n\nLoading simple rc.firewall-iptables version $FWVER..\n"
DEPMOD=/sbin/depmod
MODPROBE=/sbin/modprobe

EXTIF="eth0"
INTIF="eth1"
#INTIF2="eth0"
echo "   External Interface:  $EXTIF"
echo "   Internal Interface:  $INTIF"

#======================================================================
#== No editing beyond this line is required for initial MASQ testing == 
echo -en "   loading modules: "
echo "  - Verifying that all kernel modules are ok"
$DEPMOD -a
echo "----------------------------------------------------------------------"
echo -en "ip_tables, "
$MODPROBE ip_tables
echo -en "nf_conntrack, " 
$MODPROBE nf_conntrack
echo -en "nf_conntrack_ftp, " 
$MODPROBE nf_conntrack_ftp
echo -en "nf_conntrack_irc, " 
$MODPROBE nf_conntrack_irc
echo -en "iptable_nat, "
$MODPROBE iptable_nat
echo -en "nf_nat_ftp, "
$MODPROBE nf_nat_ftp
echo "----------------------------------------------------------------------"
echo -e "   Done loading modules.\n"
echo "   Enabling forwarding.."
echo "1" > /proc/sys/net/ipv4/ip_forward
echo "   Enabling DynamicAddr.."
echo "1" > /proc/sys/net/ipv4/ip_dynaddr 
echo "   Clearing any existing rules and setting default policy.."

iptables-restore <<-EOF
*nat
-A POSTROUTING -o "$EXTIF" -j MASQUERADE
COMMIT
*filter
:INPUT ACCEPT [0:0]
:FORWARD DROP [0:0]
:OUTPUT ACCEPT [0:0]
-A FORWARD -i "$EXTIF" -o "$INTIF" -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT 
-A FORWARD -i "$INTIF" -o "$EXTIF" -j ACCEPT
-A FORWARD -j LOG
COMMIT
EOF

echo -e "\nrc.firewall-iptables v$FWVER done.\n"
```

Teste seu script
```
sudo sh nat.sh
```

E agora teste seu script em uma máquina da rede interna, se ela for linux você pode testar pingando o DNS do google: (cuidado para não fazer isso de dentro da Ufscar)
Comando para rodar em uma OUTRA MÁQUINA DENTRO DA REDE INTERNA
```
ping -c 3 -W 10 8.8.8.8
```

Se pingou significa que seu linux ubuntu é um servidor NAT

Faça seu script rodar toda vez que reiniciar copiando ele para /etc/init.d e para /etc/rc2.d/ com os comandos

```
sudo cp nat.sh /etc/init.d/
sudo ln -s /etc/init.d/nat.sh /etc/rc2.d/S95masquradescript
```

# Adicional
Algumas versões do ubuntu precisam disso
Confira se o comando abaixo da a resposta 1
```
cat /proc/sys/net/ipv4/ip_forward
```
Resposta esperada
```
1
```

Se der a resposta zero então rode o comando
```
sysctl -w net.ipv4.ip_forward=1

```

E confira novamente se a resposta foi 1
```
cat /proc/sys/net/ipv4/ip_forward
```
Resposta esperada
```
1
```


Referências
https://help.ubuntu.com/community/Router

A se utilizar ainda
https://help.ubuntu.com/community/Router/Firewall
https://help.ubuntu.com/community/dhcp3-server