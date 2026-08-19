# 🔎 SELECT

> 🧠 **SELECT** é o principal comando utilizado para **consultar dados em um banco de dados**.
> 
> Diferente dos comandos `INSERT`, `UPDATE` e `DELETE`, o `SELECT` normalmente é utilizado para **ler e analisar informações sem alterar os registros**.

---

# 📌 O que é SELECT?

O `SELECT` faz parte da categoria:

```text
DQL — Data Query Language
```

Sua principal função é consultar informações armazenadas nas tabelas.

Sintaxe básica:

```sql
SELECT coluna1, coluna2
FROM tabela;
```

Exemplo:

```sql
SELECT nome, email
FROM usuarios;
```

Resultado:

```text
nome    | email
--------|-------------------
João    | joao@email.com
Maria   | maria@email.com
Carlos  | carlos@email.com
```

---

# 🧠 O conceito principal

Pense no `SELECT` assim:

```text
SELECT
  ↓
O que quero ver?

FROM
  ↓
De onde quero pegar?

WHERE
  ↓
Quais registros quero?

ORDER BY
  ↓
Em qual ordem?

GROUP BY
  ↓
Como quero agrupar?

HAVING
  ↓
Qual grupo quero filtrar?

LIMIT
  ↓
Quantos resultados quero?
```

Exemplo:

```sql
SELECT nome, email
FROM usuarios
WHERE ativo = TRUE
ORDER BY nome;
```

---

# 🧱 Sintaxe básica

```sql
SELECT coluna1, coluna2
FROM tabela;
```

Exemplo:

```sql
SELECT nome, idade
FROM usuarios;
```

Aqui:

```text
SELECT
  ↓
nome, idade

FROM
  ↓
usuarios
```

---

# ⭐ SELECT *

O `*` significa:

> "Todas as colunas."

Exemplo:

```sql
SELECT *
FROM usuarios;
```

Se a tabela possui:

```text
id
nome
email
idade
telefone
cidade
```

o resultado terá todas essas colunas.

---

# ⚠️ SELECT * é ruim?

Não necessariamente.

É muito útil para:

- aprender;
    
- testar consultas;
    
- inspeção rápida;
    
- descobrir o conteúdo de uma tabela.
    

Porém, em aplicações e consultas de produção, muitas vezes é melhor selecionar apenas as colunas necessárias.

Em vez de:

```sql
SELECT *
FROM usuarios;
```

prefira:

```sql
SELECT id, nome, email
FROM usuarios;
```

Isso deixa claro o que realmente será utilizado.

---

# 🎯 Selecionando uma coluna

```sql
SELECT nome
FROM usuarios;
```

Resultado:

```text
nome
------
João
Maria
Carlos
```

---

# 🎯 Selecionando várias colunas

```sql
SELECT id, nome, email
FROM usuarios;
```

Você pode escolher várias colunas separando-as por vírgula.

---

# 🚫 Selecionando nenhuma coluna?

O `SELECT` precisa de uma expressão válida.

Por exemplo:

```sql
SELECT;
```

é inválido.

Mas podemos consultar expressões:

```sql
SELECT 10 + 5;
```

Resultado:

```text
15
```

Ou:

```sql
SELECT CURRENT_DATE;
```

---

# 🏷️ ALIAS — AS

Podemos alterar o nome que aparece no resultado usando `AS`.

Exemplo:

```sql
SELECT nome AS nome_completo
FROM usuarios;
```

Resultado:

```text
nome_completo
-------------
João
Maria
Carlos
```

---

# ✏️ Alias sem AS

Na maioria dos SGBDs também podemos escrever:

```sql
SELECT nome nome_completo
FROM usuarios;
```

Mas usar `AS` deixa a intenção mais clara:

```sql
SELECT nome AS nome_completo
FROM usuarios;
```

---

# 🧮 SELECT com cálculos

O `SELECT` pode realizar operações matemáticas.

Exemplo:

```sql
SELECT 10 + 5;
```

Resultado:

```text
15
```

Também podemos trabalhar com colunas:

```sql
SELECT preco, preco * 2 AS preco_dobro
FROM produtos;
```

Resultado:

```text
preco  | preco_dobro
-------|------------
50.00  | 100.00
100.00 | 200.00
```

