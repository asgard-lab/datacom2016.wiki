# Ambiente de testes com switches Datacom

O ambiente de testes do driver datacom foi montado em servidores Centos7. Um desses servidores tem os serviços do Openstack instalados seguindo a arquitetura All-In-One (ele é ao mesmo tempo o nó controller, network e compute). O outro servidor tem o papel de nó compute. 

O RDO Packstack foi utilizado para montar esse ambiente. Ele é um utilitário que utiliza módulos Puppet para instanciar várias partes do Openstack em múltiplos servidores por ssh. É possível realizar toda instanciação do Openstack em um único servidor também.

Nesse ambiente de testes foram utilizados dois switches Datacom: um da família 4100 - 48p e outro da família 4000 - 24p.

# Descrição do ambiente

O diagrama a seguir representa a configuração adotada:
![Diagrama Testbed](https://github.com/asgard-lab/datacom2016/blob/master/images/Diagrama_Openstack4.png)

# Preparação do servidor CentOS