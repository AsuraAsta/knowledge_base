# 🎯 WHERE

> 🧠 **WHERE** é utilizado para **filtrar registros** em uma consulta SQL.
> 
> Ele permite dizer ao banco **quais linhas devem ser consideradas** no resultado.
> 
> É um dos comandos mais importantes do SQL, porque praticamente toda consulta útil acaba precisando de algum tipo de filtro.

---

# 📌 O que é WHERE?

O `WHERE` é uma cláusula usada principalmente junto do `SELECT`, mas também aparece em:

```text
SELECT
UPDATE
DELETE
```

Exemplo:

```sql
SELECT *
FROM usuarios
WHERE idade >= 18;
```

A consulta pode ser lida assim:

```text
SELECT
↓
Quero consultar

FROM usuarios
↓
Na tabela usuarios

WHERE idade >= 18
↓
Somente quem tem 18 anos ou mais
```

---

# 🧠 Conceito principal

Pense no `WHERE` como um **filtro**.

Sem `WHERE`:

```sql
SELECT *
FROM usuarios;
```

Você pode retornar todos os registros.

Com `WHERE`:

```sql
SELECT *
FROM usuarios
WHERE ativo = TRUE;
```

Você retorna somente os registros que atendem à condição.

Visualmente:

```text
Tabela inteira
      ↓
    WHERE
      ↓
Filtra registros
      ↓
Resultado
```

---

# 🧱 Sintaxe básica

```sql
SELECT colunas
FROM tabela
WHERE condição;
```

Exemplo:

```sql
SELECT nome, idade
FROM usuarios
WHERE idade > 18;
```

---

# 🔎 Operadores de comparação

Os principais operadores usados com `WHERE` são:

```text
=
<>
!=
>
<
>=
<=
```

---

# ✅ Igual `=`

Usado para encontrar valores iguais.

```sql
SELECT *
FROM usuarios
WHERE cidade = 'Belo Horizonte';
```

Retorna apenas usuários cuja cidade seja exatamente:

```text
Belo Horizonte
```

---

# ❌ Diferente `<>`

Usado para encontrar valores diferentes.

```sql
SELECT *
FROM usuarios
WHERE cidade <> 'Belo Horizonte';
```

Pode ser lido como:

```text
cidade diferente de Belo Horizonte
```

---

# ❌ Diferente `!=`

Muitos SGBDs também aceitam:

```sql
SELECT *
FROM usuarios
WHERE cidade != 'Belo Horizonte';
```

Na prática:

```text
<> 
!=
```

são utilizados para representar "diferente" em muitos bancos.

Para SQL mais portável, `<>` é uma escolha tradicional.

---

# 🔼 Maior que `>`

```sql
SELECT *
FROM produtos
WHERE preco > 100;
```

Retorna produtos com preço acima de `100`.

---

# 🔽 Menor que `<`

```sql
SELECT *
FROM produtos
WHERE preco < 100;
```

---

# ⬆️ Maior ou igual `>=`

```sql
SELECT *
FROM usuarios
WHERE idade >= 18;
```

Inclui:

```text
18
19
20
...
```

---

# ⬇️ Menor ou igual `<=`

```sql
SELECT *
FROM usuarios
WHERE idade <= 30;
```

Inclui:

```text
30
29
28
...
```

---

# 🧠 Tabela rápida

|Operador|Significado|
|---|---|
|`=`|Igual|
|`<>`|Diferente|
|`!=`|Diferente|
|`>`|Maior que|
|`<`|Menor que|
|`>=`|Maior ou igual|
|`<=`|Menor ou igual|

---

# 🔗 WHERE + AND

`AND` significa:

> **Todas as condições precisam ser verdadeiras.**

Exemplo:

```sql
SELECT *
FROM usuarios
WHERE idade >= 18
  AND ativo = TRUE;
```

A pessoa precisa:

```text
idade >= 18
     E
ativo = TRUE
```

---

# 🧪 Exemplo

Tabela:

```text
id | nome  | idade | ativo
---|-------|-------|-------
1  | João  | 25    | true
2  | Maria | 17    | true
3  | Carlos| 30    | false
4  | Ana   | 22    | true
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

---

# 🔀 WHERE + OR

`OR` significa:

> **Pelo menos uma condição precisa ser verdadeira.**

Exemplo:

```sql
SELECT *
FROM usuarios
WHERE cidade = 'BH'
   OR cidade = 'Contagem';
