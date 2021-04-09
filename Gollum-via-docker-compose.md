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
    image: gollumorg/gollum
    restart: always
    ports:
      - "80:4567/tcp"
    volumes:
      - ${PWD}/config.rb:/etc/gollum/config.rb
      - ${PWD}/wikidata:/root/wikidata
    command:
      - "--config=/etc/gollum/config.rb"
```

Start gollum in the background
```
cd /opt/gollum-wiki
docker-compose up -d
```