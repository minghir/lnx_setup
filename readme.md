# GITLAB in DOCKER
Sterg pentru a porni de la zero (daca nu am proaspat instalat linux): 
```bash
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done
```
Configureaz depozitul oficial Docker
```bash
sudo rm -f /etc/apt/keyrings/docker.asc /etc/apt/sources.list.d/docker.list
sudo apt-get update
sudo apt-get install -y docker.io docker-compose-v2
```
Adaugă utilizatorul tău în grupul docker (ca să nu folosești sudo)
```bash
sudo apt install util-linux-extra
sudo usermod -aG docker $USER
newgrp docker
```
Configurează proxy-ul pentru serviciul Docker
```bash
sudo mkdir -p /etc/systemd/system/docker.service.d

cat <<EOF | sudo tee /etc/systemd/system/docker.service.d/http-proxy.conf
[Service]
Environment="HTTP_PROXY=$http_proxy"
Environment="HTTPS_PROXY=${https_proxy:-$http_proxy}"
Environment="NO_PROXY=${no_proxy:-localhost,127.0.0.1}"
EOF

sudo systemctl daemon-reload
sudo systemctl restart docker

docker run hello-world
```

 GITLAB in docker:
```bash
docker --version && docker compose version
```
 Pornirea GitLab în Docker Compose
```bash
mkdir -p ~/gitlab/{config,logs,data}
cd ~/gitlab
cat << 'EOF' > docker-compose.yml
services:
  gitlab:
    image: gitlab/gitlab-ce:latest
    container_name: gitlab
    restart: always
    hostname: 'localhost'
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'http://localhost:8080'
        puma['port'] = 8081
        gitlab_rails['gitlab_shell_ssh_port'] = 2224
    ports:
      - '8080:8080'
      - '2224:22'
    volumes:
      - './config:/etc/gitlab'
      - './logs:/var/log/gitlab'
      - './data:/var/opt/gitlab'
    shm_size: '256m'
EOF
```

Apoi pornește containerul:
```bash
docker compose up -d
```
#afli parola de root cu:
```bash
docker exec -it gitlab grep 'Password:' /etc/gitlab/initial_root_password
```
#in browser: http://localhost:8080

Pentru a verifica starea containerelor, rulează comanda `docker ps` în terminal.

# TEST GITLAB

Creează un proiect gol în GitLab
Deschide http://localhost:8080 în browser.
Apasă New project -> Create blank project.
Pune-i numele <b>test-gitlab</b>, debifează Initialize repository with a README și apasă Create project.
```bash
mkdir ~/test-gitlab
cd ~/test-gitlab

git init --initial-branch=main
git config user.name "Test GitLab"
git config user.email "test@local.ro"
git config http.proxy ""

echo "# Test GitLab local" > README.md
git add README.md
git commit -m "Test initial"

git remote add origin http://localhost:8080/root/test-gitlab.git

docker exec -it gitlab grep 'Password:' /etc/gitlab/initial_root_password

git push -u origin main
```
User folosesc root si parola cea de mai sus 

http://localhost:8080/root/test-gitlab
Asta e tot.
