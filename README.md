# Sistema TechOS

**Sistema de Gestão de Ordens de Serviço — TechServices**

## Identificação

- **Aluna:** Maria Camilli
- **Instituição:** SENAI Belo Jardim
- **Curso:** Técnico em Desenvolvimento de Sistemas
- **Docente:** Ryan Oliveira
- **Unidade Curricular:** Desenvolvimento de Sistemas

## Descrição do Projeto

O TechOS é um sistema desenvolvido para gerenciar Ordens de Serviço da empresa TechServices, permitindo organizar clientes, equipamentos, atendimentos técnicos e acompanhar o andamento dos serviços.

## Tecnologias

- HTML5
- CSS3
- JavaScript
- PHP
- XAMPP
- MySQL
- Git e GitHub

## Estrutura do Projeto

- `docs/` — Documentação técnica.
- `src/` — Código-fonte do sistema.

## Arquitetura do Sistema

O TechOS utilizará a arquitetura cliente-servidor, organizada em três camadas:

### 1. Frontend — Interface do Usuário

- HTML5
- CSS3
- JavaScript
- Responsável pela interface utilizada pelo usuário no navegador.

### 2. Backend — Servidor

- PHP
- XAMPP
- Responsável pelo processamento das requisições e pelas regras de negócio do sistema.

### 3. Banco de Dados

- MySQL
- Responsável pelo armazenamento e gerenciamento das informações do sistema.

## Comunicação entre as Camadas

O Frontend envia requisições HTTP ao Backend. O Backend processa essas requisições, aplica as regras de negócio e realiza operações no banco de dados MySQL utilizando SQL.