```

Retorna usuários de:

```text
BH
OU
Contagem
```

---

# 🚨 AND x OR

Essa diferença é fundamental.

### AND

```text
A E B
```

As duas precisam ser verdadeiras.

### OR

```text
A OU B
```

Basta uma ser verdadeira.

---

# 🧠 Exemplo lógico

Considere:

```text
idade >= 18
ativo = TRUE
```

### AND

```sql
WHERE idade >= 18
  AND ativo = TRUE
```

Precisa atender às duas.

### OR

```sql
WHERE idade >= 18
   OR ativo = TRUE
```

Basta uma das condições.

---

# 🧩 Parênteses no WHERE

Parênteses são muito importantes quando misturamos `AND` e `OR`.

Considere:

```sql
SELECT *
FROM usuarios
WHERE cidade = 'BH'
   OR cidade = 'Contagem'
  AND ativo = TRUE;
```

O banco considera a precedência dos operadores.

Para deixar a intenção explícita:

```sql
SELECT *
FROM usuarios
WHERE (cidade = 'BH' OR cidade = 'Contagem')
  AND ativo = TRUE;
```

Isso significa:

```text
(BH OU Contagem)
       E
     ativo
```

### Regra prática

> Quando usar `AND` e `OR` juntos, use parênteses para deixar a lógica clara.

---

# 🚫 NOT

`NOT` inverte uma condição.

Exemplo:

```sql
SELECT *
FROM usuarios
WHERE NOT ativo = TRUE;
```

Também podemos escrever, dependendo da situação:

```sql
SELECT *
FROM usuarios
WHERE ativo = FALSE;
```

Em condições mais complexas:

```sql
SELECT *
FROM usuarios
WHERE NOT (idade >= 18);
```

---

# 📋 IN

Quando temos vários valores possíveis, `IN` deixa o `WHERE` muito mais limpo.

Em vez de:

```sql
SELECT *
FROM usuarios
WHERE cidade = 'BH'
   OR cidade = 'Betim'
   OR cidade = 'Contagem';
```

podemos usar:

```sql
SELECT *
FROM usuarios
WHERE cidade IN ('BH', 'Betim', 'Contagem');
```

---

# 🧠 Como interpretar IN

```sql
WHERE cidade IN ('BH', 'Betim', 'Contagem')
```

Leia:

```text
cidade está em:
BH
Betim
Contagem
```

É conceitualmente parecido com:

```sql
WHERE cidade = 'BH'
   OR cidade = 'Betim'
   OR cidade = 'Contagem'
```

---

# 🚫 NOT IN

Para excluir determinados valores:

```sql
SELECT *
FROM usuarios
WHERE cidade NOT IN ('BH', 'Betim');
```

Significa:

```text
cidade não está em BH ou Betim
```

> ⚠️ **Atenção:** `NULL` pode produzir resultados surpreendentes com `NOT IN`, por causa da lógica de três valores do SQL. Quando houver `NULL`, trate explicitamente com `IS NULL` / `IS NOT NULL`.

---

# 📏 BETWEEN

`BETWEEN` é utilizado para trabalhar com intervalos.

Exemplo:

```sql
SELECT *
FROM usuarios
WHERE idade BETWEEN 18 AND 30;
```

Normalmente:

```text
18 ✅
19 ✅
20 ✅
...
30 ✅
```

Os limites são incluídos.

---

# 🧠 BETWEEN x operadores

Isto:

```sql
WHERE idade BETWEEN 18 AND 30
```

equivale conceitualmente a:

```sql
WHERE idade >= 18
  AND idade <= 30
