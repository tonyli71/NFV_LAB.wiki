#第一步：安装Atomic0 容器主机

172.128.0.253 atomic0 是您的第一台主容器

配置网络环境：
####vim /etc/sysconfig/network-scripts/ifcfg-docker0 
> 
`DEVICE=docker0`<br>
`TYPE=Bridge`<br>
`BOOTPROTO=none`<br>
`IPADDR0=172.128.0.253`<br>
`PREFIX0=24`<br>
`GATEWAY0=172.128.0.254`<br>
`ONBOOT=yes`<br>
`BOOTPROTO=none`<br>
`DNS1=172.128.0.252`<br>
`DNS2=8.8.8.8`<br>
`DEFROUTE=yes`<br>
`PEERDNS=yes`<br>
`PEERROUTES=yes`<br>
`IPV4_FAILURE_FATAL=no`<br>
`IPV6INIT=yes`<br>
`IPV6_AUTOCONF=yes`<br>
`IPV6_DEFROUTE=yes`<br>
`IPV6_PEERDNS=yes`<br>
`IPV6_PEERROUTES=yes`<br>
`IPV6_FAILURE_FATAL=no`<br>
`NAME=docker0`<br>

####vim /etc/sysconfig/network-scripts/ifcfg-eth0    
>`TYPE=Ethernet`<br>
`BOOTPROTO=none`<br>
`NM_CONTROLLED=no`<br>
`BRIDGE=docker0`<br>
`ONBOOT=yes`<br>
`NAME=eth0`<br>
`DEVICE=eth0`<br>

从已有容器中保存docker镜像
docker save -o ipa-server
docker save -o rhel7repos

上传您的镜像到atomic host 中
加载镜像
docker load -i ipa-server
docker load -i rhel7repos

或直接下载
docker pull docker.io/tonyli71/ipa-server
docker pull docker.io/tonyli71/rhel7repos

#第二步：安装IPA身份认证服务容器

172.128.0.252  ipa的 IP 地址

>mkdir /var/lib/ipa-nfv-data

>chcon -t svirt_sandbox_file_t /var/lib/ipa-nfv-data

加载您的IPA容器

>docker run --privileged --name ipa-server -ti -e IPA_SERVER_IP=172.128.0.252 -e PASSWORD=redhat123 -v /var/lib/ipa-nfv-data:/data  --dns 8.8.8.8 -e FORWARDER=127.0.0.1 -e ETH0_IP=172.128.0.252 -e ETH0_GW=172.128.0.254 -h ipa.rhos.tli.redhat.com  ipa-server

您将得到类似以下输出

