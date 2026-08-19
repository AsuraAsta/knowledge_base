# 🛡️ IF NOT EXISTS

> 🧠 **IF NOT EXISTS** é utilizado para dizer ao banco:
> 
> **"Execute esta operação somente se o objeto ainda não existir."**
> 
> Ele é muito útil para evitar erros ao tentar criar objetos que já existem.

---

# 📌 Exemplo simples

Sem `IF NOT EXISTS`:

```sql
CREATE TABLE usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100)
);
```

Se a tabela `usuarios` já existir, o banco pode retornar um erro.

Com:

```sql
CREATE TABLE IF NOT EXISTS usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100)
);
```

A lógica é:

```text
A tabela existe?
      ↓
     SIM → não faz nada
      ↓
     NÃO → cria a tabela
```

---

# 🧱 CREATE TABLE IF NOT EXISTS

É um dos usos mais comuns:

```sql
CREATE TABLE IF NOT EXISTS usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100)
);
```

Isso evita que o script falhe simplesmente porque a tabela já existe.

---

# 🗑️ DROP TABLE IF EXISTS

Também podemos usar com `DROP`.

```sql
DROP TABLE IF EXISTS usuarios;
```

A lógica:

```text
A tabela existe?
      ↓
     SIM → remove
      ↓
     NÃO → não gera erro por ausência
```

Muito usado em scripts de teste:

```sql
DROP TABLE IF EXISTS usuarios;

CREATE TABLE usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100)
);
```

---

# 🧠 CREATE x DROP

```text
CREATE TABLE IF NOT EXISTS
↓
Crie somente se NÃO existir

DROP TABLE IF EXISTS
↓
Remova somente se EXISTIR
```

---

# 📌 IF NOT EXISTS não altera uma tabela existente

Esse é um ponto importante.

Imagine:

```sql
CREATE TABLE IF NOT EXISTS usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100)
);
```

Se `usuarios` já existir com:

```text
id
nome
email
telefone
```

o comando **não adicionará nem modificará** essas colunas.

Ele simplesmente não recria a tabela.

Para alterar uma tabela existente, usamos:

```sql
ALTER TABLE
```

---

# 🧠 IF NOT EXISTS ≠ ALTER TABLE

```text
IF NOT EXISTS
↓
Evita erro de existência

ALTER TABLE
↓
Modifica a estrutura existente
```

Exemplo:

```sql
CREATE TABLE IF NOT EXISTS usuarios (
    id INT PRIMARY KEY
);
```

não significa:

> "Crie a tabela e adicione tudo que estiver faltando."

Significa:

> "Crie a tabela somente se ela ainda não existir."

---

# 🔑 CREATE INDEX IF NOT EXISTS

Alguns SGBDs também permitem utilizar a ideia com índices.

No PostgreSQL:

```sql
CREATE INDEX IF NOT EXISTS idx_usuarios_email
ON usuarios(email);
```

Se o índice já existir com esse nome, a criação não é repetida.

---

# 🧩 Outros objetos

O suporte varia conforme o SGBD e o objeto.

Pode aparecer em comandos como:

```text
CREATE TABLE IF NOT EXISTS
CREATE INDEX IF NOT EXISTS
CREATE SCHEMA IF NOT EXISTS
```

A sintaxe exata depende do banco utilizado.

---

# ⚠️ Cuidado

`IF NOT EXISTS` evita o erro de o objeto já existir, mas **não garante que o objeto existente esteja correto**.

Imagine:

```sql
CREATE TABLE IF NOT EXISTS usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100)
);
```

A tabela já existe, mas está assim:

```text
id
nome
email
telefone
```

O comando não verifica se a estrutura corresponde ao que você esperava.

Para verificar ou corrigir a estrutura, use ferramentas de inspeção e:

```sql
ALTER TABLE
```

quando necessário.

---

# 🧠 Quando usar?

É muito útil em:

```text
✅ Scripts de inicialização
✅ Ambientes de desenvolvimento
✅ Testes
✅ Docker / containers
✅ Migrações simples
✅ Scripts que podem ser executados mais de uma vez
```

Exemplo:

```sql
CREATE TABLE IF NOT EXISTS usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100)
);
```

Se o script for executado novamente:

```text
1ª execução → cria
2ª execução → não recria
3ª execução → não recria
```

---

# 🐘 PostgreSQL — exemplos

### Tabela

```sql
CREATE TABLE IF NOT EXISTS usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100)
);
```

### Índice

```sql
CREATE INDEX IF NOT EXISTS idx_usuarios_email
ON usuarios(email);
```

### Schema

```sql
CREATE SCHEMA IF NOT EXISTS empresa;
```

### Remover tabela se existir

```sql
DROP TABLE IF EXISTS usuarios;
```

---

# 📋 CHEAT SHEET

### Criar tabela somente se não existir

```sql
CREATE TABLE IF NOT EXISTS usuarios (
    id INT PRIMARY KEY
);
```

### Remover tabela somente se existir

```sql
DROP TABLE IF EXISTS usuarios;
```

### Criar índice somente se não existir

```sql
CREATE INDEX IF NOT EXISTS idx_email
ON usuarios(email);
```

---

# 🧠 REGRA DE OURO

> **IF NOT EXISTS = "Só faça isso se ainda não existir."**

Memorize:

```text
CREATE ... IF NOT EXISTS
↓
Cria se não existir

DROP ... IF EXISTS
↓
Remove se existir
```

Exemplo clássico:

```sql
CREATE TABLE IF NOT EXISTS usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100)
);
```

Leia:

> **"Crie a tabela `usuarios`, mas somente se ela ainda não existir."**