# ↕️ ORDER BY

> 🧠 **ORDER BY** é utilizado para **ordenar os registros retornados por uma consulta SQL**.
> 
> Ele pode organizar os resultados em ordem **crescente (`ASC`)** ou **decrescente (`DESC`)**.
> 
> O `ORDER BY` é uma das cláusulas mais importantes do `SELECT`, principalmente quando precisamos apresentar dados de forma organizada, encontrar maiores ou menores valores, criar rankings ou trabalhar com paginação.

---

# 📌 O que é ORDER BY?

A função principal do `ORDER BY` é determinar **em qual ordem os registros aparecerão no resultado**.

Exemplo:

```sql
SELECT *
FROM usuarios
ORDER BY nome;
```

Resultado:

```text
id | nome
---|-------
3  | Ana
2  | Carlos
1  | João
4  | Maria
```

O banco organizou os nomes alfabeticamente.

---

# 🧱 Sintaxe básica

```sql
SELECT colunas
FROM tabela
ORDER BY coluna;
```

Por padrão, quando `ASC` ou `DESC` não é informado, a ordenação normalmente é:

```text
ASC
```

Ou seja, crescente.

Mesmo assim, é uma boa prática escrever explicitamente quando a ordem for importante:

```sql
SELECT *
FROM usuarios
ORDER BY nome ASC;
```

---

# 🔼 ASC

`ASC` significa:

```text
ASCENDING
↓
Crescente
```

Exemplo:

```sql
SELECT *
FROM usuarios
ORDER BY idade ASC;
```

Para números:

```text
18
20
25
30
40
```

Para textos:

```text
Ana
Carlos
João
Maria
```

Para datas:

```text
2026-01-01
2026-02-01
2026-03-01
```

---

# 🔽 DESC

`DESC` significa:

```text
DESCENDING
↓
Decrescente
```

Exemplo:

```sql
SELECT *
FROM usuarios
ORDER BY idade DESC;
```

Resultado:

```text
40
30
25
20
18
```

Para textos:

```text
Maria
João
Carlos
Ana
```

---

# 🧠 ASC x DESC

Memorize:

```text
ASC
↓
menor → maior
A → Z
antigo → novo

DESC
↓
maior → menor
Z → A
novo → antigo
```

---

# 🔢 ORDER BY com números

Imagine:

```text
id | idade
---|------
1  | 25
2  | 40
3  | 18
4  | 30
```

### Crescente

```sql
SELECT *
FROM usuarios
ORDER BY idade ASC;
```

Resultado:

```text
18
25
30
40
```

### Decrescente

```sql
SELECT *
FROM usuarios
ORDER BY idade DESC;
```

Resultado:

```text
40
30
25
18
```

---

# 🔤 ORDER BY com textos

```sql
SELECT *
FROM usuarios
ORDER BY nome ASC;
```

Ordenação:

```text
Ana
Carlos
João
Maria
```

Ou:

```sql
SELECT *
FROM usuarios
ORDER BY nome DESC;
```

Resultado:

```text
Maria
João
Carlos
Ana
```

---

# 📅 ORDER BY com datas

```sql
SELECT *
FROM pedidos
ORDER BY data_pedido ASC;
```

Mostra os pedidos do mais antigo para o mais recente.

Para inverter:

```sql
SELECT *
FROM pedidos
ORDER BY data_pedido DESC;
```

Agora:

```text
mais recente
      ↓
mais antigo
```

---

# 💰 ORDER BY com preços

Muito utilizado em consultas de produtos.

### Menor preço primeiro

```sql
SELECT *
FROM produtos
ORDER BY preco ASC;
```

### Maior preço primeiro

```sql
SELECT *
FROM produtos
ORDER BY preco DESC;
```

---

# 🏆 Criando um ranking

Imagine uma tabela:

```text
jogadores

nome    | pontuacao
--------|----------
João    | 150
Maria   | 300
Carlos  | 200
Ana     | 500
```

Podemos criar um ranking:

```sql
SELECT nome, pontuacao
FROM jogadores
ORDER BY pontuacao DESC;
```

Resultado:

```text
Ana     | 500
Maria   | 300
Carlos  | 200
João    | 150
```

Aqui estamos dizendo:

> "Mostre primeiro quem possui a maior pontuação."

---

# 🥇 TOP 10

Uma combinação extremamente comum é:

```text
ORDER BY + LIMIT
```

