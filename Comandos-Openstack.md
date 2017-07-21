# Comandos Openstack:

Tornando-se um usuário admin:

```
source keystone_admin
```
Criar uma imagem de disco:
```
wget http://download.cirros-cloud.net/0.3.4/cirros-0.3.4-x86_64-disk.img
openstack image create "cirros" --file cirros-0.3.4-x86_64-disk.img --disk-format qcow2 --container-format bare --public
```
Criar a rede externa:

```
neutron net-create external --router:external=True
neutron subnet-create --disable-dhcp external 192.168.88.0/24
```

Criar um flavor para teste:

```
nova flavor-create m1.nano auto 128 1 1
```

Criar um usuário sem privilégios administrativos:
```
openstack project create --description "Demo Project" demo
openstack user create --project demo --password demo demo
```

Criar um arquivo keystonerc_demo para armazenar as credenciais do usuário demo:

```
vim keystonerc_demo
```

Conteúdo:

```
export OS_USERNAME=demo
export OS_TENANT_NAME=demo
export OS_PASSWORD=demo
export OS_AUTH_URL=http://10.15.0.7:35357/v2.0/
export PS1='[\u@\h \W(keystone_demo)]\$ '
```

Separar os nós em diferentes zonas usando o host aggregate:

```
nova aggregate-create test-aggregate0 teste-0
nova aggregate-create test-aggregate1 teste-1
```
Listar os host-aggregates para recuperar seus id's:

```
nova aggregate-list
```
Adicionar o host em uma das availability zones:

```
nova aggregate-add-host 1 controller
```
```
nova aggregate-add-host 2 compute2
```

Criar um keypair (ainda como admin):

```
ssh-keygen -t rsa -b 2048 -N '' -f id_rsa_demo
nova keypair-add --pub-key id_rsa_demo.pub demo
```

Se tornar o usuário demo:

```
source keystonerc_demo
```

Criar uma rede privada (como demo):

```
neutron net-create net0
neutron subnet-create --name net0-subnet0 \
  --dns-nameserver 192.168.88.1 net0 10.0.0.0/24
```

Listar as redes para recuperar o id:
```
neutron net-list
```
Lançar a VM com as informações desejadas:

```
nova boot --poll --flavor <nome_do_flavor> --image <nome_da_imagem> \
  --nic net-id=<id_da_rede> --availability-zone <nome_da_zona> \
  --key-name <nome_da_chave> <nome_da_vm>

Exemplo:

nova boot --poll --flavor m1.nano --image cirros \
  --nic net-id=9f3c49cd-7525-4d7a-aeb2-ab7b941c3b89 --availability-zone teste-0 \
  --key-name demo test0
```

Listar as vms do openstack para recuperar o endereço atribuído à elas:

```
openstack server list
```

Listar os namespaces de rede (o neutron cria um namespace para cada rede criada, para os routers que foram criados também):

```
ip netns
```

Saída exemplo:
```
qdhcp-9f3c49cd-7525-4d7a-aeb2-ab7b941c3b89
```
O namespace é nomeado da seguinte maneira: q equivale a quantum, o módulo de rede anterior, dhcp significa que o namespace é do dhcp, seguido pelo id da rede que esse dhcp pertence.

Executar um bash nesse namespace:

```
ip netns exec qdhcp-9f3c49cd-7525-4d7a-aeb2-ab7b941c3b89 bash
```
Com o comando ifconfig, é possível perceber que a denonimação das interfaces e os endereços mudaram. A partir daí é possível acessar a VM.

```
ssh cirros@ <endereçoIP>
```