---

# 🧮 Operadores matemáticos

Podemos usar:

```text
+
-
*
/
%
```

Exemplo:

```sql
SELECT
    preco,
    preco * 1.10 AS preco_com_aumento
FROM produtos;
```

Aqui estamos adicionando 10%.

---

# 🔀 WHERE

O `WHERE` é utilizado para **filtrar registros**.

Exemplo:

```sql
SELECT *
FROM usuarios
WHERE idade >= 18;
```

Agora somente usuários com idade maior ou igual a 18 serão retornados.

---

# 🎯 Comparações

Os principais operadores são:

```text
=
<>
!=
>
<
>=
<=
```

Exemplos:

```sql
SELECT *
FROM usuarios
WHERE idade = 18;
```

```sql
SELECT *
FROM usuarios
WHERE idade > 18;
```

```sql
SELECT *
FROM usuarios
WHERE idade <= 30;
```

---

# 🔗 AND

Usado quando queremos que **todas as condições sejam verdadeiras**.

```sql
SELECT *
FROM usuarios
WHERE idade >= 18
  AND ativo = TRUE;
```

Significa:

```text
idade >= 18
      E
ativo = TRUE
```

---

# 🔀 OR

Usado quando basta uma das condições ser verdadeira.

```sql
SELECT *
FROM usuarios
WHERE cidade = 'BH'
   OR cidade = 'Contagem';
```

---

# 🚫 NOT

Inverte uma condição.

```sql
SELECT *
FROM usuarios
WHERE NOT ativo;
```

Também podemos:

```sql
SELECT *
FROM usuarios
WHERE NOT cidade = 'BH';
```

---

# 🧠 Ordem de avaliação de AND e OR

Isso é importante.

Considere:

```sql
SELECT *
FROM usuarios
WHERE cidade = 'BH'
   OR cidade = 'Contagem'
   AND ativo = TRUE;
```

O `AND` possui precedência maior que `OR`.

Para deixar a intenção explícita, use parênteses:

```sql
SELECT *
FROM usuarios
WHERE (cidade = 'BH' OR cidade = 'Contagem')
  AND ativo = TRUE;
```

---

# 📋 IN

`IN` facilita a consulta quando temos vários valores possíveis.

Em vez de:

```sql
SELECT *
FROM usuarios
WHERE cidade = 'BH'
   OR cidade = 'Contagem'
   OR cidade = 'Betim';
```

podemos escrever:

```sql
SELECT *
FROM usuarios
WHERE cidade IN ('BH', 'Contagem', 'Betim');
```

Muito mais legível.

---

# 🚫 NOT IN

Para excluir uma lista:

```sql
SELECT *
FROM usuarios
WHERE cidade NOT IN ('BH', 'Contagem');
```

> ⚠️ `NULL` pode gerar resultados inesperados com `NOT IN`. Para trabalhar com valores nulos, prefira entender o uso de `IS NULL` e `IS NOT NULL`.

---

# 📏 BETWEEN

Utilizado para procurar valores dentro de um intervalo.

```sql
SELECT *
FROM usuarios
WHERE idade BETWEEN 18 AND 30;
```

Normalmente o intervalo inclui os limites:

```text
18 ✅
19 ✅
...
30 ✅
```

---

# 🔎 LIKE

