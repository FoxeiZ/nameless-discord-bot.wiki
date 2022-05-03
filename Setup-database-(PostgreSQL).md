- The script below uses Debian-based distro, so try to adapt to your preferred OS
```shell
sudo apt update
sudo apt install postgresql postgresql-contrib -y
sudo -i -u postgres
createuser --interactive
# Type your [role-name]
# "y"
psql -U postgres
\password [role-name]
# Type your [password]
# Type your [password], again
CREATE DATABASE [db-name];
\q
# Quit current terminal session
sudo service postgresql start
```