# Pedidos Veloz

## Descrição

Projeto acadêmico desenvolvido para demonstrar práticas modernas de DevOps utilizando microsserviços, Docker, Kubernetes, CI/CD, observabilidade e infraestrutura como código.

## Arquitetura

Serviços:

* API Gateway
* Serviço de Pedidos
* Serviço de Pagamentos
* Serviço de Estoque

Tecnologias:

* Node.js
* Docker
* Docker Compose
* Kubernetes
* GitHub Actions
* Terraform

## Executando Localmente

```bash
docker compose up --build
```

Acessos:

* http://localhost:3000
* http://localhost:3001
* http://localhost:3002
* http://localhost:3003

## Kubernetes

Os manifests encontram-se na pasta:

```text
k8s/
```

## Terraform

O esqueleto de infraestrutura encontra-se em:

```text
terraform/
```
