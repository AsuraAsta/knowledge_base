# 📊 GROUP BY

> 🧠 **GROUP BY** é utilizado para **agrupar registros que possuem valores iguais em uma ou mais colunas**.
> 
> Ele é normalmente utilizado junto com **funções de agregação** como `COUNT()`, `SUM()`, `AVG()`, `MIN()` e `MAX()` para transformar vários registros em um **resumo por grupo**.
> 
> Pense assim:
> 
> ```text
> GROUP BY = "Como quero separar os dados?"
> ```

---

# 📌 O que é GROUP BY?

Imagine esta tabela:

```text
usuarios

id | nome   | cidade
---|--------|----------
1  | João   | BH
2  | Maria  | BH
3  | Carlos | Betim
4  | Ana    | BH
5  | Pedro  | Betim
```

Sem `GROUP BY`:

```sql
SELECT cidade
FROM usuarios;
```

Resultado:

```text
BH
BH
Betim
BH
Betim
```

Agora usamos:

```sql
SELECT cidade
FROM usuarios
GROUP BY cidade;
```

Resultado:

```text
BH
Betim
```

O `GROUP BY` agrupou os registros que possuem a mesma cidade.

---

# 🧠 O verdadeiro propósito do GROUP BY

O `GROUP BY` fica muito mais útil quando combinado com uma função de agregação.

Por exemplo:

```sql
SELECT cidade, COUNT(*)
FROM usuarios
GROUP BY cidade;
```

Resultado:

```text
cidade | count
-------|------
BH     | 3
Betim  | 2
```

Agora conseguimos responder:

> "Quantos usuários existem em cada cidade?"

---

# 🧱 Sintaxe básica

```sql
SELECT coluna, função_agregada(...)
FROM tabela
GROUP BY coluna;
```

Exemplo:

```sql
SELECT cidade, COUNT(*)
FROM usuarios
GROUP BY cidade;
```

A estrutura mental é:

```text
FROM
  ↓
Encontra os dados

GROUP BY
  ↓
Divide em grupos

COUNT / SUM / AVG...
  ↓
Resume cada grupo

SELECT
  ↓
Mostra o resultado
```

---

# 🔢 Funções de agregação

As funções mais utilizadas com `GROUP BY` são:

```text
COUNT()
SUM()
AVG()
MIN()
MAX()
```

---

# 🔢 COUNT + GROUP BY

Provavelmente a combinação mais importante.

```sql
SELECT cidade, COUNT(*) AS total
FROM usuarios
GROUP BY cidade;
```

Resultado:

```text
cidade   | total
---------|------
BH       | 3
Betim    | 2
```

Leia:

> "Agrupe por cidade e conte quantos registros existem em cada grupo."

---

# ➕ SUM + GROUP BY

Imagine:

```text
pedidos

id | cidade | valor
---|--------|-------
1  | BH     | 100
2  | BH     | 200
3  | Betim  | 300
4  | Betim  | 150
```

Podemos calcular o faturamento por cidade:

```sql
SELECT
    cidade,
    SUM(valor) AS total_vendas
FROM pedidos
GROUP BY cidade;
```

Resultado:

```text
cidade | total_vendas
-------|-------------
BH     | 300
Betim  | 450
```

---

# 📈 AVG + GROUP BY

Para calcular uma média por grupo:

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
BH     | 27.5
Betim  | 31
```

---

# ⬇️ MIN + GROUP BY

Para descobrir o menor valor de cada grupo:

```sql
SELECT
    cidade,
    MIN(idade) AS menor_idade
FROM usuarios
GROUP BY cidade;
```

---

# ⬆️ MAX + GROUP BY

Para descobrir o maior valor:

```sql
SELECT
    cidade,
    MAX(idade) AS maior_idade
