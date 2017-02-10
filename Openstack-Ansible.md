# Configuração do deploy do Openstack usando o Ansible:

Openstack-Ansible [[https://github.com/openstack/openstack-ansible]] é um projeto open source criado pela Rackspace [[https://www.rackspace.com]] para fazer o deploy de nuvens Openstack de um maneira mais fácil. O processo consiste em descrever o ambiente Openstack em arquivos de configuração e então o Openstack-Ansible faz o uso do Ansible para instalar os serviços do Openstack em containers LXC.

Atualmente a versão estável em uso do Openstack é a versão Newton e esta é a versão que está sendo utilizada no projeto. O texto a seguir refere-se a uma descrição resumida dos passos para realizar o deploy do Openstack utilizando como referencia o guia de instalação disponível em: [[http://docs.openstack.org/developer/openstack-ansible/install-guide/]].

# Configuração do ambiente:
Um ambiente de teste foi criado com os seguintes componentes de hardware: 6 computadores servidores e um Switch Datacom DM4100.

O processo de instalar a aplicação em um servidor de aplicações (chamado de deployment) é feito através de uma das máquinas, chamada de deploy. No nosso ambiente existem cinco máquinas alvo (target). Nelas serão instalados os serviços openstack (nova-compute, neutron, cinder, glance ...) e serviços terceiros de que o openstack necessita para garantir seu funcionamento (serviço de banco de dados, de fila de mensagens...).  
Para isso, existe uma máquina para realizar a instanciação e nela temos a aplicação do Cobbler (para gerenciamento da instalação do sistema operacional nas máquinas target - Ubuntu 14.04) e os scripts de orquestração do Openstack-Ansible. Entre as cinco máquinas target, duas são destinadas para serviços de infraestrutura do Openstack (infra1 e infra2), duas para instância de máquinas virtuais (compute1 e compute2) e uma para servir de back-end de armazenamento (storage1).
As máquinas possuem duas interfaces de rede. Uma das interfaces foi destinada à rede do cobbler para instalação do sistema operacional pela rede (PXE-boot). O endereço IP nessa interface das máquinas target é atribuído pelo serviço dhcp na máquina deploy gerenciado pelo cobbler. Na máquina de deploy, essa interface possui endereço fixo, que serve como gateway para as máquinas target. A outra interface possui a descrição das vlans das redes necessárias para os serviços do Openstack.

##infra1:
```
endereço IP da interface PXE-cobbler: 10.240.0.11 (atribuído pelo dhcp)
endereço IP da interface Openstack na vlan 10 (bridge de gerenciamento do container): 172.29.236.11
endereço IP da interface Openstack na vlan 20 (bridge de storage): 172.29.244.11
endereço IP da interface Openstack na vlan 30 (bridge de tunelamento vxlan): 172.29.240.11
```

##infra2:
```
endereço IP da interface PXE-cobbler: 10.240.0.12 (atribuído pelo dhcp)
endereço IP da interface Openstack na vlan 10 (bridge de gerenciamento do container): 172.29.236.12
endereço IP da interface Openstack na vlan 20 (bridge de storage): 172.29.244.12
endereço IP da interface Openstack na vlan 30 (bridge de tunelamento vxlan): 172.29.240.12
```

##compute1:
```
endereço IP da interface PXE-cobbler: 10.240.0.31 (atribuído pelo dhcp)
endereço IP da interface Openstack na vlan 10 (bridge de gerenciamento do container): 172.29.236.121
endereço IP da interface Openstack na vlan 20 (bridge de storage): 172.29.244.121
endereço IP da interface Openstack na vlan 30 (bridge de tunelamento vxlan): 172.29.240.121
```

##compute2:
```
endereço IP da interface PXE-cobbler: 10.240.0.32 (atribuído pelo dhcp)
endereço IP da interface Openstack na vlan 10 (bridge de gerenciamento do container): 172.29.236.122
endereço IP da interface Openstack na vlan 20 (bridge de storage): 172.29.244.122
endereço IP da interface Openstack na vlan 30 (bridge de tunelamento vxlan): 172.29.240.122
```

##storage1:
```
endereço IP da interface PXE-cobbler: 10.240.0.41 (atribuído pelo dhcp)
endereço IP da interface Openstack na vlan 10 (bridge de gerenciamento do container): 172.29.236.131
endereço IP da interface Openstack na vlan 20 (bridge de storage): 172.29.244.131
```

Para que o deploy ocorra corretamente é necessário que a máquina de deploy (onde o ansible é executado) esteja na mesma rede camada 2 de gerenciamento de container. Essa configuração reduz a taxa de falhas devido a problemas de conectividade. Esses são os endereços da máquina Deploy:

##deploy:
```
endereço IP da interface que serve cobbler: 10.240.0.1 (atribuído pelo dhcp)
endereço IP da interface Openstack na vlan 10 (bridge de gerenciamento do container): 172.29.236.1
```

O diagrama a seguir representa a configuração adotada:
![Diagrama Testbed](https://github.com/asgard-lab/datacom2016/blob/master/images/Diagrama_Openstack4.png)

Os arquivos de interface utilizados em cada uma das máquinas encontram-se salvos no diretório Interfaces desse repositório.

#Preparação do servidor de deploy:
O ambiente da testbed foi modelado com o servidor deploy separado dos servidores destinados aos serviços Openstack. É possível configurar o servidor deploy em um dos nós infra, mas como no nosso ambiente o servidor deploy também é responsável por servir imagens de instalação pelo Cobbler, problemas de conflito podem ocorrer durante a execução dos playbooks, pois alguns arquivos de configuração já se encontram modificados. O sistema operacional utilizado foi Ubuntu 14.04. É importante lembrar que esse servidor roda os serviços do cobbler, e age como uma espécie de NAT para acesso externo aos nós Openstack.
Os seguintes passos foram realizados no servidor de deploy:

###Configuração do sistema operacional:
**1:** Atualizar as listas de fonte dos pacotes:
```
# apt-get update
```
**2:** Atualizar os pacotes de sistema e o kernel:
```
# apt-get dist-upgrade
```
**3:** Reiniciar o servidor  
**4:** Instalar os pacotes de software adicionais caso eles não tenham sido instalados durante a instalação do sistema:
```
# apt-get install aptitude build-essential git ntp ntpdate openssh-server python-dev sudo
```
**5:** Configurar NTP para sincronizar com um time source adequado

###Instalação dos pacotes sources e das dependências:
**1:** Clone o último release estável do repositório git do OpenStack-Ansible no diretório /opt/openstack-ansible. A versão utilizada no projeto foi a versão Newton:

```
# git clone -b stable/newton https://git.openstack.org/openstack/openstack-ansible   /opt/openstack-ansible
```

**2:** Mudar para o diretório /opt/openstack-ansible, e  rodar o script bootstrap do Ansible:

```
# scripts/bootstrap-ansible.sh
```

#Preparação dos servidores target:
Através do cobbler, o Ubuntu 14.04 foi instalado nos nós target pela rede de PXE. O arquivo de interfaces, localizado em /etc/network/interfaces foi configurado de acordo com os endereços descritos anteriormente.

###Configuração do sistema operacional:
**1:** Atualizar as listas de fonte dos pacotes:
```
# apt-get update
```
**2:** Atualizar os pacotes de sistema e o kernel:
```
# apt-get dist-upgrade
```
**3:** Reiniciar o servidor  
**4:** Instalar os pacotes de software adicionais caso eles não tenham sido instalados durante a instalação do sistema:
```
# apt-get install bridge-utils debootstrap ifenslave ifenslave-2.6 lsof lvm2 ntp ntpdate openssh-server sudo tcpdump vlan
```
**5:** Adcionar os módulos kernel apropriados ao arquivo /etc/modules para habilitar VLAN:
```
# echo '8021q' >> /etc/modules
```
**6:** Configurar NTP para sincronizar com um time source adequado   
**7:** Reiniciar o servidor para ativar as mudanças e usar o novo kernel.

###Configuração das chaves SSH
Ansible utiliza SSH para conectar o servidor de deploy aos servidores target.
Em cada um dos servidores target é necessário copiar o conteúdo do arquivo de chave pública (localizado em /root/.ssh/id_rsa.pub) do servidor para o arquivo /root/.ssh/authorized_keys.

###Configuração do storage
O serviço de Block Storage (cinder) e os containers LXC que rodam a infraestrutura Openstack podem utilizar, opcionalmente, LVM para seu armazenamento de dados. Para isso, é necessário criar um volume group LVM no nó de storage chamado cinder-volumes.  
Uma opção é executar esses comandos:
```
# pvcreate --metadatasize 2048 physical_volume_device_path
# vgcreate cinder-volumes physical_volume_device_path
```
Na nossa configuração, já criamos o volume-group na instalação do sistema operacional no nó de storage. Isso é realizado no arquivo de presseed.

#Configuração do deploy

O ansible referencia alguns arquivos que contém diretivas de configuração mandatórias e opcionais. Antes de rodar os playbooks do ansible é necessário modificar esses arquivos, para definir o ambiente alvo. Algumas configurações incluem:
* A rede do servidor target para definir as interfaces de bridges e as redes
* Uma lista de servidores target nos quais se deve instalar o software
* A relação entre rede virtual e rede física para o funcionamento do neutron
* Senha para todos os serviços

###Configuração inicial do ambiente

1. Copiar o conteúdo do diretório _/opt/openstack-ansible/etc/openstack_deploy_ ao diretório _/etc/openstack_deploy_.
2. Mudar para o diretório _/etc/openstack_deploy_.
3. Copiar o arquivo de exemplo _openstack_user_config.yml.example_ para o arquivo _/etc/openstack_deploy/openstack_user_config.yml_.
4. Revisar o arquivo _openstack_user_config.yml_ e fazer as mudanças necessárias para definir o ambiente Openstack.

A configuração no arquivo _openstack_user_config.yml_ define quais servidores rodam os containers e os serviços instanciados pelo Openstack-Ansible. Por exemplo, servidores listados na seção **shared-infra_hosts** rodam containers para vários dos serviços compartilhados que o ambiente Openstack requer. Alguns desses serviços incluem bancos de dados, Memcached e RabbitMQ.  
Nossa configuração segue o exemplo do ambiente de teste no link: [[http://docs.openstack.org/developer/openstack-ansible/install-guide/app-config-test.html#test-environment-config]]. Nesse exemplo, existe um nó infra, um nó compute e um nó storage. A única diferença no nosso ambiente é que possuímos um nó infra e um nó compute a mais. O único arquivo que foi necessário editar foi _openstack_user_config.yml_. Como se trata de um ambiente de teste, não foi necessário editar o arquivo _/etc/openstack_deploy/user_variables.yml_, que permite sobrescrever algumas configurações nos playbooks (como por exemplo, a definição do serviço de back-end de armazenamento), pois as configurações default do Openstack já são suficientes. 

Nesse repositório temos dois exemplos de arquivos de configuração. Um deles considera o ambiente descrito anteriormente. Entretanto, essa configuração não funciona muito bem, por não ter definido o endereço externo do load balancer. Outro arquivo de configuração, que descreve um ambiente mais simples, e pode ser encontrado nesse link: [[https://github.com/asgard-lab/datacom2016/blob/master/ArqConfOpenstack/openstack_user_config2.yml]], funcionou melhor. Nessa configuração, temos apenas um nó infra (representado pela máquina Dell). Como essa máquina possui três interfaces de rede, destinamos uma das interfaces para acesso externo, e recebemos um endereço por meio do dhcp nessa interface. Esse endereço foi colocado no campo da definição do endereço externo do load balancer.

###Configuração das credenciais dos serviços
É necessário configurar as credenciais para cada serviço nos arquivos _/etc/openstack_deploy/*_secrets.yml_. A opção **keystone_auth_admin_password** configura a senha de admin do tenant para a API do Openstack e o acesso por Dashboard.

É recomendável usar o script pw-token-gen.py para gerar valores randômicos para as variáveis em cada arquivo que contenha credenciais do serviço:

```
# cd /opt/openstack-ansible/scripts
# python pw-token-gen.py --file /etc/openstack_deploy/user_secrets.yml
```

#Removendo um nó compute

Depois de pronto o deploy, pode ser que seja necessário remover um dos nós compute. O repositório openstack-ansible-ops contém um playbook para realizar a remoção do nó compute. Para isso, realizar os seguintes passos:

1 - Desabilitar todos os serviços do Openstack rodando no nó compute. Isso pode incluir os serviços nova-compute e o agente do neutron.

```
# Run these commands on the compute node to be removed
# stop nova-compute
# stop neutron-linuxbridge-agent

```

2 - Fazer o clone do repositório openstack-ansible-ops no nó deploy:

```
$ git clone https://git.openstack.org/openstack/openstack-ansible-ops \
  /opt/openstack-ansible-ops
```

3 - Rodar o playbook ansible remove_compute_node.yml com a variável host_to_be_removed setada:

```
$ cd /opt/openstack-ansible-ops/ansible_tools/playbooks
openstack-ansible remove_compute_node.yml \
-e host_to_be_removed="<name-of-compute-host>"
```