Exemplo:

```sql
SELECT nome, pontuacao
FROM jogadores
ORDER BY pontuacao DESC
LIMIT 10;
```

Isso significa:

```text
1. Ordene da maior pontuação para a menor
2. Pegue apenas os 10 primeiros
```

---

# 🧠 Por que a ordem importa?

Compare:

```sql
SELECT *
FROM produtos
LIMIT 10;
```

com:

```sql
SELECT *
FROM produtos
ORDER BY preco DESC
LIMIT 10;
```

A primeira consulta significa apenas:

> "Me dê 10 registros."

A segunda significa:

> "Me dê os 10 produtos de maior preço."

Isso é muito importante.

---

# 🧩 ORDER BY com WHERE

Podemos combinar:

```sql
SELECT *
FROM usuarios
WHERE ativo = TRUE
ORDER BY nome ASC;
```

Lógica:

```text
FROM
↓
usuarios

WHERE
↓
somente usuários ativos

ORDER BY
↓
ordena os ativos por nome
```

---

# 🧩 ORDER BY com WHERE + LIMIT

Um padrão muito utilizado:

```sql
SELECT id, nome, idade
FROM usuarios
WHERE ativo = TRUE
ORDER BY idade DESC
LIMIT 10;
```

Significa:

```text
Pegue os usuários ativos
        ↓
Ordene pela maior idade
        ↓
Retorne somente 10
```

---

# 🔀 ORDER BY com várias colunas

Também podemos ordenar por mais de uma coluna.

Exemplo:

```sql
SELECT *
FROM usuarios
ORDER BY cidade ASC, nome ASC;
```

A prioridade é:

```text
1º cidade
2º nome
```

---

# 🧠 Como funciona a prioridade?

Imagine:

```text
id | nome   | cidade
---|--------|---------
1  | João   | BH
2  | Maria  | BH
3  | Carlos | Betim
4  | Ana    | Betim
5  | Pedro  | BH
```

Consulta:

```sql
SELECT *
FROM usuarios
ORDER BY cidade ASC, nome ASC;
```

Resultado:

```text
Ana    | Betim
Carlos | Betim
João   | BH
Maria  | BH
Pedro  | BH
```

Primeiro:

```text
cidade
```

Depois:

```text
nome
```

dentro de cada cidade.

---

# 🔀 Direções diferentes

Podemos usar uma direção diferente para cada coluna.

```sql
SELECT *
FROM usuarios
ORDER BY cidade ASC, idade DESC;
```

Significa:

```text
cidade → crescente
idade  → decrescente
```

Exemplo:

```text
BH      | 40
BH      | 30
BH      | 22
Betim   | 50
Betim   | 25
```

---

# 🧠 Regra de prioridade

Sempre leia da esquerda para a direita:

```sql
ORDER BY cidade ASC, idade DESC, nome ASC;
```

Prioridade:

```text
1º cidade
2º idade
3º nome
```

A próxima coluna só é usada para desempatar os valores anteriores.

---

# 🏷️ ORDER BY usando alias

Podemos ordenar pelo alias criado no `SELECT`.

Exemplo:

```sql
SELECT
    nome,
    idade * 12 AS idade_meses
FROM usuarios
ORDER BY idade_meses DESC;
```

Resultado:

```text
nome | idade_meses
-----|------------
João | 480
Maria| 360
Ana  | 264
```

Isso é bastante útil quando estamos ordenando por uma expressão.

---

# 🧮 ORDER BY com cálculos

Também podemos ordenar por uma expressão diretamente.

```sql
SELECT
    nome,
    preco,
    preco * quantidade AS total
FROM pedidos
ORDER BY preco * quantidade DESC;
```

Aqui o banco calcula:

```text
preço × quantidade
```

e usa o resultado para ordenar.

---

# 🧠 ORDER BY com função

Podemos utilizar funções:

```sql
SELECT nome
FROM usuarios
ORDER BY LENGTH(nome) DESC;
```

Isso organiza os nomes do maior para o menor em quantidade de caracteres.

> ⚠️ Funções disponíveis e comportamento podem variar conforme o SGBD.

---

# 🔢 ORDER BY pela posição da coluna

Alguns bancos permitem:

```sql
SELECT nome, idade
FROM usuarios
ORDER BY 2 DESC;
```

O `2` representa:

```text
segunda coluna do SELECT
```