FROM usuarios
GROUP BY cidade;
```

---

# 🧠 GROUP BY sozinho x GROUP BY com agregação

É possível usar:

```sql
SELECT cidade
FROM usuarios
GROUP BY cidade;
```

Isso funciona como uma forma de obter os valores únicos de `cidade`.

Mas, na prática, é muito comum usar:

```sql
SELECT cidade, COUNT(*)
FROM usuarios
GROUP BY cidade;
```

Porque aí o agrupamento passa a produzir uma informação resumida útil.

---

# 🆚 GROUP BY x DISTINCT

Essa comparação é muito importante.

## DISTINCT

```sql
SELECT DISTINCT cidade
FROM usuarios;
```

Quer:

> "Quais cidades diferentes existem?"

Resultado:

```text
BH
Betim
Contagem
```

---

## GROUP BY

```sql
SELECT cidade, COUNT(*)
FROM usuarios
GROUP BY cidade;
```

Quer:

> "Quantos usuários existem em cada cidade?"

Resultado:

```text
BH        | 3
Betim     | 2
Contagem  | 5
```

### Memorize:

```text
DISTINCT
↓
Remove duplicidade do resultado

GROUP BY
↓
Cria grupos para agregação
```

---

# 🧩 GROUP BY com várias colunas

Podemos agrupar por mais de uma coluna.

Imagine:

```text
usuarios

cidade | sexo
-------|------
BH     | M
BH     | F
BH     | F
Betim  | M
Betim  | M
```

Podemos fazer:

```sql
SELECT
    cidade,
    sexo,
    COUNT(*) AS total
FROM usuarios
GROUP BY cidade, sexo;
```

Resultado:

```text
cidade | sexo | total
-------|------|------
BH     | M    | 1
BH     | F    | 2
Betim  | M    | 2
```

---

# 🧠 Como interpretar várias colunas?

```sql
GROUP BY cidade, sexo
```

significa:

```text
Grupo 1:
BH + M

Grupo 2:
BH + F

Grupo 3:
Betim + M
```

Ou seja:

> O grupo é formado pela **combinação dos valores** das colunas.

---

# 📊 Outro exemplo

Tabela:

```text
pedidos

cidade | status    | valor
-------|-----------|------
BH     | APROVADO  | 100
BH     | APROVADO  | 200
BH     | CANCELADO | 50
Betim  | APROVADO  | 300
Betim  | CANCELADO | 80
```

Consulta:

```sql
SELECT
    cidade,
    status,
    SUM(valor) AS total
FROM pedidos
GROUP BY cidade, status;
```

Resultado:

```text
cidade | status    | total
-------|-----------|------
BH     | APROVADO  | 300
BH     | CANCELADO | 50
Betim  | APROVADO  | 300
Betim  | CANCELADO | 80
```

---

# 🔎 GROUP BY + WHERE

O `WHERE` filtra os registros **antes** do agrupamento.

Exemplo:

```sql
SELECT
    cidade,
    COUNT(*) AS total
FROM usuarios
WHERE ativo = TRUE
GROUP BY cidade;
```

Lógica:

```text
1. Pegue usuários
        ↓
2. Filtre somente ativos
        ↓
3. Agrupe por cidade
        ↓
4. Conte os registros
```

---

# 🧠 WHERE x GROUP BY

Essa diferença é fundamental.

```text
WHERE
↓
Escolhe quais linhas entram

GROUP BY
↓
Define como essas linhas serão agrupadas
```

Exemplo:

```sql
SELECT cidade, COUNT(*)
FROM usuarios
WHERE idade >= 18
GROUP BY cidade;
```

Significa:

> "Conte somente usuários maiores de idade, separados por cidade."

---

# 🔎 GROUP BY + HAVING

`HAVING` é utilizado para **filtrar os grupos depois que eles foram formados**.

Exemplo:

```sql
SELECT
    cidade,
    COUNT(*) AS total
FROM usuarios
GROUP BY cidade
HAVING COUNT(*) >= 10;
```

Leia:

> "Agrupe os usuários por cidade e mostre somente as cidades com pelo menos 10 usuários."

---

# 🆚 WHERE x HAVING

Essa é uma das diferenças mais importantes de SQL.

## WHERE

Filtra registros:

```sql
WHERE idade >= 18
```

## HAVING

Filtra grupos:

```sql
HAVING COUNT(*) >= 10
```

Visualmente:

```text
Dados
  ↓
WHERE
  ↓
Linhas filtradas
  ↓
GROUP BY
  ↓
Grupos
  ↓
HAVING
  ↓
