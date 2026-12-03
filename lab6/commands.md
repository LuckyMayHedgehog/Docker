```bash
docker version
docker compose version
ss -ltn '( sport = :80 or sport = :443 )'
echo "127.0.0.1 docker-compose.loc" | sudo tee -a /etc/hosts
tail -n 3 /etc/hosts

git clone --depth 1 https://github.com/lisnayk/znu-lab-starters.git /tmp/znu-lab-starters
cp -R /tmp/znu-lab-starters/conteinerization/labs/06-compose/starter lab6
cd lab6

docker build -t lab6-python-check ./python_app
docker run -d --rm --name lab6-python-check -p 127.0.0.1:5051:5000 lab6-python-check
curl http://127.0.0.1:5051/articles
docker stop lab6-python-check
docker image rm lab6-python-check

cp .env.example .env
docker compose config

docker compose up -d --build python-app php-app mysql
docker compose ps
docker compose logs mysql

docker compose down
docker compose up -d --build
docker compose ps --all

curl -k --resolve docker-compose.loc:443:127.0.0.1 https://docker-compose.loc/api/articles
curl -k --resolve docker-compose.loc:443:127.0.0.1 https://docker-compose.loc/api/users
curl -I --resolve docker-compose.loc:80:127.0.0.1 http://docker-compose.loc

docker compose exec web getent hosts mysql; echo "код завершення: $?"
docker compose exec php-app getent hosts mysql

docker compose exec mysql mysql -u app -p mydb
# INSERT INTO users (username, email) VALUES ('lab6-test', 'test@example.com');
# exit

docker compose down
docker compose up -d --wait
curl -k --resolve docker-compose.loc:443:127.0.0.1 https://docker-compose.loc/api/users

docker compose down --volumes
docker compose up -d --wait
curl -k --resolve docker-compose.loc:443:127.0.0.1 https://docker-compose.loc/api/users

docker compose down --volumes
docker image rm lab6-python-app
docker compose ps --all
docker volume ls --filter label=com.docker.compose.project=lab6
rmdir frontend/node_modules frontend/dist
```