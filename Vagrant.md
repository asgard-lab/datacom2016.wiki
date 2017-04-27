# Instalação do Vagrant no Ubuntu 17.04 (Zesty Zapus)

O Vagrant é uma ferramenta para criar dinamicamente máquinas virtuais do VirtualBox da Oracle. ele pode ser utilizado também para máquinas virtuais kvm.
Começamos instalando em um linux instalado o ubuntu desktop
Para descobrir a versão do seu linux use o comando:
```
uname -a
```
A saída deverá sair assim
```
Linux ubuntu17 4.10.0-19-generic #21-Ubuntu SMP Thu Apr 6 17:04:57 UTC 2017 x86_64 x86_64 x86_64 GNU/Linux
```

Instale o git na máquina alvo
```
sudo apt-get -y install git
```

Depois disso clone o diretório do Vagrant do GitHub para um diretório na máquina alvo
```
git clone https://github.com/mitchellh/vagrant.git
```

Depois entre no diretorio criado
```
cd /path/to/your/vagrant/clone
```
Instale também o Ruby para Ubuntu/Debian com o comando
```
sudo apt-get install -y ruby-full
```
E o ruby bundler
```
apt install -y ruby-bundler
``` 

Agora sim, comece a instalação do vagrant a partir do comando
```
bundle install
```




parte que não entendi ainda
$ bundle --binstubs exec
This will generate files in exec/, including vagrant. You can now specify the full path to the exec/vagrant anywhere on your operating system:

$ /path/to/vagrant/exec/vagrant init -m hashicorp/precise64
Note that you will receive warnings that running Vagrant like this is not supported. It's true. It's not. You should listen to those warnings.

If you do not want to specify the full path to Vagrant (i.e. you just want to run vagrant), you can create a symbolic link to your exec:

$ ln -sf /path/to/vagrant/exec/vagrant /usr/local/bin/vagrant
When you want to switch back to the official Vagrant version, simply remove the symlink.



Se a instalação falhar pode instalar uma versão um pouco mais antiga do vagrant usando
```
sudo apt-get install vagrant
```

Confira se sua CPU suporta virtualização
```
egrep -c '(vmx|svm)' /proc/cpuinfo
```

Se suportar e se não tiver instalado é importante instalar o libvirt-kvm
``` 
sudo apt-get install -y qemu-kvm libvirt-bin ubuntu-vm-builder bridge-utils
```
Para testar se tudo deu certo use o comando
```
kvm-ok 
```
Instale o apititude
```
sudo apt-get install -y aptitude
```
Aproveite e instale o virt-manager
```
sudo aptitude install -y kvm libvirt-bin ubuntu-vm-builder qemu-kvm virtinst virt-manager virt-viewer
```

Para ensinar o vagrant a usar kvm e libvirt
```
vagrant plugin install vagrant-libvirt
```

Agradecimentos
http://www.lucainvernizzi.net/blog/2014/12/03/vagrant-and-libvirt-kvm-qemu-setting-up-boxes-the-easy-way/


## Configuração das máquinas alvo (Target)
As máquinas target devem ser configuradas, através da BIOS, para realizar o boot com prioridade pela rede, e as máquinas devem ter suporte a boot PXE (somente máquinas extremamente antigas não tem). Cada máquina possui uma interface de BIOS distinta, mas basta verificar a seção de boot e ordem dos dispositivos inicializáveis e mudar a ordem de prioridade.

## Configuração da máquina de deploy
O ubuntu server 14.04 deve ser instalado na máquina de deploy. Considerando uma máquina com pelo menos duas interfaces de rede, atribuir uma dessas interfaces à conexão com a internet e outra para a rede interna que estará conectada a uma topologia de rede na qual as máquinas target também estarão conectadas.
###Exemplo:
Máquina com interfaces de rede eth0 e eth1.  
**eth0:** conexão com a internet. Endereço IP determinado pelo servidor DHCP da rede.  
**eth1:** rede interna, a interface é configurada com um endereço IP fixo. Para isso, abrir o arquivo **/etc/network/interfaces** e editar com as configurações de sua topologia de rede, por exemplo:  
```
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).

# The loopback network interface
auto lo
iface lo inet loopback

# The primary network interface
auto eth0
iface eth0 inet dhcp
# This is an autoconfigured IPv6 interface
iface eth0 inet6 auto

auto eth1
iface eth1 inet static
address 10.240.0.1
netmask 255.255.255.0

```