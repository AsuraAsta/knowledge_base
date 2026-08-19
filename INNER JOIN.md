# 🔗 INNER JOIN

> 🧠 **INNER JOIN** é utilizado para **juntar informações de duas ou mais tabelas**, retornando somente os registros que possuem **correspondência entre elas**.

---

# 📌 Exemplo simples

Temos:

```text
usuarios
┌────┬────────┐
│ id │ nome   │
├────┼────────┤
│ 1  │ João   │
│ 2  │ Maria  │
│ 3  │ Carlos │
└────┴────────┘
```

E:

```text
pedidos
┌────┬────────────┬───────┐
│ id │ usuario_id │ valor │
├────┼────────────┼───────┤
│ 1  │ 1          │ 100   │
│ 2  │ 1          │ 200   │
│ 3  │ 2          │ 300   │
└────┴────────────┴───────┘
```

Queremos saber:

> Qual usuário fez cada pedido?

Usamos:

```sql
SELECT
    usuarios.nome,
    pedidos.id,
    pedidos.valor
FROM usuarios
INNER JOIN pedidos
    ON pedidos.usuario_id = usuarios.id;
```

Resultado:

```text
nome  | id | valor
------|----|------
João  | 1  | 100
João  | 2  | 200
Maria | 3  | 300
```

Carlos não aparece porque ele não possui nenhum pedido.

---

# 🧠 Como o INNER JOIN funciona?

A lógica é:

```text
usuarios
   +
pedidos
   ↓
INNER JOIN
   ↓
Somente correspondências
```

A parte mais importante é:

```sql
ON pedidos.usuario_id = usuarios.id
```

Ela diz ao banco **como as duas tabelas devem ser relacionadas**.

---

# 🧱 Sintaxe básica

```sql
SELECT colunas
FROM tabela1
INNER JOIN tabela2
    ON tabela1.coluna = tabela2.coluna;
```

Exemplo:

```sql
SELECT
    u.nome,
    p.valor
FROM usuarios AS u
INNER JOIN pedidos AS p
    ON p.usuario_id = u.id;
```

---

# 🏷️ Usando alias

É muito comum usar aliases para deixar o código mais limpo:

```sql
SELECT
    u.nome,
    p.valor
FROM usuarios u
INNER JOIN pedidos p
    ON p.usuario_id = u.id;
```

Aqui:

```text
u → usuarios
p → pedidos
```

---

# 🔗 INNER JOIN e FOREIGN KEY

O `INNER JOIN` normalmente aparece junto com relacionamentos criados por `FOREIGN KEY`.

Temos:

```text
usuarios
id ← PRIMARY KEY
 ↓
 ↓
pedidos
usuario_id ← FOREIGN KEY
```

E então:

```sql
ON pedidos.usuario_id = usuarios.id
```

---

# 🎯 O que o INNER JOIN retorna?

Ele retorna somente registros que existem **nos dois lados do relacionamento**.

Imagine:

```text
usuarios
1 João
2 Maria
3 Carlos

pedidos
1 → usuário 1
2 → usuário 1
3 → usuário 2
```

Resultado do `INNER JOIN`:

```text
João
João
Maria
```

Carlos fica de fora porque não possui correspondência.

---

# 🆚 INNER JOIN x LEFT JOIN

Essa diferença é fundamental.

### INNER JOIN

```text
Somente quem possui correspondência
```

### LEFT JOIN

```text
Todos da tabela da esquerda
+
correspondências da direita
```

Exemplo:

```sql
SELECT *
FROM usuarios u
INNER JOIN pedidos p
    ON p.usuario_id = u.id;
```

Carlos não aparece.

Já:

```sql
SELECT *
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id;
```

Carlos aparece, mesmo sem pedido.

---

# 🔎 INNER JOIN + WHERE

Podemos filtrar o resultado:

```sql
SELECT
    u.nome,
    p.valor
FROM usuarios u
INNER JOIN pedidos p
    ON p.usuario_id = u.id
WHERE p.valor > 200;
```

Lógica:

```text
INNER JOIN
↓
Relaciona usuários e pedidos

WHERE
↓
Mostra somente pedidos acima de 200
```

---

# 🔗 INNER JOIN com três tabelas

Podemos juntar várias tabelas.

Imagine:

```text
usuarios
   ↓
pedidos
   ↓
produtos
```

Consulta:

```sql
SELECT
    u.nome,
    p.id,
    pr.nome
FROM usuarios u
INNER JOIN pedidos p
    ON p.usuario_id = u.id
INNER JOIN produtos pr
    ON p.produto_id = pr.id;
```

Assim podemos obter:

```text
usuário
+
pedido
+
produto
```

---

# 🧠 Quando usar INNER JOIN?

Use quando você quer:

> **"Me mostre apenas os registros que possuem relação entre as tabelas."**

Exemplos:

```text
Usuários que possuem pedidos
Produtos que possuem vendas
Funcionários que pertencem a departamentos
Pedidos que possuem clientes
Alunos matriculados em cursos
```

---

# 📋 CHEAT SHEET

### INNER JOIN básico

```sql
SELECT *
FROM usuarios u
INNER JOIN pedidos p
    ON p.usuario_id = u.id;
```

### Com colunas específicas

```sql
SELECT
    u.nome,
    p.valor
FROM usuarios u
INNER JOIN pedidos p
    ON p.usuario_id = u.id;
```

### Com WHERE

```sql
SELECT
    u.nome,
    p.valor
FROM usuarios u
INNER JOIN pedidos p
    ON p.usuario_id = u.id
WHERE p.valor > 500;
```

### Vários JOINs

```sql
SELECT *
FROM usuarios u
INNER JOIN pedidos p
    ON p.usuario_id = u.id
INNER JOIN produtos pr
    ON p.produto_id = pr.id;
```

---

# 🧠 REGRA DE OURO

> **INNER JOIN = "me dê somente o que existe nas duas tabelas."**

Memorize:

```text
Tabela A
   +
Tabela B
   ↓
INNER JOIN
   ↓
Somente correspondências
```

Exemplo clássico:

```sql
SELECT
    u.nome,
    p.id
FROM usuarios u
INNER JOIN pedidos p
    ON p.usuario_id = u.id;
```

Leia:

> **"Pegue os usuários e seus pedidos, mas somente onde existir uma correspondência entre `usuarios.id` e `pedidos.usuario_id`."**