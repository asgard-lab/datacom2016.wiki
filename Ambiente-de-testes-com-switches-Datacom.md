# Ambiente de testes com switches Datacom

O ambiente de testes do driver datacom foi montado em servidores Centos7. Um desses servidores tem os serviços do Openstack instalados seguindo a arquitetura All-In-One (ele é ao mesmo tempo o nó controller, network e compute). O outro servidor tem o papel de nó compute. 

O RDO Packstack foi utilizado para montar esse ambiente. Ele é um utilitário que utiliza módulos Puppet para instanciar várias partes do Openstack em múltiplos servidores por ssh. É possível realizar toda instanciação do Openstack em um único servidor também.

Nesse ambiente de testes foram utilizados dois switches Datacom: um da família 4100 - 48p e outro da família 4000 - 24p.

# Descrição do ambiente

O diagrama a seguir representa a configuração adotada:
![Diagrama Testbed](https://github.com/asgard-lab/datacom2016/blob/master/images/topologiaTestes.jpeg)

**Rede de Gerenciamento Openstack:** Rede com endereços públicos, também utilizada para a instanciação do Openstack via packstack.  

**Rede vlan tagged**: rede interna vlan (em cada nó) que passa pelos switches datacom, sem espaço IP, apenas conexão física.

**Rede de Gerenciamento Datacom:** Uma das interfaces do nó controller é destinada à rede de gerenciamento dos switches. Essa rede interliga as interfaces de gerenciamento do switch datacom com a interface destinada a esse fim no controller. O endereço adotado nessa interface estática no nó controller foi 192.168.0.15. Os endereços dos switches são 192.168.0.25 e 192.168.0.26.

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

# Portando o Driver Datacom para o ambiente

Os passos seguintes mostram como portar o driver datacom dentro do ambiente packstack. Esses ajustes são realizados no nó controller.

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

Dois arquivos devem ser copiados para diretórios específicos. O arquivo de criação e remoção das tabelas do driver datacom (datacom_init_opt.py) e o arquivo de configuração do plugin ml2 que descreve o ambiente (ml2_conf_datacom.ini). Para facilitar, esses arquivos encontram-se no diretório raiz do repositório do driver.

```
cp /usr/lib/python2.7/site-packages/neutron/plugins/ml2/drivers/datacom/datacom_init_ops.py /usr/lib/python2.7/site-packages/neutron/db/migration/alembic_migrations/
cp /usr/lib/python2.7/site-packages/neutron/plugins/ml2/drivers/datacom/ml2_conf_datacom.ini /etc/neutron/plugins/ml2/
```

Agora, é necessário ajustar o banco de dados do neutron para que ele comporte as tabelas do driver datacom. Para isso, é utilizado o _wrapper_ do neutron **neutron-db-manage**, que utiliza a biblioteca Alembic para gerenciar a migração. Primeiramente, é necessário gerar o arquivo de configuração do banco de dados:

```
neutron-db-manage --config-file /etc/neutron/neutron.conf --config-file /etc/neutron/plugins/ml2/ml2_conf.ini revision -m "datacom"
```

Os arquivos **/etc/neutron/neutron.conf** e **/etc/neutron/plugins/ml2/ml2_conf.ini** armazenam as opções de configuração que são necessárias para o comando, como por exemplo a string de conexão ao banco de dados que está presente no primeiro arquivo.

Esse comando gera dois arquivos de saída, pois atualmente, as migrações são divididas em 2 branches: um contract e um expand. No expand, são colocadas operações como a criação de tabelas, no contract, são colocadas operações como a destruição das tabelas. As operações são colocadas dentro da função upgrade.

Nessa nova abordagem, o método downgrade não existe mais. Desse modo, o código relativo à remoção das tabelas foi colocado no arquivo que foi gerado dentro do branch contract, no método upgrade desse arquivo.

Exemplo do conteúdo do arquivo **/usr/lib/python2.7/site-packages/neutron/db/migration/alembic_migrations/versions/newton/expand/cf094aef71b3_datacom.py**

```
Revision ID: cf094aef71b3
Revises: 5cd92597d11d
Create Date: 2017-05-26 14:57:55.967276

"""

# revision identifiers, used by Alembic.
revision = 'cf094aef71b3'
down_revision = '5cd92597d11d'

from alembic import op
import sqlalchemy as sa



def upgrade():
    op.create_table(
        'datacomnetwork',
        sa.Column('id', sa.String(length=36), nullable=False),
        sa.Column('vlan', sa.Integer(), nullable=False, autoincrement=False),
        sa.Column('name', sa.String(length=30), nullable=True),
        sa.PrimaryKeyConstraint('id'))

    op.create_table(
        'datacomport',
        sa.Column('id', sa.String(length=36), nullable=False),
        sa.Column('network_id', sa.String(length=36), nullable=False, 
            autoincrement=False),
        sa.Column('neutron_port_id', sa.String(length=36),
            autoincrement=False),
        sa.Column('interface', sa.Integer(), nullable=False,
            autoincrement=False),
        sa.Column('switch', sa.String(length=36), nullable=False),
        sa.ForeignKeyConstraint(['network_id'], ['datacomnetwork.id'] ),
        sa.PrimaryKeyConstraint('id'))

```

Exemplo do conteúdo do arquivo **/usr/lib/python2.7/site-packages/neutron/db/migration/alembic_migrations/versions/newton/contract/a58344504775_datacom.py**

```
Revision ID: a58344504775
Revises: 5c85685d616d
Create Date: 2017-05-26 14:57:55.989990

"""

# revision identifiers, used by Alembic.
revision = 'a58344504775'
down_revision = '5c85685d616d'

from alembic import op
import sqlalchemy as sa



def upgrade():
    op.drop_table('datacomport')
    op.drop_table('datacomnetwork')

```

**Obs:** o nome (id + datacom) e o caminho desses arquivos são informados na saída do comando neutron-db-manage.

Após cada uma das edições, rodar o seguinte comando:

```
neutron-db-manage --config-file /etc/neutron/neutron.conf --config-file /etc/neutron/plugins/ml2/ml2_conf.ini upgrade head
```

O último arquivo a ser modificado é neutron-server.service, para a chamada do driver funcionar.

```
sudo nano /usr/lib/systemd/system/neutron-server.service 
```

Na linha ExecStart, adicionar o seguinte:

```
--config-file /etc/neutron/plugins/ml2/ml2_conf_datacom.ini
```

Exemplo de como ficará após a edição:
```
ExecStart=/usr/bin/python /usr/bin/neutron-server  --config-file /usr/share/neutron/neutron-dist.conf --config-file /etc/neutron/neutron.conf --config-file /etc/neutron/plugin.ini  --config-file /etc/neutron/plugins/ml2/ml2_conf_datacom.ini --log-file /var/log/neutron/server.log
```

Atualizar o serviço que utiliza esse arquivo:

```
systemctl daemon-reload
```

Por fim, rodar novamente o comando packstack, indicando o arquivo de respostas com a adição do mechanism driver datacom:

```
packstack --answer-file=newton-answer.txt
```

Configurações do newton-answer.txt:

```
CONFIG_CONTROLLER_HOST=192.168.88.150
CONFIG_COMPUTE_HOSTS=192.168.88.150,192.168.88.156
CONFIG_NETWORK_HOSTS=192.168.88.150
CONFIG_PROVISION_DEMO=n
CONFIG_CEILOMETER_INSTALL=n
CONFIG_KEYSTONE_ADMIN_PW=stack
CONFIG_NEUTRON_ML2_TYPE_DRIVERS=vlan
CONFIG_NEUTRON_ML2_MECHANISM_DRIVERS=openvswitch,datacom
CONFIG_NEUTRON_ML2_TENANT_NETWORK_TYPES=vlan
CONFIG_NEUTRON_ML2_VLAN_RANGES=physnet1:1000:2000
CONFIG_NEUTRON_OVS_BRIDGE_MAPPINGS=physnet1:br-eth1

```

# Configuração da rede

Nessa sessão será descrita a configuração da rede interna de comunicação entre as VMs. O acesso à internet não foi configurado nesse ambiente de teste.

É necessário verificar se os arquivos de configuração **ml2_conf.ini** (no nó controller) e **openvswitch_agent.ini** (no nó controller e no nó compute) possuem os atributos corretos de uma rede vlan. Esses arquivos se encontram no caminho **/etc/neutron/plugins/ml2**.

No arquivo **ml2_conf.ini**, no nó controller, garantir que:
```
Na sessão ml2
tenant_network_types =vlan
type_drivers = vlan
mechanism_drivers =openvswitch,datacom

Na sessão ml2_type_vlan
network_vlan_ranges =physnet1:1000:2000
```
No arquivo **openvswitch_agent.ini**, no nó controller e no nó compute, garantir que:

```
integration_bridge = br-int
bridge_mappings = physnet1:br-eth1
```
O nó controller também é o nó network na configuração adotada. É necessário editar o arquivo de configuração da interface da rede de gerenciamento Openstack (nesse ambiente, a interface em1 do nó controller), deixando de associar o endereço estático a essa interface e associando esse endereço a uma bridge, chamada de br-ex.

Conteúdo de /etc/sysconfig/network-scripts/ifcfg-em1
```
DEVICE=em1
ONBOOT=yes
```

Criar o arquivo de configuração da br-ex:

Conteúdo de /etc/sysconfig/network-scripts/ifcfg-br-ex
```
DEVICE=br-ex
TYPE=Ethernet
BOOTPROTO=static
ONBOOT=yes
NM_CONTROLLED=no
IPADDR=192.168.88.150
PREFIX=24
GATEWAY=192.168.88.1
PEERDNS=yes
DNS1=208.67.222.222
```
A outra interface dos servidores deve ser configurada para garantir a conexão entre as VMs passando pelo switch datacom. Nessa interface não é configurado nenhum endereço, ela é apenas ligada à bridge da rede interna. No nó controller, é a interface em2:

Conteúdo de /etc/sysconfig/network-scripts/ifcfg-em2
```
DEVICE=em2
TYPE=Ethernet
BOOTPROTO=none
ONBOOT=yes
NM_CONTROLLED=no
```

No nó compute2, a interface destinada para a rede vlan é a interface enp1s0f1.
 
Conteúdo de /etc/sysconfig/network-scripts/ifcfg-enp1s0f1:
```
DEVICE=enp1s0f1
TYPE=Ethernet
BOOTPROTO=none
ONBOOT=yes
NM_CONTROLLED=no
```

Por fim, é necessário criar as bridges e realizar o bind às interfaces físicas equivalentes:

No nó controller:

```
ovs-vsctl add-br br-ex   
ovs-vsctl add-br br-eth1 
ovs-vsctl add-port br-ex em1;
ovs-vsctl add-port br-eth1 em2; systemctl restart network
```

No nó compute2:

```
ovs-vsctl add-br br-eth1
ovs-vsctl add-port br-eth1 enp1s0f1; systemctl restart network
```

# Apêndice
### Configuração do endereço da interface de gerenciamento do switch Datacom  

```
DM4000#configure
DM4000(config)#interface mgmt-eth 
DM4000(config-if-mgmt-eth)#ip address 192.168.0.26/24
```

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