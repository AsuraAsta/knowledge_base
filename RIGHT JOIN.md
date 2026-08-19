# ➡️ RIGHT JOIN

> 🧠 **RIGHT JOIN** é utilizado para juntar duas tabelas, retornando **todos os registros da tabela da direita**, mesmo quando **não existe correspondência na tabela da esquerda**.

---

# 📌 Exemplo simples

Temos:

```text
usuarios

id | nome
---|-------
1  | João
2  | Maria
```

E:

```text
pedidos

id | usuario_id | valor
---|------------|------
1  | 1          | 100
2  | 1          | 200
3  | 3          | 300
```

Agora fazemos:

```sql
SELECT
    u.nome,
    p.id,
    p.valor
FROM usuarios u
RIGHT JOIN pedidos p
    ON p.usuario_id = u.id;
```

Resultado:

```text
nome  | pedido | valor
------|--------|------
João  | 1      | 100
João  | 2      | 200
NULL  | 3      | 300
```

O pedido `3` aparece mesmo não existindo um usuário correspondente.

---

# 🧠 Como o RIGHT JOIN funciona?

A regra é:

```text
Tabela da esquerda
       +
Tabela da direita
       ↓
RIGHT JOIN
       ↓
TODOS da direita
+
correspondências da esquerda
```

No exemplo:

```sql
FROM usuarios u
RIGHT JOIN pedidos p
```

`pedidos` é a tabela da direita.

Portanto:

```text
TODOS os pedidos
        +
usuários correspondentes
```

---

# 🧱 Sintaxe básica

```sql
SELECT colunas
FROM tabela_esquerda
RIGHT JOIN tabela_direita
    ON condição;
```

Exemplo:

```sql
SELECT
    u.nome,
    p.valor
FROM usuarios u
RIGHT JOIN pedidos p
    ON p.usuario_id = u.id;
```

---

# 🆚 RIGHT JOIN x LEFT JOIN

Essa é a parte mais importante.

### LEFT JOIN

```text
Todos da ESQUERDA
+
correspondências da direita
```

### RIGHT JOIN

```text
Todos da DIREITA
+
correspondências da esquerda
```

Visualmente:

```text
LEFT JOIN

A → TODOS
B → correspondências
```

```text
RIGHT JOIN

A → correspondências
B → TODOS
```

---

# 🔄 RIGHT JOIN pode ser convertido em LEFT JOIN

Na prática, muitas consultas com `RIGHT JOIN` podem ser reescritas usando `LEFT JOIN`, apenas invertendo a ordem das tabelas.

Por exemplo:

```sql
SELECT
    u.nome,
    p.valor
FROM usuarios u
RIGHT JOIN pedidos p
    ON p.usuario_id = u.id;
```

Pode ser escrito como:

```sql
SELECT
    u.nome,
    p.valor
FROM pedidos p
LEFT JOIN usuarios u
    ON p.usuario_id = u.id;
```

Os dois expressam essencialmente a mesma ideia.

Por isso, muitos desenvolvedores preferem usar `LEFT JOIN`, pois geralmente fica mais natural visualizar a tabela principal à esquerda.

---

# 🔎 Encontrando registros sem correspondência

Podemos encontrar pedidos que não possuem usuário correspondente:

```sql
SELECT
    p.id,
    p.valor
FROM usuarios u
RIGHT JOIN pedidos p
    ON p.usuario_id = u.id
WHERE u.id IS NULL;
```

Resultado:

```text
id | valor
---|------
3  | 300
```

A lógica:

```text
RIGHT JOIN
↓
Traz todos os pedidos
↓
Pedidos sem usuário recebem NULL
↓
WHERE u.id IS NULL
↓
Encontramos os órfãos
```

---

# 🧠 Quando usar RIGHT JOIN?

Use quando você deseja:

> **"Quero todos os registros da tabela da direita, mesmo que não exista correspondência na esquerda."**

Exemplo:

```text
Todos os pedidos
+
informações dos usuários quando existirem
```

---

# 📋 CHEAT SHEET

### RIGHT JOIN básico

```sql
SELECT *
FROM usuarios u
RIGHT JOIN pedidos p
    ON p.usuario_id = u.id;
```

### Pedidos sem usuário

```sql
SELECT
    p.id,
    p.valor
FROM usuarios u
RIGHT JOIN pedidos p
    ON p.usuario_id = u.id
WHERE u.id IS NULL;
```

### Forma equivalente usando LEFT JOIN

```sql
SELECT *
FROM pedidos p
LEFT JOIN usuarios u
    ON p.usuario_id = u.id;
```

---

# 🧠 REGRA DE OURO

> **RIGHT JOIN = "traga tudo da direita, mesmo que não exista correspondência na esquerda."**

Memorize:

```text
LEFT JOIN
→ todos da esquerda

RIGHT JOIN
→ todos da direita

INNER JOIN
→ somente correspondências
```

### Exemplo:

```sql
SELECT
    u.nome,
    p.id
FROM usuarios u
RIGHT JOIN pedidos p
    ON p.usuario_id = u.id;
```

Leia:

> **"Quero todos os pedidos e, quando existir, quero também o usuário relacionado."**