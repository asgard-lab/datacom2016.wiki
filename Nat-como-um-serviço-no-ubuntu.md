Criando um script que funciona como um serviço NAT no ubuntu 17

Comece criando o arquivo nat.sh no diretorio /usr/local/bin/nat.sh

```
nano /usr/local/bin/nat.sh
```

O conteudo desse arquivo é o script que da Mascarade na interface

```
#!/bin/bash -

echo -e "\n\nLoading simple rc.firewall-iptables version $FWVER..\n"
DEPMOD=/sbin/depmod
MODPROBE=/sbin/modprobe

EXTIF="enp4s0"
INTIF="enp1s0f0"
#INTIF2="eth0"
echo "   External Interface:  $EXTIF"
echo "   Internal Interface:  $INTIF"

#======================================================================
#== No editing beyond this line is required for initial MASQ testing == 
echo -en "   loading modules: "
echo "  - Verifying that all kernel modules are ok"
$DEPMOD -a
echo "----------------------------------------------------------------------"
echo -en "ip_tables, "
$MODPROBE ip_tables
echo -en "nf_conntrack, " 
$MODPROBE nf_conntrack
echo -en "nf_conntrack_ftp, " 
$MODPROBE nf_conntrack_ftp
echo -en "nf_conntrack_irc, " 
$MODPROBE nf_conntrack_irc
echo -en "iptable_nat, "
$MODPROBE iptable_nat
echo -en "nf_nat_ftp, "
$MODPROBE nf_nat_ftp
echo "----------------------------------------------------------------------"
echo -e "   Done loading modules.\n"
echo "   Enabling forwarding.."
echo "1" > /proc/sys/net/ipv4/ip_forward
echo "   Enabling DynamicAddr.."
echo "1" > /proc/sys/net/ipv4/ip_dynaddr 
echo "   Clearing any existing rules and setting default policy.."
```

Depois crie o arquivo que corresponde a ligar e desligar o serviço
```
nano /etc/init.d/natservice
```

Com o conteúdo abaixo
```
#!/bin/bash

case "$1" in 
start)
   /usr/local/bin/nat.sh &	
   echo $!>/var/run/nat.pid
   ;;
stop)
   kill `cat /var/run/nat.pid`
   rm /var/run/nat.pid
   ;;
restart)
   $0 stop
   $0 start
   ;;
status)
   if [ -e /var/run/hit.pid ]; then
      echo nat.sh is running, pid=`cat /var/run/nat.pid`
   else
      echo nat.sh is NOT running
      exit 1
   fi
   ;;
*)
   echo "Usage: $0 {start|stop|status|restart}"
esac

exit 0 
```

Crie link simbólicos para os diversos níveis de execução
```
cp -s /etc/init.d/natservice /etc/rc0.d/K01natservice
cp -s /etc/init.d/natservice /etc/rc1.d/K01natservice
cp -s /etc/init.d/natservice /etc/rc2.d/S01natservice
cp -s /etc/init.d/natservice /etc/rc3.d/S01natservice
cp -s /etc/init.d/natservice /etc/rc4.d/S01natservice
cp -s /etc/init.d/natservice /etc/rc5.d/S01natservice
cp -s /etc/init.d/natservice /etc/rc6.d/K01natservice
cp -s /etc/init.d/natservice /etc/rcS.d/S01natservice
```

Crie os 3 arquivos com o conteudo abaixo
```
nano /usr/lib/systemd/user/nat.service
nano /lib/systemd/system/nat.service
nano /etc/systemd/system/multi-user.target.wants/nat.service
```
Conteudo de nat.service
```
[Unit]
Description=Nat service

[Service]
Type=forking
ExecStart=/usr/local/bin/nat.sh

[Install]
WantedBy=multi-user.target
```

Dê o seguinte comando para dar reload nos serviços

```
systemctl daemon-reload
```

E comece usar o seu serviço nat

```
systemctl status natservice
systemctl is-enabled natservice
```