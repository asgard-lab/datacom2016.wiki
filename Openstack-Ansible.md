# Configuração do deploy do Openstack usando o Ansible:

Openstack-Ansible [[https://github.com/openstack/openstack-ansible]] é um projeto open source criado pela Rackspace para fazer o deploy de nuvens Openstack mais fácil. O processo consiste em descrever o ambiente Openstack em arquivos de configuração e então, o openstack-ansible faz o uso do Ansible para instalar os serviços do Openstack da fonte em containers LXC. Atualmente, a versão estável em uso do Openstack é a versão Newton.

# Configuração do ambiente:

Nossa testbed Openstack é formada por 5 máquinas target e uma máquina separada para realizar o deploy. Dessas 5 máquinas, duas são destinadas para serviços de infraestrutura do Openstack (infra1 e infra2), duas para instância de máquinas virtuais (compute1 e compute2) e uma para servir de back-end de armazenamento (storage1).
As máquinas possuem duas interfaces de rede. Uma das interfaces foi destinada à rede do cobbler para instalação do sistema operacional pela rede (PXE-boot). A outra interface possui as vlans das redes necessárias para os serviços do Openstack.

##infra1:
```
**endereço IP da interface PXE-cobbler: ** 10.240.0.11 (atribuído pelo dhcp)
**endereço IP da interface
```