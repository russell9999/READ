# READ

bash <(curl -Ls https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh)

185.177.59.26

zivpn-menu

Restart vpn

systemctl restart zivpn
sleep 2
systemctl status zivpn --no-pager

cp /root/zivpn-backup/zivpn.service /etc/systemd/system/
cp /root/zivpn-backup/config.json /etc/zivpn/
cp /root/zivpn-backup/zivpn.crt /etc/zivpn/
cp /root/zivpn-backup/zivpn.key /etc/zivpn/

systemctl daemon-reload
systemctl enable --now zivpn


We accept we are bad people, but it's not your duty to go around telling people. Let them see for themselves.

