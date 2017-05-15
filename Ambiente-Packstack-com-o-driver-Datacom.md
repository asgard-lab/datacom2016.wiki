# Ambiente Packstack com o driver Datacom

O ambiente de desenvolvimento do driver datacom foi montado em um servidor Centos7. Os serviços do Openstack foram instalados seguindo a arquitetura All-In-One usando o RDO Packstack para esse fim.

O RDO Packstack é um utilitário que utiliza módulos Puppet para instanciar várias partes do Openstack em múltiplos servidores por ssh. É possível realizar toda instanciação do Openstack em um único servidor também.

O switch datacom foi virtualizado em uma máquina virtual utilizando kvm.

A seguir, são detalhados os passos para a preparação do servidor antes de realizar a instalação do Openstack AIO por meio do packstack. É recomendável que uma das interfaces seja configurada com endereço estático. No nosso ambiente, para essa demonstração, o endereço adotado para essa interface foi 192.168.88.15.

## Preparação do servidor CentOS

Esses primeiros passos são realizados como root.

```
su -
```
Editar um dos arquivos de interface (de preferência, uma interface que tenha saída para a internet), indicando um endereço fixo para essa interface. No nosso ambiente de demonstração, uma das interfaces foi conectada via cabo ethernet ao mikrotic do Asgard, e ele foi configurado para servir ao endereço mac dessa interface um endereço IP fixo. O endereço foi definido como 192.168.88.50 para demonstração.

No CentOS, os arquivos de interface se encontram dentro do diretório localizado no caminho **/etc/sysconfig/network-scripts/** e seguem o padrão de nome ifcfg-\<nome-da-interface\>.