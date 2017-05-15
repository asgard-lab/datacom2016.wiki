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
Editar um dos arquivos de interface (de preferência, uma interface que tenha saída para a internet), indicando um endereço fixo para essa interface. No nosso ambiente de demonstração, uma das interfaces foi conectada via cabo ethernet ao mikrotic do Asgard, e ele foi configurado para servir ao endereço mac dessa interface um endereço IP fixo. O endereço foi definido como 192.168.88.15 para demonstração.

No CentOS, os arquivos de interface se encontram dentro do diretório localizado no caminho **/etc/sysconfig/network-scripts/** e seguem o padrão de nome ifcfg-\<nome-da-interface\>.

```
nano /etc/sysconfig/network-scripts/ifcfg-enp15s0
```

Conteúdo preenchido nesse arquivo:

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
NAME=enp13s0
UUID=db216ad3-d10b-4d80-ad4e-976b9dfe028c
DEVICE=enp13s0
ONBOOT=yes
NM_CONTROLLED="no"
HWADDR=00:25:90:72:78:3a
IPADDR=192.168.88.50
NETMASK=255.255.255.0
DNS1=192.168.88.1
```

Editar o arquivo **/etc/sysconfig/network**. Esse arquivo é utilizado para especificar informações relativas à configuração de rede desejada.

```
NETWORKING=yes        #Indica que Networking deve ser configurado
GATEWAY=192.168.88.1  #Endereço do gateway
HOSTNAME=packstack    #FQDN do servidor
```

Trocando e configurando o hostname (caso necessário):

```
#Troca o nome do hostname
hostnamectl set-hostname packstack

#Confere a troca do hostname
hostnamectl status
```
Desabilitando alguns serviços:

```
systemctl disable firewalld
systemctl stop firewalld
systemctl disable NetworkManager
systemctl stop NetworkManager
systemctl enable network
systemctl start network
```
Para evitar problemas de permissão enquanto o packstack estiver rodando, é recomendável desabilitar o SELinux no servidor.
Desabilitando o SELinux e verificando a sua configuração:

```
setenforce 0 ; sed -i 's/=enforcing/=disabled/g' /etc/sysconfig/selinux
getenforce           #(A resposta esperada é Permissive)
```

Verificar se as configurações de DNS estão corretas. No arquivo **/etc/resolv.conf** deve estar listado o endereço do servidor DNS. Se não estiver, adicionar essa informação ao arquivo.

```
nameserver 192.168.88.1
```

Editar o arquivo **/etc/environment** com o conteúdo:

```
LANG=en_US.utf-8
LC_ALL=en_US.utf-8
```

Garantindo que o usuário packstack (que é o usuário criado nesse servidor) esteja listado no arquivo de sudoers:

```
echo "packstack ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
```

## Rodando o utilitário Packstack e configuração da rede

Os comandos a seguir foram realizados como usuário comum, no caso, com poderes de privilégio do usuário packstack.

Instalando o repositório Openstack:

```
sudo yum install -y centos-release-openstack-newton
```

Instalando o utilitário Packstack:

```
sudo yum update -y
sudo yum install -y openstack-packstack
```

Rodando packstack para instalar o Openstack:

```
packstack --allinone --os-ceilometer-install=n --default-password=stack --os-neutron-ml2-mechanism-drivers=openvswitch
```

As opções adotadas incluem uma senha mais simples para os serviços que requerem autenticação e poder de administração e a utilização do openvswitch nas configurações de rede. Para evitar instalação de serviços desnecessários que podem aumentar o tempo desse passo, o ceilometer não é instalado.

Depois de finalizada a instalação, o packstack cria algumas bridges necessárias para a configuração de rede.
Para verificar, basta rodar o comando **ovs-vsctl show** e uma resposta similar a resposta abaixo será mostrada:

