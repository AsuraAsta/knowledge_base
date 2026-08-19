# 🔀 OR

> 🧠 **OR** é um operador lógico utilizado para combinar condições em SQL.
> 
> Diferente do `AND`, o `OR` considera a condição verdadeira quando **pelo menos uma das condições for verdadeira**.

---

# 📌 Exemplo simples

```sql
SELECT *
FROM usuarios
WHERE cidade = 'BH'
   OR cidade = 'Betim';
```

Isso significa:

```text
cidade = BH
OU
cidade = Betim
```

O usuário precisa estar em **uma das duas cidades**.

---

# 🧠 Como pensar no OR

```text
Condição 1 ✅
    +
Condição 2 ❌
    ↓
Resultado ✅
```

Também:

```text
Condição 1 ✅
    +
Condição 2 ✅
    ↓
Resultado ✅
```

Só será falso quando:

```text
Condição 1 ❌
+
Condição 2 ❌
↓
Resultado ❌
```

---

# 📊 Exemplo

Tabela:

```text
nome   | cidade
-------|---------
João   | BH
Maria  | Betim
Carlos | Contagem
Ana    | BH
```

Consulta:

```sql
SELECT *
FROM usuarios
WHERE cidade = 'BH'
   OR cidade = 'Betim';
```

Resultado:

```text
João
Maria
Ana
```

Carlos não aparece porque:

```text
Contagem ≠ BH
Contagem ≠ Betim
```

---

# 🔀 OR com várias condições

Podemos usar vários `OR`:

```sql
SELECT *
FROM usuarios
WHERE cidade = 'BH'
   OR cidade = 'Betim'
   OR cidade = 'Contagem';
```

Isso procura usuários em qualquer uma dessas cidades.

Em situações assim, geralmente podemos simplificar com `IN`:

```sql
SELECT *
FROM usuarios
WHERE cidade IN ('BH', 'Betim', 'Contagem');
```

---

# 🆚 OR x AND

Essa diferença precisa ficar muito clara.

## AND

```sql
WHERE cidade = 'BH'
  AND ativo = TRUE;
```

As **duas condições** precisam ser verdadeiras.

## OR

```sql
WHERE cidade = 'BH'
   OR ativo = TRUE;
```

Basta **uma condição** ser verdadeira.

Memorize:

```text
AND → E
OR  → OU
```

---

# 🧩 OR + AND

Podemos combinar os dois:

```sql
SELECT *
FROM usuarios
WHERE cidade = 'BH'
   OR cidade = 'Betim'
  AND ativo = TRUE;
```

Como `AND` normalmente possui precedência maior que `OR`, isso pode ser interpretado como:

```text
BH
OU
(Betim E ativo)
```

Se a intenção for:

```text
(BH OU Betim)
E ativo
```

use parênteses:

```sql
SELECT *
FROM usuarios
WHERE (cidade = 'BH' OR cidade = 'Betim')
  AND ativo = TRUE;
```

> 💡 **Boa prática:** quando misturar `AND` e `OR`, use parênteses para deixar a lógica clara.

---

# 🧩 OR com comparações

```sql
SELECT *
FROM produtos
WHERE preco < 50
   OR estoque = 0;
```

Significa:

> Produtos com preço menor que 50 **OU** sem estoque.

---

# 🧩 OR com LIKE

```sql
SELECT *
FROM usuarios
WHERE nome LIKE 'Jo%'
   OR email LIKE '%@empresa.com';
```

Retorna usuários que atendam a pelo menos uma das condições.

---

# 🧩 OR no UPDATE

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE cidade = 'BH'
   OR cidade = 'Betim';
```

Usuários de qualquer uma das cidades serão alterados.

---

# 🧩 OR no DELETE

```sql
DELETE FROM usuarios
WHERE cidade = 'BH'
   OR cidade = 'Betim';
```

Remove registros de qualquer uma das cidades.

> 🚨 Antes de usar `OR` com `DELETE` ou `UPDATE`, teste o filtro com `SELECT`.

---

# 🛡️ Exemplo seguro

Primeiro:

```sql
SELECT *
FROM usuarios
WHERE cidade = 'BH'
   OR cidade = 'Betim';
```

Confira os registros.

Depois:

```sql
DELETE FROM usuarios
WHERE cidade = 'BH'
   OR cidade = 'Betim';
```

---

# 📋 CHEAT SHEET

### Duas condições

```sql
WHERE condição1
   OR condição2;
```

### Três condições

```sql
WHERE condição1
   OR condição2
   OR condição3;
```

### Com parênteses

```sql
WHERE (cidade = 'BH' OR cidade = 'Betim')
  AND ativo = TRUE;
```

### Alternativa com IN

```sql
WHERE cidade IN ('BH', 'Betim');
```

---

# 🏆 REGRA DE OURO

> **OR = "OU"**

```text
Condição 1 ✅
OR
Condição 2 ❌
↓
Resultado ✅
```

Basta uma condição ser verdadeira.

Exemplo clássico:

```sql
SELECT *
FROM usuarios
WHERE cidade = 'BH'
   OR cidade = 'Betim';
```

Leia:

> **"Mostre os usuários que estão em BH OU em Betim."**

### Memorize

```text
AND → todas precisam ser verdadeiras
OR  → pelo menos uma precisa ser verdadeira
```