```
OLD network info :
eth0: flags=3<UP,BROADCAST>  mtu 1500
        inet 172.128.0.4  netmask 255.255.255.0  broadcast 0.0.0.0
        inet6 fe80::42:acff:fe80:4  prefixlen 64  scopeid 0x20<link>
        ether 02:42:ac:80:00:04  txqueuelen 0  (Ethernet)
        RX packets 2  bytes 132 (132.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 1  bytes 90 (90.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 0  (Local Loopback)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

HOSTNAME_FQDN=ipa.rhos.tli.redhat.com
HOSTNAME_OLD_IP=172.128.0.4
OLD route info :
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
0.0.0.0         172.128.0.253   0.0.0.0         UG    0      0        0 eth0
172.128.0.0     0.0.0.0         255.255.255.0   U     0      0        0 eth0
NEW network info :
eth0: flags=3<UP,BROADCAST>  mtu 1500
        inet 172.128.0.252  netmask 255.255.255.0  broadcast 172.128.0.255
        inet6 fe80::42:acff:fe80:4  prefixlen 64  scopeid 0x20<link>
        ether 02:42:ac:80:00:04  txqueuelen 0  (Ethernet)
        RX packets 2  bytes 132 (132.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 1  bytes 90 (90.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 0  (Local Loopback)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

NEW network route info :
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
172.128.0.0     0.0.0.0         255.255.255.0   U     0      0        0 eth0
NEW route info :
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
0.0.0.0         172.128.0.254   0.0.0.0         UG    0      0        0 eth0
172.128.0.0     0.0.0.0         255.255.255.0   U     0      0        0 eth0

The log file for this installation can be found in /var/log/ipaserver-install.log
==============================================================================
This program will set up the IPA Server.

This includes:
  * Configure a stand-alone CA (dogtag) for certificate management
  * Configure the Network Time Daemon (ntpd)
  * Create and configure an instance of Directory Server
  * Create and configure a Kerberos Key Distribution Center (KDC)
  * Configure Apache (httpd)
  * Configure DNS (bind)

Warning: skipping DNS resolution of host ipa.rhos.tli.redhat.com
The domain name has been determined based on the host name.

Using reverse zone(s) 0.128.172.in-addr.arpa.

The IPA Master Server will be configured with:
Hostname:       ipa.rhos.tli.redhat.com
IP address(es): 172.128.0.252
Domain name:    rhos.tli.redhat.com
Realm name:     RHOS.TLI.REDHAT.COM

BIND DNS server will be configured to serve IPA domain with:
Forwarders:    No forwarders
Reverse zone(s):  0.128.172.in-addr.arpa.

Configuring NTP daemon (ntpd)
  [1/4]: stopping ntpd
  [2/4]: writing configuration
  [3/4]: configuring ntpd to start on boot
  [4/4]: starting ntpd
Done configuring NTP daemon (ntpd).
Configuring directory server (dirsrv): Estimated time 1 minute
  [1/38]: creating directory server user
  [2/38]: creating directory server instance
  [3/38]: adding default schema
  [4/38]: enabling memberof plugin
  [5/38]: enabling winsync plugin
  [6/38]: configuring replication version plugin
  [7/38]: enabling IPA enrollment plugin
  [8/38]: enabling ldapi
  [9/38]: configuring uniqueness plugin
  [10/38]: configuring uuid plugin
  [11/38]: configuring modrdn plugin
  [12/38]: configuring DNS plugin
  [13/38]: enabling entryUSN plugin
  [14/38]: configuring lockout plugin
  [15/38]: creating indices
  [16/38]: enabling referential integrity plugin
  [17/38]: configuring certmap.conf
  [18/38]: configure autobind for root
  [19/38]: configure new location for managed entries
  [20/38]: configure dirsrv ccache
  [21/38]: enable SASL mapping fallback
  [22/38]: restarting directory server
  [23/38]: adding default layout
  [24/38]: adding delegation layout
  [25/38]: creating container for managed entries
  [26/38]: configuring user private groups
  [27/38]: configuring netgroups from hostgroups
  [28/38]: creating default Sudo bind user
  [29/38]: creating default Auto Member layout
  [30/38]: adding range check plugin
  [31/38]: creating default HBAC rule allow_all
  [32/38]: initializing group membership
  [33/38]: adding master entry
  [34/38]: configuring Posix uid/gid generation
  [35/38]: adding replication acis
  [36/38]: enabling compatibility plugin
  [37/38]: tuning directory server
  [38/38]: configuring directory to start on boot
Done configuring directory server (dirsrv).
Configuring certificate server (pki-tomcatd): Estimated time 3 minutes 30 seconds
  [1/27]: creating certificate server user
  [2/27]: configuring certificate server instance
  [3/27]: stopping certificate server instance to update CS.cfg
  [4/27]: backing up CS.cfg
  [5/27]: disabling nonces
  [6/27]: set up CRL publishing
  [7/27]: enable PKIX certificate path discovery and validation
  [8/27]: starting certificate server instance
  [9/27]: creating RA agent certificate database
  [10/27]: importing CA chain to RA certificate database
  [11/27]: fixing RA database permissions
  [12/27]: setting up signing cert profile
  [13/27]: set certificate subject base
  [14/27]: enabling Subject Key Identifier
  [15/27]: enabling Subject Alternative Name
  [16/27]: enabling CRL and OCSP extensions for certificates
  [17/27]: setting audit signing renewal to 2 years
  [18/27]: configuring certificate server to start on boot
  [19/27]: restarting certificate server
  [20/27]: requesting RA certificate from CA
  [21/27]: issuing RA agent certificate
  [22/27]: adding RA agent as a trusted user
  [23/27]: configure certmonger for renewals
  [24/27]: configure certificate renewals
  [25/27]: configure RA certificate renewal
  [26/27]: configure Server-Cert certificate renewal
  [27/27]: Configure HTTP to proxy connections
Done configuring certificate server (pki-tomcatd).
Configuring directory server (dirsrv): Estimated time 10 seconds
  [1/3]: configuring ssl for ds instance
  [2/3]: restarting directory server
  [3/3]: adding CA certificate entry
Done configuring directory server (dirsrv).
Configuring Kerberos KDC (krb5kdc): Estimated time 30 seconds
  [1/10]: adding sasl mappings to the directory
  [2/10]: adding kerberos container to the directory
  [3/10]: configuring KDC
  [4/10]: initialize kerberos container
WARNING: Your system is running out of entropy, you may experience long delays
  [5/10]: adding default ACIs
  [6/10]: creating a keytab for the directory
  [7/10]: creating a keytab for the machine
  [8/10]: adding the password extension to the directory
  [9/10]: starting the KDC
  [10/10]: configuring KDC to start on boot
Done configuring Kerberos KDC (krb5kdc).
Configuring kadmin
  [1/2]: starting kadmin 
  [2/2]: configuring kadmin to start on boot
Done configuring kadmin.
Configuring ipa_memcached
  [1/2]: starting ipa_memcached 
  [2/2]: configuring ipa_memcached to start on boot
Done configuring ipa_memcached.
Configuring ipa-otpd
  [1/2]: starting ipa-otpd 
  [2/2]: configuring ipa-otpd to start on boot
Done configuring ipa-otpd.
Configuring the web interface (httpd): Estimated time 1 minute
  [1/16]: setting mod_nss port to 443
  [2/16]: setting mod_nss protocol list to TLSv1.0 - TLSv1.1
  [3/16]: setting mod_nss password file
  [4/16]: enabling mod_nss renegotiate
  [5/16]: adding URL rewriting rules
  [6/16]: configuring httpd
  [7/16]: configure certmonger for renewals
  [8/16]: setting up ssl
  [9/16]: importing CA certificates from LDAP
  [10/16]: setting up browser autoconfig
  [11/16]: publish CA cert
  [12/16]: creating a keytab for httpd
  [13/16]: clean up any existing httpd ccache
  [14/16]: configuring SELinux for httpd
  [15/16]: restarting httpd
  [16/16]: configuring httpd to start on boot
Done configuring the web interface (httpd).
Applying LDAP updates
Restarting Directory server to apply updates
  [1/2]: stopping directory server
  [2/2]: starting directory server
Done.
Restarting the directory server
Restarting the KDC
Restarting the certificate server
Configuring DNS (named)
  [1/12]: generating rndc key file
WARNING: Your system is running out of entropy, you may experience long delays
  [2/12]: adding DNS container
  [3/12]: setting up our zone
  [4/12]: setting up reverse zone
  [5/12]: setting up our own record
  [6/12]: setting up records for other masters
  [7/12]: adding NS record to the zones
  [8/12]: setting up CA record
  [9/12]: setting up kerberos principal
  [10/12]: setting up named.conf
  [11/12]: configuring named to start on boot
  [12/12]: changing resolv.conf to point to ourselves
Done configuring DNS (named).
Restarting named

Global DNS configuration in LDAP server is empty
You can use 'dnsconfig-mod' command to set global DNS options that
would override settings in local named.conf files

Restarting the web server
==============================================================================
Setup complete

Next steps:
	1. You must make sure these network ports are open:
		TCP Ports:
		  * 80, 443: HTTP/HTTPS
		  * 389, 636: LDAP/LDAPS
		  * 88, 464: kerberos
		  * 53: bind
		UDP Ports:
		  * 88, 464: kerberos
		  * 53: bind
		  * 123: ntp

	2. You can now obtain a kerberos ticket using the command: 'kinit admin'
	   This ticket will allow you to use the IPA tools (e.g., ipa user-add)
	   and the web user interface.

Be sure to back up the CA certificate stored in /root/cacert.p12
This file is required to create replicas. The password for this
file is the Directory Manager password
IPA server configured.
Generating SSH2 RSA host key:                              [  OK  ]
Generating SSH2 ECDSA host key:                            [  OK  ]
Generating SSH2 ED25519 host key:                          [  OK  ]
Starting interactive shell.
```

