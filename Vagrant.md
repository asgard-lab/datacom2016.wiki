# Instalação do Cobbler no Ubuntu Server 14.04

Cobbler é um servidor de instalações Linux que permite rápida configuração de ambientes de instalação através da rede. Sua principal função é aglutinar e automatizar muitas tarefas associadas ao Linux para que você não precise passar por vários comandos e aplicações quando está instanciando novos sistemas operacionais, e em alguns casos, quando deseja modificar sistemas existentes. Cobbler pode ajudar com provisionamento, gerenciamento DNS e DHCP, atualizações de pacotes, gerenciamento de energia e muito mais. Mais informações em: [[http://cobbler.github.io/]].

## Configuração das máquinas alvo (Target)
As máquinas target devem ser configuradas, através da BIOS, para realizar o boot com prioridade pela rede, e as máquinas devem ter suporte a boot PXE (somente máquinas extremamente antigas não tem). Cada máquina possui uma interface de BIOS distinta, mas basta verificar a seção de boot e ordem dos dispositivos inicializáveis e mudar a ordem de prioridade.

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
address 10.240.0.1
netmask 255.255.255.0

```