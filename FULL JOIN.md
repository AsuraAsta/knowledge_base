# 🔄 FULL OUTER JOIN

> 🧠 **FULL OUTER JOIN** é utilizado para juntar duas tabelas, retornando **todos os registros das duas tabelas**, mesmo quando não existe correspondência entre elas.

---

# 📌 Exemplo simples

Temos:

```text
usuarios

id | nome
---|-------
1  | João
2  | Maria
3  | Carlos
```

E:

```text
pedidos

id | usuario_id | valor
---|------------|------
1  | 1          | 100
2  | 1          | 200
3  | 4          | 300
```

Agora:

```sql
SELECT
    u.nome,
    p.id,
    p.valor
FROM usuarios u
FULL OUTER JOIN pedidos p
    ON p.usuario_id = u.id;
```

Resultado:

```text
nome   | pedido | valor
-------|--------|------
João   | 1      | 100
João   | 2      | 200
Maria  | NULL   | NULL
Carlos | NULL   | NULL
NULL   | 3      | 300
```

Observe:

```text
João
→ possui pedido

Maria
→ não possui pedido

Carlos
→ não possui pedido

Pedido 3
→ não possui usuário
```

Todos aparecem.

---

# 🧠 Como o FULL JOIN funciona?

A ideia é:

```text
Tabela A
   +
Tabela B
   ↓
FULL OUTER JOIN
   ↓
TODOS dos dois lados
   +
correspondências
```

Ou seja:

```text
LEFT JOIN
+
RIGHT JOIN
=
FULL OUTER JOIN
```

De forma simplificada.

---

# 🧱 Sintaxe básica

```sql
SELECT colunas
FROM tabela_a
FULL OUTER JOIN tabela_b
    ON condição;
```

Exemplo:

```sql
SELECT
    u.nome,
    p.id,
    p.valor
FROM usuarios u
FULL OUTER JOIN pedidos p
    ON p.usuario_id = u.id;
```

---

# 🆚 FULL JOIN x INNER JOIN

### INNER JOIN

Retorna apenas:

```text
✅ correspondências
❌ sem correspondência
```

### FULL OUTER JOIN

Retorna:

```text
✅ correspondências
✅ registros sem correspondência da esquerda
✅ registros sem correspondência da direita
```

Visualmente:

```text
INNER JOIN
   ↓
Somente o meio

FULL JOIN
   ↓
Esquerda + meio + direita
```

---

# 🆚 FULL JOIN x LEFT JOIN

```text
LEFT JOIN
→ todos da esquerda
→ correspondências da direita
```

```text
FULL JOIN
→ todos da esquerda
→ todos da direita
→ correspondências
```

---

# 🔎 Encontrando registros sem correspondência

Um uso interessante é descobrir registros que existem em apenas um dos lados.

Exemplo:

```sql
SELECT
    u.id AS usuario_id,
    u.nome,
    p.id AS pedido_id,
    p.usuario_id
FROM usuarios u
FULL OUTER JOIN pedidos p
    ON p.usuario_id = u.id
WHERE u.id IS NULL
   OR p.id IS NULL;
```

Isso retorna registros que:

```text
existem somente em usuarios
OU
existem somente em pedidos
```

---

# 🧠 Exemplo prático

Imagine:

```text
usuarios
1 João
2 Maria
3 Carlos
```

e:

```text
pedidos
1 → usuário 1
2 → usuário 4
```

O `FULL OUTER JOIN` mostra:

```text
João   → pedido 1
Maria  → NULL
Carlos → NULL
NULL   → pedido 2
```

Assim podemos identificar:

```text
Usuários sem pedido
        +
Pedidos sem usuário
```

---

# ⚠️ FULL OUTER JOIN não existe em todos os SGBDs

Esse é um detalhe importante.

O PostgreSQL suporta:

```sql
FULL OUTER JOIN
```

Mas alguns SGBDs, como o **MySQL**, não possuem `FULL OUTER JOIN` nativamente.

Nesse caso, podemos obter comportamento semelhante combinando:

```text
LEFT JOIN
+
RIGHT JOIN
+
UNION
```

Exemplo conceitual:

```sql
SELECT
    u.nome,
    p.id
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id

UNION

SELECT
    u.nome,
    p.id
FROM usuarios u
RIGHT JOIN pedidos p
    ON p.usuario_id = u.id;
```

---

# 🧠 Quando usar?

Use quando você precisa saber:

> **"Quero todos os registros dos dois lados, tenham ou não correspondência."**

Exemplos:

```text
Comparar duas tabelas
Encontrar registros faltantes
Auditoria
Conferência de dados
Migração de dados
Identificar inconsistências
```

---

# 📋 CHEAT SHEET

### FULL JOIN básico

```sql
SELECT *
FROM usuarios u
FULL OUTER JOIN pedidos p
    ON p.usuario_id = u.id;
```

### Somente registros sem correspondência

```sql
SELECT *
FROM usuarios u
FULL OUTER JOIN pedidos p
    ON p.usuario_id = u.id
WHERE u.id IS NULL
   OR p.id IS NULL;
```

---

# 🧠 REGRA DE OURO

> **FULL OUTER JOIN = "traga tudo dos dois lados."**

Memorize:

```text
INNER JOIN
→ somente correspondências

LEFT JOIN
→ todos da esquerda

RIGHT JOIN
→ todos da direita

FULL OUTER JOIN
→ todos dos dois lados
```

Visualmente:

```text
        FULL OUTER JOIN

Tabela A          Tabela B
   ↓                 ↓
TODOS             TODOS
   \                 /
    \               /
     \_____________/
      correspondências
```

Exemplo clássico:

```sql
SELECT
    u.nome,
    p.id
FROM usuarios u
FULL OUTER JOIN pedidos p
    ON p.usuario_id = u.id;
```

Leia:

> **"Mostre todos os usuários e todos os pedidos. Quando houver relacionamento, junte as informações; quando não houver, mostre `NULL` no lado que não possui correspondência."**