Grupos filtrados
```

---

# 🔥 Exemplo usando WHERE + GROUP BY + HAVING

```sql
SELECT
    cidade,
    COUNT(*) AS total
FROM usuarios
WHERE ativo = TRUE
GROUP BY cidade
HAVING COUNT(*) >= 10;
```

Isso significa:

```text
1. Pegue todos os usuários
2. Mantenha apenas ativos
3. Agrupe por cidade
4. Conte os usuários de cada cidade
5. Mostre somente cidades com 10 ou mais
```

---

# ↕️ GROUP BY + ORDER BY

Podemos ordenar os grupos.

```sql
SELECT
    cidade,
    COUNT(*) AS total
FROM usuarios
GROUP BY cidade
ORDER BY total DESC;
```

Resultado:

```text
cidade   | total
---------|------
BH       | 150
Betim    | 100
Contagem | 80
```

Aqui:

```text
GROUP BY
↓
cria grupos

COUNT
↓
conta

ORDER BY
↓
ordena o resultado
```

---

# 🔢 GROUP BY + ORDER BY pela função

Também podemos escrever:

```sql
SELECT
    cidade,
    COUNT(*) AS total
FROM usuarios
GROUP BY cidade
ORDER BY COUNT(*) DESC;
```

Funciona, mas o alias costuma deixar mais legível:

```sql
ORDER BY total DESC;
```

---

# 🧩 GROUP BY + WHERE + HAVING + ORDER BY

Um padrão muito importante:

```sql
SELECT
    cidade,
    COUNT(*) AS total
FROM usuarios
WHERE ativo = TRUE
GROUP BY cidade
HAVING COUNT(*) >= 10
ORDER BY total DESC;
```

Ordem lógica:

```text
FROM
↓
WHERE
↓
GROUP BY
↓
HAVING
↓
SELECT
↓
ORDER BY
```

---

# 🧠 Regra prática do GROUP BY

Pergunte:

> "Eu quero um resultado por quê?"

Exemplos:

```text
Por cidade?
→ GROUP BY cidade

Por estado?
→ GROUP BY estado

Por usuário?
→ GROUP BY usuario_id

Por mês?
→ GROUP BY mês

Por categoria?
→ GROUP BY categoria
```

---

# 📊 Exemplo: vendas por vendedor

Tabela:

```text
vendas

vendedor | valor
---------|------
João     | 100
João     | 200
Maria    | 300
Maria    | 150
Carlos   | 400
```

Consulta:

```sql
SELECT
    vendedor,
    SUM(valor) AS total_vendido
FROM vendas
GROUP BY vendedor;
```

Resultado:

```text
vendedor | total_vendido
---------|--------------
João     | 300
Maria    | 450
Carlos   | 400
```

---

# 📊 Exemplo: número de pedidos por usuário

```sql
SELECT
    usuario_id,
    COUNT(*) AS total_pedidos
FROM pedidos
GROUP BY usuario_id;
```

Resultado:

```text
usuario_id | total_pedidos
-----------|--------------
1          | 5
2          | 10
3          | 2
```

---

# 💰 Exemplo: total gasto por usuário

```sql
SELECT
    usuario_id,
    SUM(valor) AS total_gasto
FROM pedidos
GROUP BY usuario_id;
```

---

# 🏆 Exemplo: maior pedido de cada usuário

```sql
SELECT
    usuario_id,
    MAX(valor) AS maior_pedido
FROM pedidos
GROUP BY usuario_id;
```

---

# 📈 Exemplo: média dos pedidos por usuário

```sql
SELECT
    usuario_id,
    AVG(valor) AS ticket_medio
FROM pedidos
GROUP BY usuario_id;
```

---

# 🔢 COUNT(*) x COUNT(coluna)

Essa diferença é extremamente importante.

Imagine:

```text
id | telefone
---|---------
1  | 9999
2  | NULL
3  | 8888
```

### COUNT(*)

```sql
SELECT COUNT(*)
FROM usuarios;
```

Resultado:

```text
3
```

Conta as linhas.

### COUNT(telefone)

```sql
SELECT COUNT(telefone)
FROM usuarios;
```

Resultado:

```text
2
```

Porque `COUNT(coluna)` ignora `NULL`.

---

# 🧠 COUNT DISTINCT

Podemos contar valores únicos:

```sql
SELECT COUNT(DISTINCT cidade)
FROM usuarios;
```

Isso responde:

> "Quantas cidades diferentes existem?"

---

# 🔥 GROUP BY + COUNT DISTINCT

```sql
SELECT
    estado,
    COUNT(DISTINCT cidade) AS total_cidades
