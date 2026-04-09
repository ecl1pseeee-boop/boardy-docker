
1. WSL
```bash
wsl --install -d Ubuntu-24.04
```
2. 
```bash
# Обновляем пакеты
sudo apt update && sudo apt upgrade -y

# Ставим зависимости
sudo apt install ca-certificates curl gnupg lsb-release -y

# Добавляем официальный GPG ключ Docker
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Добавляем репозиторий
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Ставим сам Docker
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```
3. Для поиска своей WSL В проводнике в адресной строке вводим: \\wsl$
4. Для переноса контейнера мы можем:
	1. Использовать git clone
	2. Перенести папку мышкой
5. Docker-демон работает от имени `root`, а наш пользователь не имеет прав обращаться к его «розетке», поэтому нам нужно добавить его в группу 'docker'. Затем применим изменения
```bash
sudo usermod -aG docker $USER
newgrp docker
```
6. Можем запускать docker
```bash
docker compose up -d --build
```
7. Через команду 
```bash
ip addr show eth0 | grep inet
```
мы получаем IP своей WSL-машины. Он будет начинаться на 127.x.x.x. Это и будет ip сайта, по которому все заработает. 