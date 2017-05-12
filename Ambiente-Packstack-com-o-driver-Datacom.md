# Ambiente Packstack com o driver Datacom

O ambiente de desenvolvimento do driver datacom foi montado em um servidor Centos7. Os serviços do Openstack foram instalados seguindo a arquitetura All-In-One usando o RDO Packstack para esse fim.

O RDO Packstack é um utilitário que utiliza módulos Puppet para instanciar várias partes do Openstack em múltiplos servidores pré-instalados por ssh. É possível realizar toda instanciação do Openstack em um único servidor também.

A seguir, são detalhados os passos para a preparação do servidor antes de realizar a instalação do Openstack AIO por meio do packstack. É recomendável que uma das interfaces seja configurada com endereço estático. No nosso ambiente, para essa demonstração, o endereço adotado para essa interface foi 192.168.88.15.