FROM usuarios
GROUP BY estado;
```

Agora temos:

```text
estado | total_cidades
-------|--------------
MG     | 10
SP     | 20
RJ     | 15
```

---

# 🧮 SUM com condições

Em muitos cenários podemos combinar `CASE` com `SUM`.

Exemplo:

```sql
SELECT
    SUM(
        CASE
            WHEN status = 'APROVADO'
            THEN valor
            ELSE 0
        END
    ) AS total_aprovado
FROM pedidos;
```

Ou por vendedor:

```sql
SELECT
    vendedor,
    SUM(
        CASE
            WHEN status = 'APROVADO'
            THEN valor
            ELSE 0
        END
    ) AS total_aprovado
FROM vendas
GROUP BY vendedor;
```

Isso é muito útil para relatórios.

---

# 🧠 GROUP BY e CASE

Podemos categorizar dados antes de agrupar.

Exemplo:

```sql
SELECT
    CASE
        WHEN idade < 18 THEN 'Menor'
        WHEN idade < 30 THEN '18-29'
        ELSE '30+'
    END AS faixa_etaria,
    COUNT(*) AS total
FROM usuarios
GROUP BY
    CASE
        WHEN idade < 18 THEN 'Menor'
        WHEN idade < 30 THEN '18-29'
        ELSE '30+'
    END;
```

Resultado:

```text
faixa_etaria | total
-------------|------
Menor        | 10
18-29        | 50
30+          | 40
```

A sintaxe para reutilizar o alias criado no `SELECT` dentro do `GROUP BY` varia de acordo com o SGBD, então repetir a expressão ou utilizar uma CTE/subquery pode ser mais portável.

---

# 🧩 GROUP BY com JOIN

Uma das situações mais importantes em sistemas reais.

Imagine:

```text
usuarios
│
├── id
└── nome

pedidos
│
├── id
├── usuario_id
└── valor
```

Queremos saber quanto cada usuário gastou.

```sql
SELECT
    u.id,
    u.nome,
    SUM(p.valor) AS total_gasto
FROM usuarios u
INNER JOIN pedidos p
    ON p.usuario_id = u.id
GROUP BY
    u.id,
    u.nome;
```

Resultado:

```text
id | nome   | total_gasto
---|--------|------------
1  | João   | 1500
2  | Maria  | 800
3  | Carlos | 2300
```

---

# 🔗 LEFT JOIN + GROUP BY

Agora queremos inclusive usuários que **não possuem pedidos**.

```sql
SELECT
    u.id,
    u.nome,
    COUNT(p.id) AS total_pedidos
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id
GROUP BY
    u.id,
    u.nome;
```

Resultado:

```text
id | nome   | total_pedidos
---|--------|--------------
1  | João   | 5
2  | Maria  | 2
3  | Carlos | 0
```

Isso é muito importante.

### Por que `COUNT(p.id)`?

Porque no usuário sem pedidos:

```text
p.id = NULL
```

e:

```sql
COUNT(p.id)
```

não conta o `NULL`.

Se usássemos:

```sql
COUNT(*)
```

o comportamento seria diferente, porque a linha produzida pelo `LEFT JOIN` ainda existiria.

---

# 🚨 GROUP BY e SELECT

Existe uma regra fundamental.

Quando utilizamos:

```sql
GROUP BY
```

as colunas do `SELECT` normalmente precisam ser:

```text
1. Colunas agrupadas
ou
2. Funções de agregação
```

Exemplo correto:

```sql
SELECT
    cidade,
    COUNT(*)
FROM usuarios
GROUP BY cidade;
```

Porque:

```text
cidade
→ está no GROUP BY

COUNT(*)
→ função de agregação
```

---

# ❌ Exemplo problemático

Imagine:

```sql
SELECT
    cidade,
    nome,
    COUNT(*)