Usado para procurar padrões em textos.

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
```

---

# 🧩 Curingas do LIKE

## `%`

Representa uma sequência de caracteres.

```sql
LIKE 'Jo%'
```

Pode significar:

```text
João
José
Jonas
```

---

## `_`

Representa um único caractere.

```sql
LIKE 'J_o'
```

Pode encontrar valores com o padrão:

```text
J + qualquer caractere + o
```

---

# 🔎 LIKE no começo

```sql
SELECT *
FROM usuarios
WHERE nome LIKE '%silva%';
```

Pode encontrar:

```text
João Silva
Ana Silva
Carlos da Silva
```

---

# ⚠️ LIKE e maiúsculas/minúsculas

O comportamento depende do SGBD e da configuração/collation.

No PostgreSQL, por exemplo, existe:

```sql
ILIKE
```

para comparação sem diferenciação de maiúsculas/minúsculas.

Exemplo:

```sql
SELECT *
FROM usuarios
WHERE nome ILIKE 'jo%';
```

---

# ❓ IS NULL

`NULL` não deve ser comparado usando:

```sql
= NULL
```

Use:

```sql
IS NULL
```

Exemplo:

```sql
SELECT *
FROM usuarios
WHERE telefone IS NULL;
```

---

# ❗ IS NOT NULL

Para encontrar valores que não são `NULL`:

```sql
SELECT *
FROM usuarios
WHERE telefone IS NOT NULL;
```

---

# 🧠 NULL não significa zero

Isso é extremamente importante.

```text
NULL → ausência de valor / valor desconhecido
0    → número zero
''   → texto vazio
```

São coisas diferentes.

---

# 🏷️ DISTINCT

`DISTINCT` remove duplicidades do resultado.

Imagine:

```text
cidade
------
BH
BH
Betim
Contagem
BH
```

Executando:

```sql
SELECT DISTINCT cidade
FROM usuarios;
```

Resultado:

```text
BH
Betim
Contagem
```

---

# 🔢 DISTINCT em várias colunas

```sql
SELECT DISTINCT cidade, estado
FROM usuarios;
```

Nesse caso, a combinação:

```text
cidade + estado
```

é considerada para encontrar duplicidades.

---

# ↕️ ORDER BY

Usado para ordenar os resultados.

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

---

# 🔼 ASC

Ordem crescente:

```text
A → Z
1 → 9
```

Exemplo:

```sql
ORDER BY idade ASC;
```

---

# 🔽 DESC

Ordem decrescente:

```text
Z → A
9 → 1
```

Exemplo:

```sql
ORDER BY idade DESC;
```

---

# 🎯 Ordenando por várias colunas

```sql
SELECT *
FROM usuarios
ORDER BY cidade ASC, nome ASC;
```

Primeiro:

```text
cidade
```

Depois, dentro de cada cidade:

```text
nome
```

---

# 🔢 ORDER BY usando posição

Alguns SGBDs permitem:

```sql
SELECT nome, idade
FROM usuarios
ORDER BY 2 DESC;
```

O `2` representa a segunda coluna do `SELECT`.

Embora funcione em muitos bancos, prefira:

```sql
ORDER BY idade DESC;
```

porque é mais claro e resistente a alterações na consulta.

---

# 🔢 LIMIT

Usado para limitar a quantidade de resultados.

Exemplo:

```sql
SELECT *
FROM usuarios
LIMIT 10;
```

Retorna no máximo 10 registros.

---

# 🐘 PostgreSQL / 🐬 MySQL

```sql
SELECT *
FROM usuarios
LIMIT 10;
```

---

# 🪟 SQL Server

A sintaxe tradicional utiliza:

```sql
SELECT TOP 10 *
FROM usuarios;
```

Por exemplo:

```sql
SELECT TOP 10 *
FROM usuarios
ORDER BY idade DESC;
```

---

# 📄 OFFSET

Permite pular uma quantidade de registros.

Exemplo:

```sql
SELECT *
FROM usuarios
ORDER BY id
LIMIT 10 OFFSET 20;
```

Significa aproximadamente:

```text
Pule 20
↓
Retorne os próximos 10
```

Isso é comum em paginação.

---

# 📊 Paginação

Um padrão:

```sql
SELECT *
FROM usuarios
ORDER BY id
LIMIT 10 OFFSET 0;
```

Página 1.

```sql
SELECT *
FROM usuarios
ORDER BY id
LIMIT 10 OFFSET 10;
```

Página 2.

```sql
SELECT *
FROM usuarios
ORDER BY id
LIMIT 10 OFFSET 20;
```

Página 3.

---

# 🧮 Funções de agregação

O `SELECT` pode utilizar funções que resumem dados.

Principais:

```text
COUNT()
SUM()
AVG()
MIN()
MAX()
```

---

# 🔢 COUNT

Conta registros.

```sql
SELECT COUNT(*)
FROM usuarios;
```

Resultado:

```text
COUNT
-----
150
```

---

# 🔢 COUNT por coluna

```sql
SELECT COUNT(email)
FROM usuarios;
```

Aqui o comportamento relacionado a `NULL` é importante: `COUNT(coluna)` conta valores não nulos da coluna.

Já:

```sql
COUNT(*)
```

conta as linhas.

---

# ➕ SUM

Soma valores.

```sql
SELECT SUM(preco)
FROM produtos;
```

---

# 📈 AVG

Calcula a média.

```sql
SELECT AVG(preco)
FROM produtos;
```

---

# ⬇️ MIN

Menor valor.

```sql
SELECT MIN(preco)
FROM produtos;
```

---

# ⬆️ MAX

Maior valor.

```sql
SELECT MAX(preco)
FROM produtos;
```

---

# 📊 GROUP BY

Agrupa registros.

Imagine:

```text
cidade
------
BH
BH
Betim
Betim
Betim
Contagem
```

Podemos fazer:

```sql
SELECT cidade, COUNT(*)
FROM usuarios
GROUP BY cidade;
```

Resultado:

```text
cidade    | count
----------|------
BH        | 2
Betim     | 3
Contagem  | 1
```

---

# 🧠 Como pensar no GROUP BY

```text
Dados individuais
       ↓
