# Docker compose

To use Gollum with [Docker compose](https://docs.docker.com/compose/), create a file named `docker-compose.yml` and add the following contents:

```yaml
services:
  gollum:
    image: gollumwiki/gollum:6
    restart: always
    ports:
      - "4567:4567/tcp" # change the first port number to expose Gollum on a different port on the host
    volumes:
      # - ${PWD}/config.rb:/etc/gollum/config.rb # if using config.rb in your current directory
      - ${PWD}/wikidata:/wiki # with your repository in the 'wiki' subdirectory of your current directory
    command:
      # - "--config=/etc/gollum/config.rb" # if using config.rb
      - "--math"
      # - ... # your additional options here

```

**Note**: the above examples assumes you have your wiki's repository in the `wiki` subdirectory of your current directory (the one containing `docker-compose.yml`)!


Run `docker compose up`.