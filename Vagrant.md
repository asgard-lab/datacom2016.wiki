# Instalação do Vagrant no Ubuntu 17.04 (Zesty Zapus)
Esse tutorial ensina como instalar o Vagrant, o Ruby, o GCC e o ambiente de desenvolvimento em um Ubuntu server.
Depois ensina a instalar o KVM, o libvirt e integrar essas soluções.
Todos os comandos da linha de comando foram executados como usuário normal e por isso todos tem sudo.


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

Depois disso clone o diretório do Vagrant do GitHub para um diretório local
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
sudo apt install -y ruby-bundler
```
O diretório onde está instalado aparece com o comando
```
which ruby
```
 
Teste a instalação do RUBY com o comando
```
ruby -v
```

Instale agora o GCC para Ubuntu (Isso instalará todo o build essentials para desenvolvedores)
```
sudo apt-get update && \
sudo apt-get install build-essential software-properties-common -y && \
sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y && \
sudo apt-get update && \
sudo apt-get install gcc-snapshot -y && \
sudo apt-get update && \
sudo apt-get install gcc-6 g++-6 -y && \
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-6 60 --slave /usr/bin/g++ g++ /usr/bin/g++-6 && \
sudo apt-get install gcc-4.8 g++-4.8 -y && \
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 60 --slave /usr/bin/g++ g++ /usr/bin/g++-4.8;
```
Configure o GCC com o comando
``` 
sudo update-alternatives --config gcc
```
Teste a instalação do GCC com o comando
```
gcc -v
```
Instale mais algumas dependências que não são automáticas
```
sudo apt-get install -y build-essential bison openssl libreadline6 libreadline6-dev curl \
git-core zlib1g zlib1g-dev libssl-dev libyaml-dev libxml2-dev autoconf libc6-dev \
ncurses-dev automake libtool\
```

Agora sim, comece a instalação do vagrant a partir do comando
```
bundle install
```
Quando acabar teste a instalação do Vagrant com o seguinte comando
```
cd /path/to/your/vagrant/clone/bin
./vagrant -v
```
#Plugins e configurações do Vagrant

Volte ao diretório do vagrant e execute o comando abaixo para gerar os arquivos em exec/
```
cd /path/to/your/vagrant/clone/
 
bundle --binstubs exec
```

Especificando o caminho completo de exec/vagrant em qualquer lugar do seu sistema operacional
```
/path/to/vagrant/exec/vagrant init -m hashicorp/precise64
```
Para executar o comando acima tive que remover o Vagrantfile dessa pasta

Para criar um link simbólico use o comando
```
ln -sf /path/to/vagrant/exec/vagrant /usr/local/bin/vagrant
```

No meu caso estava instalado na pasta abaixo então o comando ficou acima
```
sudo ln -sf /home/ubuntu/vagrant/exec/vagrant /usr/local/bin/vagrant
``` 


Se a instalação falhar talvez você queira instalar uma versão um pouco mais antiga do vagrant usando
```
sudo apt-get install vagrant
```

#Instalação do KVM
Confira se sua CPU suporta virtualização
```
egrep -c '(vmx|svm)' /proc/cpuinfo
```
Qualquer resposta numérica diferente de zero significa que sim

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

Instale a biblioteca libvirt-dev
```
sudo apt-get install -y libvirt-dev
```
Atualize o bundle
```
bundle update
```

Para ensinar o vagrant a usar kvm e libvirt
```
vagrant plugin install vagrant-libvirt
```
Como isso deu erro instalei pelo gem
```
sudo gem install vagrant-libvirt
```
Se tiver um erro de conflito de nokogiri remova a versão indesejada

Como o recado do meu erro foi
/usr/lib/ruby/2.3.0/rubygems/specification.rb:2287:in `raise_if_conflicts': Unable to activate vagrant-libvirt-0.0.40, because nokogiri-1.7.1 conflicts with nokogiri (~> 1.6.0) (Gem::ConflictError)

Vou remover a 1.7.1 e instalar a 1.6.0

```
sudo gem uninstall nokogiri -v '1.7.1'
```

```
sudo gem install nokogiri -v '1.6.0'
```

Para fazer o vagrant conversar vms do virtualbox para o kvm use o mutate 
```
vagrant plugin install vagrant-mutate
```

preset passwords and a built-in “insecure” SSH ke
As box vagrant vem com passwords pré definidios e chaves built-in “insecure” SSH key, para te-las instale um último plugin
```
vagrant plugin install vagrant-rekey-ssh
```


#Testando uma primeira VM no vagrant e KVM juntos
Vamos agora pegar uma vagrant box do ubuntu14.04 e faze-la ser amigável com kvm. 
```
vagrant box add trusty64 https://vagrantcloud.com/ubuntu/boxes/trusty64/versions/14.04/providers/virtualbox.box
```
Converter do virtual box para kvm pelo vagrant usando mutate
```
vagrant mutate trusty64  libvirt
```


E agora um exemplo de configuração de VM usando o seu primeiro arquivo Vagrantfile
```

Vagrant.configure("2") do |config|
  config.vm.box = "trusty64"
  config.vm.hostname = "ubuntu14"
  config.vm.network :private_network, ip: "192.168.220.42"

  config.vm.provider :libvirt do |libvirt|
    libvirt.host = 'ubuntu14'
    libvirt.username = 'root'
    libvirt.connect_via_ssh = true
  end
end

```


Para iniciar o essa VM que você acabou de configurar:
```
vagrant up --provider=libvirt
```
SSH to it:

vagrant ssh
Burn it to the ground:

vagrant destroy
Oh, and by the way, do you want to start the VM locally in VirtualBox?

vagrant up
Pretty great :)

[OPTIONAL] Setting libvirt as default provider
You might grow bored of passing --provider=libvirt in the command line. If that’s the case, just add

ENV['VAGRANT_DEFAULT_PROVIDER'] = 'libvirt'
at the top of your Vagrantfile. Good coders are lazy, after all.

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