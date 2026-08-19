# 🐍 CRUD com Python + MySQL

> CRUD representa as quatro operações básicas de manipulação de dados em um banco de dados.

|Letra|Operação|SQL|
|---|---|---|
|**C**|Create|`INSERT`|
|**R**|Read|`SELECT`|
|**U**|Update|`UPDATE`|
|**D**|Delete|`DELETE`|

---

# 1. 🗄️ Criando o Banco de Dados

Primeiro vamos criar o banco de dados no MySQL.

```sql
CREATE DATABASE sistema;

USE sistema;
```

Agora vamos criar a tabela `usuarios`:

```sql
CREATE TABLE usuarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL,
    idade INT
);
```

Nossa tabela ficará assim:

```text
usuarios
│
├── id
├── nome
├── email
└── idade
```

Exemplo de registros:

```text
1 | João   | joao@email.com   | 25
2 | Maria  | maria@email.com  | 30
3 | Carlos | carlos@email.com | 28
```

---

# 2. 🐍 Instalação do Conector

Para o Python conseguir se comunicar com o MySQL, precisamos instalar o pacote:

```bash
pip install mysql-connector-python
```

Esse pacote permite que o Python estabeleça uma conexão com o MySQL e execute comandos SQL.

---

# 3. 🔌 Conectando o Python ao MySQL

Crie um arquivo chamado:

```text
conexao.py
```

Código:

```python
import mysql.connector

conexao = mysql.connector.connect(
    host="localhost",
    user="root",
    password="sua_senha",
    database="sistema"
)

print("Conectado ao banco!")
```

### O que significa cada parâmetro?

```python
host="localhost"
```

Indica onde está o servidor MySQL.

```python
user="root"
```

Usuário utilizado para acessar o MySQL.

```python
password="sua_senha"
```

Senha do usuário do MySQL.

```python
database="sistema"
```

Banco de dados que será utilizado.

---

# 4. 🎯 Criando um Cursor

Depois de estabelecer a conexão, precisamos criar um cursor:

```python
cursor = conexao.cursor()
```

O `cursor` é responsável por executar comandos SQL através do Python.

Exemplo:

```python
cursor.execute(sql)
```

Podemos pensar no fluxo:

```text
Python
   ↓
Conexão
   ↓
Cursor
   ↓
SQL
   ↓
MySQL
```

---

# 5. 🟢 CREATE — Inserindo Dados

O `CREATE` representa a criação de novos registros.

No SQL utilizamos:

```sql
INSERT
```

Exemplo:

```python
sql = """
INSERT INTO usuarios (nome, email, idade)
VALUES (%s, %s, %s)
"""

valores = ("João", "joao@email.com", 25)

cursor.execute(sql, valores)

conexao.commit()

print("Usuário cadastrado!")
```

---

## 📌 Entendendo o código

### SQL

```python
sql = """
INSERT INTO usuarios (nome, email, idade)
VALUES (%s, %s, %s)
"""
```

Estamos dizendo:

```text
Insira na tabela usuarios:

nome
email
idade
```

---

### Valores

```python
valores = ("João", "joao@email.com", 25)
```

Os valores serão enviados para os `%s`.

```text
%s → João
%s → joao@email.com
%s → 25
```

---

# 6. 💾 `commit()`

Depois de operações que modificam o banco:

```python
INSERT
UPDATE
DELETE
```

precisamos confirmar a alteração:

```python
conexao.commit()
```

Podemos pensar:

```text
Python
   ↓
SQL
   ↓
MySQL
   ↓
commit()
   ↓
Alteração confirmada
```

---

# 7. 🔵 READ — Consultando Dados

O `READ` representa a leitura dos dados.

No SQL utilizamos:

```sql
SELECT
```

Exemplo:

```python
sql = "SELECT * FROM usuarios"

cursor.execute(sql)

usuarios = cursor.fetchall()

for usuario in usuarios:
    print(usuario)
```

Resultado:

```text
(1, 'João', 'joao@email.com', 25)
(2, 'Maria', 'maria@email.com', 30)
```

---

# 8. 📦 `fetchall()`

Depois de executar:

