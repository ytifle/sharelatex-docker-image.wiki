Installation Procedure:

Install Docker (Not from the ubuntu repo, it's outdated), and the dependencies.
```
sudo apt-get update
sudo apt-get install git build-essential curl python-software-properties zlib1g-dev zip unzip
sudo add-apt-repository ppa:docker-maint/testing
sudo add-apt-repository ppa:chris-lea/redis-server
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee /etc/apt/sources.list.d/mongodb.list
sudo apt-get update
sudo apt-get install docker.io mongodb-org redis-server
```
Warning, MongoDB should be < 3.x, it seems to fail.

Edit MongoDB and Redis to allow docker connections

```
# /etc/mongod.conf (replace, don't add more bind_ip entries)
...
bind_ip = 172.17.42.1
...

# /etc/redis/redis.conf (don't add more entries, add them after if more binds are needed)
...
bind 172.17.42.1
...
```

Clone the repo, and build the docker image.
```
git clone git@github.com:ytifle/sharelatex-docker-image.git
cd sharelatex-docker-image
sudo docker build -t ytifle/sharelatex_ssl .
```

Install TeXLive
```
wget http://mirror.ctan.org/systems/texlive/tlnet/install-tl-unx.tar.gz
tar -xvf install-tl-unx.tar.gz
cd install-tl-*
sudo ./install-tl
export PATH=/usr/local/texlive/2014/bin/x86_64-linux:$PATH # You might need to do this as root (sudo su)
sudo tlmgr install latexmk # You might need to do this as root (sudo su)
```

Substitute __DIE__STUFF__

```
sudo docker run -d -P -p 443:443 -v /opt/sharelatex --env SHARELATEX_MONGO_URL=mongodb://mongo/sharelatex --env SHARELATEX_REDIS_HOST=redis --env SHARELATEX_ADMIN_EMAIL="__DAS__ADMIN__EMAIL__" --env SHARELATEX_SITE_URL="https://__DAS__URL__" --env SHARELATEX_APP_NAME="__DAS__NAME__" --env SHARELATEX_SECURE_COOKIE=true --link sharemongo:mongo --link shareredis:redis --name sharelatex ytifle/sharelatex_ssl
```

The parameter `-p 443:443` forwards the port to the host system (system_port:docker_port). Internally, ngnix uses 443, so if you want to use a custom port, just edit the system_port.

Then, create an admin
```
docker exec sharelatex /bin/bash -c "cd /var/www/sharelatex/web; grunt create-admin-user --email joe@example.com"
```