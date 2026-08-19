# 📈 AVG()

> 🧠 **AVG()** é uma função de agregação utilizada para calcular a **média dos valores numéricos** de uma coluna.
> 
> Em termos simples:
> 
> ```text
> AVG = média
> ```

---

# 📌 Sintaxe básica

```sql
SELECT AVG(coluna)
FROM tabela;
```

Exemplo:

```sql
SELECT AVG(idade)
FROM usuarios;
```

Se tivermos:

```text
idade
-----
20
30
40
```

A média será:

```text
(20 + 30 + 40) / 3 = 30
```

Resultado:

```text
30
```

---

# 🏷️ Usando AS

Podemos dar um nome ao resultado:

```sql
SELECT AVG(idade) AS idade_media
FROM usuarios;
```

Resultado:

```text
idade_media
-----------
30
```

---

# 🔎 AVG + WHERE

Podemos calcular a média somente dos registros que atendem a uma condição.

```sql
SELECT AVG(idade) AS idade_media
FROM usuarios
WHERE ativo = TRUE;
```

Leia:

> "Calcule a idade média somente dos usuários ativos."

---

# 📊 AVG + GROUP BY

Um dos usos mais comuns.

Imagine:

```text
cidade | idade
-------|------
BH     | 20
BH     | 30
Betim  | 40
Betim  | 50
```

Consulta:

```sql
SELECT
    cidade,
    AVG(idade) AS idade_media
FROM usuarios
GROUP BY cidade;
```

Resultado:

```text
cidade | idade_media
-------|------------
BH     | 25
Betim  | 45
```

Leia:

> "Calcule a idade média de cada cidade."

---

# 🔎 AVG + HAVING

Podemos filtrar os grupos pela média:

```sql
SELECT
    cidade,
    AVG(idade) AS idade_media
FROM usuarios
GROUP BY cidade
HAVING AVG(idade) > 30;
```

Isso mostra somente cidades cuja idade média seja maior que `30`.

---

# ↕️ AVG + ORDER BY

Também podemos ordenar pela média:

```sql
SELECT
    cidade,
    AVG(idade) AS idade_media
FROM usuarios
GROUP BY cidade
ORDER BY idade_media DESC;
```

Resultado:

```text
cidade | idade_media
-------|------------
Betim  | 45
BH     | 25
```

---

# ❓ AVG e NULL

O `AVG()` normalmente **ignora valores `NULL`**.

Exemplo:

```text
idade
-----
20
30
NULL
40
```

```sql
SELECT AVG(idade)
FROM usuarios;
```

A média será calculada usando:

```text
20
30
40
```

e não:

```text
NULL
```

Resultado:

```text
30
```

---

# ⚠️ AVG não considera NULL como zero

Isso é importante.

Imagine:

```text
10
20
NULL
```

A média é:

```text
(10 + 20) / 2
```

e não:

```text
(10 + 20 + 0) / 3
```

---

# 🧠 AVG x SUM x COUNT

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
```

Exemplo:

```sql
SELECT
    COUNT(idade) AS quantidade,
    SUM(idade) AS soma,
    AVG(idade) AS media
FROM usuarios;
```

---

# 💰 Exemplo com preços

Imagine:

```text
preco
------
100
200
300
```

Consulta:

```sql
SELECT AVG(preco) AS preco_medio
FROM produtos;
```

Resultado:

```text
200
```

---

# 🧾 Exemplo com pedidos

```sql
SELECT AVG(valor) AS ticket_medio
FROM pedidos;
```

Isso pode ser utilizado para descobrir o **valor médio dos pedidos**.

---

# 📊 AVG por cliente

```sql
SELECT
    cliente_id,
    AVG(valor) AS ticket_medio
FROM pedidos
GROUP BY cliente_id;
```

Resultado:

```text
cliente_id | ticket_medio
-----------|-------------
1          | 250
2          | 500
3          | 180
```

---

# 📋 CHEAT SHEET

### Média simples

```sql
SELECT AVG(idade)
FROM usuarios;
```

### Com alias

```sql
SELECT AVG(idade) AS media
FROM usuarios;
```

### Com filtro

```sql
SELECT AVG(idade)
FROM usuarios
WHERE ativo = TRUE;
```

### Média por grupo

```sql
SELECT
    cidade,
    AVG(idade) AS media
FROM usuarios
GROUP BY cidade;
```

### Filtrar grupos

```sql
SELECT
    cidade,
    AVG(idade) AS media
FROM usuarios
GROUP BY cidade
HAVING AVG(idade) > 30;
```

### Ordenar pela média

```sql
SELECT
    cidade,
    AVG(idade) AS media
FROM usuarios
GROUP BY cidade
ORDER BY media DESC;
```

---

# 🏆 REGRA DE OURO

> **AVG() = calcular a média.**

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
```

Exemplo clássico:

```sql
SELECT
    departamento_id,
    AVG(salario) AS salario_medio
FROM funcionarios
GROUP BY departamento_id;
```

Leia:

> **"Agrupe os funcionários por departamento e calcule o salário médio de cada departamento."**