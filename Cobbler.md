# Instalação do Cobbler no Ubuntu Server 14.04

Cobbler é um servidor de instalações Linux que permite rápida configuração de ambientes de instalação através da rede. Ele junta e automatiza muitas tarefas associadas ao Linux então você não precisa passar por vários comandos e aplicações quando está instanciando novos sistemas operacionais, e em alguns casos, modificar sistemas existentes. Cobbler pode ajudar com provisionamento, gerenciamento DNS e DHCP, atualizações de pacotes, gerenciamento de energia e muito mais. [[Cobbler|http://cobbler.github.io/]]

## Configuração das máquinas alvo (Target)
As máquinas target devem ser configuradas, através da BIOS, para realizar o boot com prioridade pela rede. Cada máquina possui uma interface de BIOS distinta, mas basta verificar a seção de boot e mudar a ordem de prioridade.

## Configuração da máquina de deploy
O ubuntu server 14.04 deve ser instalado na máquina de deploy. Considerando uma máquina com pelo menos duas interfaces de rede, atribuir uma dessas interfaces à conexão com a internet e outra para a rede interna que estará conectada a uma topologia de rede na qual as máquinas target também estarão conectadas.
###Exemplo:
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
address 10.1.1.100
netmask 255.255.255.0

```
Nesse exemplo, a interface eth1 tem o endereço IP estático 10.1.1.100 atribuído a ela.

## Instalação do Cobbler na máquina de deploy
Instalar os pacotes necessários (realizar essas operações como usuário root):  
    `apt-get install cobbler dhcp3-server`








