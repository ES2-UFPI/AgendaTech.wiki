# 1. Preparação do Ambiente de Trabalho
Atenção: comandos foram colocados de acordo com o SO ubuntu 22
# 1.1 Ferramentas Básicas

Antes de iniciar, atualize seu sistema:
```
sudo apt update && sudo apt upgrade
```
# 1.2 Node.js e NPM (para React e Vue.js)

Para instalar Node.js e NPM:
```
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
```

Verifique a instalação:

```
node -v
npm -v
```
# 1.3 Instalação do Django

Para o backend com Django:

```
sudo apt install python3-pip
pip install django
```
Para iniciar um projeto Django:
```
django-admin startproject mybackend
```
# 1.4 PostgreSQL

Para o banco de dados:

```
sudo apt install postgresql postgresql-contrib
```
Inicie o PostgreSQL:
```
sudo systemctl start postgresql
```
# 1.5 Outras Ferramentas

Axios para comunicação HTTP (Frontend):

```
npm install axios
Bootstrap ou Material UI:
```

Para Bootstrap:
```
npm install bootstrap
```
Para Material UI:
```
npm install @mui/material @emotion/react @emotion/styled
```
JWT para autenticação:
```
npm install jsonwebtoken
Socket.io para comunicação em tempo real:
```
```
npm install socket.io
```