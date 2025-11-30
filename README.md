 Atividade Final: Sistema de Gerenciamento Escolar (CRUD JavaFX/MySQL)

Este projeto implementa o **CRUD (Create, Read, Update, Delete)** completo para as entidades **Aluno (Student)** e **Matéria (Subject)**, utilizando JavaFX, Maven e MySQL, conforme os requisitos da Atividade Final.

O script cria o banco de dados `escola`, a tabela `students` (e a altera para incluir `birth_date`, `phone` e `active`), e cria a tabela `subjects` (com `name`, `workload_hours` e `description`).

## 2. Como Executar o Projeto

O projeto é configurado para ser executado via **Maven**.

### Pré-requisitos
* Java Development Kit (JDK) 21.
* Apache Maven.

### Comando de Execução

```bash
É NECESSARIO UTILIZAR O COMANDO PARA RODAR: 
mvn clean install javafx:run

nao consegui fazer rodar o codigo utilizando a Main, mil desculpas, se puder precisaria de algumas dicas ainda.
