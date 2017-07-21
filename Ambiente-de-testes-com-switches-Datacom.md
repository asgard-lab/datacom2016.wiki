# Ambiente de testes com switches Datacom

O ambiente de testes do driver datacom foi montado em servidores Centos7. Um desses servidores tem os serviços do Openstack instalados seguindo a arquitetura All-In-One (ele é ao mesmo tempo o nó controller, network e compute). O outro servidor tem o papel de nó compute. 

O RDO Packstack foi utilizado para montar esse ambiente. Ele é um utilitário que utiliza módulos Puppet para instanciar várias partes do Openstack em múltiplos servidores por ssh. É possível realizar toda instanciação do Openstack em um único servidor também.

Nesse ambiente de testes foram utilizados dois switches Datacom: um da família 4100 - 48p e outro da família 4000 - 24p.
=======================
Os passos a seguir descrevem a instanciação do Openstack em apenas um nó seguindo uma arquitetura AIO, e depois a adição de um nó compute. A adição do
=======================

# Descrição do ambiente

O diagrama a seguir representa a configuração adotada:
![Diagrama Testbed](https://github.com/asgard-lab/datacom2016/blob/master/images/topologiaTestes.jpeg)

**Rede de Gerenciamento Openstack:** Rede com endereços públicos, também utilizada para a instanciação do Openstack via packstack.  

**Rede vlan tagged**: rede interna vlan (em cada nó) que passa pelos switches datacom, sem espaço IP, apenas conexão física.

**Rede de Gerenciamento Datacom:** Uma das interfaces do nó controller é destinada à rede de gerenciamento dos switches. Essa rede interliga as interfaces de gerenciamento do switch datacom com a interface destinada a esse fim no controller. O endereço adotado nessa interface estática no nó controller foi 192.168.0.15. Os endereços dos swithces são 192.168.0.25 e 192.168.0.26.

# Preparação do servidor CentOS

Editar o arquivo de interfaces destinado à rede de gerenciamento do Openstack no nó controller e no nó compute2. Essa interface deve ser estática.

### Exemplo das interfaces:

Nó controller:
```
TYPE=Ethernet
BOOTPROTO=static
DEFROUTE=yes
PEERDNS=no
PEERROUTES=yes
IPV4_FAILURE_FATAL=no
IPV6INIT=yes
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_PEERDNS=yes
IPV6_PEERROUTES=yes
IPV6_FAILURE_FATAL=no
IPV6_ADDR_GEN_MODE=stable-privacy
NAME=em1
DEVICE=em1
ONBOOT=yes
NM_CONTROLLED="no"
HWADDR=74:86:7a:fa:44:ed
IPADDR=192.168.88.150
NETMASK=255.255.255.0
DNS1=208.67.222.222
GATEWAY=192.168.88.1

```

Nó compute2:

```
TYPE="Ethernet"
BOOTPROTO="static"
DEFROUTE="no"
PEERDNS="no"
PEERROUTES="no"
IPV4_FAILURE_FATAL="no"
IPV6INIT="yes"
IPV6_AUTOCONF="yes"
IPV6_DEFROUTE="yes"
IPV6_PEERDNS="yes"
IPV6_PEERROUTES="yes"
IPV6_FAILURE_FATAL="no"
IPV6_ADDR_GEN_MODE="stable-privacy"
NAME="enp4s0"
DEVICE="enp4s0"
ONBOOT="yes"
IPADDR=192.168.88.156
NETMASK=255.255.255.0
DNS1=208.67.222.222
GATEWAY=192.168.88.1

```

Desabilitar em ambos os nós alguns serviços:

```
systemctl disable firewalld
systemctl stop firewalld
systemctl disable NetworkManager
systemctl stop NetworkManager
systemctl enable network
systemctl start network
```

Para evitar problemas de permissão enquanto o packstack estiver rodando, é recomendável desabilitar o SELinux no servidor. Desabilitando o SELinux e verificando a sua configuração:

```
setenforce 0 ; sed -i 's/=enforcing/=disabled/g' /etc/sysconfig/selinux
getenforce           #(A resposta esperada é Permissive)
```

# Rodando o utilitário Packstack

Os comandos a seguir foram realizados como usuário comum, no nó controller.

Instalando o repositório Openstack:

```
sudo yum install -y centos-release-openstack-newton
```

Instalando o utilitário Packstack:

```
sudo yum update -y
sudo yum install -y openstack-packstack
```

Gerando um arquivo de configuração do Packstack:

```
packstack --gen-answer-file=newton-answer.txt
```

Editando o arquivo de configuração do packstack gerado anteriormente (newton-answer.txt) para descrever o ambiente, nos seguintes campos (lembrando que o endereço do nó controller é 192.168.88.150 e o endereço do nó compute2 é 192.168.88.156):

```
CONFIG_CONTROLLER_HOST=192.168.88.150
CONFIG_COMPUTE_HOSTS=192.168.88.150,192.168.88.156
CONFIG_NETWORK_HOSTS=192.168.88.150
CONFIG_PROVISION_DEMO=n
CONFIG_CEILOMETER_INSTALL=n
CONFIG_KEYSTONE_ADMIN_PW=stack
CONFIG_NEUTRON_ML2_TYPE_DRIVERS=vlan
CONFIG_NEUTRON_ML2_MECHANISM_DRIVERS=openvswitch
CONFIG_NEUTRON_ML2_TENANT_NETWORK_TYPES=vlan
CONFIG_NEUTRON_ML2_VLAN_RANGES=physnet1:1000:2000
CONFIG_NEUTRON_OVS_BRIDGE_MAPPINGS=physnet1:br-eth1

```

Nesse momento o mechanism driver listado é apenas o openvswitch. Depois de portar o driver, o packstack será rodado novamente indicando o novo mechanism driver datacom.

Rodar o comando packstack, indicando as novas configurações:

```
packstack --answer-file=newton-answer.txt
```
# Configuração da rede

Nessa sessão será descrita a configuração da rede interna de comunicação entre as VMs. O acesso à internet não foi configurado nesse ambiente de teste.

# Portando o driver para o ambiente



# Apêndice
### Configuração do endereço da interface de gerenciamento do switch Datacom
### Configuração do hostname da máquina

É necessário garantir que o hostname da máquina seja o mesmo que está listado no arquivo de configuração ml2_conf_datacom.ini.

Trocando e configurando o hostname (caso necessário):
```
#Troca o nome do hostname
hostnamectl set-hostname packstack

#Confere a troca do hostname
hostnamectl status
```
Editar o arquivo /etc/sysconfig/network com o nome do servidor (nesse exemplo, compute2):
```
HOSTNAME=compute2

```