设置您的容器ssh登陆的密码以便将来用ssh 172.128.0.252 进行IPA的管理工作

```
[root@ipa /]# passwd 
Changing password for user root.
New password: 
BAD PASSWORD: The password is shorter than 8 characters
Retype new password: 
passwd: all authentication tokens updated successfully.
```

验证容器内的IP是否能与外界进行通信

```
[root@ipa /]# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN 
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
8: eth0: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP 
    link/ether 02:42:ac:80:00:04 brd ff:ff:ff:ff:ff:ff
    inet 172.128.0.252/24 brd 172.128.0.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::42:acff:fe80:4/64 scope link 
       valid_lft forever preferred_lft forever
[root@ipa /]# 
[root@ipa /]# ping 172.128.0.254
PING 172.128.0.254 (172.128.0.254) 56(84) bytes of data.
64 bytes from 172.128.0.254: icmp_seq=1 ttl=64 time=0.109 ms
64 bytes from 172.128.0.254: icmp_seq=2 ttl=64 time=0.150 ms
64 bytes from 172.128.0.254: icmp_seq=3 ttl=64 time=0.161 ms
^C
--- 172.128.0.254 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 1999ms
rtt min/avg/max/mdev = 0.109/0.140/0.161/0.022 ms
[root@ipa /]# 
```

