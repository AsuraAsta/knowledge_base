# ⬅️ LEFT JOIN

> 🧠 **LEFT JOIN** é utilizado para juntar duas tabelas, retornando **todos os registros da tabela da esquerda**, mesmo quando **não existe correspondência na tabela da direita**.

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
3  | 2          | 300
```

Agora:

```sql
SELECT
    u.nome,
    p.id,
    p.valor
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id;
```

Resultado:

```text
nome   | pedido | valor
-------|--------|------
João   | 1      | 100
João   | 2      | 200
Maria  | 3      | 300
Carlos | NULL   | NULL
```

Carlos aparece mesmo sem possuir pedido.

---

# 🧠 Como o LEFT JOIN funciona?

A ideia principal:

```text
Tabela da esquerda
       ↓
   TODOS aparecem
       ↓
Tabela da direita
       ↓
Só aparecem os correspondentes
```

Nesse exemplo:

```sql
FROM usuarios u
LEFT JOIN pedidos p
```

`usuarios` é a tabela da esquerda.

Portanto:

```text
TODOS os usuarios
        +
pedidos correspondentes
```

---

# 🧱 Sintaxe básica

```sql
SELECT colunas
FROM tabela_esquerda
LEFT JOIN tabela_direita
    ON condição;
```

Exemplo:

```sql
SELECT
    u.nome,
    p.valor
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id;
```

---

# 🔗 LEFT JOIN e FOREIGN KEY

É muito comum utilizar `LEFT JOIN` com relacionamentos:

```text
usuarios
id
 ↓
pedidos.usuario_id
```

A condição:

```sql
ON p.usuario_id = u.id
```

faz a ligação entre as tabelas.

---

# 🆚 LEFT JOIN x INNER JOIN

Essa é a parte mais importante.

## INNER JOIN

```text
Somente correspondências
```

Resultado:

```text
João
João
Maria
```

Carlos não aparece.

---

## LEFT JOIN

```text
Todos da esquerda
+
Correspondências da direita
```

Resultado:

```text
João
João
Maria
Carlos
```

Carlos aparece com:

```text
NULL
```

nas colunas de `pedidos`.

---

# 🔎 Encontrando registros sem correspondência

Essa é uma das utilizações mais importantes do `LEFT JOIN`.

Podemos descobrir usuários que **não possuem pedidos**:

```sql
SELECT
    u.nome
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id
WHERE p.id IS NULL;
```

Resultado:

```text
Carlos
```

A lógica é:

```text
LEFT JOIN
↓
Traz todos os usuários
↓
Quem não possui pedido recebe NULL
↓
WHERE p.id IS NULL
↓
Encontra os sem pedido
```

---

# 📊 Contando registros relacionados

Podemos usar `LEFT JOIN` com `GROUP BY`.

```sql
SELECT
    u.nome,
    COUNT(p.id) AS total_pedidos
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id
GROUP BY u.id, u.nome;
```

Resultado:

```text
nome   | total_pedidos
-------|--------------
João   | 2
Maria  | 1
Carlos | 0
```

> 💡 Aqui usamos `COUNT(p.id)` porque `p.id` será `NULL` para quem não possui pedido.

---

# ⚠️ LEFT JOIN + WHERE

Esse é um ponto que merece atenção.

Considere:

```sql
SELECT
    u.nome,
    p.valor
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id
WHERE p.valor > 100;
```

O `WHERE` elimina as linhas em que:

```text
p.valor = NULL
```

Então usuários sem pedidos deixam de aparecer.

Na prática, isso pode fazer o resultado se comportar como um `INNER JOIN` para essa condição.

---

# 🧠 Condição no ON x WHERE

Compare:

### Condição no WHERE

```sql
SELECT
    u.nome,
    p.valor
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id
WHERE p.valor > 100;
```

### Condição no ON

```sql
SELECT
    u.nome,
    p.valor
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id
   AND p.valor > 100;
```

No segundo caso, o usuário continua aparecendo mesmo sem um pedido acima de `100`.

A ideia é:

```text
ON
↓
Define quais registros da direita entram no relacionamento

WHERE
↓
Filtra o resultado final
```

---

# 🧠 Quando usar LEFT JOIN?

Use quando a pergunta for parecida com:

> "Quero todos os registros da tabela principal, mesmo que não tenham relacionamento."

Exemplos:

```text
Todos os usuários, tenham ou não pedidos
Todos os clientes, tenham ou não compras
Todos os funcionários, estejam ou não em projetos
Todos os produtos, tenham ou não vendas
```

---

# 📋 CHEAT SHEET

### LEFT JOIN básico

```sql
SELECT *
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id;
```

### Usuários sem pedidos

```sql
SELECT u.nome
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id
WHERE p.id IS NULL;
```

### Contando pedidos

```sql
SELECT
    u.nome,
    COUNT(p.id) AS total
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id
GROUP BY u.id, u.nome;
```

### Com filtro no relacionamento

```sql
SELECT
    u.nome,
    p.valor
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id
   AND p.valor > 500;
```

---

# 🧠 REGRA DE OURO

> **LEFT JOIN = "traga tudo da esquerda, mesmo que não exista correspondência na direita."**

Memorize:

```text
Tabela A
   ↓
TODOS
   +
Tabela B
   ↓
Somente correspondências
```

Exemplo:

```sql
SELECT
    u.nome,
    p.id
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id;
```

Leia:

> **"Quero todos os usuários e, quando existir, quero também o pedido relacionado."**

### Diferença principal:

```text
INNER JOIN
→ somente quem tem correspondência

LEFT JOIN
→ todos da esquerda + correspondências
```