Como o `SELECT` possui:

```text
1 → nome
2 → idade
```

então:

```sql
ORDER BY 2 DESC
```

ordena por `idade`.

---

# ⚠️ Por que evitar ORDER BY por posição?

Embora funcione em muitos SGBDs, geralmente é mais claro escrever:

```sql
ORDER BY idade DESC;
```

em vez de:

```sql
ORDER BY 2 DESC;
```

Imagine que alguém altere:

```sql
SELECT nome, idade
```

para:

```sql
SELECT email, nome, idade
```

Agora:

```sql
ORDER BY 2
```

passará a ordenar por `nome`, e não mais por `idade`.

Por isso:

```sql
ORDER BY idade DESC;
```

é mais legível e resistente a alterações.

---

# ❓ ORDER BY e NULL

Os valores `NULL` podem ter tratamento diferente entre SGBDs.

Imagine:

```text
idade
-----
20
30
NULL
40
```

Ao executar:

```sql
SELECT *
FROM usuarios
ORDER BY idade ASC;
```

a posição do `NULL` depende do SGBD.

---

# 🐘 PostgreSQL — NULLS FIRST / NULLS LAST

No PostgreSQL podemos controlar explicitamente:

```sql
SELECT *
FROM usuarios
ORDER BY idade ASC NULLS LAST;
```

Ou:

```sql
SELECT *
FROM usuarios
ORDER BY idade ASC NULLS FIRST;
```

Assim temos controle sobre a posição dos valores nulos.

---

# 🧠 NULLS FIRST

```sql
ORDER BY idade ASC NULLS FIRST;
```

Os `NULL` aparecem primeiro.

```text
NULL
NULL
18
20
30
40
```

---

# 🧠 NULLS LAST

```sql
ORDER BY idade ASC NULLS LAST;
```

Os `NULL` aparecem por último.

```text
18
20
30
40
NULL
NULL
```

---

# 🧩 ORDER BY com GROUP BY

Podemos ordenar resultados agrupados.

Exemplo:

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
Cria os grupos

COUNT
↓
Conta

ORDER BY
↓
Ordena o resultado
```

---

# 🧩 ORDER BY + GROUP BY + HAVING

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

Lógica:

```text
1. Pegue usuários
2. Filtre ativos
3. Agrupe por cidade
4. Mantenha cidades com 10+ usuários
5. Ordene da maior para menor quantidade
```

---

# 🔗 ORDER BY com JOIN

Também podemos ordenar resultados provenientes de várias tabelas.

```sql
SELECT
    u.nome,
    p.valor
FROM usuarios u
INNER JOIN pedidos p
    ON p.usuario_id = u.id
ORDER BY p.valor DESC;
```

Resultado:

```text
João   | 5000
Maria  | 3500
Carlos | 1200
Ana    | 800
```

---

# 🧩 ORDER BY usando coluna de outra tabela

Exemplo:

```sql
SELECT
    u.nome,
    p.valor
FROM usuarios u
INNER JOIN pedidos p
    ON p.usuario_id = u.id
ORDER BY p.valor DESC;
```

Podemos utilizar:

```text
u.nome
p.valor
```

para deixar explícita a origem da coluna.

---

# 🧠 ORDER BY e DISTINCT

Podemos combinar:

```sql
SELECT DISTINCT cidade
FROM usuarios
ORDER BY cidade ASC;
```

Resultado:

```text
BH
Betim
Contagem
```

---

# 🔢 ORDER BY e LIMIT

Essa combinação é extremamente importante.

### Os 5 maiores salários

```sql
SELECT nome, salario
FROM funcionarios
ORDER BY salario DESC
LIMIT 5;
```

### Os 5 menores salários

```sql
SELECT nome, salario
FROM funcionarios
ORDER BY salario ASC
LIMIT 5;
```

---

# 🏆 Maior valor

Uma forma simples:

```sql
SELECT *
FROM produtos
ORDER BY preco DESC
LIMIT 1;
```

Isso retorna o produto com maior preço.

---

# 🥉 Menor valor

```sql
SELECT *
FROM produtos
ORDER BY preco ASC
LIMIT 1;
```

---

# 🔥 Segundo maior valor

Podemos fazer:

```sql
SELECT *
FROM produtos
ORDER BY preco DESC
LIMIT 1 OFFSET 1;
```

Lógica:

```text
DESC
↓
maior primeiro

