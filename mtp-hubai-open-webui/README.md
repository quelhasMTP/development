# 📘 Open WebUI – Ambiente DEV em Docker (AWS EC2)
**Versão:** `v0.6.40`  
**Deploy baseado em imagem oficial do projeto via `ghcr.io/open-webui/open-webui:main`**  
**Ambiente validado em:** Ubuntu 22.04 LTS (AWS EC2)

## Objetivo
Implantar o Open WebUI em um ambiente DEV totalmente isolado via Docker.

## 1. Preparar a EC2
```bash
ssh -i /caminho/para/sua-chave.pem ubuntu@SEU_IP_EC2
sudo apt update && sudo apt upgrade -y
sudo apt install docker.io docker-compose-plugin -y
sudo usermod -aG docker ubuntu
newgrp docker
```

## 2. Criar diretório do projeto
```bash
mkdir -p ~/projetos/open-webui
cd ~/projetos/open-webui
```

## 3. Criar Dockerfile
```Dockerfile
FROM ghcr.io/open-webui/open-webui:main
```

## 4. Criar docker-compose-dev.yml
```yaml
services:
  openwebui:
    build: .
    container_name: openwebui-dev
    ports:
      - "8080:8080"
    volumes:
      - ./data:/app/backend/data
    restart: unless-stopped
```

## 5. Build
```bash
docker compose -f docker-compose-dev.yml build --no-cache
```

## 6. Subir
```bash
docker compose -f docker-compose-dev.yml up -d
```

## 7. Validar
```bash
curl localhost:8080
```

## 8. Liberar Porta AWS
Adicionar a porta 8080 no Security Group.

## 9. Logs
```bash
docker logs -f openwebui-dev
```

## Estrutura
```
open-webui/
 ├── Dockerfile
 ├── docker-compose-dev.yml
 ├── data/
```

