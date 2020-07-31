yum -y install epel-release
# Для корректной работы с OpenStack, что не работает с NetworkManager
systemctl stop NetworkManager.service
systemctl disable NetworkManager.service