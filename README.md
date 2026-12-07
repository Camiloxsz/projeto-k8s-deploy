# Deploy de Aplicação em Kubernetes (Kind)

## 1. Integrantes da Equipe
- **Marcelino Marcelo do Nascimento Camilo** (GitHub: `Camiloxsz` | Docker Hub: `camiloxsz`)

## 2. Objetivo do Projeto
Deploy automatizado de uma aplicação web de 3 camadas (React, Flask e PostgreSQL) em cluster local **Kind**, utilizando namespaces distintos (`app-ns` e `db-ns`), alta disponibilidade (2 réplicas), `ConfigMap`/`Secret`, persistência via `StatefulSet`/`PVC`, roteamento unificado via NGINX Ingress (`http://marcelino.local`) e sondas de saúde.

## 3. Arquitetura da Solução
* **Namespace `db-ns`:** Inclui `postgres-pvc` (1Gi), `postgres-secret`, `StatefulSet` (`postgres:15-alpine`) e `postgres-service` (ClusterIP na porta 5432).
* **Namespace `app-ns`:** Inclui `backend-config`, `backend-secret`, `backend-deployment` (2 réplicas com imagem `camiloxsz/projeto01-backend:latest`), `backend-service` (5000), `frontend-deployment` (2 réplicas com imagem `camiloxsz/projeto01-frontend:latest`), `frontend-service` (80) e `app-ingress` direcionando tráfego de `http://marcelino.local` para os serviços internos.

### Estrutura do Repositório
```plaintext
projeto-k8s-deploy/
├── README.md
├── kind-config.yaml
├── frontend/deployment.yaml
├── backend/
│   ├── deployment.yaml
│   ├── configmap.yaml
│   └── secret.yaml
├── database/
│   ├── statefulset.yaml
│   ├── pvc.yaml
│   └── secret.yaml
├── ingress/ingress.yaml
└── namespace.yaml
```

## 4. Imagens Públicas no Docker Hub
* **Frontend:** `camiloxsz/projeto01-frontend:latest`
* **Backend:** `camiloxsz/projeto01-backend:latest`

## 5. Passo a Passo para Execução
* **Pré-requisitos:** Docker, Kind, kubectl, Git e porta 80 livre.
* **Passo 1:** Clonar o repositório:
  ```bash
  git clone https://github.com
  cd projeto-k8s-deploy
  ```
* **Passo 2:** Configurar `hosts` (`127.0.0.1 marcelino.local`) via PowerShell (Admin) ou `/etc/hosts` no Linux/macOS.
* **Passo 3:** Criar cluster Kind com suporte a portas 80/443:
  ```bash
  kind create cluster --name projeto-k8s --config kind-config.yaml
  ```
* **Passo 4:** Instalar o NGINX IngressController:
  ```bash
  kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
  kubectl wait --namespace ingress-nginx --for=condition=ready pod --selector=app.kubernetes.io/component=controller --timeout=180s
  ```
* **Passo 5:** Aplicar manifestos:
  ```bash
  kubectl apply -f namespace.yaml
  kubectl apply -f database/
  kubectl apply -f backend/
  kubectl apply -f frontend/
  kubectl apply -f ingress/
  ```
* **Passo 6:** Verificar recursos com `kubectl get pods -n db-ns`, `kubectl get pods -n app-ns` e `kubectl get all,pvc,ingress -A`.

## 6. Endereço de Acesso Esperado
* **Frontend:** `http://marcelino.local`
* **Backend (Health):** `http://marcelino.local`
* **Backend (Mensagens):** `http://marcelino.local`

## 7. Testes de Validação Recomendados
* **7.1. Persistência:** Excluir o pod `postgres-0` em `db-ns` e validar a retenção de dados no PVC.
* **7.2. Alta Disponibilidade:** Deletar réplicas do backend/frontend e observar a recriação pelo ReplicaSet.
* **7.3. Probes (Readiness/Liveness):** Simular falha removendo o `index.html` do container frontend e acompanhar a auto-recuperação pelo Kubernetes.
