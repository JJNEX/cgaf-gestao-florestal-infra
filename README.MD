# Projeto Infra

## 📌 Descrição
Este projeto contém a infraestrutura do sistema cgaf utilizando Docker Compose para subir os serviços necessários do ambiente de desenvolvimento.

---

## ⚙️ Pré-requisitos
Antes de iniciar, você precisa ter instalado:

- Docker
- Docker Compose

---

## 🚀 Como subir o projeto

1. Clone o repositório:

```bash
git clone https://github.com/JJNEX/cgaf-gestao-florestal-infra.git 
```

2. Acesse a pasta do projeto:

```bash
cd cgaf-gestao-florestal-infra
```

3. Crie o arquivo de variáveis de ambiente:

```bash
cp .env.example .env
```

4. Suba os containers:

```bash
docker-compose up -d
```