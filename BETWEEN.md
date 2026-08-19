# 📏 BETWEEN

> 🧠 **BETWEEN** é utilizado para verificar se um valor está **dentro de um intervalo**.
> 
> Ele é muito usado com números, datas e outros valores que possuem uma ordem.

---

# 📌 Exemplo simples

```sql
SELECT *
FROM usuarios
WHERE idade BETWEEN 18 AND 30;
```

Isso significa:

```text
idade >= 18
E
idade <= 30
```

Ou seja:

```text
18 ✅
19 ✅
20 ✅
...
30 ✅
```

> 🧠 **Importante:** `BETWEEN` normalmente inclui os dois limites.

---

# 🧱 Sintaxe

```sql
WHERE coluna BETWEEN valor_inicial AND valor_final;
```

Exemplo:

```sql
SELECT *
FROM produtos
WHERE preco BETWEEN 100 AND 500;
```

Retorna produtos com preço entre:

```text
100 ✅
500 ✅
```

---

# 🔢 BETWEEN com números

```sql
SELECT *
FROM produtos
WHERE estoque BETWEEN 10 AND 50;
```

Retorna produtos com estoque de:

```text
10 até 50
```

---

# 📅 BETWEEN com datas

Também podemos usar com datas:

```sql
SELECT *
FROM pedidos
WHERE data_pedido BETWEEN '2026-01-01' AND '2026-01-31';
```

Isso busca datas dentro desse intervalo.

---

# ⚠️ Cuidado com TIMESTAMP

Se a coluna possuir **data e hora**, é preciso ter cuidado.

Por exemplo:

```sql
WHERE criado_em BETWEEN '2026-01-01' AND '2026-01-31'
```

pode não incluir todos os registros do dia `31`, dependendo de como o horário é armazenado.

Uma abordagem comum é:

```sql
WHERE criado_em >= '2026-01-01'
  AND criado_em < '2026-02-01';
```

Assim pegamos todo o mês de janeiro, incluindo todos os horários do último dia.

---

# 🆚 BETWEEN x operadores

Estas duas consultas são equivalentes:

```sql
SELECT *
FROM usuarios
WHERE idade BETWEEN 18 AND 30;
```

e:

```sql
SELECT *
FROM usuarios
WHERE idade >= 18
  AND idade <= 30;
```

---

# 🚫 NOT BETWEEN

Podemos fazer o contrário:

```sql
SELECT *
FROM usuarios
WHERE idade NOT BETWEEN 18 AND 30;
```

Isso procura valores fora do intervalo.

Equivale conceitualmente a:

```sql
WHERE idade < 18
   OR idade > 30;
```

---

# 🧩 BETWEEN com AND

Não confunda o `AND` dentro do `BETWEEN`.

```sql
WHERE idade BETWEEN 18 AND 30
```

Esse `AND` faz parte da própria sintaxe do `BETWEEN`.

Já:

```sql
WHERE idade >= 18
  AND ativo = TRUE
```

é o operador lógico `AND`.

---

# 📊 Exemplo

Tabela:

```text
nome   | idade
-------|------
João   | 17
Maria  | 18
Carlos | 25
Ana    | 30
Pedro  | 35
```

Consulta:

```sql
SELECT *
FROM usuarios
WHERE idade BETWEEN 18 AND 30;
```

Resultado:

```text
Maria
Carlos
Ana
```

---

# 🧠 BETWEEN x IN

Não confunda.

### BETWEEN

Trabalha com um **intervalo**:

```sql
WHERE idade BETWEEN 18 AND 30;
```

### IN

Trabalha com **valores específicos**:

```sql
WHERE idade IN (18, 20, 25, 30);
```

Visualmente:

```text
BETWEEN
↓
18 → 30
↓
todos dentro do intervalo

IN
↓
18, 20, 25, 30
↓
somente esses valores
```

---

# 🧩 BETWEEN no UPDATE

Também pode ser usado no `UPDATE`:

```sql
UPDATE produtos
SET categoria = 'Promoção'
WHERE preco BETWEEN 100 AND 200;
```

---

# 🗑️ BETWEEN no DELETE

Também podemos usar no `DELETE`:

```sql
DELETE FROM produtos
WHERE preco BETWEEN 0 AND 10;
```

> 🚨 Antes de um `DELETE`, teste primeiro com `SELECT`.

---

# 📋 CHEAT SHEET

### Intervalo numérico

```sql
WHERE idade BETWEEN 18 AND 30;
```

### Intervalo de preço

```sql
WHERE preco BETWEEN 100 AND 500;
```

### Intervalo de datas

```sql
WHERE data_pedido BETWEEN '2026-01-01' AND '2026-01-31';
```

### Fora do intervalo

```sql
WHERE idade NOT BETWEEN 18 AND 30;
```

### Forma equivalente

```sql
WHERE idade >= 18
  AND idade <= 30;
```

---

# 🏆 REGRA DE OURO

> **BETWEEN = "está entre esses dois valores?"**

Memorize:

```text
BETWEEN 10 AND 20
↓
10 ✅
11 ✅
12 ✅
...
20 ✅
```

E:

```text
NOT BETWEEN
↓
fora do intervalo
```

Exemplo clássico:

```sql
SELECT *
FROM produtos
WHERE preco BETWEEN 100 AND 500;
```

Leia:

> **"Mostre os produtos cujo preço esteja entre 100 e 500, incluindo os limites."**