# Gerenciador de Board (Kanban) - Projeto de Curso

Este é um projeto de gerenciamento de quadros (boards) estilo Kanban, desenvolvido em Java. Ele permite a criação de boards, colunas personalizadas e a gestão do ciclo de vida de cards (tarefas), incluindo bloqueios, desbloqueios e cancelamentos.

## 🚀 Funcionalidades

- **Gestão de Boards**: Criar, selecionar e excluir quadros de tarefas.
- **Colunas Customizáveis**: Além das colunas padrão (Inicial, Final, Cancelamento), você pode adicionar colunas intermediárias conforme sua necessidade.
- **Ciclo de Vida de Cards**:
  - Criar cards com título e descrição.
  - Movimentação entre colunas (validação de fluxo).
  - Bloqueio de cards com motivo (impede movimentação).
  - Histórico de bloqueios.
  - Cancelamento de cards.
- **Persistência Robusta**: Utiliza MySQL para armazenamento de dados e Liquibase para controle de versões do banco de dados (migrations).

## 🛠️ Tecnologias Utilizadas

- **Java 17+**
- **Gradle**: Gerenciador de dependências.
- **JDBC**: Conexão nativa com o banco de dados.
- **MySQL**: Banco de dados relacional.
- **Liquibase**: Migrations automáticas.
- **Lombok**: Redução de código boilerplate.

## 📋 Pré-requisitos

- Java Development Kit (JDK) 17 ou superior instalado.
- Servidor MySQL rodando localmente (ou em um container Docker).
- Banco de dados chamado `board` criado.

## ⚙️ Configuração

O projeto suporta configuração via variáveis de ambiente para facilitar o deploy e a segurança:

| Variável | Descrição | Padrão |
|----------|-----------|---------|
| `BOARD_DB_URL` | URL JDBC do MySQL | `jdbc:mysql://localhost/board` |
| `BOARD_DB_USER` | Usuário do banco | `board` |
| `BOARD_DB_PASSWORD` | Senha do banco | `board` |

## 🏃 Como Executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/rodrigod3v/board.git
   ```
2. Certifique-se de que seu MySQL está rodando e o banco `board` existe.
3. Execute o projeto usando o Gradle:
   ```bash
   ./gradlew run
   ```
   *Nota: Na primeira execução, o Liquibase criará automaticamente todas as tabelas necessárias.*

## 📂 Estrutura do Projeto

- `src/main/java`: Código fonte em Java, seguindo padrões de Service, DAO e DTO.
- `src/main/resources/db/changelog`: Migrations do banco de dados controladas pelo Liquibase.

---
Desenvolvido como projeto prático para o curso de Java da **DIO**.
