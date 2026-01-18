系统准备

    禁用SELinux：setenforce 0 并修改配置文件

    关闭防火墙：systemctl stop firewalld 并禁用

    配置yum源

安装软件
bash

yum install epel-release -y
yum -y install easy-rsa openvpn openssl

生成证书
bash

mkdir -p /opt/easy-rsa
cd /opt/easy-rsa
cp -r /usr/share/easy-rsa/3/* .
./easyrsa init-pki
./easyrsa build-ca
./easyrsa gen-req server nopass
./easyrsa sign server server
./easyrsa gen-dh
./easyrsa gen-req client nopass
./easyrsa sign client client

配置OpenVPN服务器
bash

mkdir -p /etc/openvpn
cat > /etc/openvpn/server.conf << 'EOF'
port 1194
proto tcp
dev tun
ca /opt/easy-rsa/pki/ca.crt
cert /opt/easy-rsa/pki/issued/server.crt
key /opt/easy-rsa/pki/private/server.key
dh /opt/easy-rsa/pki/dh.pem
server 10.8.0.0 255.255.255.0
ifconfig-pool-persist ipp.txt
push "redirect-gateway def1 bypass-dhcp"
push "route 192.168.15.0 255.255.255.0"
push "dhcp-option DNS 114.114.114.114"
push "dhcp-option DNS 8.8.8.8"
keepalive 10 120
cipher AES-256-CBC
persist-key
persist-tun
status /var/log/openvpn/openvpn-status.log
log-append /var/log/openvpn/openvpn.log
verb 3
explicit-exit-notify 1
comp-lzo
user nobody
group nobody
EOF

系统配置
bash

echo "net.ipv4.ip_forward = 1" >> /etc/sysctl.conf
sysctl -p
iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o ens33 -j MASQUERADE
service iptables save
systemctl enable iptables
mkdir -p /var/log/openvpn

启动服务
bash

systemctl stop openvpn-server@server.service 2>/dev/null
systemctl disable openvpn-server@server.service 2>/dev/null
cat > /etc/systemd/system/openvpn.service << 'EOF'
[Unit]
Description=OpenVPN Server
After=network.target
[Service]
Type=forking
ExecStart=/usr/sbin/openvpn --daemon --config /etc/openvpn/server.conf
ExecStop=pkill openvpn
Restart=on-failure
RestartSec=5
[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
systemctl start openvpn
systemctl enable openvpn

创建客户端配置
bash

mkdir -p /root/openvpn-client
cp /opt/easy-rsa/pki/ca.crt /root/openvpn-client/
cp /opt/easy-rsa/pki/issued/client.crt /root/openvpn-client/
cp /opt/easy-rsa/pki/private/client.key /root/openvpn-client/
SERVER_IP="192.168.15.132"
cat > /root/openvpn-client/client.ovpn << EOF
client
dev tun
proto tcp
remote $SERVER_IP 1194
resolv-retry infinite
nobind
persist-key
persist-tun
ca ca.crt
cert client.crt
key client.key
remote-cert-tls server
cipher AES-256-CBC
verb 3
EOF
cd /root
tar -czf openvpn-client.tar.gz openvpn-client/