```
[root@packstack]# ovs-vsctl show 
1767e50b-ce3d-4237-9d9f-57827aea975c
    Manager "ptcp:6640:127.0.0.1"
        is_connected: true
    Bridge br-ex
        Port br-ex
            Interface br-ex
                type: internal
        Port "qg-120df867-d4"
            Interface "qg-120df867-d4"
                type: internal
    Bridge br-tun
        Controller "tcp:127.0.0.1:6633"
            is_connected: true
        fail_mode: secure
        Port br-tun
            Interface br-tun
                type: internal
        Port patch-int
            Interface patch-int
                type: patch
                options: {peer=patch-tun}
    Bridge br-int
        Controller "tcp:127.0.0.1:6633"
            is_connected: true
        fail_mode: secure
        Port br-int
            Interface br-int
                type: internal
        Port patch-tun
            Interface patch-tun
                type: patch
                options: {peer=patch-int}
        Port "tap221493a5-23"
            tag: 1
            Interface "tap221493a5-23"
                type: internal
        Port "qr-56c9a0a2-c2"
            tag: 1
            Interface "qr-56c9a0a2-c2"
                type: internal
    ovs_version: "2.5.0"
```

É necessário associar a bridge br-ex a uma interface. Na nossa demonstração, a interface enp15s0 foi utilizada para esse fim.

Editar o arquivo de interface indicando que a br-ex está ligada a essa interface. O conteúdo do arquivo de configuração da interface (lembrando que essa é uma interface separada da interface configurada anteriormente) deve se parecer com:

```
TYPE=Ethernet
BOOTPROTO=none
NAME=enp15s0
UUID=2d9dd14b-f8d4-4143-8309-7e84311272a8
DEVICE=enp15s0
ONBOOT=yes
OVS_BRIDGE=br-ex
DEVICETYPE=ovs
HWADDR="00:25:90:72:78:3b"
TYPE=OVSPort
```

Criar um arquivo de configuração no diretório de scripts de configuração de interface descrevendo a bridge br-ex:

```
cd /etc/sysconfig/network-scripts/
touch ifcfg-br-ex
nano ifcfg-br-ex
```

O conteúdo desse arquivo é o seguinte:

```
DEVICE=br-ex
DEVICETYPE=ovs
TYPE=OVSBridge
BOOTPROTO=none

```

Adicionar o ligamento entre a bridge e a interface:

```
ovs-vsctl add-port br-ex enp15s0
```
No print abaixo, é possível perceber que a bridge br-ex está ligada à interface enp15s0.
```
[root@packstack ~]# ovs-vsctl show 
1767e50b-ce3d-4237-9d9f-57827aea975c
    Manager "ptcp:6640:127.0.0.1"
    Bridge br-ex
        Controller "tcp:127.0.0.1:6633"
        fail_mode: secure
        Port "enp15s0"
            Interface "enp15s0"
        Port br-ex
            Interface br-ex
                type: internal
        Port "qg-120df867-d4"
            Interface "qg-120df867-d4"
                type: internal
        Port phy-br-ex
            Interface phy-br-ex
                type: patch
                options: {peer=int-br-ex}
    Bridge br-tun
        Controller "tcp:127.0.0.1:6633"
        fail_mode: secure
        Port br-tun
            Interface br-tun
                type: internal
        Port patch-int
            Interface patch-int
                type: patch
                options: {peer=patch-tun}
    Bridge br-int
        Controller "tcp:127.0.0.1:6633"
        fail_mode: secure
        Port br-int
            Interface br-int
                type: internal
        Port int-br-ex
            Interface int-br-ex
                type: patch
                options: {peer=phy-br-ex}
        Port patch-tun
            Interface patch-tun
                type: patch
                options: {peer=patch-int}
    ovs_version: "2.5.0"
```

Alguns arquivos de configuração do Openstack devem ser editados para configurar a rede Vlan. Na versão Newton do Openstack, utilizando o openvswitch como mechanism driver, esses arquivos são os arquivos **ml2_conf.ini** e **openvswitch_agent.ini**. É importante salientar que essas opções podem estar em arquivos diferentes em  diferentes versões do openstack, ou quando se escolher utilizar de um mechanism driver distinto. Esses arquivos se encontram no caminho **/etc/neutron/plugins/ml2**. Essa configuração é perdida quando se roda o utilitário do packstack, então é bom sempre checar se ainda está configurado dessa maneira.

No ml2_conf.ini:

```
Na sessão ml2
tenant_network_type=vlan
type_drivers = vlan

Na sessão ml2_type_vlan
network_vlan_ranges = physnet-ex:1:1000
```

No openvswitch_agent.ini

```
bridge_mappings = physnet-ex:br-ex
```