OFFSET 1
↓
pula o primeiro

LIMIT 1
↓
pega o próximo
```

> ⚠️ Isso encontra o segundo registro da ordenação, não necessariamente o segundo **valor distinto**. Para problemas de ranking com valores repetidos, pode ser melhor usar `DISTINCT`, funções de janela ou outra estratégia.

---

# 🏆 Ranking com valores repetidos

Imagine:

```text
nome  | pontos
------|-------
João  | 100
Maria | 90
Carlos| 90
Ana   | 80
```

Um simples:

```sql
ORDER BY pontos DESC;
```

produz:

```text
João
Maria
Carlos
Ana
```

Mas se você precisa de uma posição numérica:

```sql
SELECT
    nome,
    pontos,
    RANK() OVER (ORDER BY pontos DESC) AS posicao
FROM jogadores;
```

Resultado:

```text
nome   | pontos | posicao
-------|--------|--------
João   | 100    | 1
Maria  | 90     | 2
Carlos | 90     | 2
Ana    | 80     | 4
```

Aqui `ORDER BY` também aparece dentro de uma **função de janela**.

---

# 🧠 ORDER BY em funções de janela

Exemplo:

```sql
SELECT
    nome,
    salario,
    ROW_NUMBER() OVER (
        ORDER BY salario DESC
    ) AS ranking
FROM funcionarios;
```

Resultado:

```text
nome   | salario | ranking
-------|---------|--------
João   | 10000   | 1
Maria  | 8000    | 2
Carlos | 7000    | 3
Ana    | 5000    | 4
```

Existem várias funções:

```text
ROW_NUMBER()
RANK()
DENSE_RANK()
```

Cada uma trata empates de maneira diferente.

---

# 🧠 ORDER BY x RANK

Não confunda:

```sql
ORDER BY salario DESC
```

com:

```sql
RANK() OVER (ORDER BY salario DESC)
```

O primeiro:

```text
organiza o resultado
```

O segundo:

```text
calcula uma posição/ranking
```

Podemos usar ambos:

```sql
SELECT
    nome,
    salario,
    RANK() OVER (ORDER BY salario DESC) AS ranking
FROM funcionarios
ORDER BY salario DESC;
```

---

# 📄 ORDER BY + OFFSET para paginação

Um exemplo:

```sql
SELECT id, nome
FROM usuarios
ORDER BY id
LIMIT 20 OFFSET 0;
```

Página 1.

```sql
SELECT id, nome
FROM usuarios
ORDER BY id
LIMIT 20 OFFSET 20;
```

Página 2.

```sql
SELECT id, nome
FROM usuarios
ORDER BY id
LIMIT 20 OFFSET 40;
```

Página 3.

---

# ⚠️ Paginação sem ORDER BY

Evite:

```sql
SELECT *
FROM usuarios
LIMIT 20 OFFSET 20;
```

Sem uma ordenação explícita, não existe garantia geral de uma ordem estável dos registros.

Prefira:

```sql
SELECT *
FROM usuarios
ORDER BY id
LIMIT 20 OFFSET 20;
```

Assim existe um critério claro para definir a sequência dos registros.

---

# 🚀 ORDER BY e performance

Ordenar dados pode ser uma operação custosa, especialmente em tabelas grandes.

Exemplo:

```sql
SELECT *
FROM pedidos
ORDER BY valor DESC;
```

Se milhões de linhas precisarem ser ordenadas, isso pode consumir:

```text
CPU
Memória
I/O
Tempo
```

Um índice apropriado pode ajudar em determinados padrões de consulta.

---

# 🔍 Índices e ORDER BY

Imagine:

```sql
SELECT *
FROM usuarios
WHERE ativo = TRUE
ORDER BY criado_em DESC
LIMIT 20;
```

Dependendo da tabela e do SGBD, um índice apropriado pode ajudar o banco a localizar os registros já em uma ordem útil.

Por exemplo, um índice pode envolver:

```text
ativo
criado_em
```

Mas a melhor estrutura depende da consulta real, da seletividade e do plano de execução.

Use:

```sql
EXPLAIN
```

para investigar.

---

# 🧠 ORDER BY e índice não são sinônimos

Criar um índice em:

```sql
criado_em
```

não significa automaticamente que:

```sql
ORDER BY criado_em
```

será sempre executado da maneira mais rápida.

O otimizador considera:

```text
tamanho da tabela
filtros
cardinalidade
seletividade
índices disponíveis
custo estimado
LIMIT
```

Por isso, não crie índices apenas porque existe um `ORDER BY`.

---

# 🔥 Exemplo realista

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

> "Os 20 pedidos aprovados de maior valor."

Consulta:

```sql
SELECT
    id,
    usuario_id,
    valor,
    criado_em