设置您的域名服务器  /etc/resolv.conf 
指向IPA的IP地址172.128.0.252

```
nameserver 172.128.0.252
```
用浏览器访问您的IPA省份认证服务器


##开启安装源服务容器

docker run --privileged -ti -h rhel7repos.nfv.redhat.huawei.com -p 81:80 --name=rhel7repos rhel7repos

#第三步：安装ospinstaller

编辑  /etc/yum.repos.d/local.repo 设置本地安装源

```
[lrhel-7-server-rpms]
name=lrhel-7-server-rpms
baseurl=http://rhel7repos.nfv.redhat.huawei.com:81/repos/rhel-7-server-rpms/
gpgcheck=0
enabled=1

[lrhel-7-server-openstack-6.0-rpms]
name=lrhel-7-server-openstack-6.0-rpms
baseurl=http://rhel7repos.nfv.redhat.huawei.com:81/repos/rhel-7-server-openstack-6.0-rpms/
gpgcheck=0
enabled=1

[lrhel-7-server-openstack-6.0-installer-rpms]
name=lrhel-7-server-openstack-6.0-installer-rpms
baseurl=http://rhel7repos.nfv.redhat.huawei.com:81/repos/rhel-7-server-openstack-6.0-installer-rpms/
gpgcheck=0
enabled=1

```

编辑 /etc/hostname

```
ospinstaller.nfv.redhat.huawei.com
```

编辑 /etc/sysconfig/network-scripts/ifcfg-eth0 

```
TYPE=Ethernet
BOOTPROTO=static
DEFROUTE=yes
PEERDNS=yes
PEERROUTES=yes
IPV4_FAILURE_FATAL=no
IPV6INIT=yes
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_PEERDNS=yes
IPV6_PEERROUTES=yes
IPV6_FAILURE_FATAL=no
NAME=eth0
UUID=7958636f-de67-4813-b47b-5b87c12c1b3a
IPADDR0=172.25.22.251
PREFIX0=24
GATEWAY0=172.25.22.254
DNS1=172.25.22.252
DNS2=8.8.8.8
DEVICE=eth0
ONBOOT=yes
```

####yum install -y deltarpm yum-utils

####yum install -y ipa-client ipa-admintools 
####yum install -y dbus perl perl-Data-Dumper xinetd 
####yum install -y postgresql puppet 
####yum install -y rhel-osp-installer 

vim /etc/resolv.conf

