# ✅ IS NOT NULL

> 🧠 **IS NOT NULL** é utilizado para verificar se uma coluna **possui um valor**, ou seja, se o valor não é `NULL`.

---

# 📌 Exemplo simples

Imagine:

```text
usuarios

id | nome   | telefone
---|--------|---------
1  | João   | 999999
2  | Maria  | NULL
3  | Carlos | 888888
```

Para encontrar quem possui telefone:

```sql
SELECT *
FROM usuarios
WHERE telefone IS NOT NULL;
```

Resultado:

```text
João
Carlos
```

---

# 🧠 NULL

`NULL` significa ausência de valor ou valor desconhecido.

Não confunda:

```text
NULL
0
''
FALSE
```

São coisas diferentes.

Por isso não usamos:

```sql
WHERE telefone != NULL;
```

Nem:

```sql
WHERE telefone = NULL;
```

Use:

```sql
WHERE telefone IS NOT NULL;
```

---

# 🔎 Exemplo com email

```sql
SELECT *
FROM usuarios
WHERE email IS NOT NULL;
```

Significa:

> "Mostre os usuários que possuem email informado."

---

# 🆚 IS NULL x IS NOT NULL

```text
IS NULL
↓
valor não existe / está NULL

IS NOT NULL
↓
valor não é NULL
```

Exemplo:

```sql
WHERE telefone IS NULL;
```

→ usuários sem telefone.

```sql
WHERE telefone IS NOT NULL;
```

→ usuários com telefone.

---

# 🧩 IS NOT NULL + AND

```sql
SELECT *
FROM usuarios
WHERE telefone IS NOT NULL
  AND ativo = TRUE;
```

Significa:

```text
telefone possui valor
        E
usuário está ativo
```

---

# 🔀 IS NOT NULL + OR

```sql
SELECT *
FROM usuarios
WHERE telefone IS NOT NULL
   OR email IS NOT NULL;
```

Retorna usuários que possuem pelo menos um dos dois valores.

---

# ✏️ IS NOT NULL no UPDATE

Podemos atualizar somente registros que possuem determinado valor:

```sql
UPDATE usuarios
SET possui_contato = TRUE
WHERE telefone IS NOT NULL;
```

---

# 🗑️ IS NOT NULL no DELETE

Também podemos utilizar no `DELETE`:

```sql
DELETE FROM usuarios
WHERE telefone IS NOT NULL;
```

Isso removeria os usuários que possuem telefone.

> 🚨 Antes de usar `DELETE`, sempre confira primeiro com `SELECT`.

---

# 🔢 IS NOT NULL + COUNT

Podemos contar quantos registros possuem um valor:

```sql
SELECT COUNT(*)
FROM usuarios
WHERE telefone IS NOT NULL;
```

Isso responde:

> "Quantos usuários possuem telefone cadastrado?"

---

# 🔗 IS NOT NULL com JOIN

Também pode ser usado em consultas com `JOIN`.

Por exemplo:

```sql
SELECT
    u.nome,
    p.id
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id
WHERE p.id IS NOT NULL;
```

Nesse caso, estamos selecionando somente os usuários que possuem algum pedido correspondente.

---

# 📋 CHEAT SHEET

### Encontrar valores preenchidos

```sql
SELECT *
FROM usuarios
WHERE telefone IS NOT NULL;
```

### Com AND

```sql
WHERE telefone IS NOT NULL
  AND ativo = TRUE;
```

### Com OR

```sql
WHERE telefone IS NOT NULL
   OR email IS NOT NULL;
```

### Contar valores preenchidos

```sql
SELECT COUNT(*)
FROM usuarios
WHERE telefone IS NOT NULL;
```

### UPDATE

```sql
UPDATE usuarios
SET possui_telefone = TRUE
WHERE telefone IS NOT NULL;
```

---

# 🏆 REGRA DE OURO

> **IS NOT NULL = verificar se existe um valor.**

Memorize:

```text
IS NULL
↓
não possui valor

IS NOT NULL
↓
possui valor
```

Exemplo clássico:

```sql
SELECT *
FROM usuarios
WHERE email IS NOT NULL;
```

Leia:

> **"Mostre os usuários que possuem um email informado."**