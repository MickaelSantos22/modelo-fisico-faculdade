# 🗄️ Modelo Físico — Banco de Dados da Faculdade

Script SQL com o modelo físico do banco de dados de uma faculdade, criado em um trabalho do curso de Análise e Desenvolvimento de Sistemas.

## 📋 Tabelas

| Tabela | Conteúdo |
| --- | --- |
| `aluno` | Dados dos alunos |
| `endereco_aluno` | Endereço de cada aluno |
| `professor` | Dados dos professores |
| `endereco_professor` | Endereço de cada professor |
| `cursos` | Cursos oferecidos |
| `disciplina` | Disciplinas de cada curso |

As tabelas são ligadas por chaves estrangeiras (`FOREIGN KEY`).

## 🛠️ Tecnologias

- SQL (MySQL)

## 🚀 Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/MickaelSantos22/modelo-fisico-faculdade.git
   ```
2. Execute o arquivo `modelo_fisico_faculdade.sql` no MySQL Workbench ou no terminal:
   ```bash
   mysql -u root -p < modelo_fisico_faculdade.sql
   ```

O script cria o banco `faculdade` e todas as tabelas.

## 📚 Conceitos praticados

- Criação de banco e tabelas com `CREATE DATABASE` e `CREATE TABLE`
- Chaves primárias e estrangeiras
- Normalização, com endereços em tabelas separadas

## 👨‍💻 Autor

**Mickael Santos** — [GitHub](https://github.com/MickaelSantos22)