GROUP BY
       ↓
Grupos
       ↓
Função de agregação
       ↓
Resumo
```

Exemplo:

```sql
SELECT cidade, COUNT(*)
FROM usuarios
GROUP BY cidade;
```

---

# 🔎 HAVING

`HAVING` filtra **grupos**.

Exemplo:

```sql
SELECT cidade, COUNT(*)
FROM usuarios
GROUP BY cidade
HAVING COUNT(*) > 5;
```

Isso significa:

```text
Agrupe por cidade
       ↓
Conte usuários
       ↓
Mostre somente cidades
com mais de 5 usuários
```

---

# 🆚 WHERE x HAVING

Memorize:

```text
WHERE
↓
Filtra registros

HAVING
↓
Filtra grupos
```

Exemplo:

```sql
SELECT cidade, COUNT(*)
FROM usuarios
WHERE ativo = TRUE
GROUP BY cidade
HAVING COUNT(*) > 5;
```

Aqui:

```text
WHERE
→ filtra usuários ativos

GROUP BY
→ agrupa por cidade

HAVING
→ filtra cidades com mais de 5 usuários
```

---

# 🔗 JOIN

`SELECT` é utilizado junto com `JOIN` para consultar informações de várias tabelas.

Imagine:

```text
usuarios
│
├── id
└── nome

pedidos
│
├── id
└── usuario_id
```

Podemos consultar:

```sql
SELECT
    usuarios.nome,
    pedidos.id
FROM usuarios
INNER JOIN pedidos
    ON pedidos.usuario_id = usuarios.id;
```

---

# 🔗 INNER JOIN

Retorna registros que possuem correspondência nas duas tabelas.

```sql
SELECT
    u.nome,
    p.id
FROM usuarios u
INNER JOIN pedidos p
    ON p.usuario_id = u.id;
```

---

# ⬅️ LEFT JOIN

Retorna todos os registros da tabela da esquerda, mesmo sem correspondência.

```sql
SELECT
    u.nome,
    p.id
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id;
```

Isso permite encontrar usuários que não possuem pedidos.

```sql
SELECT u.nome
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id
WHERE p.id IS NULL;
```

---

# ➡️ RIGHT JOIN

Retorna todos os registros da tabela da direita.

```sql
SELECT
    u.nome,
    p.id
FROM usuarios u
RIGHT JOIN pedidos p
    ON p.usuario_id = u.id;
```

É menos utilizado por muitos desenvolvedores, porque a mesma lógica muitas vezes pode ser escrita usando `LEFT JOIN` invertendo as tabelas.

---

# 🔄 FULL OUTER JOIN

Quando suportado pelo SGBD:

```sql
SELECT
    u.nome,
    p.id
FROM usuarios u
FULL OUTER JOIN pedidos p
    ON p.usuario_id = u.id;
