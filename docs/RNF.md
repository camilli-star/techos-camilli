# Requisitos Não Funcionais (RNF) — TechOS

## Desempenho

- **RNF01 [Desempenho]:** Os endpoints da API devem responder em até 250ms sob 50 requisições simultâneas.
- **RNF05 [Desempenho]:** As páginas principais do sistema devem carregar em até 3 segundos em condições normais de uso.

## Segurança

- **RNF02 [Segurança - OWASP]:** As senhas dos usuários devem ser armazenadas utilizando hash seguro, como bcrypt ou password_hash, com custo mínimo de 10.
- **RNF03 [Segurança - JWT]:** As rotas privadas devem exigir token Bearer JWT com expiração de 8 horas.
- **RNF06 [Segurança]:** O sistema deve encerrar sessões inativas após 15 minutos.

## Acessibilidade

- **RNF04 [Acessibilidade - WCAG 2.1]:** O sistema deve apresentar contraste mínimo de 4.5:1 e permitir navegação completa pelo teclado.

## Confiabilidade

- **RNF07 [Confiabilidade]:** O sistema deve manter disponibilidade mínima de 99% durante o período mensal de operação.

## Manutenibilidade

- **RNF08 [Manutenibilidade]:** O código-fonte deve ser organizado em arquivos e funções com responsabilidades definidas, mantendo pelo menos 80% das funções documentadas com comentários ou descrições.