FROM usuarios
GROUP BY cidade;
```

Qual `nome` deveria aparecer para a cidade?

Imagine:

```text
BH
João
Maria
Carlos
```

O banco não sabe qual nome escolher.

Por isso, em SGBDs que aplicam a regra estritamente, essa consulta gera erro.

---

# ✅ Como resolver?

Se você realmente quer agrupar por `cidade` e `nome`:

```sql
SELECT
    cidade,
    nome,
    COUNT(*)
FROM usuarios
GROUP BY cidade, nome;
```

Agora:

```text
cidade + nome
```

formam o grupo.

---

# 🧠 Regra fundamental

Memorize:

```text
SELECT
↓
Coluna sem agregação
       ↓
Precisa estar no GROUP BY
```

Ou:

```text
SELECT
    cidade,
    COUNT(*)
```

```text
cidade
→ GROUP BY

COUNT(*)
→ agregação
```

---

# 🧩 GROUP BY com expressão

Também podemos agrupar por uma expressão.

Exemplo:

```sql
SELECT
    EXTRACT(YEAR FROM criado_em) AS ano,
    COUNT(*) AS total
FROM usuarios
GROUP BY EXTRACT(YEAR FROM criado_em);
```

Isso permite criar um resumo por ano.

> ⚠️ A função para extrair partes de datas muda entre SGBDs.

---

# 📅 GROUP BY por mês

Um relatório comum:

> "Quantos pedidos tivemos por mês?"

A ideia é agrupar pela parte da data que representa o mês.

No PostgreSQL, por exemplo:

```sql
SELECT
    DATE_TRUNC('month', criado_em) AS mes,
    COUNT(*) AS total
FROM pedidos
GROUP BY DATE_TRUNC('month', criado_em)
ORDER BY mes;
```

Resultado:

```text
mes         | total
------------|------
2026-01-01  | 120
2026-02-01  | 150
2026-03-01  | 180
```

---

# 📆 GROUP BY por ano

PostgreSQL:

```sql
SELECT
    EXTRACT(YEAR FROM criado_em) AS ano,
    COUNT(*) AS total
FROM pedidos
GROUP BY EXTRACT(YEAR FROM criado_em)
ORDER BY ano;
```

---

# 🧠 Cuidado ao agrupar por número do mês

Não faça simplesmente:

```sql
GROUP BY MONTH(data)
```

sem pensar no ano.

Imagine:

```text
2025-01
2026-01
```

Ambos poderiam virar:

```text
1
```

e seriam misturados.

Uma solução é agrupar por ano e mês, ou por um valor de data truncado ao mês.

---

# 🔥 Exemplo de relatório completo

Imagine uma tabela:

```text
pedidos

id
usuario_id
valor
status
criado_em
```

Queremos:

> "Quanto foi vendido por mês, considerando apenas pedidos aprovados?"

No PostgreSQL:

```sql
SELECT
    DATE_TRUNC('month', criado_em) AS mes,
    COUNT(*) AS quantidade_pedidos,
    SUM(valor) AS faturamento
FROM pedidos
WHERE status = 'APROVADO'
GROUP BY DATE_TRUNC('month', criado_em)
ORDER BY mes;
```

Resultado:

```text
mes        | quantidade | faturamento
-----------|------------|------------
2026-01-01 | 100        | 50000
2026-02-01 | 120        | 65000
2026-03-01 | 140        | 73000
```

---

# 🧠 Como pensar em uma consulta com GROUP BY

Quando receber uma pergunta:

> "Quantos usuários existem por cidade?"

Transforme em:

```text
O que quero mostrar?
↓
cidade + quantidade

Qual função?
↓
COUNT

Como separar?
↓
cidade
```

SQL:

```sql
SELECT
    cidade,
    COUNT(*) AS total
FROM usuarios
GROUP BY cidade;
```

---

Outro exemplo:

> "Quanto cada cliente gastou?"

Pense:

```text
O que?
↓
cliente + total

Função?
↓
SUM

Agrupar por?
↓
cliente
```

SQL:

```sql
SELECT
    cliente_id,
    SUM(valor) AS total_gasto
