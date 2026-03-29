# 📚 Sistema Escola (CRUD em Python + MySQL)

## 📌 Descrição

O **Sistema Escola** é uma aplicação em Python que realiza operações básicas de gerenciamento de alunos utilizando um banco de dados MySQL.

O sistema permite:

* ✅ Cadastrar alunos
* 📋 Listar alunos
* ✏️ Atualizar dados
* ❌ Excluir registros

Segue o padrão **CRUD**:

* **Create** (Criar)
* **Read** (Ler)
* **Update** (Atualizar)
* **Delete** (Excluir)

---

## 🧱 Estrutura do Projeto

```
projeto/
│
├── conexao.py
├── insert.py
├── select.py
├── update.py
├── delete.py
└── main.py
```

---

## ⚙️ Tecnologias Utilizadas

* Python 3
* MySQL
* Biblioteca:

  * `mysql-connector-python`

---

## 🗄️ Banco de Dados

### Criar banco:

```sql
CREATE DATABASE escola;
```

### Criar tabela:

```sql
USE escola;

CREATE TABLE alunos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100),
    data_nascimento DATE,
    cpf VARCHAR(20)
);
```

---

## 🔌 Configuração da Conexão

Edite o arquivo `conexao.py` com suas credenciais:

```python
conexao = mysql.connector.connect(
    host="localhost",
    user="root",
    password="SUA_SENHA",
    database="escola"
)
```

---

## ▶️ Como Executar

### 1. Instalar dependência:

```bash
pip install mysql-connector-python
```

### 2. Executar o sistema:

```bash
python main.py
```

---

## 🧭 Funcionalidades

### ➕ Cadastrar aluno

Insere um novo aluno no banco de dados.

### 📋 Listar alunos

Exibe todos os alunos cadastrados.

### ✏️ Atualizar aluno

Atualiza o nome de um aluno pelo ID.

### ❌ Excluir aluno

Remove um aluno do banco de dados.

---

## ⚠️ Possíveis Erros

### ❌ Erro de conexão:

```
Access denied for user
```

✔ Verifique usuário e senha do MySQL

---

### ❌ Erro de data:

✔ Use o formato:

```
YYYY-MM-DD
```

---

## 🚀 Melhorias Futuras

* Interface gráfica (Tkinter)
* Validação de CPF
* Sistema de login
* Busca por nome
* Evitar dados duplicados
* API com Flask

---

## 📌 Autor

Projeto desenvolvido para fins de estudo em Python + Banco de Dados.

---
