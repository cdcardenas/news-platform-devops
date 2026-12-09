# Bitácora


##Day 1 - 2026-12-01 - Docker


**What did I do:** 
- Read the getting started docs from Docker, completed the proposed exercises and configured my enviroment with the basic tools to work with docker on my machine.
- Docker image with php83 and Wordpress installed.
**What failed and how I fixed it:** 

- I had some issues understanding how the context affect a Dockerfile configuration, but was resolved easily by lookig at some examples and by doing in my own machine the proposed todo-list app examples in the guides
- Some of the dependencies didn't appeared at first because I was using a different Dockerfile

**What did I learn:**
- the basics from docker
- the importance of labeling docker images and tags
- Docker layering and multi stage advantages  

##Day 2 - 2026-12-09 - Docker Compose

**What did I do:** 
- nginx + mariadb + php-fpm stack with docker compose, running WordPress on localhost:8080.

**What failed and how I fixed it:**
- 

**What did I learn:**
- Where does healthcheck in mariadb images comes from
- Where are the volumes stored (Docker Desktop VM)
- the difference between named volumes vs bind mounts and when to use each
- What does :ro mean and when to use it.
- `wp_html` volume fills itself the first time, the second time it just uses it unless you deleted previously by using compose -v


