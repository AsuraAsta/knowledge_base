# 🔗 FOREIGN KEY

> 🧠 **FOREIGN KEY (FK)** é utilizada para **criar um relacionamento entre duas tabelas**.
> 
> Ela normalmente aponta para uma `PRIMARY KEY` (ou outra chave candidata/`UNIQUE`, conforme o SGBD) de outra tabela.

---

# 📌 Exemplo simples

Temos:

```text
usuarios
│
├── id
└── nome
```

E:

```text
pedidos
│
├── id
└── usuario_id
```

Queremos dizer:

```text
pedidos.usuario_id
        ↓
usuarios.id
```

Ou seja:

> "Este pedido pertence a este usuário."

---

# 🧱 Criando FOREIGN KEY

```sql
CREATE TABLE usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100)
);
```

Depois:

```sql
CREATE TABLE pedidos (
    id INT PRIMARY KEY,
    usuario_id INT,

    FOREIGN KEY (usuario_id)
        REFERENCES usuarios(id)
);
```

Aqui:

```text
usuarios.id
    ↑
    │
    │ referência
    │
pedidos.usuario_id
```

---

# 🧠 PRIMARY KEY x FOREIGN KEY

```text
PRIMARY KEY
↓
Identifica o registro

FOREIGN KEY
↓
Referencia um registro de outra tabela
```

Exemplo:

```text
usuarios
id PK
1
2
3

pedidos
id | usuario_id FK
1  | 1
2  | 2
3  | 1
```

Nesse exemplo:

```text
pedido 1 → usuário 1
pedido 2 → usuário 2
pedido 3 → usuário 1
```

---

# 🔗 Relacionamento

A `FOREIGN KEY` ajuda a manter a **integridade referencial**.

Se existir:

```text
usuarios.id = 1
```

podemos ter:

```text
pedidos.usuario_id = 1
```

Mas se:

```text
usuarios.id = 999
```

não existir, este insert pode ser rejeitado:

```sql
INSERT INTO pedidos (id, usuario_id)
VALUES (10, 999);
```

---

# 🛡️ FOREIGN KEY evita registros órfãos

Sem uma FK, poderíamos ter:

```text
pedidos

id | usuario_id
---|-----------
1  | 999
```

mesmo sem existir:

```text
usuarios.id = 999
```

Com a FK, o banco pode impedir esse tipo de inconsistência.

---

# 🔄 ON DELETE

Podemos definir o que acontece quando o registro referenciado for removido.

### CASCADE

```sql
FOREIGN KEY (usuario_id)
REFERENCES usuarios(id)
ON DELETE CASCADE
```

Se o usuário for excluído, os pedidos relacionados também podem ser excluídos.

### RESTRICT

```sql
ON DELETE RESTRICT
```

Impede a exclusão enquanto existirem registros relacionados.

### SET NULL

```sql
ON DELETE SET NULL
```

Ao excluir o usuário, `usuario_id` pode virar `NULL`.

> Nesse caso, a coluna precisa permitir `NULL`.

---

# 🧩 Criando uma FK com nome

É uma boa prática dar nome à constraint:

```sql
CONSTRAINT fk_pedidos_usuario
    FOREIGN KEY (usuario_id)
    REFERENCES usuarios(id)
```

Exemplo completo:

```sql
CREATE TABLE pedidos (
    id INT PRIMARY KEY,
    usuario_id INT,

    CONSTRAINT fk_pedidos_usuario
        FOREIGN KEY (usuario_id)
        REFERENCES usuarios(id)
);
```

---

# 🔧 Adicionando FK depois

Também podemos criar a tabela primeiro e adicionar a FK depois:

```sql
ALTER TABLE pedidos
ADD CONSTRAINT fk_pedidos_usuario
FOREIGN KEY (usuario_id)
REFERENCES usuarios(id);
```

---

# 🧠 Regra de ouro

> **FOREIGN KEY = conecta uma tabela a outra.**

Memorize:

```text
usuarios
id ← PRIMARY KEY
 ↓
 ↓ referência
 ↓
pedidos
usuario_id ← FOREIGN KEY
```

### Exemplo clássico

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

> 💡 **Dica:** sempre que você enxergar algo como `usuario_id`, `produto_id`, `cliente_id` ou `pedido_id`, pense: **"essa coluna provavelmente está apontando para outra tabela."**