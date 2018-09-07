instalação do centos
Fazer a partição manual

yum -y install net-tools
yum -y install nano wget

systemctl stop NetworkManager.service
systemctl disable NetworkManager.service

cd ~
wget https://securedownloads.cpanel.net/latest

sh latest

cpanel
Password Strength Configuration