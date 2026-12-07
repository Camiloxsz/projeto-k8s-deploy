# Deploy de Aplicação Fullstack em Kubernetes (Kind)

Projeto prático desenvolvido para a disciplina de Orquestração de Containers / Kubernetes (**IFPB**), focado no deploy de uma aplicação fullstack (**React + Flask + PostgreSQL**) em um cluster Kubernetes local (**Kind**) com alta disponibilidade, namespaces isolados, ConfigMaps, Secrets, volumes persistentes e NGINX Ingress Controller.

---

## Integrantes
- **Marcelino Marcelo do Nascimento Camilo** — Docker Hub: `camiloxsz` | GitHub: `Camiloxsz`

---

## Visão Geral e Arquitetura
A aplicação adota uma arquitetura de três camadas (*3-tier*) distribuída em namespaces (`app-ns` e `db-ns`):
- **Frontend (React/Vite):** 2 réplicas gerenciadas por um `Deployment` e expostas via `ClusterIP`.
- **Backend (Flask/Gunicorn):** 2 réplicas gerenciadas por um `Deployment`, conectando-se ao banco via `ConfigMap` e `Secrets`.
- **Banco de Dados (PostgreSQL 15):** Executado via `StatefulSet` com `PersistentVolumeClaim` (1Gi) e credenciais protegidas por `Secret`.
- **Ingress:** O `NGINX Ingress Controller` roteia o tráfego do domínio local `marcelino.local` para o Frontend (`/`) e Backend (`/api`).

*(Para visualizar o diagrama completo da arquitetura e a árvore detalhada de diretórios do projeto, consulte o repositório original no GitHub).*

---

## Imagens Docker Publicadas
- **Frontend:** `camiloxsz/projeto01-frontend:latest`
- **Backend:** `camiloxsz/projeto01-backend:latest`

---

## Pré-requisitos
- Docker
- kubectl
- Kind (*Kubernetes in Docker*)

---

## Passo a Passo para Execução

### 1. Clonar o Repositório
```bash
git clone https://github.com
projeto-k8s-deploy
```

### 2. Criar o Cluster Kind e Ingress Controller
```bash
kind create cluster --config kind-config.yaml --name projeto-k8s
kubectl apply -f https://githubusercontent.com
kubectl wait --namespace ingress-nginx --for=condition=ready pod --selector=app.kubernetes.io/component=controller --timeout=120s
```

### 3. Aplicar os Manifestos Kubernetes
```bash
kubectl apply -f namespace.yaml
kubectl apply -f database/
kubectl apply -f backend/
kubectl apply -f frontend/
kubectl apply -f ingress/
```

### 4. Configurar Resolução de Nome Local
Adicione a linha abaixo ao arquivo de hosts (`C:\Windows\System32\drivers\etc\hosts` no Windows ou `/etc/hosts` no Linux/macOS):
```text
127.0.0.1 marcelino.local
```

---

## Endereços de Acesso
- **Frontend:** `http://marcelino.local`
- **Health Check do Backend:** `http://marcelino.local`
- **API de Mensagens:** `http://marcelino.local`
