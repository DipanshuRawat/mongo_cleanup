# mongo_cleanup


# FULL NUCLEAR PURGE – run this before your install script
sudo systemctl stop mongod mongodb mongod.service mongodb.service 2>/dev/null || true
sudo pkill -9 mongod mongos mongosh 2>/dev/null || true

sudo apt-get purge -y 'mongodb*' 'mongosh*' 2>/dev/null || true
sudo apt-get autoremove -y
sudo apt-get autoclean

sudo rm -rf /etc/mongod.conf /etc/mongodb.conf
sudo rm -rf /var/lib/mongodb /var/lib/mongo /var/log/mongodb
sudo rm -rf /usr/lib/mongodb /usr/bin/mongodb /usr/bin/mongod* /usr/bin/mongosh
sudo rm -rf /tmp/mongodb-*.sock /run/mongodb
sudo rm -f /lib/systemd/system/mongod.service /lib/systemd/system/mongodb.service
sudo rm -f /etc/systemd/system/mongod.service /etc/systemd/system/mongodb.service
sudo rm -f /etc/apt/sources.list.d/mongodb-org*
sudo rm -f /usr/share/keyrings/mongodb-server-*.gpg

sudo systemctl daemon-reload
sudo systemctl reset-failed 2>/dev/null || true

echo "MongoDB completely obliterated – system is now 100 % clean"
