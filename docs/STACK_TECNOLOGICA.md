
# Seleção da Stack Tecnológica — TechOS

## 1. Objetivo

Comparar Node.js e PHP para definir a tecnologia de backend utilizada no desenvolvimento do sistema TechOS.

## 2. Matriz comparativa

| Critério | Node.js + Express | PHP 8 + XAMPP |
|---|---|---|
| Tipagem | JavaScript com tipagem dinâmica e suporte a TypeScript | Suporte a tipagem dinâmica e declarações de tipos |
| Ecossistema | Utiliza NPM para instalação de pacotes | Utiliza Composer para gerenciamento de dependências |
| Modelo de execução | Event Loop com operações assíncronas | Request/Response executado pelo servidor Apache |
| JSON | Suporte nativo por meio de objetos JSON | Suporte por meio de json_encode() e json_decode() |
| MySQL | Integração por bibliotecas como mysql2 | Integração por MySQLi ou PDO |
| Ambiente local | Requer Node.js e configuração do servidor | Utiliza XAMPP com Apache e MySQL |

## 3. Stack tecnológica escolhida

A stack escolhida para o projeto TechOS é:

- Backend: PHP 8.
- Servidor local: XAMPP (Apache).
- Frontend: HTML5, CSS3 e JavaScript.
- Banco de dados: MySQL.
- Gerenciamento do banco: MySQL Workbench.

## 4. Justificativa técnica

A escolha do PHP 8 + XAMPP foi realizada considerando a estrutura atual do projeto TechOS e a facilidade de integração com o ambiente local.

O PHP permite desenvolver as funcionalidades do backend, processar formulários, trabalhar com dados JSON e realizar consultas ao MySQL por meio do PDO.

Essa escolha também atende aos requisitos não funcionais definidos no Encontro 03:

- **Segurança:** utilização de password_hash() para proteger senhas e consultas preparadas com PDO.
- **Desempenho:** processamento das requisições pelo servidor Apache e organização das consultas ao banco.
- **Acessibilidade:** possibilidade de desenvolver interfaces HTML semânticas, com navegação por teclado e contraste adequado.

## 5. Conclusão

O PHP 8 com XAMPP foi escolhido por atender às necessidades atuais do TechOS, facilitar o desenvolvimento individual e permitir a integração com MySQL.

A stack definida será utilizada como base para as próximas etapas do projeto.
