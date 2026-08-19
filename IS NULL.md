# ❓ IS NULL

> 🧠 **IS NULL** é utilizado para verificar se uma coluna **não possui valor (`NULL`)**.
> 
> Em SQL, `NULL` representa algo como **ausência de valor ou valor desconhecido**.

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

Para encontrar quem não possui telefone:

```sql
SELECT *
FROM usuarios
WHERE telefone IS NULL;
```

Resultado:

```text
Maria
```

---

# 🧠 O que é NULL?

`NULL` não significa:

```text
0
''
FALSE
```

São valores diferentes.

Pense:

```text
NULL
↓
não existe valor informado
```

Por exemplo:

```text
telefone = NULL
```

significa que não temos um valor armazenado para o telefone.

---

# 🚨 Não use = NULL

Errado:

```sql
SELECT *
FROM usuarios
WHERE telefone = NULL;
```

Para verificar `NULL`, usamos:

```sql
WHERE telefone IS NULL;
```

E para o contrário:

```sql
WHERE telefone IS NOT NULL;
```

---

# ✅ IS NULL

Verifica se o valor é `NULL`.

```sql
SELECT *
FROM usuarios
WHERE telefone IS NULL;
```

Leia:

> "Mostre os usuários cujo telefone está sem valor."

---

# ❌ IS NOT NULL

Verifica se existe um valor diferente de `NULL`.

```sql
SELECT *
FROM usuarios
WHERE telefone IS NOT NULL;
```

Leia:

> "Mostre os usuários que possuem um telefone informado."

---

# 🧩 IS NULL + AND

```sql
SELECT *
FROM usuarios
WHERE telefone IS NULL
  AND ativo = TRUE;
```

Significa:

```text
telefone é NULL
E
usuário está ativo
```

---

# 🔀 IS NULL + OR

```sql
SELECT *
FROM usuarios
WHERE telefone IS NULL
   OR email IS NULL;
```

Retorna usuários que não possuem telefone **ou** email.

---

# ✏️ IS NULL no UPDATE

Muito utilizado para preencher valores que estão faltando:

```sql
UPDATE usuarios
SET telefone = 'Não informado'
WHERE telefone IS NULL;
```

---

# 🗑️ IS NULL no DELETE

Também podemos remover registros sem determinado valor:

```sql
DELETE FROM usuarios
WHERE telefone IS NULL;
```

> 🚨 Antes de usar `DELETE`, confira primeiro com `SELECT`.

---

# 📊 IS NULL com COUNT

Imagine:

```text
id | email
---|----------------
1  | a@email.com
2  | NULL
3  | b@email.com
```

Podemos contar quantos não possuem email:

```sql
SELECT COUNT(*)
FROM usuarios
WHERE email IS NULL;
```

Resultado:

```text
1
```

---

# 🔗 IS NULL com LEFT JOIN

Esse é um uso muito importante.

Podemos encontrar usuários sem pedidos:

```sql
SELECT u.nome
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id
WHERE p.id IS NULL;
```

A lógica é:

```text
LEFT JOIN
↓
Todos os usuários
↓
Quem não possui pedido recebe NULL
↓
IS NULL
↓
Encontramos os que não possuem pedido
```

---

# 🧠 IS NULL x IS NOT NULL

Memorize:

```text
IS NULL
↓
não possui valor

IS NOT NULL
↓
possui algum valor
```

Exemplo:

```sql
WHERE telefone IS NULL;
```

→ sem telefone

```sql
WHERE telefone IS NOT NULL;
```

→ com telefone

---

# 📋 CHEAT SHEET

### Encontrar NULL

```sql
SELECT *
FROM usuarios
WHERE telefone IS NULL;
```

### Encontrar valores preenchidos

```sql
SELECT *
FROM usuarios
WHERE telefone IS NOT NULL;
```

### Com AND

```sql
WHERE telefone IS NULL
  AND ativo = TRUE;
```

### Com OR

```sql
WHERE telefone IS NULL
   OR email IS NULL;
```

### UPDATE

```sql
UPDATE usuarios
SET telefone = 'Não informado'
WHERE telefone IS NULL;
```

### DELETE

```sql
DELETE FROM usuarios
WHERE telefone IS NULL;
```

---

# 🏆 REGRA DE OURO

> **IS NULL = verificar ausência de valor.**

Nunca faça:

```sql
WHERE coluna = NULL;
```

Use:

```sql
WHERE coluna IS NULL;
```

E para o contrário:

```sql
WHERE coluna IS NOT NULL;
```

### Memorize:

```text
=       → compara valores

IS NULL
        → verifica ausência de valor

IS NOT NULL
        → verifica presença de valor
```

Exemplo clássico:

```sql
SELECT *
FROM usuarios
WHERE email IS NULL;
```

Leia:

> **"Mostre os usuários que não possuem email informado."**