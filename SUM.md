# ➕ SUM()

> 🧠 **SUM()** é uma função de agregação utilizada para **somar valores numéricos** em uma coluna.
> 
> É muito utilizada para calcular:
> 
> ```text
> faturamento
> total de vendas
> salários
> quantidades
> despesas
> valores por cliente
> ```

---

# 📌 Sintaxe básica

```sql
SELECT SUM(coluna)
FROM tabela;
```

Exemplo:

```sql
SELECT SUM(valor)
FROM pedidos;
```

Se tivermos:

```text
valor
-----
100
200
300
```

Resultado:

```text
600
```

---

# 🏷️ Usando AS

Podemos dar um nome melhor ao resultado:

```sql
SELECT SUM(valor) AS total_vendas
FROM pedidos;
```

Resultado:

```text
total_vendas
------------
600
```

---

# 🔎 SUM + WHERE

Podemos somar somente registros que atendam a uma condição.

```sql
SELECT SUM(valor) AS total_aprovado
FROM pedidos
WHERE status = 'APROVADO';
```

Isso significa:

> "Some somente os pedidos aprovados."

---

# 📊 SUM + GROUP BY

Um dos usos mais importantes.

Imagine:

```text
vendedor | valor
---------|------
João     | 100
João     | 200
Maria    | 300
Maria    | 150
```

Consulta:

```sql
SELECT
    vendedor,
    SUM(valor) AS total_vendas
FROM vendas
GROUP BY vendedor;
```

Resultado:

```text
vendedor | total_vendas
---------|-------------
João     | 300
Maria    | 450
```

Leia:

> "Some os valores de cada vendedor."

---

# 🧠 SUM + GROUP BY + WHERE

```sql
SELECT
    vendedor,
    SUM(valor) AS total_vendas
FROM vendas
WHERE status = 'APROVADO'
GROUP BY vendedor;
```

A lógica:

```text
WHERE
↓
filtra as vendas aprovadas

GROUP BY
↓
separa por vendedor

SUM
↓
soma os valores de cada grupo
```

---

# 🔎 SUM + HAVING

Podemos filtrar os grupos depois da soma:

```sql
SELECT
    vendedor,
    SUM(valor) AS total_vendas
FROM vendas
GROUP BY vendedor
HAVING SUM(valor) > 10000;
```

Isso mostra apenas vendedores cujo total vendido seja maior que `10.000`.

---

# ↕️ SUM + ORDER BY

Também podemos ordenar pelo valor somado:

```sql
SELECT
    vendedor,
    SUM(valor) AS total_vendas
FROM vendas
GROUP BY vendedor
ORDER BY total_vendas DESC;
```

Resultado:

```text
vendedor | total_vendas
---------|-------------
Maria    | 15000
João     | 12000
Carlos   | 8000
```

---

# ❓ SUM e NULL

O `SUM()` normalmente ignora valores `NULL`.

Exemplo:

```text
valor
-----
100
200
NULL
300
```

```sql
SELECT SUM(valor)
FROM pedidos;
```

Resultado:

```text
600
```

O `NULL` não é considerado como um número.

---

# ⚠️ E se todos os valores forem NULL?

Dependendo do SGBD e da expressão, `SUM()` pode retornar `NULL`.

Para garantir `0`, podemos utilizar `COALESCE`:

```sql
SELECT COALESCE(SUM(valor), 0) AS total
FROM pedidos;
```

Assim:

```text
SUM = NULL
↓
COALESCE
↓
0
```

---

# 🧠 SUM x COUNT

Não confunda:

```text
COUNT()
↓
Conta

SUM()
↓
Soma
```

Exemplo:

```text
valor
-----
100
200
300
```

```sql
SELECT COUNT(valor)
FROM pedidos;
```

Resultado:

```text
3
```

Enquanto:

```sql
SELECT SUM(valor)
FROM pedidos;
```

Resultado:

```text
600
```

---

# 📋 CHEAT SHEET

### Somar uma coluna

```sql
SELECT SUM(valor)
FROM pedidos;
```

### Com alias

```sql
SELECT SUM(valor) AS total
FROM pedidos;
```

### Somar com filtro

```sql
SELECT SUM(valor)
FROM pedidos
WHERE status = 'APROVADO';
```

### Somar por grupo

```sql
SELECT
    cliente_id,
    SUM(valor) AS total
FROM pedidos
GROUP BY cliente_id;
```

### Filtrar grupos

```sql
SELECT
    cliente_id,
    SUM(valor) AS total
FROM pedidos
GROUP BY cliente_id
HAVING SUM(valor) > 1000;
```

### Ordenar pelo total

```sql
SELECT
    cliente_id,
    SUM(valor) AS total
FROM pedidos
GROUP BY cliente_id
ORDER BY total DESC;
```

### Tratar resultado NULL

```sql
SELECT COALESCE(SUM(valor), 0)
FROM pedidos;
```

---

# 🏆 REGRA DE OURO

> **SUM() = somar valores.**

Memorize:

```text
COUNT()
↓
Quantos?

SUM()
↓
Quanto no total?

AVG()
↓
Qual a média?

MIN()
↓
Qual o menor?

MAX()
↓
Qual o maior?
```

Exemplo clássico:

```sql
SELECT
    cliente_id,
    SUM(valor) AS total_gasto
FROM pedidos
GROUP BY cliente_id;
```

Leia:

> **"Agrupe os pedidos por cliente e some o valor de cada cliente."**