FROM pedidos
GROUP BY cliente_id;
```

---

Outro:

> "Quais cidades possuem mais de 100 usuários ativos?"

Pense:

```text
Filtrar?
↓
ativo = TRUE

Agrupar?
↓
cidade

Contar?
↓
COUNT

Filtrar grupos?
↓
HAVING > 100
```

SQL:

```sql
SELECT
    cidade,
    COUNT(*) AS total
FROM usuarios
WHERE ativo = TRUE
GROUP BY cidade
HAVING COUNT(*) > 100;
```

---

# 🧠 GROUP BY x WHERE x HAVING

Guarde este fluxo:

```text
                    DADOS
                      ↓
                    WHERE
                      ↓
               LINHAS FILTRADAS
                      ↓
                   GROUP BY
                      ↓
                    GRUPOS
                      ↓
                   HAVING
                      ↓
              GRUPOS FILTRADOS
                      ↓
                   SELECT
                      ↓
                 ORDER BY
```

Exemplo:

```sql
SELECT
    cidade,
    COUNT(*) AS total
FROM usuarios
WHERE ativo = TRUE
GROUP BY cidade
HAVING COUNT(*) >= 10
ORDER BY total DESC;
```

---

# 🚨 Erros comuns

## ❌ Esquecer o GROUP BY

Errado:

```sql
SELECT cidade, COUNT(*)
FROM usuarios;
```

Você está pedindo:

```text
cidade
+
contagem geral
```

sem dizer como a cidade deve ser definida em relação à agregação.

Correto:

```sql
SELECT cidade, COUNT(*)
FROM usuarios
GROUP BY cidade;
```

---

# ❌ Colocar coluna não agrupada

Errado:

```sql
SELECT cidade, nome, COUNT(*)
FROM usuarios
GROUP BY cidade;
```

Em SGBDs que exigem correspondência estrita, `nome` precisa estar no `GROUP BY` ou ser agregado.

---

# ❌ Confundir WHERE com HAVING

Errado:

```sql
SELECT cidade, COUNT(*)
FROM usuarios
GROUP BY cidade
WHERE COUNT(*) > 10;
```

`WHERE` não é utilizado para filtrar o resultado da agregação.

Correto:

```sql
SELECT cidade, COUNT(*)
FROM usuarios
GROUP BY cidade
HAVING COUNT(*) > 10;
```

---

# ❌ Usar HAVING para filtro de linha sem necessidade

Evite:

```sql
SELECT cidade, COUNT(*)
FROM usuarios
GROUP BY cidade
HAVING ativo = TRUE;
```

O filtro de linha deve normalmente ficar no `WHERE`:

```sql
SELECT cidade, COUNT(*)
FROM usuarios
WHERE ativo = TRUE
GROUP BY cidade;
```

Isso também ajuda o banco a eliminar registros antes da agregação.

---

# ❌ Confundir grupo com registro

Depois do:

```sql
GROUP BY cidade
```

você não está mais trabalhando simplesmente com cada usuário individual.

Agora está trabalhando com:

```text
grupo BH
grupo Betim
grupo Contagem
```

Cada grupo representa várias linhas originais.

---

# 🚨 GROUP BY e NULL

`NULL` pode formar seu próprio grupo.

Imagine:

```text
cidade
------
BH
BH
NULL
Betim
NULL
```

Consulta:

```sql
SELECT
    cidade,
    COUNT(*)
FROM usuarios
GROUP BY cidade;
```

Pode resultar em:

```text
cidade | count
-------|------
BH     | 2
Betim  | 1
NULL   | 2
```

Ou seja, valores `NULL` são tratados como um mesmo grupo dentro da agregação.

---

# 🔢 GROUP BY + COUNT(DISTINCT)

Exemplo:

```sql
SELECT
    estado,
    COUNT(DISTINCT cidade) AS cidades
FROM usuarios
GROUP BY estado;
```

Isso responde:

> "Quantas cidades diferentes existem em cada estado?"

---

# 🧩 GROUP BY com múltiplas métricas

Podemos criar várias métricas no mesmo agrupamento:

```sql
SELECT
    cidade,
    COUNT(*) AS total_pedidos,
    SUM(valor) AS faturamento,
    AVG(valor) AS ticket_medio,
    MIN(valor) AS menor_pedido,
    MAX(valor) AS maior_pedido
