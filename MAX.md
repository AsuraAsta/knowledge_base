# ⬆️ MAX()

> 🧠 **MAX()** é uma função de agregação utilizada para encontrar o **maior valor** de uma coluna.

Ela é muito usada para descobrir:

```text
maior preço
maior salário
maior idade
maior venda
data mais recente
maior quantidade
```

---

# 📌 Sintaxe básica

```sql
SELECT MAX(coluna)
FROM tabela;
```

Exemplo:

```sql
SELECT MAX(preco)
FROM produtos;
```

Se tivermos:

```text
preco
------
100
250
50
300
```

Resultado:

```text
300
```

---

# 🏷️ Usando AS

Podemos dar um nome ao resultado:

```sql
SELECT MAX(preco) AS maior_preco
FROM produtos;
```

Resultado:

```text
maior_preco
-----------
300
```

---

# 🔎 MAX + WHERE

Podemos encontrar o maior valor somente entre determinados registros:

```sql
SELECT MAX(preco) AS maior_preco
FROM produtos
WHERE categoria = 'Eletrônicos';
```

Leia:

> "Qual é o maior preço entre os produtos eletrônicos?"

---

# 📊 MAX + GROUP BY

Podemos encontrar o maior valor de cada grupo:

```sql
SELECT
    categoria,
    MAX(preco) AS maior_preco
FROM produtos
GROUP BY categoria;
```

Resultado:

```text
categoria    | maior_preco
-------------|------------
Eletrônicos  | 2000
Informática  | 3500
Acessórios   | 500
```

Leia:

> "Qual é o maior preço dentro de cada categoria?"

---

# 🔎 MAX + HAVING

Podemos filtrar grupos usando o maior valor:

```sql
SELECT
    categoria,
    MAX(preco) AS maior_preco
FROM produtos
GROUP BY categoria
HAVING MAX(preco) > 1000;
```

Mostra somente categorias que possuem algum produto acima de `1000`.

---

# ↕️ MAX + ORDER BY

Também podemos ordenar os grupos pelo maior valor:

```sql
SELECT
    categoria,
    MAX(preco) AS maior_preco
FROM produtos
GROUP BY categoria
ORDER BY maior_preco DESC;
```

---

# ❓ MAX e NULL

O `MAX()` normalmente ignora valores `NULL`.

Exemplo:

```text
preco
------
100
NULL
50
300
```

```sql
SELECT MAX(preco)
FROM produtos;
```

Resultado:

```text
300
```

O `NULL` não é tratado como `0`.

---

# 🧠 MAX x ORDER BY

Existem duas formas comuns de encontrar o maior valor.

### Apenas o maior valor

```sql
SELECT MAX(preco)
FROM produtos;
```

Retorna:

```text
300
```

### Registro com maior preço

```sql
SELECT *
FROM produtos
ORDER BY preco DESC
LIMIT 1;
```

A segunda forma permite retornar também:

```text
id
nome
categoria
preco
```

> ⚠️ Se houver empate no maior preço, `LIMIT 1` retorna apenas uma linha. Para retornar todos os empatados, é necessário usar outra estratégia.

---

# 🆚 MAX x MIN

```text
MAX()
↓
maior valor

MIN()
↓
menor valor
```

Exemplo:

```sql
SELECT
    MIN(preco) AS menor,
    MAX(preco) AS maior
FROM produtos;
```

Resultado:

```text
menor | maior
------|------
50    | 300
```

---

# 📋 CHEAT SHEET

### Maior valor

```sql
SELECT MAX(preco)
FROM produtos;
```

### Com alias

```sql
SELECT MAX(preco) AS maior_preco
FROM produtos;
```

### Com filtro

```sql
SELECT MAX(preco)
FROM produtos
WHERE categoria = 'Eletrônicos';
```

### Maior valor por grupo

```sql
SELECT
    categoria,
    MAX(preco) AS maior_preco
FROM produtos
GROUP BY categoria;
```

### Filtrar grupos

```sql
SELECT
    categoria,
    MAX(preco) AS maior_preco
FROM produtos
GROUP BY categoria
HAVING MAX(preco) > 1000;
```

---

# 🏆 REGRA DE OURO

> **MAX() = encontrar o maior valor.**

Memorize:

```text
COUNT()
↓
quantidade

SUM()
↓
soma

AVG()
↓
média

MIN()
↓
menor

MAX()
↓
maior
```

Exemplo clássico:

```sql
SELECT
    vendedor_id,
    MAX(valor) AS maior_venda
FROM vendas
GROUP BY vendedor_id;
```

Leia:

> **"Agrupe as vendas por vendedor e mostre a maior venda de cada vendedor."**