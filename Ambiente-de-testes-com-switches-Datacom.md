# Ambiente de testes com switches Datacom

O ambiente de testes do driver datacom foi montado em servidores Centos7. Um desses servidores tem os serviços do Openstack instalados seguindo a arquitetura All-In-One (ele é ao mesmo tempo o nó controller, network e compute). O outro servidor tem o papel de nó compute. 

O RDO Packstack foi utilizado para montar esse ambiente. Ele é um utilitário que utiliza módulos Puppet para instanciar várias partes do Openstack em múltiplos servidores por ssh. É possível realizar toda instanciação do Openstack em um único servidor também.

Nesse ambiente de testes foram utilizados dois switches Datacom: um da família 4100 - 48p e outro da família 4000 - 24p.

# Descrição do ambiente

O diagrama a seguir representa a configuração adotada:
![Diagrama Testbed](https://github.com/asgard-lab/datacom2016/blob/master/images/topologiaTestes.jpeg)

**Rede de Gerenciamento Openstack:** Rede com endereços públicos, também utilizada para a instanciação do Openstack via packstack.  

**Rede vlan tagged**: rede interna vlan (em cada nó) que passa pelos switches datacom, sem espaço IP, apenas conexão física.

**Rede de Gerenciamento Datacom:** Uma das interfaces do nó controller é destinada à rede de gerenciamento dos switches. Essa rede interliga as interfaces de gerenciamento do switch datacom com a interface destinada a esse fim no controller. O endereço adotado nessa interface estática no nó controller foi 192.168.0.15. Os endereços dos swithces são 192.168.0.25 e 192.168.0.26.

# Preparação do servidor CentOS

# Apêndice A
## Configuração do endereço da interface de gerenciamento do switch Datacom