```

Retorna correspondências e também registros sem correspondência dos dois lados.

> ⚠️ MySQL, por exemplo, não oferece `FULL OUTER JOIN` diretamente como comando nativo.

---

# 🧩 CROSS JOIN

Cria combinações entre as linhas das duas tabelas.

```sql
SELECT *
FROM cores
CROSS JOIN tamanhos;
```

Se houver:

```text
3 cores
4 tamanhos
```

teremos:

```text
3 × 4 = 12 combinações
```

---

# 🧠 Alias em JOIN

Alias deixa consultas grandes muito mais fáceis de ler.

Em vez de:

```sql
SELECT
    usuarios.nome,
    pedidos.id
FROM usuarios
INNER JOIN pedidos
    ON pedidos.usuario_id = usuarios.id;
```

podemos escrever:

```sql
SELECT
    u.nome,
    p.id
FROM usuarios AS u
INNER JOIN pedidos AS p
    ON p.usuario_id = u.id;
```

---

# 🧩 CASE

O `SELECT` também pode criar lógica condicional.

Exemplo:

```sql
SELECT
    nome,
    idade,
    CASE
        WHEN idade >= 18 THEN 'Maior'
        ELSE 'Menor'
    END AS faixa
FROM usuarios;
```

Resultado:

```text
nome  | idade | faixa
------|-------|-------
João  | 25    | Maior
Pedro | 15    | Menor
```

---

# 🧮 Funções de texto

Podemos utilizar funções dentro do `SELECT`.

Exemplo:

```sql
SELECT UPPER(nome)
FROM usuarios;
```

Resultado:

```text
JOÃO
MARIA
CARLOS
```

Outro exemplo:

```sql
SELECT LOWER(email)
FROM usuarios;
```

---

# 📅 Funções de data

Exemplo:

```sql
SELECT CURRENT_DATE;
```

Ou:

```sql
SELECT CURRENT_TIMESTAMP;
```

O comportamento exato e as funções disponíveis variam conforme o SGBD.

---

# 🔗 CONCAT

Podemos juntar informações.

```sql
SELECT CONCAT(nome, ' - ', email)
FROM usuarios;
```

Resultado:

```text
João - joao@email.com
Maria - maria@email.com
```

---

# 🧠 COALESCE

Muito importante para trabalhar com `NULL`.

```sql
SELECT
    nome,
    COALESCE(telefone, 'Não informado') AS telefone
FROM usuarios;
```

Se:

```text
telefone = NULL
```

o resultado será:

```text
Não informado
```

---

# 🧩 Subquery

Podemos utilizar uma consulta dentro de outra.

Exemplo:

```sql
SELECT *
FROM produtos
WHERE preco > (
    SELECT AVG(preco)
    FROM produtos
);
```

Lógica:

```text
1. Calcula a média dos preços
          ↓
2. Busca produtos acima da média
```

---

# 🔗 EXISTS

Usado para verificar se existe algum registro relacionado.

```sql
SELECT *
FROM usuarios u
WHERE EXISTS (
    SELECT 1
    FROM pedidos p
    WHERE p.usuario_id = u.id
);
```

Isso retorna usuários que possuem pelo menos um pedido.

---

# 🚫 NOT EXISTS

```sql
SELECT *
FROM usuarios u
WHERE NOT EXISTS (
    SELECT 1
    FROM pedidos p
    WHERE p.usuario_id = u.id
);
```

Retorna usuários que não possuem pedidos.

---

# 🔀 UNION

Combina resultados de dois `SELECTs`.

```sql
SELECT nome
FROM clientes

UNION

SELECT nome
FROM fornecedores;
```

`UNION` normalmente elimina duplicidades.

---

# 🔀 UNION ALL

```sql
SELECT nome
FROM clientes

UNION ALL

SELECT nome
FROM fornecedores;
```

Mantém duplicidades.

---

# 🧠 UNION x UNION ALL

```text
UNION
↓
Combina
↓
Remove duplicados

UNION ALL
↓
Combina
↓
Mantém duplicados
```

`UNION ALL` normalmente exige menos trabalho porque não precisa eliminar duplicidades.

---

# 🧱 CTE — WITH

Consultas mais complexas podem utilizar `WITH`.

Exemplo:

```sql
WITH usuarios_ativos AS (
    SELECT *
    FROM usuarios
    WHERE ativo = TRUE
)
SELECT *
FROM usuarios_ativos;
```

Isso cria uma consulta temporária nomeada dentro da instrução.

---

# 🧠 Ordem lógica de execução do SELECT

Essa é uma das partes mais importantes para entender SQL.

Embora escrevamos:

```sql
SELECT
    ...
