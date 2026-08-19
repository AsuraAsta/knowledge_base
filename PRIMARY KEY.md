# 🔑 PRIMARY KEY

> 🧠 **PRIMARY KEY** é a chave utilizada para **identificar de forma única cada registro de uma tabela**.

Em uma tabela de usuários, por exemplo, o `id` pode ser a `PRIMARY KEY`:

```sql
CREATE TABLE usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100),
    email VARCHAR(150)
);
```

Nesse caso:

```text
id
↓
PRIMARY KEY
↓
Identifica cada usuário
```

---

# 📌 Regras principais

Uma `PRIMARY KEY` precisa:

```text
✅ Ser única
❌ Não pode ser NULL
✅ Identificar cada registro
```

Exemplo:

```text
id | nome
---|------
1  | João
2  | Maria
3  | Carlos
```

Não podemos ter:

```text
1 | Pedro
```

porque o `id = 1` já existe.

Também não podemos ter:

```text
NULL | João
```

porque uma `PRIMARY KEY` não aceita `NULL`.

---

# 🧱 Criando uma PRIMARY KEY

Podemos definir diretamente na coluna:

```sql
CREATE TABLE usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100)
);
```

Ou usando uma constraint:

```sql
CREATE TABLE usuarios (
    id INT,
    nome VARCHAR(100),

    CONSTRAINT pk_usuarios
        PRIMARY KEY (id)
);
```

---

# 🔢 PRIMARY KEY com ID automático

É muito comum usar um ID gerado pelo próprio banco.

### PostgreSQL

```sql
id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY
```

### MySQL

```sql
id INT AUTO_INCREMENT PRIMARY KEY
```

Assim podemos fazer:

```sql
INSERT INTO usuarios (nome)
VALUES ('João');
```

e o banco gera o `id`.

---

# 🔗 PRIMARY KEY x FOREIGN KEY

A `PRIMARY KEY` identifica o registro na própria tabela.

A `FOREIGN KEY` é utilizada para **referenciar essa identificação em outra tabela**.

Exemplo:

```text
usuarios
id PK
 ↓
pedidos.usuario_id FK
```

```sql
CREATE TABLE usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100)
);

CREATE TABLE pedidos (
    id INT PRIMARY KEY,
    usuario_id INT,
    
    FOREIGN KEY (usuario_id)
        REFERENCES usuarios(id)
);
```

---

# 🧩 PRIMARY KEY composta

Uma tabela também pode ter uma chave formada por **duas ou mais colunas**.

```sql
CREATE TABLE pedido_produto (
    pedido_id INT,
    produto_id INT,

    PRIMARY KEY (pedido_id, produto_id)
);
```

Nesse caso:

```text
pedido_id + produto_id
        ↓
   PRIMARY KEY
```

A combinação dos dois valores precisa ser única.

---

# 🆚 PRIMARY KEY x UNIQUE

As duas podem impedir duplicidade, mas não são a mesma coisa.

```text
PRIMARY KEY
→ identifica o registro
→ uma por tabela
→ não aceita NULL

UNIQUE
→ impede duplicidade
→ pode haver várias constraints UNIQUE
→ tratamento de NULL depende do SGBD
```

---

# 🧠 Exemplo prático

```sql
CREATE TABLE funcionarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100),
    email VARCHAR(150) UNIQUE
);
```

Aqui:

```text
id
↓
PRIMARY KEY
↓
Identifica o funcionário

email
↓
UNIQUE
↓
Não permite duplicidade
```

---

# 📋 CHEAT SHEET

### Criar PRIMARY KEY

```sql
CREATE TABLE usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100)
);
```

### Adicionar depois

```sql
ALTER TABLE usuarios
ADD CONSTRAINT pk_usuarios
PRIMARY KEY (id);
```

### PRIMARY KEY composta

```sql
PRIMARY KEY (pedido_id, produto_id)
```

---

# 🏆 REGRA DE OURO

> **PRIMARY KEY = identidade única do registro.**

Memorize:

```text
PRIMARY KEY
↓
Única
↓
Não pode ser NULL
↓
Identifica o registro
```

Exemplo clássico:

```text
usuarios
│
├── id ← PRIMARY KEY
├── nome
└── email
```