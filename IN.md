# 📋 IN

> 🧠 **IN** é utilizado para verificar se um valor **está dentro de uma lista de valores**.
> 
> Ele é muito útil quando você teria vários `OR` para escrever.

---

# 📌 Exemplo simples

Sem `IN`:

```sql
SELECT *
FROM usuarios
WHERE cidade = 'BH'
   OR cidade = 'Betim'
   OR cidade = 'Contagem';
```

Com `IN`:

```sql
SELECT *
FROM usuarios
WHERE cidade IN ('BH', 'Betim', 'Contagem');
```

Os dois têm a mesma ideia.

---

# 🧠 Como pensar no IN

```text
cidade está em:
    ↓
BH
Betim
Contagem
```

Se o valor estiver na lista:

```text
✅ retorna
```

Se não estiver:

```text
❌ não retorna
```

---

# 🧱 Sintaxe

```sql
SELECT *
FROM tabela
WHERE coluna IN (valor1, valor2, valor3);
```

Exemplo:

```sql
SELECT *
FROM produtos
WHERE categoria IN ('Eletrônicos', 'Informática');
```

---

# 🔢 IN com números

Não precisamos usar aspas em números:

```sql
SELECT *
FROM usuarios
WHERE idade IN (18, 20, 25, 30);
```

Isso significa:

> Usuários cuja idade seja 18, 20, 25 ou 30.

---

# 🔤 IN com texto

Textos usam aspas simples:

```sql
SELECT *
FROM usuarios
WHERE cidade IN ('BH', 'Betim', 'Contagem');
```

---

# 📅 IN com datas

Também podemos usar datas:

```sql
SELECT *
FROM pedidos
WHERE data_pedido IN ('2026-08-01', '2026-08-10', '2026-08-19');
```

---

# 🆚 IN x OR

Essas consultas são equivalentes em lógica:

```sql
SELECT *
FROM usuarios
WHERE cidade = 'BH'
   OR cidade = 'Betim';
```

E:

```sql
SELECT *
FROM usuarios
WHERE cidade IN ('BH', 'Betim');
```

Com muitos valores, `IN` fica muito mais limpo.

---

# 🚫 NOT IN

Podemos fazer o contrário:

```sql
SELECT *
FROM usuarios
WHERE cidade NOT IN ('BH', 'Betim');
```

Significa:

> "Traga usuários que não estejam nessas cidades."

---

# 🧩 IN com AND

Podemos combinar:

```sql
SELECT *
FROM usuarios
WHERE cidade IN ('BH', 'Betim')
  AND ativo = TRUE;
```

Significa:

```text
cidade = BH OU Betim
        E
ativo = TRUE
```

---

# 🔎 IN + WHERE

O uso mais comum:

```sql
SELECT nome, email
FROM usuarios
WHERE cidade IN ('BH', 'Betim');
```

---

# ✏️ IN no UPDATE

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE cidade IN ('BH', 'Betim');
```

Altera usuários dessas cidades.

---

# 🗑️ IN no DELETE

```sql
DELETE FROM usuarios
WHERE cidade IN ('BH', 'Betim');
```

Remove usuários dessas cidades.

> 🚨 Antes de usar `IN` em `UPDATE` ou `DELETE`, teste primeiro com `SELECT`.

---

# 🧠 IN com subquery

O `IN` também pode receber o resultado de outra consulta.

Exemplo:

```sql
SELECT *
FROM pedidos
WHERE usuario_id IN (
    SELECT id
    FROM usuarios
    WHERE ativo = TRUE
);
```

Lógica:

```text
1. Encontra os IDs dos usuários ativos
          ↓
2. Procura pedidos desses usuários
```

Esse é um uso muito importante do `IN`.

---

# 🔢 IN com muitos valores

Exemplo:

```sql
SELECT *
FROM produtos
WHERE id IN (10, 15, 20, 30, 50);
```

É como escrever vários `OR`:

```sql
WHERE id = 10
   OR id = 15
   OR id = 20
   OR id = 30
   OR id = 50;
```

---

# ⚠️ IN x BETWEEN

Não confunda.

### IN

Procura valores específicos:

```sql
WHERE idade IN (18, 20, 25, 30);
```

Só esses valores.

### BETWEEN

Procura um intervalo:

```sql
WHERE idade BETWEEN 18 AND 30;
```

Inclui os valores entre 18 e 30.

---

# ⚠️ IN x LIKE

Também são coisas diferentes.

### IN

```sql
WHERE nome IN ('João', 'Maria', 'Carlos');
```

Procura valores específicos.

### LIKE

```sql
WHERE nome LIKE 'Jo%';
```

Procura um padrão de texto.

---

# 🚨 Cuidado com NOT IN e NULL

Esse é um detalhe importante.

Considere:

```sql
WHERE cidade NOT IN ('BH', 'Betim');
```

Se `cidade` puder ser `NULL`, o resultado pode não ser o que você espera por causa da lógica de três valores do SQL.

Quando precisar incluir `NULL`, trate explicitamente:

```sql
WHERE cidade NOT IN ('BH', 'Betim')
   OR cidade IS NULL;
```

---

# 📋 CHEAT SHEET

### Valores específicos

```sql
WHERE cidade IN ('BH', 'Betim');
```

### Números

```sql
WHERE id IN (1, 5, 10, 20);
```

### Excluir valores

```sql
WHERE cidade NOT IN ('BH', 'Betim');
```

### Com AND

```sql
WHERE cidade IN ('BH', 'Betim')
  AND ativo = TRUE;
```

### Com subquery

```sql
WHERE usuario_id IN (
    SELECT id
    FROM usuarios
    WHERE ativo = TRUE
);
```

---

# 🏆 REGRA DE OURO

> **IN = "esse valor está dentro desta lista?"**

Memorize:

```text
IN
↓
está na lista

NOT IN
↓
não está na lista
```

Exemplo clássico:

```sql
SELECT *
FROM usuarios
WHERE cidade IN ('BH', 'Betim', 'Contagem');
```

Leia:

> **"Mostre os usuários cuja cidade seja BH, Betim ou Contagem."**

E lembre:

```text
OR
↓
cidade = BH
OU
cidade = Betim
OU
cidade = Contagem

IN
↓
cidade IN ('BH', 'Betim', 'Contagem')
```

> 💡 **Dica:** sempre que perceber que está repetindo vários `OR` comparando a mesma coluna, pense em `IN`.