```
# Generated by NetworkManager
search rhos.tli.redhat.com
# No nameservers found; try putting DNS servers into your
# ifcfg files in /etc/sysconfig/network-scripts like so:
#
# DNS1=xxx.xxx.xxx.xxx
# DNS2=xxx.xxx.xxx.xxx
# DOMAIN=lab.foo.com bar.foo.com
nameserver 172.128.0.253
```
####wget -O /etc/ipa/ca.crt http://ipa.rhos.tli.redhat.com/ipa/config/ca.crt

####/usr/sbin/ipa-client-install -U  --domain=nfv.redhat.huawei.com --enable-dns-updates  -w redhat123 --realm=NFV.REDHAT.HUAWEI.COM --server=ipa.nfv.redhat.huawei.com --unattended --no-ntp -p admin --force-join

初始化

#### rhel-osp-installer --provisioning-wizard interactive --foreman-proxy-dns=false --foreman-admin-password=redhat123

```
Networking setup:
       Network interface: 'eth0'
              IP address: '172.128.0.251'
            Network mask: '255.255.255.0'
         Network address: '172.128.0.0'
            Host Gateway: '172.128.0.254'
        DHCP range start: '172.128.0.252'
          DHCP range end: '172.128.0.254'
            DHCP Gateway: '172.128.0.251'
           DNS forwarder: '172.128.0.251'
                  Domain: 'rhos.tli.redhat.com'
           NTP sync host: '0.rhel.pool.ntp.org'
                Timezone: 'America/New_York'
Configure networking on this machine: ✓
Configure firewall on this machine: ✓

The installer can configure the networking and firewall rules on this machine with the above configuration. Default values are populated from the this machine's existing networking configuration.

If you DO NOT want to configure networking please set 'Configure networking on this machine' to No before proceeding. Do this by selecting option 'Do not configure networking' from the list below.

How would you like to proceed?:
1. Proceed with the above values
2. Change Network interface
3. Change IP address
4. Change Network mask
5. Change Network address
6. Change Host Gateway
7. Change DHCP range start
8. Change DHCP range end
9. Change DHCP Gateway
10. Change DNS forwarder
11. Change Domain
12. Change NTP sync host
13. Change Timezone
14. Do not configure networking
15. Do not configure firewall
16. Cancel Installation
12
Enter a list of NTP hosts, separated by commas. First in the list will be the default.
172.128.0.253
Networking setup:
       Network interface: 'eth0'
              IP address: '172.128.0.251'
            Network mask: '255.255.255.0'
         Network address: '172.128.0.0'
            Host Gateway: '172.128.0.254'
        DHCP range start: '172.128.0.252'
          DHCP range end: '172.128.0.254'
            DHCP Gateway: '172.128.0.251'
           DNS forwarder: '172.128.0.251'
                  Domain: 'rhos.tli.redhat.com'
           NTP sync host: '172.128.0.253'
                Timezone: 'America/New_York'
Configure networking on this machine: ✓
Configure firewall on this machine: ✓

The installer can configure the networking and firewall rules on this machine with the above configuration. Default values are populated from the this machine's existing networking configuration.

If you DO NOT want to configure networking please set 'Configure networking on this machine' to No before proceeding. Do this by selecting option 'Do not configure networking' from the list below.

How would you like to proceed?:
1. Proceed with the above values
2. Change Network interface
3. Change IP address
4. Change Network mask
5. Change Network address
6. Change Host Gateway
7. Change DHCP range start
8. Change DHCP range end
9. Change DHCP Gateway
10. Change DNS forwarder
11. Change Domain
12. Change NTP sync host
13. Change Timezone
14. Do not configure networking
15. Do not configure firewall
16. Cancel Installation
1
Configure client authentication
          SSH public key: ''
           Root password: '*******************************************'

Please set a default root password for newly provisioned machines. If you choose not to set a password, it will be generated randomly. The password must be a minimum of 8 characters. You can also set a public ssh key which will be deployed to newly provisioned machines.

How would you like to proceed?:
1. Proceed with the above values
2. Change SSH public key
3. Change Root password
4. Toggle Root password visibility
3
new value for root password
*********
enter new root password again to confirm
*********
Configure client authentication
          SSH public key: ''
           Root password: '*********'

Please set a default root password for newly provisioned machines. If you choose not to set a password, it will be generated randomly. The password must be a minimum of 8 characters. You can also set a public ssh key which will be deployed to newly provisioned machines.

How would you like to proceed?:
1. Proceed with the above values
2. Change SSH public key
3. Change Root password
4. Toggle Root password visibility
1
Starting networking setup

Networking setup has finished
IInstalling             Notice: /Stage[main]/Puppet::Agent::Service/Servic [99%] [............Installing             Done                                               [100%] [................]]]]]]
Starting configuration...
Redirecting to /bin/systemctl stop  puppet.service
Redirecting to /bin/systemctl start  puppet.service

Now you should configure installation media which will be used for provisioning.
Note that if you don't configure it properly, host provisioning won't work until you configure installation media manually.

Enter RHEL repo path:
1. Set RHEL repo path (http or https URL): http://
2. Proceed with configuration
3. Skip this step (provisioning won't work)
Ambiguous choice.  Please choose one of [1, 2, 3].
?  3

Enter your subscription manager credentials:
1. Subscription manager username:        
2. Subscription manager password:        
3. Comma or Space separated repositories: rhel-7-server-rpms rhel-7-server-openstack-6.0-rpms rhel-7-server-openstack-6.0-installer-rpms rhel-ha-for-rhel-7-server-rpms rhel-7-server-rh-common-rpms
4. Subscription manager pool (recommended): 
5. Subscription manager proxy hostname:  
6. Subscription manager proxy port:      
7. Subscription manager proxy username:  
8. Subscription manager proxy password:  
9. Proceed with configuration
10. Skip this step (provisioning won't subscribe your machines)
10
Starting to seed provisioning data
Installation medium for RedHat not found, provisioning will not work for hostgroup base_RedHat_7 unless you create it manually
Use 'base_RedHat_7' hostgroup for provisioning
  Success!
  * Foreman is running at https://ospinstaller.rhos.tli.redhat.com
      Initial credentials are admin / redhat123
  * Foreman Proxy is running at https://ospinstaller.rhos.tli.redhat.com:8443
  * Puppetmaster is running at port 8140
  The full log is at /var/log/rhel-osp-installer/rhel-osp-installer.log

```

