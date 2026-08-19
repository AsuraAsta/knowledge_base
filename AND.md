# 🔗 AND

> 🧠 **AND** é um operador lógico utilizado para combinar **duas ou mais condições** em uma consulta SQL.
> 
> Para o resultado ser considerado verdadeiro, **todas as condições ligadas por `AND` precisam ser verdadeiras**.

---

# 📌 Exemplo simples

```sql
SELECT *
FROM usuarios
WHERE idade >= 18
  AND ativo = TRUE;
```

Aqui o usuário precisa:

```text
idade >= 18
       E
ativo = TRUE
```

Somente quem atender às **duas condições** aparecerá.

---

# 🧠 Como pensar no AND

```text
Condição 1 ✅
    +
Condição 2 ✅
    ↓
Resultado ✅
```

Mas:

```text
Condição 1 ✅
    +
Condição 2 ❌
    ↓
Resultado ❌
```

---

# 📊 Exemplo

Tabela:

```text
nome   | idade | ativo
-------|-------|-------
João   | 25    | true
Maria  | 17    | true
Carlos | 30    | false
Ana    | 22    | true
```

Consulta:

```sql
SELECT *
FROM usuarios
WHERE idade >= 18
  AND ativo = TRUE;
```

Resultado:

```text
João
Ana
```

Maria:

```text
idade >= 18 ❌
```

Carlos:

```text
ativo = TRUE ❌
```

---

# 🔗 Mais de duas condições

Podemos usar vários `AND`:

```sql
SELECT *
FROM usuarios
WHERE idade >= 18
  AND ativo = TRUE
  AND cidade = 'BH';
```

Agora todas precisam ser verdadeiras:

```text
idade >= 18
    E
ativo = TRUE
    E
cidade = BH
```

---

# 🧩 AND com outros operadores

`AND` pode ser combinado com:

```text
=
<>
>
<
>=
<=
IN
BETWEEN
LIKE
IS NULL
IS NOT NULL
```

Exemplo:

```sql
SELECT *
FROM produtos
WHERE preco >= 100
  AND estoque > 0;
```

---

# 🔀 AND x OR

Essa é uma diferença fundamental.

### AND

```sql
WHERE idade >= 18
  AND ativo = TRUE;
```

Significa:

```text
idade >= 18
E
ativo = TRUE
```

### OR

```sql
WHERE idade >= 18
   OR ativo = TRUE;
```

Significa:

```text
idade >= 18
OU
ativo = TRUE
```

---

# 🧠 AND com OR

Quando misturamos os dois, use parênteses para deixar a lógica clara.

Exemplo:

```sql
SELECT *
FROM usuarios
WHERE ativo = TRUE
  AND (cidade = 'BH' OR cidade = 'Betim');
```

Leia:

> Usuário ativo **e** que esteja em BH **ou** Betim.

A lógica é:

```text
ativo
  E
(BH OU Betim)
```

---

# ⚠️ Precedência

O SQL normalmente avalia `AND` antes de `OR`.

Por isso:

```sql
WHERE cidade = 'BH'
   OR cidade = 'Betim'
  AND ativo = TRUE;
```

é interpretado como:

```text
BH
OU
(Betim E ativo)
```

Se sua intenção for:

```text
(BH OU Betim)
E ativo
```

escreva:

```sql
WHERE (cidade = 'BH' OR cidade = 'Betim')
  AND ativo = TRUE;
```

---

# 🧩 AND com BETWEEN

```sql
SELECT *
FROM usuarios
WHERE idade >= 18
  AND idade <= 30;
```

Pode ser simplificado para:

```sql
SELECT *
FROM usuarios
WHERE idade BETWEEN 18 AND 30;
```

---

# 🧩 AND com IS NULL

```sql
SELECT *
FROM usuarios
WHERE ativo = TRUE
  AND telefone IS NULL;
```

Significa:

> Usuários ativos que não possuem telefone informado.

---

# 🧩 AND no UPDATE

O `AND` também pode ser usado no `UPDATE`:

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE idade >= 18
  AND cidade = 'BH';
```

Somente os registros que atendem às duas condições serão alterados.

---

# 🧩 AND no DELETE

Também podemos usar no `DELETE`:

```sql
DELETE FROM usuarios
WHERE ativo = FALSE
  AND cidade = 'BH';
```

Somente registros que atendem às duas condições serão removidos.

---

# 📋 CHEAT SHEET

### Duas condições

```sql
WHERE condição1
  AND condição2;
```

### Três condições

```sql
WHERE condição1
  AND condição2
  AND condição3;
```

### Com números

```sql
WHERE idade >= 18
  AND idade <= 30;
```

### Com texto

```sql
WHERE cidade = 'BH'
  AND ativo = TRUE;
```

### Com lista

```sql
WHERE cidade IN ('BH', 'Betim')
  AND ativo = TRUE;
```

### Com parênteses

```sql
WHERE ativo = TRUE
  AND (cidade = 'BH' OR cidade = 'Betim');
```

---

# 🏆 REGRA DE OURO

> **AND = "E"**

```text
Condição 1 ✅
AND
Condição 2 ✅
↓
Resultado ✅
```

Se **uma das condições for falsa**, o registro não atende ao filtro.

Exemplo clássico:

```sql
SELECT *
FROM usuarios
WHERE idade >= 18
  AND ativo = TRUE;
```

Leia:

> **"Mostre os usuários com 18 anos ou mais E que estejam ativos."**