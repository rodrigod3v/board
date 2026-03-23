# Descrição do Projeto para Entrega

## Título: Sistema de Gerenciamento de Board (Projeto Prático)

Este projeto consiste em uma aplicação de terminal robusta para gerenciamento de processos via quadros Kanban. O foco principal foi a implementação de uma arquitetura limpa utilizando padrões como **DAO (Data Access Object)** e **Service**, garantindo a separação de responsabilidades e facilidade de manutenção.

### Pontos de Destaque da Implementação:
1. **Controle de Fluxo**: Implementação de lógica rigorosa para movimentação de cards, impedindo saltos de colunas ou movimentos de cards bloqueados.
2. **Persistência e Migrações**: Uso de **Liquibase** para garantir que o esquema do banco de dados seja versionado e criado automaticamente em qualquer ambiente.
3. **Segurança e Flexibilidade**: Refatoração da camada de conexão para suportar variáveis de ambiente, seguindo boas práticas de desenvolvimento (12-factor app).
4. **Interface Intuitiva**: Menu de terminal interativo com validações de entrada e mensagens de erro claras para o usuário final.

O projeto demonstra competências em Java Core, integração com bancos de dados relacionais via JDBC e gerenciamento de dependências com Gradle.