应用定制的补丁

cp -f /root/ha_controller.pp /usr/share/openstack-foreman-installer/puppet/modules/quickstack/manifests/neutron/ha_controller.pp

cp -f /root/ha_compute.pp /usr/share/openstack-foreman-installer/puppet/modules/quickstack/manifests/neutron/ha_compute.pp

cp -f /root/ha_networker.pp /usr/share/openstack-foreman-installer/puppet/modules/quickstack/manifests/neutron/ha_networker.pp

cp -f /root/99-quickstack.rb /usr/share/foreman/db/seeds.d/99-quickstack.rb

cd / 要换到没有.pp 的目录执行rhel-osp-installer

####rhel-osp-installer --provisioning-wizard non-interactive --foreman-proxy-dns=false --foreman-admin-password=redhat123

#第四步：安装controller1

宿主机（host1）中

####qemu-img create -f qcow2 controller1.img 80G

安装配置虚拟机

###scp 172.25.22.251:/etc/yum.repos.d/local.repo /etc/yum.repos.d/local.repo

编辑 /etc/hostname
```
controller1.nfv.redhat.huawei.com
```

编辑 /etc/sysconfig/network-scripts/ifcfg-eth0

```
HWADDR=52:54:00:72:22:2d
NAME=eth0
DEVICE=eth0
TYPE=Ethernet
BOOTPROTO=static
DEFROUTE=yes
PEERDNS=yes
PEERROUTES=yes
IPV4_FAILURE_FATAL=no
IPV6INIT=yes
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_PEERDNS=yes
IPV6_PEERROUTES=yes
IPV6_FAILURE_FATAL=no
NAME=eth0
IPADDR0=172.25.22.249
PREFIX0=24
GATEWAY0=172.25.22.250
DNS1=172.25.22.252
DNS2=8.8.8.8
DEVICE=eth0
ONBOOT=yes
```

###yum -y update

###yum -t -y -e 0 install ntp

###yum -t -y -e 0 install puppet

vi /etc/ntp.conf

把时钟服务器指向IPA
```
server ipa.nfv.redhat.huawei.com iburst
```
####service ntpd restart

