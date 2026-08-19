# 🚫 NOT

> 🧠 **NOT** é um operador lógico utilizado para **inverter uma condição**.
> 
> Se uma condição seria `TRUE`, o `NOT` transforma em `FALSE`.
> 
> Se seria `FALSE`, transforma em `TRUE`.

---

# 📌 Exemplo simples

```sql
SELECT *
FROM usuarios
WHERE NOT ativo = TRUE;
```

Isso significa:

> "Traga os usuários que **não** estão ativos."

Uma forma mais simples seria:

```sql
SELECT *
FROM usuarios
WHERE ativo = FALSE;
```

---

# 🧠 Como pensar no NOT

```text
Condição verdadeira
        ↓
       NOT
        ↓
Condição falsa
```

E:

```text
Condição falsa
        ↓
       NOT
        ↓
Condição verdadeira
```

---

# 🔎 NOT + IN

Muito utilizado para excluir valores de uma lista:

```sql
SELECT *
FROM usuarios
WHERE cidade NOT IN ('BH', 'Betim');
```

Leia:

> "Usuários que não estão em BH nem Betim."

---

# 📏 NOT + BETWEEN

Podemos buscar valores que estão fora de um intervalo:

```sql
SELECT *
FROM usuarios
WHERE idade NOT BETWEEN 18 AND 30;
```

Retorna usuários fora desse intervalo.

É parecido com:

```sql
WHERE idade < 18
   OR idade > 30;
```

---

# 🔎 NOT + LIKE

Podemos excluir um padrão:

```sql
SELECT *
FROM usuarios
WHERE nome NOT LIKE 'Jo%';
```

Significa:

> "Nomes que não começam com `Jo`."

---

# ❓ NOT + NULL

Aqui existe um detalhe importante.

Para verificar se algo **não é NULL**, não use:

```sql
WHERE NOT telefone = NULL;
```

Use:

```sql
WHERE telefone IS NOT NULL;
```

---

# 🔗 NOT + AND / OR

Podemos combinar:

```sql
SELECT *
FROM usuarios
WHERE NOT (cidade = 'BH' OR cidade = 'Betim');
```

Isso significa:

> "Não quero usuários de BH nem Betim."

---

# 🧠 NOT e parênteses

Parênteses são importantes quando o `NOT` envolve várias condições.

Exemplo:

```sql
WHERE NOT (idade >= 18 AND ativo = TRUE);
```

Aqui estamos negando a expressão inteira:

```text
(idade >= 18 E ativo = TRUE)
              ↓
             NOT
```

---

# 🧩 NOT no UPDATE

```sql
UPDATE usuarios
SET ativo = TRUE
WHERE NOT cidade = 'BH';
```

Pode ser usado para atualizar usuários que não estejam em BH.

---

# 🧩 NOT no DELETE

```sql
DELETE FROM usuarios
WHERE NOT ativo = TRUE;
```

Pode remover usuários que não estejam ativos.

> 🚨 Sempre teste primeiro com `SELECT` antes de usar `NOT` em `UPDATE` ou `DELETE`.

---

# 📋 CHEAT SHEET

### Negar uma condição

```sql
WHERE NOT ativo = TRUE;
```

### Fora de uma lista

```sql
WHERE cidade NOT IN ('BH', 'Betim');
```

### Fora de um intervalo

```sql
WHERE idade NOT BETWEEN 18 AND 30;
```

### Não corresponde ao padrão

```sql
WHERE nome NOT LIKE 'Jo%';
```

### Não é NULL

```sql
WHERE telefone IS NOT NULL;
```

---

# 🏆 REGRA DE OURO

> **NOT = "NÃO" / "inverta essa condição".**

Memorize:

```text
AND
→ E

OR
→ OU

NOT
→ NÃO
```

Exemplo clássico:

```sql
SELECT *
FROM usuarios
WHERE cidade NOT IN ('BH', 'Betim');
```

Leia:

> **"Mostre os usuários que NÃO estão em BH nem em Betim."**