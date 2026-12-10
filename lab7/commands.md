# Журнал команд лабораторної роботи № 7 (Docker Swarm в AWS)

## 1. Підготовка стартера та налаштування SSH-ключа
    git clone --depth 1 https://github.com/lisnayk/znu-lab-starters.git /tmp/znu-lab-starters
    cp -R /tmp/znu-lab-starters/containerization/labs/07-swarm/starter lab7
    cd lab7
    chmod 600 ~/labsuser.pem

## 2. Перевірка Docker та ініціалізація кластера Swarm
    # На всіх 3 вузлах:
    cloud-init status --wait
    ls -l /var/tmp/docker-ready
    docker --version
    docker ps

    # На lab7-manager-1:
    PRIVATE_IP=$(hostname -I | awk '{print $1}')
    docker swarm init --advertise-addr "$PRIVATE_IP"

    # На lab7-worker-1 та lab7-worker-2:
    docker swarm join --token <WORKER_TOKEN> <PRIVATE_IP>:2377

    # Перевірка складу кластера на manager-1:
    docker node ls

## 3. Копіювання конфігів і розгортання стеку
    # З локального ПК на manager-1:
    ssh -i ~/labsuser.pem ubuntu@<MANAGER_PUBLIC_IP> "mkdir -p ~/lab7"
    scp -i ~/labsuser.pem compose.yaml nginx.conf app.py ubuntu@<MANAGER_PUBLIC_IP>:~/lab7/

    # На manager-1:
    cd ~/lab7
    docker stack deploy -c compose.yaml lab7
    docker stack services lab7
    docker service ps --no-trunc lab7_proxy
    docker service ps --no-trunc lab7_web
    docker service ps --no-trunc lab7_redis

## 4. Перевірка Routing Mesh та балансування Nginx
    curl -I http://<EMPTY_NODE_PUBLIC_IP>/
    for i in 1 2 3 4 5 6; do curl -s http://<EMPTY_NODE_PUBLIC_IP>/; echo ""; done

## 5. Дренаж вузла (drain)
    docker node update --availability drain <WORKER_HOSTNAME>
    docker node ls
    docker service ps lab7_web
    docker node update --availability active <WORKER_HOSTNAME>
    docker node ls

## 6. Масштабування, оновлення до v2.0 та відкат (rollback)
    docker service scale lab7_web=4
    docker service ps lab7_web

    docker service update --env-add APP_VERSION=2.0 lab7_web
    docker service ps lab7_web

    docker service rollback lab7_web
    docker service ps lab7_web
    for i in 1 2 3 4; do curl -s http://<MANAGER_PUBLIC_IP>/; echo ""; done

## 7. Очищення ресурсів
    docker stack rm lab7
    docker stack ls
    docker service ls
