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
ncurses-dev automake libtool
```

Instale o vagrant com o comando
```
sudo apt-get install -y vagrant
```

# Instalação do KVM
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


Para ensinar o vagrant a usar kvm e libvirt
```
vagrant plugin install vagrant-libvirt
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

# Instalando Virtualbox

Adicione o repositório do virtualbox
```
sudo sh -c 'echo "deb http://download.virtualbox.org/virtualbox/debian $(lsb_release -cs) contrib" >> /etc/apt/sources.list.d/virtualbox.list'
```
Instale a chave do repositório usando os seguintes comandos:
```
wget -q https://www.virtualbox.org/download/oracle_vbox_2016.asc -O- | sudo apt-key add -
```
```
wget -q https://www.virtualbox.org/download/oracle_vbox.asc -O- | sudo apt-key add -
```
Rode o update do apt
```
sudo apt-get update -y
```

Se houver versões antigas irão conflitar logo remova-as
```
sudo apt remove virtualbox virtualbox-5.0 virtualbox-4.*
```

```
sudo apt-get install virtualbox
```

Confira a versão do virtalbox com o comando
```
vboxmanage --version
```
# Testando uma primeira VM no vagrant

-------------------------PAREI AQUI--------------------


# Testando uma primeira VM no vagrant e KVM juntos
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


Agradecimentos
http://www.lucainvernizzi.net/blog/2014/12/03/vagrant-and-libvirt-kvm-qemu-setting-up-boxes-the-easy-way/