FROM
    ...
WHERE
    ...
GROUP BY
    ...
HAVING
    ...
ORDER BY
    ...
LIMIT
    ...
```

conceitualmente, o banco avalia a consulta em uma ordem lógica parecida com:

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

Memorize:

```text
FROM
JOIN
WHERE
GROUP BY
HAVING
SELECT
DISTINCT
ORDER BY
LIMIT
```

---

# 🔥 Exemplo utilizando quase tudo

```sql
SELECT
    u.cidade,
    COUNT(*) AS total_usuarios,
    AVG(u.idade) AS idade_media
FROM usuarios AS u
WHERE u.ativo = TRUE
GROUP BY u.cidade
HAVING COUNT(*) >= 5
ORDER BY total_usuarios DESC
LIMIT 10;
```

Lógica:

```text
FROM
↓
usuarios

WHERE
↓
somente usuários ativos

GROUP BY
↓
cidade

HAVING
↓
somente cidades com 5+ usuários

SELECT
↓
cidade
total
média

ORDER BY
↓
maior quantidade primeiro

LIMIT
↓
somente 10 resultados
```

---

# 🔎 SELECT DISTINCT + ORDER BY

Exemplo:

```sql
SELECT DISTINCT cidade
FROM usuarios
ORDER BY cidade;
```

Resultado:

```text
BH
Betim
Contagem
```

---

# 🧠 SELECT e NULL

Considere:

```text
id | nome  | telefone
---|-------|----------
1  | João  | 9999
2  | Maria | NULL
3  | Carlos| 8888
```

Consulta:

```sql
SELECT *
FROM usuarios
WHERE telefone IS NULL;
```

Resultado:

```text
Maria
```

Não faça:

```sql
WHERE telefone = NULL;
```

---

# ⚠️ SELECT e performance

Nem todo `SELECT` é eficiente.

Esta consulta:

```sql
SELECT *
FROM usuarios;
```

pode retornar milhões de linhas.

Em bancos grandes, isso pode ser pesado.

Preferível:

```sql
SELECT id, nome, email
FROM usuarios
WHERE ativo = TRUE
LIMIT 100;
```

---

# 🚀 INDEX e SELECT

Índices podem melhorar determinadas consultas.

Imagine:

```sql
SELECT *
FROM usuarios
WHERE email = 'joao@email.com';
```

Se `email` possuir um índice apropriado, o banco pode localizar os dados de forma mais eficiente.

Um índice não garante automaticamente uma consulta melhor: depende da cardinalidade, seletividade, tamanho da tabela, plano de execução e outros fatores.

---

# 🔍 EXPLAIN

Para analisar como o banco pretende executar uma consulta, podemos usar `EXPLAIN`.

Exemplo no PostgreSQL:

```sql
EXPLAIN
SELECT *
FROM usuarios
WHERE email = 'joao@email.com';
```

Isso ajuda a entender:

```text
Qual plano foi escolhido?
Existe índice?
Está fazendo seq scan?
Quanto custa a operação?
```

No PostgreSQL também existe:

```sql
EXPLAIN ANALYZE
SELECT *
FROM usuarios
WHERE email = 'joao@email.com';
```

`EXPLAIN ANALYZE` executa a consulta para mostrar informações reais da execução.

> ⚠️ Tenha cuidado em consultas que modificam dados, especialmente ao combinar análise com comandos destrutivos.

---

# 🧪 Exemplo de problema

Imagine:

```sql
SELECT *
FROM pedidos;
```

A tabela possui:

```text
20 milhões de registros
```

O banco pode precisar processar uma quantidade enorme de dados.

Talvez seja melhor:

```sql
SELECT id, usuario_id, valor
FROM pedidos
WHERE usuario_id = 10
ORDER BY id DESC
LIMIT 100;
```

A consulta ficou muito mais específica.

---

# 🎯 SELECT com WHERE + ORDER BY + LIMIT

Um padrão muito comum:

```sql
SELECT id, nome, email
FROM usuarios
WHERE ativo = TRUE
ORDER BY id DESC
LIMIT 20;
```

Significa:

```text
Selecione
↓
id, nome, email