```python
cursor.execute(sql)
```

podemos pegar todos os resultados usando:

```python
usuarios = cursor.fetchall()
```

Fluxo:

```text
SELECT
   ↓
cursor.execute()
   ↓
fetchall()
   ↓
Python recebe os registros
```

---

# 9. 🎯 `fetchone()`

Se queremos apenas um registro:

```python
sql = "SELECT * FROM usuarios WHERE id = %s"

cursor.execute(sql, (1,))

usuario = cursor.fetchone()

print(usuario)
```

Resultado:

```text
(1, 'João', 'joao@email.com', 25)
```

### Diferença

```python
fetchall()
```

Retorna todos os registros.

```python
fetchone()
```

Retorna apenas um registro.

---

# 10. 🟡 UPDATE — Atualizando Dados

O `UPDATE` serve para alterar registros existentes.

Exemplo:

```python
sql = """
UPDATE usuarios
SET nome = %s,
    email = %s,
    idade = %s
WHERE id = %s
"""

valores = (
    "João Silva",
    "joao.silva@email.com",
    26,
    1
)

cursor.execute(sql, valores)

conexao.commit()

print("Usuário atualizado!")
```

O SQL representa:

```sql
UPDATE usuarios
SET nome = 'João Silva',
    email = 'joao.silva@email.com',
    idade = 26
WHERE id = 1;
```

---

# ⚠️ Cuidado com UPDATE

Nunca faça isso sem ter certeza:

```sql
UPDATE usuarios
SET idade = 30;
```

Isso altera a idade de **todos os usuários**.

Normalmente queremos:

```sql
UPDATE usuarios
SET idade = 30
WHERE id = 1;
```

> ⚠️ O `WHERE` é extremamente importante quando queremos alterar apenas um registro.

---

# 11. 🔴 DELETE — Excluindo Dados

O `DELETE` serve para remover registros.

Exemplo:

```python
sql = "DELETE FROM usuarios WHERE id = %s"

cursor.execute(sql, (1,))

conexao.commit()

print("Usuário removido!")
```

Estamos executando:

```sql
DELETE FROM usuarios
WHERE id = 1;
```

---

# ⚠️ Cuidado com DELETE

Nunca execute sem ter certeza:

```sql
DELETE FROM usuarios;
```

Isso remove **todos os registros** da tabela.

Normalmente utilizamos:

```sql
DELETE FROM usuarios
WHERE id = %s;
```

---

# 12. 📁 Organizando o Projeto

Uma estrutura simples:

```text
crud_mysql/
│
├── conexao.py
└── main.py
```

---

# 13. 🔌 `conexao.py`

```python
import mysql.connector


def conectar():

    return mysql.connector.connect(
        host="localhost",
        user="root",
        password="sua_senha",
        database="sistema"
    )
```

Agora podemos importar essa função em outros arquivos.

---

# 14. 🧠 `main.py`

Começamos importando a função:

```python
from conexao import conectar


conexao = conectar()
cursor = conexao.cursor()
```

Agora podemos criar as funções do nosso CRUD.

---

# 15. 🟢 CREATE — Cadastrar Usuário

```python
def cadastrar_usuario(nome, email, idade):

    sql = """
    INSERT INTO usuarios (nome, email, idade)
    VALUES (%s, %s, %s)
    """

    valores = (nome, email, idade)

    cursor.execute(sql, valores)

    conexao.commit()

    print("Usuário cadastrado!")
```

Para utilizar:

```python
cadastrar_usuario(
    "João",
    "joao@email.com",
    25
)
```

---

# 16. 🔵 READ — Listar Usuários

```python
def listar_usuarios():

    sql = "SELECT * FROM usuarios"

    cursor.execute(sql)

    usuarios = cursor.fetchall()

    for usuario in usuarios:
        print(usuario)
```

Para utilizar:

```python
listar_usuarios()
```

---

# 17. 🟡 UPDATE — Atualizar Usuário

```python
def atualizar_usuario(id_usuario, nome, email, idade):

    sql = """
    UPDATE usuarios
    SET nome = %s,
        email = %s,
        idade = %s
    WHERE id = %s
    """

    valores = (nome, email, idade, id_usuario)

    cursor.execute(sql, valores)

    conexao.commit()

    print("Usuário atualizado!")
```

