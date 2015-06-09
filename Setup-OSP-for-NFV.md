#第一步：安装Atomic0 容器主机

172.128.0.253 atomic0 是您的第一台主容器

配置网络环境：
####vim /etc/sysconfig/network-scripts/ifcfg-docker0 
`DEVICE=docker0`
`TYPE=Bridge`
`BOOTPROTO=none`
`IPADDR0=172.128.0.253`
`PREFIX0=24`
`GATEWAY0=172.128.0.254`
`ONBOOT=yes`
`BOOTPROTO=none`
`DNS1=172.128.0.252`
`DNS2=8.8.8.8`
`DEFROUTE=yes`
`PEERDNS=yes`
`PEERROUTES=yes`
`IPV4_FAILURE_FATAL=no`
`IPV6INIT=yes`
`IPV6_AUTOCONF=yes`
`IPV6_DEFROUTE=yes`
`IPV6_PEERDNS=yes`
`IPV6_PEERROUTES=yes`
`IPV6_FAILURE_FATAL=no`
`NAME=docker0`

####vim /etc/sysconfig/network-scripts/ifcfg-eth0    
`TYPE=Ethernet`
`BOOTPROTO=none`
`NM_CONTROLLED=no`
`BRIDGE=docker0`
`ONBOOT=yes`
`NAME=eth0`
`DEVICE=eth0`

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

mkdir /var/lib/ipa-nfv-data

chcon -t svirt_sandbox_file_t /var/lib/ipa-nfv-data

加载您的IPA容器

docker run --privileged --name ipa-server -ti -e IPA_SERVER_IP=172.128.0.252 -e PASSWORD=redhat123 -v /var/lib/ipa-nfv-data:/data  --dns 8.8.8.8 -e FORWARDER=127.0.0.1 -e ETH0_IP=172.128.0.252 -e ETH0_GW=172.128.0.254 -h ipa.rhos.tli.redhat.com  ipa-server