## Portando o Driver Datacom:

Os passos seguintes mostram como portar o driver datacom dentro do ambiente packstack, considerando que a imagem do switch datacom já se encontra virtualizada no ambiente e que seja possível conectar a interface de gerência dentro do servidor.

Instalação dos pacotes necessários:

```
sudo yum install python-pip -y
sudo yum install python-wheel -y

sudo pip install --upgrade requests
sudo pip install requests_toolbelt
sudo pip install oslo.serialization
```

Alguns arquivos de configuração devem ser modificados para poder portar o driver. Dependendo da versão do Openstack que foi instalada pelo packstack, o caminho da localização dos arquivos pode ser diferente. Uma dica é procurar por esses arquivos pelo comando find. 

Depois de instalado o packstack, deve-se informar ao packstack que existirá uma opção de driver datacom. Dentro do diretório site-packages, do python 2.7, existe um arquivo chamado neutron_350.py. É necessário editar esse arquivo e na OPTION_LIST dentro opção **os-neutron-ml2-mechanism-drivers** adicionar a opção datacom.

```
nano /usr/lib/python2.7/site-packages/packstack/plugins/neutron_350.py
```

Exemplo de como ficará após a edição:

```
            {"CMD_OPTION": "os-neutron-ml2-mechanism-drivers",
             "CONF_NAME": "CONFIG_NEUTRON_ML2_MECHANISM_DRIVERS",
             "PROMPT": ("Enter a comma separated ordered list of networking "
                        "mechanism driver entrypoints"),
             "OPTION_LIST": ["logger", "test", "linuxbridge", "openvswitch",
                             "hyperv", "ncs", "arista", "cisco_nexus",
                             "mlnx", "l2population", "sriovnicswitch", "datacom"],
             "VALIDATORS": [validators.validate_multi_options],
             "DEFAULT_VALUE": "openvswitch",
             "MASK_INPUT": False,
             "LOOSE_VALIDATION": False,
             "USE_DEFAULT": False,
             "NEED_CONFIRM": False,
             "CONDITION": False},

```

Editar também o arquivo entry_points, no caminho **/usr/lib/python2.7/site-packages/neutron-9.2.0-py2.7.egg-info/** (lembrando que dependendo da versão, o caminho pode ser diferente).

```
nano /usr/lib/python2.7/site-packages/neutron-9.2.0-py2.7.egg-info/entry_points.txt
```

Dentro da seção **[neutron.ml2.mechanism_drivers]**, adicionar a seguinte linha:

```
datacom = neutron.plugins.ml2.drivers.datacom.mech_datacom:DatacomDriver
```

Exemplo de como ficará após a edição:
```
[neutron.ml2.mechanism_drivers]
fake_agent = neutron.tests.unit.plugins.ml2.drivers.mech_fake_agent:FakeAgentMechanismDriver
l2population = neutron.plugins.ml2.drivers.l2pop.mech_driver:L2populationMechanismDriver
linuxbridge = neutron.plugins.ml2.drivers.linuxbridge.mech_driver.mech_linuxbridge:LinuxbridgeMechanismDriver
logger = neutron.tests.unit.plugins.ml2.drivers.mechanism_logger:LoggerMechanismDriver
macvtap = neutron.plugins.ml2.drivers.macvtap.mech_driver.mech_macvtap:MacvtapMechanismDriver
openvswitch = neutron.plugins.ml2.drivers.openvswitch.mech_driver.mech_openvswitch:OpenvswitchMechanismDriver
sriovnicswitch = neutron.plugins.ml2.drivers.mech_sriov.mech_driver.mech_driver:SriovNicSwitchMechanismDriver
test = neutron.tests.unit.plugins.ml2.drivers.mechanism_test:TestMechanismDriver
datacom = neutron.plugins.ml2.drivers.datacom.mech_datacom:DatacomDriver

```

Depois dessas edições, o código do driver deve ser colocado dentro do diretório de drivers. No nosso ambiente, esse diretório era **/usr/lib/python2.7/site-packages/neutron/plugins/ml2/drivers/datacom** (O diretório datacom foi criado nesse caminho).

```
git clone https://github.com/asgard-lab/driver /usr/lib/python2.7/site-packages/neutron/plugins/ml2/drivers/datacom

```