Para utilizar:

```python
atualizar_usuario(
    1,
    "João Silva",
    "joao.silva@email.com",
    26
)
```

---

# 18. 🔴 DELETE — Excluir Usuário

```python
def excluir_usuario(id_usuario):

    sql = """
    DELETE FROM usuarios
    WHERE id = %s
    """

    cursor.execute(sql, (id_usuario,))

    conexao.commit()

    print("Usuário excluído!")
```

Para utilizar:

```python
excluir_usuario(1)
```

---

# 19. 🚀 CRUD Completo

```python
from conexao import conectar


conexao = conectar()
cursor = conexao.cursor()


def cadastrar_usuario(nome, email, idade):

    sql = """
    INSERT INTO usuarios (nome, email, idade)
    VALUES (%s, %s, %s)
    """

    valores = (nome, email, idade)

    cursor.execute(sql, valores)

    conexao.commit()

    print("Usuário cadastrado!")


def listar_usuarios():

    sql = "SELECT * FROM usuarios"

    cursor.execute(sql)

    usuarios = cursor.fetchall()

    for usuario in usuarios:
        print(usuario)


def atualizar_usuario(id_usuario, nome, email, idade):

    sql = """
    UPDATE usuarios
    SET nome = %s,
        email = %s,
        idade = %s
    WHERE id = %s
    """

    valores = (nome, email, idade, id_usuario)

    cursor.execute(sql, valores)

    conexao.commit()

    print("Usuário atualizado!")


def excluir_usuario(id_usuario):

    sql = """
    DELETE FROM usuarios
    WHERE id = %s
    """

    cursor.execute(sql, (id_usuario,))

    conexao.commit()

    print("Usuário excluído!")
```

---

# 🧠 Entendendo o CRUD

O mais importante é memorizar a relação:

```text
CREATE
   ↓
INSERT
   ↓
commit()
```

```text
READ
   ↓
SELECT
   ↓
fetchall() / fetchone()
```

```text
UPDATE
   ↓
UPDATE
   ↓
commit()
```

```text
DELETE
   ↓
DELETE
   ↓
commit()
```

---

# 🔄 Fluxo Python → MySQL

```text
             PYTHON
                │
                ▼
        mysql-connector
                │
                ▼
            CONEXÃO
                │
                ▼
             CURSOR
                │
                ▼
           SQL + valores
                │
                ▼
              MYSQL
```

---

# 🔐 SQL parametrizado

Ao trabalhar com Python + MySQL, prefira:

```python
sql = """
INSERT INTO usuarios (nome)
VALUES (%s)
"""

cursor.execute(sql, (nome,))
```

Em vez de:

```python
sql = f"INSERT INTO usuarios (nome) VALUES ('{nome}')"
```

O uso de parâmetros é mais seguro e ajuda a evitar **SQL Injection**.

---

# 📌 Resumo

|Python / MySQL|Função|
|---|---|
|`mysql.connector`|Conecta Python ao MySQL|
|`connect()`|Cria conexão|
|`cursor()`|Cria cursor|
|`execute()`|Executa SQL|
|`commit()`|Confirma alterações|
|`fetchall()`|Retorna todos os registros|
|`fetchone()`|Retorna um registro|

---

# 🎯 O que estudar depois

Depois de dominar esse CRUD básico:

-  Criar menu no terminal
    
-  Utilizar `input()`
    
-  Utilizar `while`
    
-  Utilizar `if / elif / else`
    
-  Criar busca por ID
    
-  Implementar `try / except`
    
-  Validar dados
    
-  Verificar se o usuário existe antes de atualizar
    
-  Verificar se o usuário existe antes de excluir
    
-  Fechar cursor e conexão
    
-  Organizar o projeto em vários arquivos
    
-  Criar um projeto CRUD completo
    

> 🚀 **Objetivo:** conseguir criar um sistema de cadastro completo utilizando **Python + SQL + MySQL**, entendendo tanto o código Python quanto as consultas SQL executadas pelo programa.