####chkconfig ntpd on

OR

####systemctl enable ntpd.service


vim /etc/puppet/puppet.conf 

```
[main]
    # The Puppet log directory.
    # The default value is '$vardir/log'.
    logdir = /var/log/puppet
    vardir = /var/lib/puppet
    # Where Puppet PID files are kept.
    # The default value is '$vardir/run'.
    rundir = /var/run/puppet

    # Where SSL certificates are kept.
    # The default value is '$confdir/ssl'.
    ssldir = $vardir/ssl

[agent]
    # The file in which puppetd stores a list of the classes
    # associated with the retrieved configuratiion.  Can be loaded in
    # the separate ``puppet`` executable using the ``--loadclasses``
    # option.
    # The default value is '$confdir/classes.txt'.
    classfile = $vardir/classes.txt

    # Where puppetd caches the local configuration.  An
    # extension indicating the cache format is added automatically.
    # The default value is '$confdir/localconfig'.
    localconfig = $vardir/localconfig
    pluginsync      = true
    report          = true
    ignoreschedules = true
    daemon          = false
    ca_server       = ospinstaller.nfv.redhat.huawei.com
    environment     = production
    certname        = compute2.nfv.redhat.huawei.com
    server          = ospinstaller.nfv.redhat.huawei.com

```

####/sbin/chkconfig --level 345 puppet on

####puppet agent -tv

```
Info: Caching certificate for ca
Info: csr_attributes file loading from /etc/puppet/csr_attributes.yaml
Info: Creating a new SSL certificate request for compute1.nfv.redhat.huawei.com
Info: Certificate Request fingerprint (SHA256): BD:5C:E0:E8:F6:44:02:25:D7:F7:16:77:F9:D0:3D:5B:5A:1B:D4:04:5F:94:EC:3D:A3:11:CA:FC:6E:93:97:06
Info: Caching certificate for ca
Exiting; no certificate found and waitforcert is disabled
```

在Master端

#### puppet cert list

```
  "compute1.nfv.redhat.huawei.com" (SHA256) BD:5C:E0:E8:F6:44:02:25:D7:F7:16:77:F9:D0:3D:5B:5A:1B:D4:04:5F:94:EC:3D:A3:11:CA:FC:6E:93:97:06
```

####puppet cert sign compute2.nfv.redhat.huawei.com

```
Notice: Signed certificate request for compute1.nfv.redhat.huawei.com
Notice: Removing file Puppet::SSL::CertificateRequest compute1.nfv.redhat.huawei.com at '/var/lib/puppet/ssl/ca/requests/compute1.nfv.redhat.huawei.com.pem'
```

ipa dnsrecord-add 22.25.172.in-addr.arpa 243 --ptr-rec=compute1.nfv.redhat.huawei.com.

#第五步：安装controller2

采用与第四步相同的方法在另一宿主机（host1）中建立新的controller2

#第六步：安装controller3

采用与第四步相同的方法在另一宿主机（host2）中建立新的controller3

#第七步：安装ceph1

采用与第四步相同的方法在宿主机（host0）中建立ceph1

#第八步：安装ceph2

采用与第四步相同的方法在宿主机（host1）中建立ceph2

#第九步：安装ceph3

采用与第四步相同的方法在宿主机（host2）中建立ceph3

#第十步：安装compute1

采用与第四步相同的方法安装，只是把虚拟机换成物理机而已。

#第十一步：安装compute2

采用与第四步相同的方法安装，只是把虚拟机换成物理机而已。

#第十二步：安装compute3

采用与第四步相同的方法安装，只是把虚拟机换成物理机而已。

#第十三步：安装compute4

采用与第四步相同的方法安装，只是把虚拟机换成物理机而已。

#第十四步：在ospInstaller内分派相应的虚拟机和物理机角色

到了着一步，我们已经在ospInstaller登记了以下十个目标,分别对它们进行主机组指定。

controller1   ==> 

controller2   ==>

controller3   ==>

ceph1         ==>

ceph2         ==>

ceph3         ==>

compute1      ==>

compute2      ==>

compute3      ==>

compute4      ==>


#第十五步：验证测试

