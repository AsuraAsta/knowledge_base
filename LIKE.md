# 🔎 LIKE

> 🧠 **LIKE** é utilizado para fazer **buscas por padrão em textos**.
> 
> Diferente de `=`, que procura um valor exato, o `LIKE` permite procurar valores que **começam, terminam ou contêm determinado texto**.

---

# 📌 Exemplo simples

```sql
SELECT *
FROM usuarios
WHERE nome LIKE 'Jo%';
```

Isso pode encontrar:

```text
João
José
Jonas
Jorge
```

Porque todos começam com:

```text
Jo
```

---

# 🧩 O caractere `%`

O `%` representa **zero ou mais caracteres**.

## 🔹 Começa com

```sql
WHERE nome LIKE 'Jo%';
```

Procura:

```text
João
José
Jonas
```

---

## 🔹 Termina com

```sql
WHERE nome LIKE '%Silva';
```

Pode encontrar:

```text
João Silva
Maria Silva
Carlos Silva
```

---

## 🔹 Contém

```sql
WHERE nome LIKE '%Silva%';
```

Pode encontrar:

```text
João Silva
Carlos da Silva
Silvana
```

---

# 🧩 O caractere `_`

O `_` representa **exatamente um caractere**.

Exemplo:

```sql
WHERE nome LIKE 'J_o';
```

A ideia é:

```text
J + 1 caractere + o
```

Por exemplo:

```text
Jao
Jio
Jão
```

---

# 🆚 LIKE x =

Essa diferença é muito importante.

### Igualdade

```sql
WHERE nome = 'João';
```

Procura o valor exato:

```text
João
```

### LIKE

```sql
WHERE nome LIKE 'Jo%';
```

Procura um padrão:

```text
João
José
Jonas
```

Memorize:

```text
=    → valor exato
LIKE → padrão
```

---

# 🔤 LIKE com email

Muito comum para procurar domínios:

```sql
SELECT *
FROM usuarios
WHERE email LIKE '%@empresa.com';
```

Isso procura emails que terminam com:

```text
@empresa.com
```

---

# 🔎 LIKE com parte do texto

```sql
SELECT *
FROM produtos
WHERE nome LIKE '%teclado%';
```

Pode encontrar:

```text
Teclado Mecânico
Teclado Gamer
Suporte para Teclado
```

---

# 🚫 NOT LIKE

Podemos fazer o contrário:

```sql
SELECT *
FROM usuarios
WHERE nome NOT LIKE 'Jo%';
```

Isso retorna nomes que **não começam com `Jo`**.

---

# 🐘 ILIKE — PostgreSQL

No PostgreSQL existe:

```sql
ILIKE
```

que normalmente permite ignorar diferenças entre maiúsculas e minúsculas.

Exemplo:

```sql
SELECT *
FROM usuarios
WHERE nome ILIKE 'jo%';
```

Pode encontrar:

```text
João
JOÃO
joana
Jorge
```

---

# ⚠️ LIKE e maiúsculas/minúsculas

O comportamento do `LIKE` em relação a maiúsculas e minúsculas depende do **SGBD, collation e configuração**.

Por isso, não presuma que:

```sql
LIKE 'jo%'
```

e:

```sql
LIKE 'JO%'
```

terão sempre o mesmo resultado em qualquer banco.

---

# 🧩 LIKE + AND

Podemos combinar condições:

```sql
SELECT *
FROM usuarios
WHERE nome LIKE 'Jo%'
  AND ativo = TRUE;
```

Significa:

```text
nome começa com Jo
        E
usuário está ativo
```

---

# 🔀 LIKE + OR

```sql
SELECT *
FROM usuarios
WHERE nome LIKE 'Jo%'
   OR nome LIKE 'Ma%';
```

Procura nomes que começam com:

```text
Jo
OU
Ma
```

---

# 🧠 LIKE no UPDATE

```sql
UPDATE usuarios
SET categoria = 'Cliente'
WHERE email LIKE '%@empresa.com';
```

Altera usuários que possuem email da empresa.

---

# 🗑️ LIKE no DELETE

```sql
DELETE FROM usuarios
WHERE email LIKE '%@teste.com';
```

Isso pode remover todos os usuários cujo email corresponde ao padrão.

> 🚨 Sempre teste primeiro com `SELECT` antes de usar `LIKE` em `UPDATE` ou `DELETE`.

---

# 📋 CHEAT SHEET

### Começa com

```sql
WHERE nome LIKE 'Jo%';
```

### Termina com

```sql
WHERE nome LIKE '%Silva';
```

### Contém

```sql
WHERE nome LIKE '%Silva%';
```

### Um caractere específico

```sql
WHERE nome LIKE 'J_o';
```

### Não corresponde

```sql
WHERE nome NOT LIKE 'Jo%';
```

### PostgreSQL — ignorando maiúsculas/minúsculas

```sql
WHERE nome ILIKE 'jo%';
```

---

# 🆚 LIKE x IN x BETWEEN

```text
LIKE
↓
Padrão de texto

IN
↓
Lista de valores específicos

BETWEEN
↓
Intervalo de valores
```

Exemplos:

```sql
WHERE nome LIKE 'Jo%';
```

```sql
WHERE cidade IN ('BH', 'Betim');
```

```sql
WHERE idade BETWEEN 18 AND 30;
```

---

# 🏆 REGRA DE OURO

> **LIKE = "esse texto segue este padrão?"**

Memorize:

```text
'Jo%'    → começa com Jo

'%Jo'    → termina com Jo

'%Jo%'   → contém Jo

'J_o'    → J + um caractere + o
```

Exemplo clássico:

```sql
SELECT *
FROM usuarios
WHERE nome LIKE '%Silva%';
```

Leia:

> **"Mostre os usuários cujo nome contenha 'Silva' em alguma parte do texto."**