De
↓
usuarios

Onde
↓
ativo = TRUE

Ordene
↓
id decrescente

Retorne
↓
20 registros
```

---

# 🧠 Perguntas rápidas

### SELECT altera os dados?

Normalmente, não.

O `SELECT` é utilizado para consulta.

---

### SELECT pertence a DDL?

❌ Não.

Normalmente é classificado como:

```text
DQL
```

---

### Posso selecionar apenas algumas colunas?

✅ Sim.

```sql
SELECT nome, email
FROM usuarios;
```

---

### O que significa `*`?

Todas as colunas da tabela/resultado correspondente.

```sql
SELECT *
FROM usuarios;
```

---

### Como filtrar registros?

Use:

```sql
WHERE
```

---

### Como ordenar?

Use:

```sql
ORDER BY
```

---

### Como remover duplicados?

Use:

```sql
DISTINCT
```

---

### Como limitar a quantidade?

Use:

```sql
LIMIT
```

ou, em SQL Server, frequentemente:

```sql
TOP
```

---

### Como procurar `NULL`?

Use:

```sql
IS NULL
```

ou:

```sql
IS NOT NULL
```

---

### WHERE ou HAVING?

```text
WHERE
↓
Filtra linhas

HAVING
↓
Filtra grupos
```

---

### Qual a diferença entre UNION e UNION ALL?

```text
UNION
→ remove duplicados

UNION ALL
→ mantém duplicados
```

---

# 📋 CHEAT SHEET

## Selecionar tudo

```sql
SELECT *
FROM usuarios;
```

## Selecionar colunas

```sql
SELECT id, nome, email
FROM usuarios;
```

## Filtrar

```sql
SELECT *
FROM usuarios
WHERE ativo = TRUE;
```

## Ordenar

```sql
SELECT *
FROM usuarios
ORDER BY nome ASC;
```

## Ordenar decrescente

```sql
SELECT *
FROM usuarios
ORDER BY id DESC;
```

## Limitar

```sql
SELECT *
FROM usuarios
LIMIT 10;
```

## Remover duplicados

```sql
SELECT DISTINCT cidade
FROM usuarios;
```

## Procurar intervalo

```sql
SELECT *
FROM usuarios
WHERE idade BETWEEN 18 AND 30;
```

## Procurar lista

```sql
SELECT *
FROM usuarios
WHERE cidade IN ('BH', 'Betim');
```

## Procurar texto

```sql
SELECT *
FROM usuarios
WHERE nome LIKE 'Jo%';
```

## Procurar NULL

```sql
SELECT *
FROM usuarios
WHERE telefone IS NULL;
```

## Contar

```sql
SELECT COUNT(*)
FROM usuarios;
```

## Somar

```sql
SELECT SUM(valor)
FROM pedidos;
```

## Média

```sql
SELECT AVG(valor)
FROM pedidos;
```

## Agrupar

```sql
SELECT cidade, COUNT(*)
FROM usuarios
GROUP BY cidade;
```

## Filtrar grupos

```sql
SELECT cidade, COUNT(*)
FROM usuarios
GROUP BY cidade
HAVING COUNT(*) > 5;
```

## JOIN

```sql
SELECT
    u.nome,
    p.id
FROM usuarios u
INNER JOIN pedidos p
    ON p.usuario_id = u.id;
```

---

# 🔥 EXEMPLO COMPLETO

```sql
SELECT
    u.id,
    u.nome,
    u.email,
    COUNT(p.id) AS total_pedidos,
    COALESCE(SUM(p.valor), 0) AS valor_total
FROM usuarios AS u
LEFT JOIN pedidos AS p
    ON p.usuario_id = u.id
WHERE u.ativo = TRUE
GROUP BY
    u.id,
    u.nome,
    u.email
HAVING COUNT(p.id) > 0
ORDER BY valor_total DESC
LIMIT 20;
```

Esse `SELECT` faz:

```text
1. Pega usuários
        ↓
2. Junta pedidos
        ↓
3. Considera usuários ativos
        ↓
4. Agrupa por usuário
        ↓