```

---

# 🔎 LIKE

`LIKE` permite filtrar texto com padrões.

Exemplo:

```sql
SELECT *
FROM usuarios
WHERE nome LIKE 'Jo%';
```

Pode retornar:

```text
João
José
Jonas
Jorge
```

---

# 🧩 Curinga `%`

O `%` representa uma sequência de caracteres.

### Começa com

```sql
WHERE nome LIKE 'Jo%'
```

Exemplos:

```text
João
José
Jonas
```

---

### Termina com

```sql
WHERE nome LIKE '%Silva';
```

Exemplos:

```text
João Silva
Ana Silva
Carlos Silva
```

---

### Contém

```sql
WHERE nome LIKE '%Silva%';
```

Pode encontrar:

```text
João Silva
Ana Silva
Carlos da Silva
Silvana
```

---

# 🔤 Curinga `_`

O `_` representa um único caractere.

Exemplo:

```sql
WHERE nome LIKE 'J_o';
```

O banco procura um padrão semelhante a:

```text
J + 1 caractere + o
```

---

# 🐘 ILIKE no PostgreSQL

No PostgreSQL existe:

```sql
ILIKE
```

que permite uma comparação de texto sem diferenciação entre maiúsculas e minúsculas.

Exemplo:

```sql
SELECT *
FROM usuarios
WHERE nome ILIKE 'jo%';
```

Pode encontrar nomes como:

```text
João
JOÃO
joana
Jorge
```

> ⚠️ `ILIKE` não é uma cláusula SQL universal. É específico do PostgreSQL e de alguns sistemas compatíveis.

---

# ❓ IS NULL

`NULL` representa ausência de valor ou valor desconhecido.

Não devemos fazer:

```sql
WHERE telefone = NULL;
```

O correto é:

```sql
WHERE telefone IS NULL;
```

---

# ❗ IS NOT NULL

Para buscar valores que não sejam `NULL`:

```sql
SELECT *
FROM usuarios
WHERE telefone IS NOT NULL;
```

---

# 🚨 Por que `= NULL` não funciona?

No SQL:

```text
NULL ≠ 0
NULL ≠ ''
NULL ≠ FALSE
```

E comparações comuns com `NULL` não produzem `TRUE` da maneira que se espera.

Por isso usamos:

```sql
IS NULL
```

e:

```sql
IS NOT NULL
```

---

# 🧠 WHERE e NULL

Imagine:

```text
id | nome  | telefone
---|-------|----------
1  | João  | 9999
2  | Maria | NULL
3  | Carlos| 8888
```

Para encontrar Maria:

```sql
SELECT *
FROM usuarios
WHERE telefone IS NULL;
```

Para encontrar João e Carlos:

```sql
SELECT *
FROM usuarios
WHERE telefone IS NOT NULL;
```

---

# 🧮 WHERE com datas

Podemos filtrar datas:

```sql
SELECT *
FROM pedidos
WHERE data_pedido = '2026-08-19';
```

Ou:

```sql
SELECT *
FROM pedidos
WHERE data_pedido >= '2026-01-01';
```

---

# 📅 Intervalo de datas com BETWEEN

```sql
SELECT *
FROM pedidos
WHERE data_pedido BETWEEN '2026-01-01' AND '2026-01-31';
```

> ⚠️ Com `TIMESTAMP`, tenha cuidado: usar `BETWEEN` com o final do dia pode excluir registros dependendo do horário armazenado.

Por exemplo, se `data_pedido` tiver horário, uma abordagem segura para um mês inteiro frequentemente é:

```sql
WHERE data_pedido >= '2026-01-01'
  AND data_pedido <  '2026-02-01'
```

Isso evita depender de um horário final como `23:59:59`.

---

# 🔢 WHERE com números

```sql
SELECT *
FROM produtos
WHERE preco >= 100;
```

Ou:

```sql
SELECT *
FROM produtos
WHERE estoque < 10;
```

---

# 📝 WHERE com texto

Strings normalmente são escritas entre aspas simples:

```sql
WHERE nome = 'João'
```

Não use aspas duplas como regra geral para valores:

```sql
WHERE nome = "João";
```

Em vários SGBDs, aspas duplas são utilizadas para identificadores.

Prefira:

```sql
WHERE nome = 'João';
```

---

# 🧩 WHERE + funções

Podemos utilizar funções dentro da condição.

Exemplo:

```sql
SELECT *
FROM usuarios
WHERE LENGTH(nome) > 10;
```

Ou:

```sql
SELECT *
FROM usuarios
WHERE UPPER(nome) = 'JOÃO';
```

> ⚠️ Aplicar funções sobre uma coluna pode afetar o uso de índices, dependendo do SGBD e da existência de índices adequados.

---

# 🧮 WHERE com cálculos

Também podemos utilizar expressões:

```sql
SELECT *
FROM produtos
WHERE preco * 1.10 > 100;
```

A condição será avaliada sobre o resultado da expressão.

---

# 🔗 WHERE com JOIN

O `WHERE` pode filtrar resultados depois de um `JOIN`.

Exemplo:

```sql
SELECT
    u.nome,
    p.valor
FROM usuarios u
INNER JOIN pedidos p
    ON p.usuario_id = u.id
WHERE p.valor > 500;
```

Aqui:

```text
JOIN
↓
Relaciona usuários e pedidos

