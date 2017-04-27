# Instalação do Vagrant no Ubuntu 17.04 (Zesty Zapus)

O Vagrant é uma ferramenta para criar dinamicamente máquinas virtuais do VirtualBox da Oracle. ele pode ser utilizado também para máquinas virtuais kvm.
Começamos instalando em um linux instalado o ubuntu desktop
Para descobrir a versão do seu linux use o comando:
```
uname -a
```
A saída deverá sair assim
```
Linux ubuntu17 4.10.0-19-generic #21-Ubuntu SMP Thu Apr 6 17:04:57 UTC 2017 x86_64 x86_64 x86_64 GNU/Linux
```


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