Create the root folder:
```
mkdir -p /opt/gollum-wiki && cd /opt/gollum-wiki
```

Initialize the necessary files and repositories:
```
touch config.rb
mkdir wikidata && git init wikidata
```

Create `/opt/gollum-wiki/docker-compose.yml`:
```
version: "3.7"

services:
  gollum:
    image: suttang/gollum
    container_name: gollum
    restart: always
    ports:
      - 80:8080
    volumes:
      - ${PWD}/config.rb:/etc/gollum/config.rb
      - ${PWD}/wikidata:/root/wikidata
    command:
      - "--port=8080"
      - "--config=/etc/gollum/config.rb"
```

Start gollum in the background
```
cd /opt/gollum-wiki
docker-compose up -d
```