# 🔢 COUNT()

> 🧠 **COUNT()** é uma função de agregação utilizada para **contar registros ou valores** em uma consulta SQL.
> 
> É muito usada junto com `GROUP BY` para descobrir quantos registros existem em cada grupo.

---

# 📌 COUNT(*)

A forma mais comum:

```sql
SELECT COUNT(*)
FROM usuarios;
```

Isso conta **todas as linhas** da tabela.

Exemplo:

```text
usuarios

id | nome
---|------
1  | João
2  | Maria
3  | Carlos
```

Consulta:

```sql
SELECT COUNT(*)
FROM usuarios;
```

Resultado:

```text
3
```

---

# 🔢 COUNT(coluna)

Também podemos contar uma coluna específica:

```sql
SELECT COUNT(email)
FROM usuarios;
```

Nesse caso, o `COUNT(coluna)` conta somente os valores **não NULL** daquela coluna.

Exemplo:

```text
id | nome   | email
---|--------|----------------
1  | João   | joao@email.com
2  | Maria  | NULL
3  | Carlos | carlos@email.com
```

```sql
SELECT COUNT(email)
FROM usuarios;
```

Resultado:

```text
2
```

Porque existem apenas 2 emails preenchidos.

---

# 🆚 COUNT(*) x COUNT(coluna)

Essa diferença é muito importante:

```text
COUNT(*)
↓
Conta linhas

COUNT(coluna)
↓
Conta valores NÃO NULL daquela coluna
```

Exemplo:

```sql
SELECT
    COUNT(*) AS total_usuarios,
    COUNT(email) AS usuarios_com_email
FROM usuarios;
```

Resultado:

```text
total_usuarios | usuarios_com_email
---------------|-------------------
3              | 2
```

---

# 🧩 COUNT(DISTINCT)

Podemos contar somente valores diferentes.

Imagine:

```text
cidade
------
BH
BH
Betim
Betim
Contagem
```

```sql
SELECT COUNT(DISTINCT cidade)
FROM usuarios;
```

Resultado:

```text
3
```

Porque existem:

```text
BH
Betim
Contagem
```

---

# 📊 COUNT + GROUP BY

Esse é um dos usos mais importantes.

```sql
SELECT
    cidade,
    COUNT(*) AS total
FROM usuarios
GROUP BY cidade;
```

Resultado:

```text
cidade   | total
---------|------
BH       | 2
Betim    | 2
Contagem | 1
```

Leia:

> "Conte quantos usuários existem em cada cidade."

---

# 🔎 COUNT + WHERE

Podemos contar somente registros que atendam a uma condição:

```sql
SELECT COUNT(*)
FROM usuarios
WHERE ativo = TRUE;
```

Isso responde:

> "Quantos usuários estão ativos?"

---

# 🧩 COUNT + WHERE + GROUP BY

```sql
SELECT
    cidade,
    COUNT(*) AS total
FROM usuarios
WHERE ativo = TRUE
GROUP BY cidade;
```

Agora:

> "Quantos usuários ativos existem em cada cidade?"

---

# 🔎 COUNT + HAVING

Podemos filtrar os grupos depois da contagem:

```sql
SELECT
    cidade,
    COUNT(*) AS total
FROM usuarios
GROUP BY cidade
HAVING COUNT(*) > 10;
```

Isso mostra somente cidades com mais de 10 usuários.

---

# 🔗 COUNT + LEFT JOIN

Muito utilizado para descobrir quantos registros relacionados existem.

```sql
SELECT
    u.nome,
    COUNT(p.id) AS total_pedidos
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id
GROUP BY u.id, u.nome;
```

Resultado:

```text
nome   | total_pedidos
-------|--------------
João   | 5
Maria  | 2
Carlos | 0
```

> 💡 Aqui usamos `COUNT(p.id)` para que um usuário sem pedido seja contado como `0`.

---

# 🧠 COUNT(*) x COUNT(p.id) no LEFT JOIN

Imagine:

```text
Carlos → nenhum pedido
```

O `LEFT JOIN` ainda mantém a linha de Carlos, mas:

```text
p.id = NULL
```

Então:

```sql
COUNT(p.id)
```

resulta em:

```text
0
```

Enquanto:

```sql
COUNT(*)
```

conta a linha produzida pelo `LEFT JOIN`.

Essa diferença é muito importante.

---

# 🧮 COUNT com condições

Podemos contar apenas registros que atendam a uma condição usando `CASE`.

Exemplo:

```sql
SELECT
    COUNT(
        CASE
            WHEN ativo = TRUE THEN 1
        END
    ) AS ativos
FROM usuarios;
```

Uma alternativa bastante usada em PostgreSQL é:

```sql
SELECT
    COUNT(*) FILTER (WHERE ativo = TRUE) AS ativos
FROM usuarios;
```

> ⚠️ `FILTER` é suportado por PostgreSQL e alguns outros SGBDs, mas não é sintaxe SQL universal.

---

# 🧠 COUNT para verificar existência

Às vezes queremos apenas saber se existem registros.

Exemplo:

```sql
SELECT COUNT(*)
FROM pedidos
WHERE usuario_id = 10;
```

Se retornar:

```text
0
```

não existem pedidos.

Se retornar:

```text
5
```

existem 5 pedidos.

---

# 📋 CHEAT SHEET

### Contar todas as linhas

```sql
SELECT COUNT(*)
FROM usuarios;
```

### Contar valores preenchidos

```sql
SELECT COUNT(email)
FROM usuarios;
```

### Contar valores únicos

```sql
SELECT COUNT(DISTINCT cidade)
FROM usuarios;
```

### Contar com filtro

```sql
SELECT COUNT(*)
FROM usuarios
WHERE ativo = TRUE;
```

### Contar por grupo

```sql
SELECT cidade, COUNT(*)
FROM usuarios
GROUP BY cidade;
```

### Filtrar grupos

```sql
SELECT cidade, COUNT(*) AS total
FROM usuarios
GROUP BY cidade
HAVING COUNT(*) > 10;
```

---

# 🏆 REGRA DE OURO

> **COUNT() = contar.**

Memorize:

```text
COUNT(*)
↓
Conta linhas

COUNT(coluna)
↓
Conta valores não NULL

COUNT(DISTINCT coluna)
↓
Conta valores diferentes
```

Exemplo clássico:

```sql
SELECT
    cidade,
    COUNT(*) AS total
FROM usuarios
GROUP BY cidade;
```

Leia:

> **"Agrupe os usuários por cidade e conte quantos existem em cada cidade."**

### Dica

Quando a pergunta for:

```text
"Quantos existem?"
"Quantos usuários?"
"Quantos pedidos?"
"Quantos por cidade?"
```

pense imediatamente em:

```sql
COUNT()
```