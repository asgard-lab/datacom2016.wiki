# Configuração do switch datacom para o Openstack Ansible

```
Building configuration...
!
! Board models in this configuration:
! Unit 1: ETH44GT+4GC+S+L3
!
hostname DM4100
!
username admin access-level 15
username admin password 7 d033e22ae348aeb5660fc2140aec35850c4da997
username guest access-level 0
username guest password 7 35675e68f4b5af7b995d9205ad0fc43842f16450
!
ip telnet server
ip http server
ip http secure-server
no ip ssh server
!
ip snmp-server
ip snmp-server community public ro
!
interface vlan 1
 name DefaultVlan
 set-member untagged ethernet range 1/7 1/48
!        
interface vlan 10
 set-member tagged ethernet range 1/1 1/7
!        
interface vlan 20
 set-member tagged ethernet range 1/1 1/6
!        
interface vlan 30
 set-member tagged ethernet range 1/1 1/6
!        
vlan-group 1
vlan-group 1 vlan all
!        
interface mgmt-eth
 ip address 192.168.0.25/24
!        
spanning-tree 1
spanning-tree 1 vlan-group 1
! 

```
As portas 1 a 6 equivalem à rede do Openstack. Elas fazem parte de 3 vlans, que segregam a rede de gerenciamento (10), a rede tunel - vxlan (20) e a rede de armazenamento - storage (30). Foram configuradas como tagged para permitir o tráfego de mais de uma vlan na mesma porta. A porta 7 está conectada a uma interface no servidor deploy, por esse motivo, ela é tanto tagged quanto untagged, pois ela faz parte tanto da rede do cobbler, quanto da rede de gerenciamento do Openstack (na vlan 10). As portas 7 a 12 são as portas da rede do cobbler, utilizada para provisionar os servidores com uma imagem do Ubuntu, permitindo o boot via pxe. Elas são untagged.