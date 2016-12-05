#Openstack-Ansible

###Erro na task "Prepare cached image setup commands"
```
TASK [lxc_hosts : Prepare cached image setup commands] *************************
fatal: [infra2]: FAILED! => {"changed": true, "cmd": ["chroot", "/var/lib/lxc/LXC_NAME/rootfs", "/usr/local/bin/cache-prep-commands.sh"], "delta": "0:00:02.783286", "end": "2016-10-26 19:27:17.307468", "failed": true, "rc": 100, "start": "2016-10-26 19:27:14.524182", "stderr": "+ '[' -a /etc/resolv.conf ']'\n+ mv /etc/resolv.conf /etc/resolv.conf.org\n+ echo 'nameserver 10.0.3.1'\n+ apt-key add /root/repo.keys\n+ rm /root/repo.keys\n+ export DEBIAN_FRONTEND=noninteractive\n+ DEBIAN_FRONTEND=noninteractive\n+ apt-get update\n+ apt-get install -y -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold --force-yes apt-transport-https ca-certificates iptables openssh-server python2.7\nE: Unable to correct problems, you have held broken packages.", "stdout": "OK\nHit:1 http://security.ubuntu.com/ubuntu trusty-security InRelease\nIgn:2 http://archive.ubuntu.com/ubuntu trusty InRelease\nHit:3 http://archive.ubuntu.com/ubuntu trusty-updates InRelease\nHit:4 http://archive.ubuntu.com/ubuntu trusty-backports InRelease\nHit:5 http://archive.ubuntu.com/ubuntu trusty Release\nReading package lists...\nReading package lists...\nBuilding dependency tree...\nReading state information...\napt-transport-https is already the newest version (1.2.12~ubuntu16.04.1).\nSome packages could not be installed. This may mean that you have\nrequested an impossible situation or if you are using the unstable\ndistribution that some required packages have not yet been created\nor been moved out of Incoming.\nThe following information may help to resolve the situation:\n\nThe following packages have unmet dependencies:\n openssh-server : Depends: openssh-client (= 1:6.6p1-2ubuntu2.8) but 1:7.2p2-4ubuntu2.1 is to be installed\n                  Recommends: xauth but it is not going to be installed\n                  Recommends: ncurses-term but it is not going to be installed\n                  Recommends: ssh-import-id but it is not going to be installed", "stdout_lines": ["OK", "Hit:1 http://security.ubuntu.com/ubuntu trusty-security InRelease", "Ign:2 http://archive.ubuntu.com/ubuntu trusty InRelease", "Hit:3 http://archive.ubuntu.com/ubuntu trusty-updates InRelease", "Hit:4 http://archive.ubuntu.com/ubuntu trusty-backports InRelease", "Hit:5 http://archive.ubuntu.com/ubuntu trusty Release", "Reading package lists...", "Reading package lists...", "Building dependency tree...", "Reading state information...", "apt-transport-https is already the newest version (1.2.12~ubuntu16.04.1).", "Some packages could not be installed. This may mean that you have", "requested an impossible situation or if you are using the unstable", "distribution that some required packages have not yet been created", "or been moved out of Incoming.", "The following information may help to resolve the situation:", "", "The following packages have unmet dependencies:", " openssh-server : Depends: openssh-client (= 1:6.6p1-2ubuntu2.8) but 1:7.2p2-4ubuntu2.1 is to be installed", "                  Recommends: xauth but it is not going to be installed", "                  Recommends: ncurses-term but it is not going to be installed", "                  Recommends: ssh-import-id but it is not going to be installed"], "warnings": []}
changed: [compute2]
changed: [infra1]
changed: [compute1]

```
Esse erro pode ser causado por algum problema no sources.list do host no qual o erro acontece. Caso os playbooks estejam rodando após uma tentativa com erro, esse erro também pode resultar de algum conflito da tentativa de instalação anterior. Uma opção para solucionar o problema é refazer o nó onde o problema ocorre, reinstalando o sistema operacional.

###Erro na task "Add in cinder devices types"

```
TASK [os_cinder : Add in cinder devices types] *********************************
fatal: [infra1]: FAILED! => {"failed": true, "msg": "the field 'args' has an invalid value, which appears to include a variable that is undefined. The error was: 'dict object' has no attribute 'volume_backend_name'\n\nThe error appears to have been in '/etc/ansible/roles/os_cinder/tasks/cinder_backends.yml': line 25, column 3, but may\nbe elsewhere in the file depending on the exact syntax problem.\n\nThe offending line appears to be:\n\n\n- name: Add in cinder devices types\n  ^ here\n"}
skipping: [storage1] => (item={'value': {u'shares': [{u'ip': u'172.29.244.131', u'share': u'/vol/cinder'}], u'nfs_shares_config': u'/etc/cinder/nfs_shares'}, 'key': u'cinder_nfs_client'}) 
skipping: [infra2] => (item={'value': {u'shares': [{u'ip': u'172.29.244.131', u'share': u'/vol/cinder'}], u'nfs_shares_config': u'/etc/cinder/nfs_shares'}, 'key': u'cinder_nfs_client'}) 

TASK [os_cinder : Add in cinder devices types] *********************************
task path: /etc/ansible/roles/os_cinder/tasks/cinder_backends.yml:25
fatal: [storage1]: FAILED! => {"failed": true, "msg": "the field 'args' has an invalid value, which appears to include a variable that is undefined. The error was: 'dict object' has no attribute 'volume_backend_name'\n\nThe error appears to have been in '/etc/ansible/roles/os_cinder/tasks/cinder_backends.yml': line 25, column 3, but may\nbe elsewhere in the file depending on the exact syntax problem.\n\nThe offending line appears to be:\n\n\n- name: Add in cinder devices types\n  ^ here\n"}
```