FROM pedidos
GROUP BY cidade;
```

Resultado:

```text
cidade | total | faturamento | ticket | menor | maior
-------|-------|-------------|--------|-------|-------
BH     | 100   | 50000       | 500    | 10    | 5000
Betim  | 80    | 30000       | 375    | 20    | 3000
```

Isso é extremamente útil para relatórios.

---

# 🔥 GROUP BY + CASE + JOIN

Em consultas mais avançadas podemos combinar tudo.

Exemplo:

```sql
SELECT
    u.cidade,
    CASE
        WHEN p.valor >= 500 THEN 'Alto'
        ELSE 'Normal'
    END AS categoria,
    COUNT(*) AS total
FROM usuarios u
INNER JOIN pedidos p
    ON p.usuario_id = u.id
GROUP BY
    u.cidade,
    CASE
        WHEN p.valor >= 500 THEN 'Alto'
        ELSE 'Normal'
    END;
```

Agora temos grupos como:

```text
cidade | categoria | total
-------|-----------|------
BH     | Alto      | 20
BH     | Normal    | 80
Betim  | Alto      | 10
Betim  | Normal    | 70
```

---

# 🧠 GROUP BY x funções de janela

Não confunda os dois.

### GROUP BY

Reduz várias linhas em grupos.

Exemplo:

```sql
SELECT cidade, COUNT(*)
FROM usuarios
GROUP BY cidade;
```

Resultado:

```text
BH     | 100
Betim  | 80
```

As linhas individuais deixam de aparecer.

---

### Window Function

Pode calcular uma métrica sem eliminar as linhas individuais.

Exemplo:

```sql
SELECT
    nome,
    cidade,
    COUNT(*) OVER (PARTITION BY cidade) AS usuarios_na_cidade
FROM usuarios;
```

Resultado:

```text
nome   | cidade | usuarios_na_cidade
-------|--------|-------------------
João   | BH     | 3
Maria  | BH     | 3
Carlos | BH     | 3
Ana    | Betim  | 2
Pedro  | Betim  | 2
```

Aqui as linhas continuam individuais.

---

# 🧠 Regra para diferenciar

```text
GROUP BY
↓
Agrupa e resume
↓
Menos linhas

PARTITION BY / Window Function
↓
Calcula por grupo sem necessariamente remover linhas
↓
Mesma quantidade de linhas
```

---

# 📋 CHEAT SHEET

## Agrupar por cidade

```sql
SELECT cidade
FROM usuarios
GROUP BY cidade;
```

## Contar por cidade

```sql
SELECT cidade, COUNT(*)
FROM usuarios
GROUP BY cidade;
```

## Soma por usuário

```sql
SELECT usuario_id, SUM(valor)
FROM pedidos
GROUP BY usuario_id;
```

## Média por cidade

```sql
SELECT cidade, AVG(idade)
FROM usuarios
GROUP BY cidade;
```

## Maior valor por cliente

```sql
SELECT cliente_id, MAX(valor)
FROM pedidos
GROUP BY cliente_id;
```

## Menor valor por cliente

```sql
SELECT cliente_id, MIN(valor)
FROM pedidos
GROUP BY cliente_id;
```

## Filtrar antes do agrupamento

```sql
SELECT cidade, COUNT(*)
FROM usuarios
WHERE ativo = TRUE
GROUP BY cidade;
```

## Filtrar depois do agrupamento

```sql
SELECT cidade, COUNT(*)
FROM usuarios
GROUP BY cidade
HAVING COUNT(*) > 10;
```

## Ordenar grupos

```sql
SELECT cidade, COUNT(*) AS total
FROM usuarios
GROUP BY cidade
ORDER BY total DESC;
```

## Agrupar por duas colunas

```sql
SELECT cidade, estado, COUNT(*)
FROM usuarios
GROUP BY cidade, estado;
```

---

# 🧭 MODELO MENTAL

Quando alguém pedir:

> "Quantos X existem por Y?"

pense:

```text
Quantos?
↓
COUNT()