FROM pedidos
WHERE status = 'APROVADO'
ORDER BY valor DESC
LIMIT 20;
```

Lógica:

```text
FROM
↓
pedidos

WHERE
↓
somente APROVADO

ORDER BY
↓
maior valor primeiro

LIMIT
↓
20 registros
```

---

# 🔥 Exemplo com desempate

Imagine:

```text
nome | salario
-----|--------
João | 5000
Maria| 5000
Carlos|4000
Ana  | 3000
```

Podemos fazer:

```sql
SELECT nome, salario
FROM funcionarios
ORDER BY salario DESC, nome ASC;
```

Resultado:

```text
João
Maria
Carlos
Ana
```

O salário é a prioridade.

O nome funciona como critério de desempate.

---

# 🧠 Por que critérios de desempate são importantes?

Imagine:

```sql
SELECT *
FROM pedidos
ORDER BY valor DESC
LIMIT 10;
```

Existem 50 pedidos com:

```text
valor = 1000
```

Todos estão empatados.

Dependendo da consulta e do plano, a ordem desses registros empatados pode não ser estável.

Para tornar a ordenação mais determinística:

```sql
SELECT *
FROM pedidos
ORDER BY valor DESC, id ASC
LIMIT 10;
```

Agora:

```text
1º valor
2º id
```

O `id` funciona como critério de desempate.

---

# 🧠 ORDER BY e ordem lógica do SELECT

Uma consulta:

```sql
SELECT nome, idade
FROM usuarios
WHERE idade >= 18
ORDER BY idade DESC;
```

A ordem lógica geral é:

```text
FROM
↓
WHERE
↓
SELECT
↓
ORDER BY
```

Em uma consulta completa:

```text
FROM
↓
JOIN
↓
WHERE
↓
GROUP BY
↓
HAVING
↓
SELECT
↓
DISTINCT
↓
ORDER BY
↓
LIMIT
```

---

# 🚨 Erros comuns

## ❌ Confundir ASC e DESC

```sql
ORDER BY salario ASC;
```

significa:

```text
menor → maior
```

Já:

```sql
ORDER BY salario DESC;
```

significa:

```text
maior → menor
```

---

## ❌ Usar LIMIT sem ORDER BY

```sql
SELECT *
FROM usuarios
LIMIT 10;
```

Não significa:

> "Os 10 primeiros usuários por algum critério específico."

Não há uma ordem definida apenas porque os registros aparecem naquela sequência.

Prefira:

```sql
SELECT *
FROM usuarios
ORDER BY id
LIMIT 10;
```

---

## ❌ Ordenar pela coluna errada

Você quer:

> "Os produtos mais caros."

Mas escreve:

```sql
ORDER BY nome DESC;
```

Isso ordena pelo nome, não pelo preço.

Correto:

```sql
ORDER BY preco DESC;
```

---

## ❌ Esquecer o desempate

```sql
ORDER BY salario DESC;
```

Pode deixar empates sem ordem determinística.

Uma alternativa:

```sql
ORDER BY salario DESC, id ASC;
```

---

## ❌ Usar posição da coluna sem necessidade

Evite:

```sql
ORDER BY 2 DESC;
```

Prefira:

```sql
ORDER BY salario DESC;
```

---

# 🧪 Exemplo completo

Tabela:

```text
funcionarios

id | nome   | setor       | salario | ativo
---|--------|-------------|---------|------
1  | João   | TI          | 7000    | true
2  | Maria  | RH          | 5000    | true
3  | Carlos | TI          | 8500    | true
4  | Ana    | Financeiro  | 6000    | false
5  | Pedro  | TI          | 7000    | true
```

Consulta:

```sql
SELECT
    id,
    nome,
    salario
FROM funcionarios
WHERE ativo = TRUE
ORDER BY salario DESC, nome ASC
LIMIT 3;
```

Resultado:

```text
id | nome   | salario
---|--------|--------
3  | Carlos | 8500
1  | João   | 7000
5  | Pedro  | 7000
```

Observe:

```text
WHERE
↓
remove Ana

