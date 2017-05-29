# Instalação do Cobbler no Ubuntu Server 14.04

Cobbler é um servidor de instalações Linux que permite rápida configuração de ambientes de instalação através da rede. Sua principal função é aglutinar e automatizar muitas tarefas associadas ao Linux para que você não precise passar por vários comandos e aplicações quando está instanciando novos sistemas operacionais, e em alguns casos, quando deseja modificar sistemas existentes. Cobbler pode ajudar com provisionamento, gerenciamento DNS e DHCP, atualizações de pacotes, gerenciamento de energia e muito mais. Mais informações em: [[http://cobbler.github.io/]].

## Configuração das máquinas alvo (Target)
As máquinas target devem ser configuradas, através da BIOS, para realizar o boot com prioridade pela rede, e as máquinas devem ter suporte a boot PXE (somente máquinas extremamente antigas não tem). Cada máquina possui uma interface de BIOS distinta, mas basta verificar a seção de boot e ordem dos dispositivos inicializáveis e mudar a ordem de prioridade.

## Configuração da máquina de deploy
O ubuntu server 14.04 deve ser instalado na máquina de deploy. Considerando uma máquina com pelo menos duas interfaces de rede, atribuir uma dessas interfaces à conexão com a internet e outra para a rede interna que estará conectada a uma topologia de rede na qual as máquinas target também estarão conectadas.

### Exemplo:
Máquina com interfaces de rede eth0 e eth1.  
**eth0:** conexão com a internet. Endereço IP determinado pelo servidor DHCP da rede.  
**eth1:** rede interna, a interface é configurada com um endereço IP fixo. Para isso, abrir o arquivo **/etc/network/interfaces** e editar com as configurações de sua topologia de rede, por exemplo:  
```
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).

# The loopback network interface
auto lo
iface lo inet loopback

# The primary network interface
auto eth0
iface eth0 inet dhcp
# This is an autoconfigured IPv6 interface
iface eth0 inet6 auto

auto eth1
iface eth1 inet static
address 10.240.0.1
netmask 255.255.255.0

```
Nesse exemplo, a interface eth1 tem o endereço IP estático 10.1.1.100 atribuído a ela.

## Instalação do Cobbler na máquina de deploy
Instalar os pacotes necessários (realizar essas operações como usuário root):  
```
apt-get install cobbler dhcp3-server
```

Para o ubuntu 16 ou mais recente
```
sudo apt-get install -y cobbler isc-dhcp-server
```

### Configuração do servidor DHCP
Para que o boot das máquinas target pela rede tenha sucesso, é necessário configurar o servidor DHCP na máquina de deploy.  
Abrir o arquivo de configuração **/etc/cobbler/settings** e editar as seguintes linhas (de acordo com a configuração de rede adotada):
```
manage_dhcp: 1
restart_dhcp: 1
next_server: 10.240.0.1
server: 10.240.0.1
```

O OpenSSL foi utilizado para gerar uma senha root criptografada para estabelecer aos sistemas durante o kickstart. A senha nesse exemplo foi ubuntu, gerando uma senha criptografada, a partir dos comandos:
```
openssl passwd -1
```
No arquivo: **/etc/cobbler/settings**, editar o seguinte parâmetro com a senha criptografada:

```
default_password_crypted: "$1$97sljX94$AeRmWXeHwDExxPsP8xJh71"
```


Abrir o arquivo de configuração **/etc/cobbler/modules.conf** e editar as seguintes linhas:
```
[dhcp]
module = manage_isc
```
Abrir o arquivo de configuração **/etc/default/isc-dhcp-server** e configurar a interface de rede que o servidor DHCP irá escutar (no nosso exemplo, eth1):
```
INTERFACES=eth1
```
Abrir o arquivo **/etc/cobbler/dhcp.template** e ajustar as configurações de DHCP, alterando a rede, os intervalos de endereços IP de rede e a máscara de sub-rede para ficar equivalente a configuração adotada. No nosso exemplo, o seguinte trecho foi alterado:
```
subnet 192.168.236.0 netmask 255.255.255.0 {
     option routers             192.168.236.1;
     option domain-name-servers 8.8.8.8;
     option subnet-mask         255.255.255.0;
     range dynamic-bootp        192.168.236.100 192.168.236.254;
     default-lease-time         21600;
     max-lease-time             43200;
     next-server                $next_server;
```
Para:
```
subnet 10.240.0.0 netmask 255.255.255.0 {
     option routers             10.240.0.1;
     option domain-name-servers 10.240.0.1;
     option domain-name         "deploy";
     option subnet-mask         255.255.255.0;
     range dynamic-bootp        10.240.0.10 10.240.0.254;
     default-lease-time         21600;
     max-lease-time             43200;
     next-server                $next_server;
```

### Configuração do servidor DNS
Assim como o servidor DHCP, editar o arquivo **/etc/cobbler/settings**, nas seguintes linhas:
```
manage_dns: 1
bind_master: 10.240.0.1
```
O valor da variável em bind_master garantirá que todos as máquinas PXE conseguirão comunicar com o bind server (deploy) corretamente.
No mesmo arquivo de configuração, é necessário estabelecer as variáveis **manage_forward_zones** e **manage_reverse_zones**. Em **manage_forward_zones** é necessário colocar o nome de domínio no qual os sistemas farão o boot. Em **manage_reverse_zones** colocar o lookup reverso do endereço IP da rede.

Em **/etc/cobbler/settings**, por exemplo, para **manage_forward_zones**:
```
manage_forward_zones: ['example.com']
  
## se existir várias zonas, vai ficar assim ##
  
manage_forward_zones: ['example.com', 'foo.example.com', 'bar.com']

## No nosso servidor, que tem como hostname deploy a configuração ficou assim

manage_forward_zones: ['deploy']

```
Para **manage_reverse_zones**:
```
## se a rede for classe C (192.168.1.0/24), a configuração ficará da seguinte maneira ##
  
manage_reverse_zones: ['192.168.1']
  
## se a rede for classe B (172.168.0.0/16), a configuração ficará da seguinte maneira ##
  
manage_reverse_zones: ['172.168']
 
## se a rede for classe A (10.0.0.0/8), a configuração ficará da seguinte maneira #
 
manage_reverse_zones: ['10']

## No nosso servidor a configuração ficou assim 

manage_reverse_zones: ['10.240.0']

## Ficou dessa maneira pois apesar de ser da faixa 10, estamos utilizando a máscara 255.255.255.0, equivalente a classe C
```

É necessário editar o arquivo **/etc/cobbler/named.template** para que a porta listen-on tenha o endereço IP interno do ambiente cobbler.

```
options {
          ## IP address of the interface the server listens on
          listen-on port 53 { 192.168.1.160; };
          directory       "/var/named";
          dump-file       "/var/named/data/cache_dump.db";
          statistics-file "/var/named/data/named_stats.txt";
          memstatistics-file "/var/named/data/named_mem_stats.txt";
          allow-query     { any; };
          recursion yes;
         
          ## This line sets up DNS forwarding. This is so that for all the hostnames the server can't resolve itself
          ## it asks the configured servers to resolve it for it. After the initial query, the local server can resolve
          ## the dns queries itself. This example uses the Google Public DNS servers, but you should use your own local DNS servers
          forwarders { 8.8.8.8; 8.8.4.4; };
};
logging {
        channel default_debug {
                file "data/named.run";
                severity dynamic;
        };
};
#for $zone in $forward_zones
zone "${zone}." IN{
    type master;
    file "$zone";
  
    ## Add these two lines to allow DNS querying
    allow-update { any; };
    notify no;
};
#end for
#for $zone, $arpa in $reverse_zones
zone "${arpa}." IN {
    type master;
    file "$zone";
  
    ## Add these two lines to allow DNS querying
    allow-update { any; };
    notify no;
};
#end for


## NO NOSSO CASO FICOU ASSIM

options {
          ## IP address of the interface the server listens on
          listen-on port 53 { 10.240.0.1; };
          directory       "/var/named";
          dump-file       "/var/named/data/cache_dump.db";
          statistics-file "/var/named/data/named_stats.txt";
          memstatistics-file "/var/named/data/named_mem_stats.txt";
          allow-query     { any; };
          recursion yes;
         
          ## This line sets up DNS forwarding. This is so that for all the hostnames the server can't resolve itself
          ## it asks the configured servers to resolve it for it. After the initial query, the local server can resolve
          ## the dns queries itself. This example uses the Google Public DNS servers, but you should use your own local DNS servers
          forwarders { 200.18.99.1; 200.133.224.5; 200.136.207.5; };
};
logging {
        channel default_debug {
                file "data/named.run";
                severity dynamic;
        };
};

#for $zone in $forward_zones
zone "${zone}." {
    type master;
    file "/etc/bind/db.$zone";
    allow-update { any; };
    notify no;
};

#end for
#for $zone, $arpa in $reverse_zones
zone "${arpa}." {
    type master;
    file "/etc/bind/db.$zone";
    allow-update { any; };
    notify no;
};

#end for


```

## Importando os arquivos ISO para boot:
Com as informações de DHCP configuradas, é necessário configurar o sistema que será instalado nas máquinas target. Para isso, uma distro do cobbler será criada. O Ubuntu Server 14.04.5 foi importado nesse exemplo.  
Fazer do download da ISO do Ubuntu Server 14.04.5:
```
wget http://releases.ubuntu.com/14.04.5/ubuntu-14.04.5-server-amd64.iso
```
Montar no sistema a ISO do ubuntu:
```
mount -o loop ubuntu-14.04.5-server-amd64.iso /mnt
```
Importar a ISO do Ubuntu no cobbler para criar a distro do cobbler:
```
cobbler import --name=ubuntu-14.04.5-server-amd64 --path=/mnt
```
Por fim, desmontar do sistema a ISO do Ubuntu:
```
umount /mnt
```
##Substituição do sources.list
Quando se utiliza arquivos Preseed (de pré-configuração) do próprio Cobbler, ou personalizados, o Cobbler irá reescrever o arquivo **sources.list** para baixar os pacotes vindos do servidor Cobbler. O arquivo Pressed que foi utilizado nesse exemplo referencia o arquivo sources.list definido em [[Preseed|https://raw.githubusercontent.com/jameswthorne/default-ubuntu-sources.list/master/trusty-sources.list]], que faz download dos pacotes de [[archive.ubuntu.com]] ao invés do servidor do Cobbler.

```
wget https://raw.githubusercontent.com/jameswthorne/default-ubuntu-sources.list/master/trusty-sources.list -O /var/www/html/trusty-sources.list
```


##Configuração de uma Profile do Cobbler:
Uma profile do cobbler faz o mapeamento de um KickStart ou de um arquivo Preseed para uma distro do cobbler. O arquivo de Preseed utilizado nesse exemplo pode ser encontrado nesse repositório.
Criar o arquivo **/var/lib/cobbler/kickstarts/ubuntu-server-14.04-unattended-cobbler.seed** e preencher com o conteúdo do arquivo de pressed desse repositório.
Depois, criar uma profile do Cobbler, e associá-la ao arquivo de preseed configurado:
```
cobbler profile add \
--name ubuntu-14.04.5-server-unattended \
--distro ubuntu-14.04.5-server-x86_64 \
--kickstart /var/lib/cobbler/kickstarts/ubuntu-server-14.04-unattended-cobbler.seed
```

#Configurar um sistema Cobbler:
Para que a instalação seja totalmente automática sem interação com o usuário é necessário criar um sistema cobbler (cobbler system) que descreva a máquina. Para isso, é necessário ter o endereço MAC da interface na qual a máquina irá realizar o boot PXE e o nome dessa interface. É necessário determinar o nome do servidor e o endereço IP que esse servidor irá receber (que deve estar na mesma sub-rede do cobbler). Essas informações devem ser distintas para cada sistema adicionado.
###Exemplo:
**MAC**: d0:27:88:04:c0:d6  
**Interface**: eth0  
**Nome**: ubuntu  
**IP**:10.240.0.101

```
cobbler system add \
--name=ubuntu \
--mac=d0:27:88:04:c0:d6 \
--profile=ubuntu-14.04.5-server-unattended \
--hostname=ubuntu \
--interface=eth0 \
--ip-address=10.240.0.101 \
--subnet=255.255.255.0 \
--gateway=10.240.0.1 \
--name-servers=200.18.99.1 200.133.224.5 \
--kopts="interface=eth0"
```

Por fim, reiniciar e sincronizar o cobbler:

```
service cobbler restart
cobbler sync
```

# Considerações Finais

Antes de realizar qualquer operação do cobbler, é necessário verificar se o apache está funcionando.
```
service apache2 status
```
O erro: "httpd does not appear to be running and proxying cobbler, or SELinux is in the way", que é emitido pelo cobbler, pode ser causado pelo mal funcionamento do apache.  

Uma solução para esse problema:  
Criar o diretório:
```
mkdir -p /etc/apache2/conf.d/
```
Verificar se o comando:
```
grep conf.d /etc/apache2/apache2.conf
```

dá a resposta:
```
Include conf.d/
```
Se não, incluir essa linha no arquivo. Por fim, fazer um restart do serviço:

```
sudo /etc/init.d/apache2 restart
```

# Outros comandos que podem ser úteis

Para listar os sistemas operacionais já adicionados no Cobbler
```
cobbler system list
```

Caso seja necessário remover uma entrada de sistema operacional no Cobbler utilize o seguinte comando (onde storage_ubuntu é o nome da máquina exemplo que está sendo removida)
```
sudo cobbler system remove --name=storage_ubuntu
```

## Problema na instalação automática através do Cobbler devido a uma configuração prévia do LVM:
Esse problema pode ocorrer quando se tenta instalar o ubuntu para substituir uma instalação anterior do CentOS. Uma solução realizar o boot por uma sessão live e colocar o seguinte comando:

```
sudo vgdisplay
```
Com a informação do grupo a ser deletado, rodar o seguinte comando:
```
sudo vgremove <groupname>
```

# Configuração deploy como NAT
Para garantir que os sistemas da rede interna consigam acesso a internet, é necessário garantir que a máquina deploy faça encaminhe as requisições dessas máquinas e comporte-se como um NAT. Considerando o seguinte cenário:

```
eth0 - WAN IP público 
eth1 - LAN IP privado
```

No arquivo **/etc/sysctl.conf**, descomentar a seguinte linha:

```
net.ipv4.ip_forward=1
```

Para habilitar IP masquerading, colocar os seguintes comandos no terminal:
```
sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE

sudo iptables -A FORWARD -i eth1 -o eth0 -m state --state RELATED,ESTABLISHED -j ACCEPT

sudo iptables -A FORWARD -i eth0 -o eth1 -j ACCEPT
```

Para que a alteração em **/etc/sysctl.conf** tenha efeito, rodar o seguinte comando:

```
sudo sysctl -p /etc/sysctl.conf
```

#DHCPD Ubuntu 16


Exemplo de rede feita no ubuntu 16 que parou de dar erro no serviço isc dhcp
```
 vim /etc/hcp/dhcpd.conf
```

```
subnet 10.240.0.0 netmask 255.255.0.0 {
range 10.240.0.2 10.240.2.250;
option domain-name-servers 192.168.1.1, 192.168.0.1;
option routers 10.240.0.1;
option broadcast-address 10.0.255.255;
}
```
#Referência

Tutorial Cobbler: [[https://thornelabs.net/2015/11/26/install-and-configure-cobbler-on-ubuntu-1404.html]]

Tutorial Cobbler - Com DNS e DHCP: [[https://hcc-docs.unl.edu/pages/viewpage.action?pageId=2851383]]

NAT: [[http://askubuntu.com/questions/590920/ubuntu-14-04-as-a-gateway-router-and-a-firewall]]