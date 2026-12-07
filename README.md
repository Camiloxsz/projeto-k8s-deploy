# Deploy de Aplicação em Kubernetes (Kind)

## 1. Integrantes da Equipe
- **Marcelino Marcelo do Nascimento Camilo** (GitHub: `Camiloxsz` | Docker Hub: `camiloxsz`)

## 2. Objetivo do Projeto
Deploy automatizado de uma aplicação web de 3 camadas (**React, Flask e PostgreSQL**) acrescida de um serviço **NGINX customizado** (`/camilo`) em um cluster local **Kubernetes (Kind)**, utilizando namespaces isolados (`app-ns` e `db-ns`), alta disponibilidade (2 réplicas), `ConfigMap`/`Secret`, persistência via `StatefulSet`/`PVC`, roteamento unificado via NGINX Ingress no domínio `http://marcelino.com.br` e sondas de saúde.

## 3. Arquitetura da Solução
* **Namespace `db-ns`:** Inclui `postgres-pvc` (1Gi), `postgres-secret`, `StatefulSet` (`postgres:15-alpine`) e `postgres-service` (ClusterIP na porta 5432).
* **Namespace `app-ns`:** Inclui configurações e segredos do backend, deployments com 2 réplicas para o backend (`camiloxsz/projeto01-backend:latest`), frontend (`camiloxsz/projeto01-frontend:latest`) e NGINX customizado (`camiloxsz/nginx-camilo:latest`), serviços internos correspondentes e os recursos `app-ingress` e `camilo-ingress` com reescrita de URL (`rewrite-target`).

### Estrutura do Repositório
```plaintext
projeto-k8s-deploy/
├── README.md
├── kind-config.yaml
├── namespace.yaml
├── camilo-nginx/
│   ├── Dockerfile
│   └── index.html
├── frontend/
│   ├── deployment.yaml
│   └── camilo-deployment.yaml
├── backend/
│   ├── deployment.yaml
│   ├── configmap.yaml
│   └── secret.yaml
├── database/
│   ├── statefulset.yaml
│   ├── pvc.yaml
│   └── secret.yaml
└── ingress/
    ├── ingress.yaml
    └── camilo-ingress.yaml
```

## 4. Imagens Públicas no Docker Hub
* **Frontend (React):** `camiloxsz/projeto01-frontend:latest`
* **Backend (Flask):** `camiloxsz/projeto01-backend:latest`
* **NGINX Customizado (`/camilo`):** `camiloxsz/nginx-camilo:latest`

## 5. Passo a Passo para Execução
* **Pré-requisitos:** Docker, Kind, kubectl, Git e porta 80 livre.
* **Passo 1:** Clonar o repositório:
  ```bash
  git clone https://github.com/Camiloxsz/projeto-k8s-deploy.git
  cd projeto-k8s-deploy
  ```
* **Passo 2:** Configurar hosts (`127.0.0.1 marcelino.com.br`) via PowerShell (Admin) ou `/etc/hosts` no Linux/macOS.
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

## 6. Endereços de Acesso Esperados
* **Frontend:** `http://marcelino.com.br`
* **Backend (Health Check):** `http://marcelino.com.br`
* **Backend (Mensagens):** `http://marcelino.com.br`
* **NGINX Customizado:** `http://marcelino.com.br`

## 7. Testes de Validação Recomendados
* **7.1. Persistência:** Excluir o pod `postgres-0` em `db-ns` e validar a retenção de dados no PVC.
* **7.2. Alta Disponibilidade:** Deletar réplicas do backend/frontend e observar a recriação automática pelo ReplicaSet.
* **7.3. Reescrita de URL:** Acompanhar os logs do container NGINX ao acessar `/camilo` para verificar o redirecionamento do caminho.
* **7.4. Probes (Readiness/Liveness):** Simular falha removendo o `index.html` do container frontend e acompanhar a auto-recuperação pelo Kubernetes.