WHERE
↓
Mantém apenas pedidos > 500
```

---

# ⚠️ WHERE x ON no JOIN

Esse assunto é muito importante.

Considere:

```sql
SELECT
    u.nome,
    p.valor
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id
WHERE p.valor > 500;
```

O `WHERE` pode eliminar as linhas onde `p.valor` é `NULL`, fazendo o resultado se comportar de maneira semelhante a um `INNER JOIN` em determinados casos.

Compare com:

```sql
SELECT
    u.nome,
    p.valor
FROM usuarios u
LEFT JOIN pedidos p
    ON p.usuario_id = u.id
   AND p.valor > 500;
```

Aqui a condição faz parte da regra do `JOIN`.

### Ideia principal

```text
ON
↓
Como as tabelas se relacionam

WHERE
↓
Quais resultados permanecem
```

Isso fica especialmente importante em `LEFT JOIN`.

---

# 🧠 WHERE no SELECT, UPDATE e DELETE

## SELECT

```sql
SELECT *
FROM usuarios
WHERE ativo = TRUE;
```

Consulta somente determinados registros.

---

## UPDATE

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE id = 10;
```

Modifica somente o usuário 10.

---

## DELETE

```sql
DELETE FROM usuarios
WHERE id = 10;
```

Remove somente o usuário 10.

---

# 🚨 WHERE em UPDATE

Um dos maiores riscos do SQL é esquecer o `WHERE`.

Veja:

```sql
UPDATE usuarios
SET ativo = FALSE;
```

Isso pode modificar **todos os registros**.

Já:

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE id = 10;
```

afeta somente o registro correspondente.

---

# 🚨 WHERE em DELETE

Mesmo problema:

```sql
DELETE FROM usuarios;
```

Remove todos os registros.

Enquanto:

```sql
DELETE FROM usuarios
WHERE id = 10;
```

remove somente um.

---

# 🛡️ Regra de segurança

Antes de executar:

```sql
UPDATE
DELETE
```

uma prática muito importante é testar primeiro o `WHERE` com `SELECT`.

Por exemplo:

```sql
SELECT *
FROM usuarios
WHERE cidade = 'BH';
```

Confira os registros.

Depois, se for realmente necessário:

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE cidade = 'BH';
```

Isso ajuda a evitar alterações acidentais.

---

# 🧠 WHERE não cria dados

O `WHERE` não cria, altera ou transforma registros por si só.

Ele apenas define:

```text
Quais registros serão considerados?
```

Exemplo:

```sql
SELECT *
FROM usuarios
WHERE idade >= 18;
```

O `WHERE` não altera:

```text
idade
nome
email
```

Ele apenas decide quais linhas entram no resultado.

---

# 🔥 Exemplo completo

Tabela:

```text
usuarios

id | nome   | idade | cidade | ativo
---|--------|-------|--------|-------
1  | João   | 25    | BH     | true
2  | Maria  | 17    | BH     | true
3  | Carlos | 30    | Betim  | false
4  | Ana    | 22    | BH     | true
5  | Pedro  | 40    | Contagem| true
```

Consulta:

```sql
SELECT nome, idade
FROM usuarios
WHERE idade >= 18
  AND cidade = 'BH'
  AND ativo = TRUE;
```

Resultado:

```text
nome | idade
-----|------
João | 25
Ana  | 22
```

---

# 🔥 Exemplo com OR

```sql
SELECT nome, cidade
FROM usuarios
WHERE cidade = 'BH'
   OR cidade = 'Betim';
```

Resultado:

```text
João   | BH
Maria  | BH
Carlos | Betim
Ana    | BH
```

---

# 🔥 Exemplo com IN

Mais limpo:

```sql
SELECT nome, cidade
FROM usuarios
WHERE cidade IN ('BH', 'Betim');
```

---

# 🔥 Exemplo com intervalo

```sql
SELECT nome, idade
FROM usuarios
WHERE idade BETWEEN 20 AND 30;
```

Resultado:

```text
João
Carlos
Ana
```

---

# 🔥 Exemplo com LIKE

```sql
SELECT nome
FROM usuarios
WHERE nome LIKE 'Jo%';
```

Resultado possível:

```text
João
José
Jonas
```

---

# 🔥 Exemplo com NULL

```sql
SELECT nome
FROM usuarios
WHERE telefone IS NULL;
```

Retorna somente usuários sem telefone informado.

---

# 🔥 Exemplo complexo

```sql
SELECT
    id,
    nome,
    idade,
    cidade,
    ativo
FROM usuarios
WHERE idade >= 18
  AND ativo = TRUE
  AND cidade IN ('BH', 'Betim', 'Contagem')
  AND nome LIKE 'J%'
ORDER BY idade DESC;
```

