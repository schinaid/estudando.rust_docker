# Rust Modular Development Environment  
**Docker + DevContainers + Segurança**

Este projeto fornece um ambiente completo de desenvolvimento em **Rust**, totalmente isolado, reprodutível e seguro, utilizando uma arquitetura modular com **Docker Compose** e integração nativa com **VS Code DevContainers**.

---

## Visão Geral

O objetivo deste setup é simplificar o desenvolvimento em Rust com:

- Ambiente consistente entre máquinas  
- Isolamento completo via containers  
- Configuração rápida e padronizada  
- Boas práticas de segurança por padrão  

---

## Tecnologias Utilizadas

- **Rust 1.78 (Slim Bookworm)**  
- **Docker & Docker Compose** — Orquestração de containers  
- **VS Code DevContainers** — Ambiente integrado de desenvolvimento  

### Segurança

- Execução como usuário não-root (`developer`)  
- Restrições de kernel (`cap_drop`, `no-new-privileges`)  

---

## Estrutura do Projeto

```plaintext
├── .devcontainer/         # Configuração do VS Code (Dev Containers)
├── docker/                # Infraestrutura Docker
│   ├── app.Dockerfile     # Imagem base do ambiente Rust
│   ├── compose-base.yaml  # Definições de rede e volumes
│   └── compose-dev.yaml   # Configuração para desenvolvimento
├── src/                   # Código-fonte da aplicação Rust
├── .env                   # Variáveis de ambiente (não versionado)
├── docker-compose.yaml    # Arquivo principal (compose modular)
└── Cargo.toml             # Gerenciador de dependências Rust
```

---

## Como Iniciar

### 1. Pré-requisitos

Antes de começar, você precisa ter instalado:

- Docker  
- Docker Compose  
- VS Code  
- Extensão **Dev Containers**  

---

### 2. Configuração de Ambiente

Crie um arquivo `.env` na raiz do projeto (baseie-se no `.env.example`):

```bash
RUST_LOG=debug
APP_PORT=8080
DATABASE_URL=postgres://user:pass@localhost:5432/db
```

---

### 3. Subindo o Ambiente

Você pode iniciar o ambiente de duas formas:

#### 🔹 Via Terminal

```bash
docker compose up -d
```

---

#### 🔹 Via VS Code (Recomendado)

1. Abra a pasta do projeto no VS Code  
2. Clique no ícone azul no canto inferior esquerdo (`><`)  
3. Selecione: **Dev Containers: Reopen in Container**

---

## Comandos Úteis (Dentro do Container)

```bash
# Compilar e executar
cargo run

# Rodar testes
cargo test

# Linter (análise estática)
cargo clippy

# Formatação de código
cargo fmt
```

---

## Segurança e Performance

### Segurança

- O container roda com usuário **não-root** (`developer`, UID 1000)  
- `no-new-privileges` habilitado  
- Todas as capabilities do kernel removidas (`cap_drop`)  

---

### Performance

- Volume dedicado `cargo-cache`:  
  - Mantém dependências entre builds  
  - Reduz significativamente o tempo de compilação  

---

## Benefícios

- Ambiente portátil e reproduzível  
- Setup rápido para novos desenvolvedores  
- Segurança reforçada por padrão  
- Melhor desempenho com cache persistente  
- Integração completa com VS Code  

---

## Observações

- O arquivo `.env` **não deve ser versionado**  
- Ideal para padronização de ambientes em equipe  
- Pode ser adaptado facilmente para produção  
