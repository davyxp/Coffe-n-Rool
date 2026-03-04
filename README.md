# ☕ Coffee-n-Roll 🎸

Sistema desenvolvido em **JavaFX** para gerenciamento de receitas culinárias de uma cafeteria temática de rock.

## 📌 Descrição do Projeto

Após enfrentar dificuldades para organizar e localizar suas receitas, a Sra. Roberta solicitou o desenvolvimento de um sistema simples e eficiente que permitisse cadastrar, consultar e gerenciar receitas culinárias de sua cafeteria.

O **Coffee-n-Roll** foi criado para atender essa necessidade, oferecendo uma interface gráfica intuitiva integrada a um banco de dados MySQL.

## 🎯 Objetivo

Facilitar o **cadastro, organização e consulta de receitas culinárias**, permitindo:
- Melhor controle das receitas
- Agilidade na busca por categorias e subcategorias
- Persistência segura dos dados em banco de dados

## ⚙️ Funcionalidades

- Cadastro de receitas com:
  - Nome
  - Categoria
  - Subcategoria
  - Ingredientes
  - Modo de preparo
- Edição e exclusão de receitas
- Filtro por categoria e subcategoria
- Interface gráfica desenvolvida com JavaFX
- Persistência de dados utilizando JDBC e MySQL

## 🛠️ Tecnologias Utilizadas

- Java 21
- JavaFX
- MySQL
- JDBC
- IntelliJ IDEA
- Git e GitHub

## 🗂️ Estrutura do Projeto
controller/
├── ContTelaPrincipal
└── ContConsulta

dao/
├── CategoriaDAO
├── SubCategoriaDAO
├── ReceitaDAO
└── Conexao

model/
├── Categoria
├── SubCategoria
└── Receita

view/
├── TelaPrincipal
└── Consulta


## 🧪 Banco de Dados

- Banco: `cafeteria`
- Utiliza tabelas para:
  - Categorias
  - Subcategorias
  - Receitas