Lógica:

```text
idade >= 18
      ↓
ativo = TRUE
      ↓
cidade está na lista
      ↓
nome começa com J
      ↓
ordena por idade
```

---

# 🧠 Ordem lógica

Dentro de uma consulta maior:

```sql
SELECT
    nome
FROM usuarios
WHERE idade >= 18
ORDER BY nome;
```

A ideia lógica é:

```text
FROM
↓
Encontra a origem dos dados

WHERE
↓
Filtra as linhas

SELECT
↓
Escolhe o que será exibido

ORDER BY
↓
Ordena o resultado
```

De maneira geral, a ordem lógica completa do `SELECT` é:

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

# 🚨 WHERE e desempenho

Nem todo `WHERE` é igual em performance.

Compare:

```sql
SELECT *
FROM usuarios
WHERE email = 'joao@email.com';
```

com:

```sql
SELECT *
FROM usuarios
WHERE UPPER(email) = 'JOAO@EMAIL.COM';
```

Dependendo do banco e dos índices, aplicar uma função diretamente na coluna pode impedir o uso de um índice convencional.

Isso não significa que nunca devemos usar funções no `WHERE`, mas sim que devemos entender o impacto em consultas grandes.

---

# 🔍 WHERE e índices

Um índice pode ajudar consultas como:

```sql
SELECT *
FROM usuarios
WHERE email = 'joao@email.com';
```

se houver um índice apropriado em `email`.

Exemplo:

```sql
CREATE INDEX idx_usuarios_email
ON usuarios(email);
```

O banco então pode conseguir localizar os registros de forma mais eficiente.

> ⚠️ Índices também possuem custo de armazenamento e manutenção. Criar índice em toda coluna não é uma boa prática.

---

# 🧪 EXPLAIN

Podemos analisar o plano de execução de uma consulta.

No PostgreSQL:

```sql
EXPLAIN
SELECT *
FROM usuarios
WHERE email = 'joao@email.com';
```

Para medir a execução real:

```sql
EXPLAIN ANALYZE
SELECT *
FROM usuarios
WHERE email = 'joao@email.com';
```

Isso ajuda a entender:

```text
Existe índice?
Qual estratégia foi utilizada?
Quantas linhas foram examinadas?
Quanto tempo levou?
```

---

# 🧠 Erros comuns

## ❌ Esquecer aspas em texto

Errado:

```sql
WHERE nome = João;
```

Correto:

```sql
WHERE nome = 'João';
```

---

## ❌ Comparar NULL com `=`

Errado:

```sql
WHERE telefone = NULL;
```

Correto:

```sql
WHERE telefone IS NULL;
```

---

## ❌ Usar AND quando queria OR

Errado:

```sql
WHERE cidade = 'BH'
  AND cidade = 'Betim';
```

Um mesmo valor de `cidade` não pode ser simultaneamente `'BH'` e `'Betim'`.

Correto:

```sql
WHERE cidade = 'BH'
   OR cidade = 'Betim';
```

Ou:

```sql
WHERE cidade IN ('BH', 'Betim');
```

---

## ❌ Misturar AND e OR sem parênteses

Evite:

```sql
WHERE cidade = 'BH'
   OR cidade = 'Betim'
  AND ativo = TRUE;
```

Prefira:

```sql
WHERE (cidade = 'BH' OR cidade = 'Betim')
  AND ativo = TRUE;
```

---

## ❌ Usar `BETWEEN` sem entender os limites

Lembre:

```sql
BETWEEN 10 AND 20
```

inclui:

```text
10 ✅
20 ✅
```

---

## ❌ Esquecer que `%` muda completamente o LIKE

```sql
LIKE 'Jo%'
```

→ começa com `Jo`

```sql
LIKE '%Jo'
```

→ termina com `Jo`

```sql
LIKE '%Jo%'
```

→ contém `Jo`

---

# 🧩 Subquery dentro do WHERE

Podemos usar outra consulta dentro do filtro.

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
Calcula preço médio
       ↓
WHERE
       ↓
