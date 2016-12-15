# Configuring your VM to do Django-Postgres-Heroku development

## Get latest packages

Run `sudo apt-get update` to get the latest package indexes

## Install latest python

Ubuntu 14 comes with Python 2.7.6. If you want the latest one, you will need to build it yourself:

```
wget https://www.python.org/ftp/python/2.7.12/Python-2.7.12.tgz
sudo apt-get install build-essential checkinstall
sudo apt-get install libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev
tar xzf Python-2.7.12.tgz
cd Python-2.7.12.tgz
./configure
make install
```
