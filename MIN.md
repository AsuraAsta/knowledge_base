# ⬇️ MIN()

> 🧠 **MIN()** é uma função de agregação utilizada para encontrar o **menor valor** de uma coluna.

Ela é muito usada para descobrir:

```text
menor preço
menor idade
menor salário
data mais antiga
menor quantidade
```

---

# 📌 Sintaxe básica

```sql
SELECT MIN(coluna)
FROM tabela;
```

Exemplo:

```sql
SELECT MIN(preco)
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
50
```

---

# 🏷️ Usando AS

Podemos dar um nome ao resultado:

```sql
SELECT MIN(preco) AS menor_preco
FROM produtos;
```

Resultado:

```text
menor_preco
-----------
50
```

---

# 🔎 MIN + WHERE

Podemos procurar o menor valor somente entre determinados registros:

```sql
SELECT MIN(preco) AS menor_preco
FROM produtos
WHERE categoria = 'Eletrônicos';
```

Leia:

> "Qual é o menor preço entre os produtos eletrônicos?"

---

# 📊 MIN + GROUP BY

Podemos encontrar o menor valor de cada grupo.

```sql
SELECT
    categoria,
    MIN(preco) AS menor_preco
FROM produtos
GROUP BY categoria;
```

Resultado:

```text
categoria    | menor_preco
-------------|------------
Eletrônicos  | 100
Informática  | 50
Acessórios   | 20
```

Leia:

> "Qual é o menor preço dentro de cada categoria?"

---

# 🔎 MIN + HAVING

Podemos filtrar grupos com base no menor valor:

```sql
SELECT
    categoria,
    MIN(preco) AS menor_preco
FROM produtos
GROUP BY categoria
HAVING MIN(preco) < 100;
```

Mostra somente categorias que possuem pelo menos um produto com preço abaixo de `100`.

---

# ↕️ MIN + ORDER BY

Podemos ordenar os resultados pelo menor valor:

```sql
SELECT
    categoria,
    MIN(preco) AS menor_preco
FROM produtos
GROUP BY categoria
ORDER BY menor_preco ASC;
```

---

# ❓ MIN e NULL

O `MIN()` normalmente ignora valores `NULL`.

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
SELECT MIN(preco)
FROM produtos;
```

Resultado:

```text
50
```

O `NULL` não é tratado como `0`.

---

# 🧠 MIN x ORDER BY

Existem duas formas diferentes de encontrar o menor valor.

### Apenas o menor valor:

```sql
SELECT MIN(preco)
FROM produtos;
```

Retorna:

```text
50
```

### O registro completo com menor preço:

```sql
SELECT *
FROM produtos
ORDER BY preco ASC
LIMIT 1;
```

Aqui conseguimos outras informações do produto, não apenas o preço.

> ⚠️ Se houver empate no menor preço, `LIMIT 1` retorna apenas uma das linhas. Para tratar empates de forma adequada, pode ser necessário utilizar outra abordagem.

---

# 🧠 MIN x MAX

```text
MIN()
↓
menor valor

MAX()
↓
maior valor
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

### Menor valor

```sql
SELECT MIN(preco)
FROM produtos;
```

### Com alias

```sql
SELECT MIN(preco) AS menor_preco
FROM produtos;
```

### Com filtro

```sql
SELECT MIN(preco)
FROM produtos
WHERE categoria = 'Eletrônicos';
```

### Menor valor por grupo

```sql
SELECT
    categoria,
    MIN(preco) AS menor_preco
FROM produtos
GROUP BY categoria;
```

### Filtrar grupos

```sql
SELECT
    categoria,
    MIN(preco) AS menor_preco
FROM produtos
GROUP BY categoria
HAVING MIN(preco) < 100;
```

---

# 🏆 REGRA DE OURO

> **MIN() = encontrar o menor valor.**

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
    categoria,
    MIN(preco) AS menor_preco
FROM produtos
GROUP BY categoria;
```

Leia:

> **"Agrupe os produtos por categoria e mostre o menor preço de cada categoria."**