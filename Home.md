Installation Procedure:

Install Docker (Not from the ubuntu repo, it's outdated)
```
sudo add-apt-repository ppa:docker-maint/testing
sudo apt-get update
sudo apt-get install docker.io
```

Clone the repo

`sudo docker build .`

`sudo docker images` (Retrieve the image ID)

From: https://github.com/sharelatex/sharelatex-docker-image/issues/2

`docker run -d --name sharemongo mongo:2.6.9` From: https://github.com/sharelatex/sharelatex-docker-image/issues/7
`docker run -d --name shareredis redis:latest` 

Substitute __DIE__STUFF__

`sudo docker run -d -P -p 443:443 -v /opt/sharelatex --env SHARELATEX_MONGO_URL=mongodb://mongo/sharelatex --env SHARELATEX_REDIS_HOST=redis --env SHARELATEX_ADMIN_EMAIL="__DAS__ADMIN__EMAIL__" --env SHARELATEX_SITE_URL="https://__DAS__URL__" --env SHARELATEX_APP_NAME="__DAS__NAME__" --env SHARELATEX_SECURE_COOKIE=true --link sharemongo:mongo --link shareredis:redis --name sharelatex __DAS__IMAGE_ID__`

Remove `-d` to output to terminal
The `-p 443:443` is for forwarding the port (OUTSIDE:DOCKER)

Then, create an admin

`docker exec sharelatex /bin/bash -c "cd /var/www/sharelatex/web; grunt create-admin-user --email joe@example.com"`