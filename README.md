# Project_DataBase-ERP
Projeto de modelagem e implementação de banco de dados relacional para sistema ERP, desenvolvido no MySQL Workbench com foco em integridade referencial e boas práticas de SQL.

# 🗄️ Projeto ERP — Banco de Dados Relacional

![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MySQL Workbench](https://img.shields.io/badge/MySQL%20Workbench-Modeling-00758F?style=for-the-badge&logo=mysql&logoColor=white)
![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-yellow?style=for-the-badge)

Modelagem e implementação de um banco de dados relacional para um sistema **ERP (Enterprise Resource Planning)**, desenvolvido no **MySQL Workbench**. O projeto foi estruturado com foco em normalização, integridade referencial e organização modular para suportar operações reais de negócio.

---

## 📋 Sobre o Projeto

O **`projetoerp`** centraliza e relaciona os principais fluxos de uma empresa em uma única base de dados consistente, permitindo o controle eficiente de:

* 👥 **Pessoas:** Cadastro completo e histórico de relacionamento.
* 💼 **Colaboradores:** Gestão de colaboradores, cargos e vínculos operacionais.
* 📦 **Estoque:** Controle de produtos, categorias e movimentação de quantidades.
* 🛒 **Vendas:** Registro de pedidos, itens vendidos e associação direta entre clientes, vendedores e produtos.
* 💰 **Financeiro:** Acompanhamento de transações, pagamentos e controle de fluxo de caixa.
* 📋 **Dados pré-existentes:** Outras informações externas importantes para o modelo do negócio.

---

## 🗺️ Diagrama Entidade-Relacionamento (EER)

A modelagem conceitual e lógica foi construída no MySQL Workbench (`DER.mwb`) garantindo o correto mapeamento de chaves primárias (PK), chaves estrangeiras (FK) e cardinalidades.

> 📸 
<<<<<<< Updated upstream
![Diagrama EER do Projeto ERP](SchemaERP.png)
=======
![Diagrama EER do Projeto ERP]("Github\ProjectERP\Project_DataBase-ERP\SchemaERP")
>>>>>>> Stashed changes

---

## 📂 Estrutura do Repositório

```text
Project_DataBase-ERP/
├── README.md
├── LICENSE
├── .gitignore
├── docker-compose.yml
├── docs/
│   ├── SchemaERP.png
│   └── dicionario-de-dados.md
├── schema/
│   └── 001_create_tables.sql
├── seeds/
│   └── 002_insert_data.sql
├── queries/
│   ├── consultas_basicas.sql
│   └── consultas_avancadas.sql
├── routines/
│   ├── views.sql
│   ├── procedures.sql
│   └── triggers.sql
└── tests/