ORDER BY salario DESC
↓
maior salário primeiro

nome ASC
↓
desempata os salários iguais

LIMIT 3
↓
traz somente três
```

---

# 📋 CHEAT SHEET

## Crescente

```sql
SELECT *
FROM usuarios
ORDER BY nome ASC;
```

## Decrescente

```sql
SELECT *
FROM usuarios
ORDER BY nome DESC;
```

## Por números

```sql
SELECT *
FROM produtos
ORDER BY preco DESC;
```

## Por datas

```sql
SELECT *
FROM pedidos
ORDER BY criado_em DESC;
```

## Várias colunas

```sql
SELECT *
FROM usuarios
ORDER BY cidade ASC, nome ASC;
```

## Critério de desempate

```sql
SELECT *
FROM funcionarios
ORDER BY salario DESC, id ASC;
```

## Com WHERE

```sql
SELECT *
FROM usuarios
WHERE ativo = TRUE
ORDER BY nome ASC;
```

## Com LIMIT

```sql
SELECT *
FROM produtos
ORDER BY preco DESC
LIMIT 10;
```

## Com GROUP BY

```sql
SELECT cidade, COUNT(*) AS total
FROM usuarios
GROUP BY cidade
ORDER BY total DESC;
```

## PostgreSQL — NULL primeiro

```sql
SELECT *
FROM usuarios
ORDER BY idade ASC NULLS FIRST;
```

## PostgreSQL — NULL por último

```sql
SELECT *
FROM usuarios
ORDER BY idade ASC NULLS LAST;
```

---

# 🧭 MODELO MENTAL

Quando receber uma tarefa como:

> "Quero os usuários mais velhos."

Pense:

```text
O que quero?
↓
usuários

Como ordenar?
↓
idade

Qual direção?
↓
DESC
```

Então:

```sql
SELECT *
FROM usuarios
ORDER BY idade DESC;
```

---

Para:

> "Quero os produtos mais baratos."

```sql
SELECT *
FROM produtos
ORDER BY preco ASC;
```

---

Para:

> "Quero os 10 produtos mais caros."

```sql
SELECT *
FROM produtos
ORDER BY preco DESC
LIMIT 10;
```

---

Para:

> "Quero os funcionários ativos, ordenados pelo maior salário."

```sql
SELECT *
FROM funcionarios
WHERE ativo = TRUE
ORDER BY salario DESC;
```

---

# 🎯 O que você precisa dominar

Para considerar `ORDER BY` bem estudado:

-  Entender o propósito do `ORDER BY`
    
-  `ASC`
    
-  `DESC`
    
-  Ordenação numérica
    
-  Ordenação textual
    
-  Ordenação por datas
    
-  Ordenação por várias colunas
    
-  Critérios de desempate
    
-  `ORDER BY` + `WHERE`
    
-  `ORDER BY` + `GROUP BY`
    
-  `ORDER BY` + `HAVING`
    
-  `ORDER BY` + `LIMIT`
    
-  `ORDER BY` + `OFFSET`
    
-  Ordenar por alias
    
-  Ordenar por expressão
    
-  Ordenar por função
    
-  Entender `NULL`
    
-  `NULLS FIRST`
    
-  `NULLS LAST`
    
-  Entender `ORDER BY` em funções de janela
    
-  `ROW_NUMBER()`
    
-  `RANK()`
    
-  `DENSE_RANK()`
    
-  Noções de índice
    
-  Noções de `EXPLAIN`
    
-  Entender por que paginação deve ter uma ordenação definida
    

---

# 🏆 REGRA DE OURO

> **ORDER BY = "Em qual ordem eu quero receber os resultados?"**

Memorize:

```text
ASC
↓
crescente
menor → maior
A → Z
antigo → novo

DESC
↓
decrescente
maior → menor
Z → A
novo → antigo
```

A estrutura mais importante:

```sql
SELECT colunas
FROM tabela
WHERE condição
ORDER BY coluna ASC|DESC
LIMIT quantidade;
```

E quando existirem empates:

```sql
ORDER BY valor DESC, id ASC;
```

> 💡 **Dica de estudo:** pratique `ORDER BY` junto com `WHERE` e `LIMIT`. Esses três comandos juntos aparecem o tempo todo em consultas reais e ajudam muito a entender como montar um `SELECT` de forma lógica.