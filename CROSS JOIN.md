# 🔀 CROSS JOIN

> 🧠 **CROSS JOIN** combina **cada registro de uma tabela com todos os registros da outra tabela**.
> 
> Ele gera um **produto cartesiano**.

---

# 📌 Exemplo simples

Temos:

```text
cores

id | cor
---|------
1  | Azul
2  | Preto
3  | Branco
```

E:

```text
tamanhos

id | tamanho
---|--------
1  | P
2  | M
3  | G
```

Agora:

```sql
SELECT
    c.cor,
    t.tamanho
FROM cores c
CROSS JOIN tamanhos t;
```

Resultado:

```text
cor     | tamanho
--------|--------
Azul    | P
Azul    | M
Azul    | G
Preto   | P
Preto   | M
Preto   | G
Branco  | P
Branco  | M
Branco  | G
```

---

# 🧠 Como funciona?

O `CROSS JOIN` faz:

```text
Cada linha da tabela A
        ↓
com TODAS as linhas da tabela B
```

Se temos:

```text
3 cores
3 tamanhos
```

teremos:

```text
3 × 3 = 9 combinações
```

---

# 🧱 Sintaxe

```sql
SELECT *
FROM tabela_a
CROSS JOIN tabela_b;
```

Exemplo:

```sql
SELECT *
FROM cores
CROSS JOIN tamanhos;
```

Diferente de `INNER JOIN`, não precisamos de:

```sql
ON
```

porque não estamos procurando correspondências.

---

# 🆚 CROSS JOIN x INNER JOIN

### INNER JOIN

```text
Procura correspondências
↓
Precisa de uma condição normalmente usando ON
```

Exemplo:

```sql
SELECT *
FROM usuarios u
INNER JOIN pedidos p
    ON p.usuario_id = u.id;
```

### CROSS JOIN

```text
Não procura correspondência
↓
Combina tudo com tudo
```

```sql
SELECT *
FROM usuarios
CROSS JOIN produtos;
```

---

# 🎯 Quando usar?

O `CROSS JOIN` é útil quando realmente queremos **todas as combinações possíveis**.

Exemplos:

```text
Produtos × tamanhos
Produtos × cores
Dias × horários
Categorias × regiões
Planos × períodos
```

---

# 💡 Exemplo prático

Imagine:

```text
produtos

Teclado
Mouse
```

E:

```text
cores

Preto
Branco
```

Consulta:

```sql
SELECT
    p.nome,
    c.cor
FROM produtos p
CROSS JOIN cores c;
```

Resultado:

```text
Teclado | Preto
Teclado | Branco
Mouse   | Preto
Mouse   | Branco
```

Isso pode ser usado, por exemplo, para gerar combinações de produtos e variações.

---

# ⚠️ Cuidado com a quantidade de registros

O `CROSS JOIN` pode gerar uma quantidade enorme de linhas.

Se tivermos:

```text
1.000 registros
×
1.000 registros
```

teremos:

```text
1.000.000 combinações
```

E:

```text
10.000 × 10.000
=
100.000.000
```

Por isso, use `CROSS JOIN` conscientemente.

---

# 🧠 Regra de ouro

> **CROSS JOIN = "combine tudo da tabela A com tudo da tabela B."**

Memorize:

```text
Tabela A
   ↓
TODOS
   ×
Tabela B
   ↓
TODOS
   =
TODAS AS COMBINAÇÕES
```

Exemplo:

```sql
SELECT
    p.nome,
    t.tamanho
FROM produtos p
CROSS JOIN tamanhos t;
```

Leia:

> **"Para cada produto, gere uma combinação com cada tamanho disponível."**