5. Conta pedidos
        ↓
6. Soma valores
        ↓
7. Mantém usuários com pedidos
        ↓
8. Ordena pelo maior valor
        ↓
9. Retorna os 20 primeiros
```

---

# 🧭 COMO CONSTRUIR UM SELECT

Quando receber uma pergunta como:

> "Quero o nome e o email dos usuários ativos."

Pense:

```text
O que quero?
↓
nome, email

De onde?
↓
usuarios

Qual condição?
↓
ativo = TRUE
```

Então:

```sql
SELECT nome, email
FROM usuarios
WHERE ativo = TRUE;
```

---

Outro exemplo:

> "Quero saber quantos usuários existem por cidade."

Pense:

```text
O que quero?
↓
cidade + COUNT

De onde?
↓
usuarios

Como separar?
↓
GROUP BY cidade
```

Então:

```sql
SELECT cidade, COUNT(*)
FROM usuarios
GROUP BY cidade;
```

---

Outro:

> "Quero as 10 maiores vendas."

Pense:

```text
O que quero?
↓
vendas

Como ordenar?
↓
valor DESC

Quantas?
↓
10
```

Então:

```sql
SELECT *
FROM vendas
ORDER BY valor DESC
LIMIT 10;
```

---

# 🧠 MODELO MENTAL

Antes de escrever qualquer `SELECT`, faça estas perguntas:

```text
1. O que quero retornar?
        ↓
2. De qual tabela?
        ↓
3. Preciso juntar outra tabela?
        ↓
4. Preciso filtrar?
        ↓
5. Preciso agrupar?
        ↓
6. Preciso filtrar grupos?
        ↓
7. Preciso ordenar?
        ↓
8. Preciso limitar?
```

Isso evita montar consultas aleatoriamente.

---

# 🎯 O que você precisa dominar

Para considerar `SELECT` bem estudado:

-  `SELECT`
    
-  `SELECT *`
    
-  Selecionar colunas específicas
    
-  `FROM`
    
-  `AS` / aliases
    
-  Cálculos no `SELECT`
    
-  `WHERE`
    
-  Operadores de comparação
    
-  `AND`
    
-  `OR`
    
-  `NOT`
    
-  `IN`
    
-  `NOT IN`
    
-  `BETWEEN`
    
-  `LIKE`
    
-  `IS NULL`
    
-  `IS NOT NULL`
    
-  `DISTINCT`
    
-  `ORDER BY`
    
-  `ASC`
    
-  `DESC`
    
-  `LIMIT`
    
-  `OFFSET`
    
-  `COUNT`
    
-  `SUM`
    
-  `AVG`
    
-  `MIN`
    
-  `MAX`
    
-  `GROUP BY`
    
-  `HAVING`
    
-  `INNER JOIN`
    
-  `LEFT JOIN`
    
-  `RIGHT JOIN`
    
-  `FULL OUTER JOIN`
    
-  `CROSS JOIN`
    
-  `CASE`
    
-  `COALESCE`
    
-  Subqueries
    
-  `EXISTS`
    
-  `NOT EXISTS`
    
-  `UNION`
    
-  `UNION ALL`
    
-  `WITH` / CTE
    
-  Ordem lógica de execução
    
-  `EXPLAIN`
    
-  Noções de índices e performance
    

---

# 🏆 REGRA DE OURO

> **SELECT responde à pergunta: "quais dados eu quero enxergar?"**

A estrutura mental principal é:

```text
SELECT
↓
O QUE?

FROM
↓
DE ONDE?

JOIN
↓
PRECISO DE OUTRA TABELA?

WHERE
↓
QUAIS REGISTROS?

GROUP BY
↓
COMO AGRUPAR?

HAVING
↓
QUAIS GRUPOS?

ORDER BY
↓
EM QUAL ORDEM?

LIMIT
↓
QUANTOS?
```

E memorize a ordem lógica:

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

> 💡 **Dica de estudo:** não tente decorar dezenas de consultas prontas. Aprenda a montar um `SELECT` perguntando primeiro **o que**, **de onde** e **quais condições**. Depois você adiciona `JOIN`, `GROUP BY`, `HAVING`, `ORDER BY` e `LIMIT` conforme a necessidade.