Esse erro pode ocorrer por diferentes razões. O motivo de erro na mensagem se deve a problemas de informações em cache. Nesse caso, em um teste anterior o papel de storage foi atribuído aos nós de infra, depois esse papel ficou apenas relacionado ao nó de storage separado. A informação de que os nós infra tinham o papel de storage ainda estava em cache, o que pode ter causado o erro. Para corrigir, é necessário editar o arquivo **/etc/openstack_deploy/openstack_inventory.json** (esse arquivo descreve o inventório) e eliminar essa informação. Se o ambiente não estiver em produção, é possível deletar esse arquivo, mas é necessário rodar anteriormente o playbook lxc-containers-destroy.yml.
Esse problema pode também ocorrer quando o nó de storage não tiver o volume group LVM cinder-volumes definido.

###Erro na task "ceph_client : assert"

```
TASK [ceph_client : assert] ****************************************************
task path: /etc/ansible/roles/ceph_client/tasks/ceph_all.yml:17
container_name: "infra1_glance_container-22d9922c"
physical_hostname: "infra1"
Container confirmed
container_name: "infra2_glance_container-0e9ab78b"
physical_hostname: "infra2"
Container confirmed
fatal: [infra1_glance_container-22d9922c]: FAILED! => {"assertion": "ceph_mons != []", "changed": false, "evaluated_to": false, "failed": true, "invocation": {"module_args": {"that": ["ceph_mons != []", "ceph_mons | list == ceph_mons"]}, "module_name": "assert"}}
fatal: [infra2_glance_container-0e9ab78b]: FAILED! => {"assertion": "ceph_mons != []", "changed": false, "evaluated_to": false, "failed": true, "invocation": {"module_args": {"that": ["ceph_mons != []", "ceph_mons | list == ceph_mons"]}, "module_name": "assert"}}
```

Esse erro ocorre quando a variável ceph_mons, que define o endereço dos monitores do ceph, no arquivo **user_variables.yml** não está definida. Na configuração que segue o proposto para ambiente de teste do tutorial do openstack ansible, não é necessário definir essa variável, nem nenhuma variável presente no arquivo **user_variables.yml**, os valores default são suficientes considerando o uso LVM como backend do cinder. No entanto, se ocorrer alguma modificação na configuração, como definir o backend do glance como sendo rbd, ou qualquer outra modificação, pode ser que seja necessário definir mais aspectos do ambiente.

###Erro no começo da execução dos playbooks

```
No config file found; using defaults
ERROR! The file /opt/openstack-ansible/playbooks/inventory/dynamic_inventory.py is marked as executable, but failed to execute correctly. If this is not supposed to be an executable script, correct this with `chmod -x /opt/openstack-ansible/playbooks/inventory/dynamic_inventory.py`.
Inventory script (/opt/openstack-ansible/playbooks/inventory/dynamic_inventory.py) had an execution error: Traceback (most recent call last):
  File "/opt/openstack-ansible/playbooks/inventory/dynamic_inventory.py", line 1304, in <module>
    output = main(**all_args)
  File "/opt/openstack-ansible/playbooks/inventory/dynamic_inventory.py", line 1252, in main
    user_defined_config
  File "/opt/openstack-ansible/playbooks/inventory/dynamic_inventory.py", line 814, in container_skel_load
    static_routes=p_net.get('static_routes')
  File "/opt/openstack-ansible/playbooks/inventory/dynamic_inventory.py", line 654, in _add_additional_networks
    static_routes
  File "/opt/openstack-ansible/playbooks/inventory/dynamic_inventory.py", line 720, in _add_additional_networks
    phg = user_config[cphg][container_host]
KeyError: u'storage1'
 
/opt/openstack-ansible/playbooks/inventory/dynamic_inventory.py:18: Expected key=value host variable assignment, got: argparse
```
Esse problema pode ocorrer por problemas de cache. Normalmente ocorre antes da execução dos playbooks, quando se elimina ou modifica o nome de algum dos nós do ambiente.
O script **manage_inventory.py**, localizado no diretório /opt/openstack_ansible/scripts é util para resolver esse problema, pois permite remover do inventório nós que não fazem mais parte do ambiente.  

Alguns comandos:
```
./inventory-manage.py -r infra3  #remove o nó infra3
./inventory-manage.py -l         #lista todos os nós e containers
```