Seleciona preços acima da média
```

---

# 🔗 WHERE + EXISTS

Exemplo:

```sql
SELECT *
FROM usuarios u
WHERE EXISTS (
    SELECT 1
    FROM pedidos p
    WHERE p.usuario_id = u.id
);
```

Leia:

> "Mostre os usuários para os quais existe pelo menos um pedido."

---

# 🚫 WHERE + NOT EXISTS

```sql
SELECT *
FROM usuarios u
WHERE NOT EXISTS (
    SELECT 1
    FROM pedidos p
    WHERE p.usuario_id = u.id
);
```

Leia:

> "Mostre os usuários que não possuem pedidos."

---

# 📋 CHEAT SHEET

## Igual

```sql
WHERE idade = 18
```

## Diferente

```sql
WHERE idade <> 18
```

## Maior

```sql
WHERE idade > 18
```

## Menor

```sql
WHERE idade < 18
```

## Maior ou igual

```sql
WHERE idade >= 18
```

## Menor ou igual

```sql
WHERE idade <= 18
```

## E

```sql
WHERE idade >= 18
  AND ativo = TRUE
```

## OU

```sql
WHERE cidade = 'BH'
   OR cidade = 'Betim'
```

## Lista

```sql
WHERE cidade IN ('BH', 'Betim')
```

## Fora da lista

```sql
WHERE cidade NOT IN ('BH', 'Betim')
```

## Intervalo

```sql
WHERE idade BETWEEN 18 AND 30
```

## Texto começando com

```sql
WHERE nome LIKE 'Jo%'
```

## Texto contendo

```sql
WHERE nome LIKE '%Jo%'
```

## NULL

```sql
WHERE telefone IS NULL
```

## Não NULL

```sql
WHERE telefone IS NOT NULL
```

## Negação

```sql
WHERE NOT ativo
```

---

# 🧭 MODELO MENTAL

Quando precisar criar um `WHERE`, faça estas perguntas:

```text
1. Qual coluna quero filtrar?
          ↓
2. Qual condição?
          ↓
3. É igualdade?
   maior/menor?
   lista?
   intervalo?
   texto?
   NULL?
          ↓
4. Preciso de AND ou OR?
          ↓
5. Preciso de parênteses?
```

Exemplo:

> "Quero usuários ativos de BH ou Betim com mais de 18 anos."

Transformando em lógica:

```text
idade >= 18
       E
ativo = TRUE
       E
(BH OU Betim)
```

SQL:

```sql
SELECT *
FROM usuarios
WHERE idade >= 18
  AND ativo = TRUE
  AND cidade IN ('BH', 'Betim');
```

---

# 🎯 O que você precisa dominar

Para considerar `WHERE` bem estudado:

-  Entender para que serve o `WHERE`
    
-  `=`
    
-  `<>`
    
-  `!=`
    
-  `>`
    
-  `<`
    
-  `>=`
    
-  `<=`
    
-  `AND`
    
-  `OR`
    
-  `NOT`
    
-  Parênteses
    
-  `IN`
    
-  `NOT IN`
    
-  `BETWEEN`
    
-  `LIKE`
    
-  `%`
    
-  `_`
    
-  `IS NULL`
    
-  `IS NOT NULL`
    
-  Filtros com datas
    
-  Filtros numéricos
    
-  Filtros de texto
    
-  `WHERE` com `JOIN`
    
-  Diferença entre `ON` e `WHERE`
    
-  `WHERE` com `UPDATE`
    
-  `WHERE` com `DELETE`
    
-  Subqueries
    
-  `EXISTS`
    
-  `NOT EXISTS`
    
-  Relação entre `WHERE` e índices
    
-  Noções de `EXPLAIN`
    
-  Precedência entre `AND` e `OR`
    

---

# 🏆 REGRA DE OURO

> **WHERE = "quais registros eu quero?"**

Memorize:

```text
SELECT
↓
O QUE quero ver?

FROM
↓
DE ONDE vem?

WHERE
↓
QUAIS registros?

ORDER BY
↓
EM QUAL ORDEM?

LIMIT
↓
QUANTOS?
```

E principalmente:

```text
=       igual
<>      diferente
>       maior
<       menor
>=      maior ou igual
<=      menor ou igual

AND     E
OR      OU
NOT     NÃO

IN      dentro da lista
BETWEEN dentro do intervalo
LIKE    padrão de texto

IS NULL
IS NOT NULL
```

> 💡 **Dica de estudo:** quando estiver praticando `WHERE`, pegue uma tabela com bastante informação e tente escrever filtros do mais simples para o mais complexo: primeiro `=`, depois comparações, `AND/OR`, `IN`, `BETWEEN`, `LIKE`, `NULL` e, por fim, combinações com várias condições. Isso fixa muito melhor do que apenas decorar sintaxe.