Por quê?
↓
GROUP BY
```

Exemplo:

> "Quantos pedidos existem por cliente?"

```sql
SELECT
    cliente_id,
    COUNT(*) AS total_pedidos
FROM pedidos
GROUP BY cliente_id;
```

---

Quando alguém disser:

> "Qual o total de vendas por vendedor?"

```sql
SELECT
    vendedor_id,
    SUM(valor) AS total_vendas
FROM vendas
GROUP BY vendedor_id;
```

---

Quando disser:

> "Qual a média de salário por departamento?"

```sql
SELECT
    departamento_id,
    AVG(salario) AS salario_medio
FROM funcionarios
GROUP BY departamento_id;
```

---

Quando disser:

> "Quais departamentos possuem mais de 10 funcionários?"

```sql
SELECT
    departamento_id,
    COUNT(*) AS total_funcionarios
FROM funcionarios
GROUP BY departamento_id
HAVING COUNT(*) > 10;
```

---

# 🧠 FORMULA MENTAL

Uma boa forma de montar consultas com `GROUP BY` é:

```text
O QUE QUERO MEDIR?
        ↓
COUNT / SUM / AVG / MIN / MAX

POR QUAL CATEGORIA?
        ↓
GROUP BY

PRECISO FILTRAR LINHAS ANTES?
        ↓
WHERE

PRECISO FILTRAR OS GRUPOS?
        ↓
HAVING

QUERO ORDENAR?
        ↓
ORDER BY
```

Exemplo:

> "Quero saber quanto cada vendedor faturou, somente com vendas aprovadas, mostrando primeiro os maiores."

Transformamos em:

```text
Quanto?
↓
SUM(valor)

Cada vendedor?
↓
GROUP BY vendedor

Somente aprovadas?
↓
WHERE status = 'APROVADO'

Maiores primeiro?
↓
ORDER BY total DESC
```

SQL:

```sql
SELECT
    vendedor_id,
    SUM(valor) AS total
FROM vendas
WHERE status = 'APROVADO'
GROUP BY vendedor_id
ORDER BY total DESC;
```

---

# 🎯 O que você precisa dominar

Para considerar `GROUP BY` bem estudado:

-  Entender o conceito de agrupamento
    
-  Saber usar `GROUP BY`
    
-  `COUNT()`
    
-  `SUM()`
    
-  `AVG()`
    
-  `MIN()`
    
-  `MAX()`
    
-  `COUNT(DISTINCT ...)`
    
-  Agrupar por uma coluna
    
-  Agrupar por múltiplas colunas
    
-  `GROUP BY` + `WHERE`
    
-  `GROUP BY` + `HAVING`
    
-  `GROUP BY` + `ORDER BY`
    
-  `GROUP BY` + `JOIN`
    
-  `GROUP BY` + `CASE`
    
-  Agrupamentos por data
    
-  Entender `NULL` em agrupamentos
    
-  Diferenciar `COUNT(*)` de `COUNT(coluna)`
    
-  Diferenciar `GROUP BY` de `DISTINCT`
    
-  Saber por que colunas do `SELECT` precisam ser agrupadas ou agregadas
    
-  Entender a diferença entre `GROUP BY` e funções de janela
    
-  Montar consultas de relatório
    

---

# 🏆 REGRA DE OURO

> **GROUP BY = "Por qual categoria eu quero resumir meus dados?"**

Memorize:

```text
COUNT
↓
Quantos?

SUM
↓
Quanto no total?

AVG
↓
Qual a média?

MIN
↓
Qual o menor?

MAX
↓
Qual o maior?

GROUP BY
↓
Por qual grupo?
```

E o fluxo:

```text
FROM
↓
WHERE
↓
GROUP BY
↓
HAVING
↓
SELECT
↓
ORDER BY
```

### Exemplo para decorar

```sql
SELECT
    cidade,
    COUNT(*) AS total
FROM usuarios
WHERE ativo = TRUE
GROUP BY cidade
HAVING COUNT(*) >= 10
ORDER BY total DESC;
```

Leia como uma frase:

> **"Pegue os usuários ativos, agrupe por cidade, conte quantos existem em cada cidade, mostre apenas cidades com 10 ou mais usuários e ordene da maior para a menor."**