# 📚 Dicionários em Python

> 🧠 **Dicionário (`dict`)** é uma estrutura de dados do Python utilizada para armazenar informações no formato **chave → valor** (_key → value_).

Diferentemente de uma lista, que utiliza **índices numéricos**, o dicionário permite acessar um valor através de uma **chave** definida por você.

---

# 1. O que é um Dicionário?

Um dicionário armazena dados no formato:

```text
chave → valor
```

Por exemplo:

```python
usuario = {
    "nome": "João",
    "idade": 25,
    "cidade": "Itabirito"
}
```

Nesse exemplo:

|Chave|Valor|
|---|---|
|`"nome"`|`"João"`|
|`"idade"`|`25`|
|`"cidade"`|`"Itabirito"`|

Podemos visualizar o dicionário assim:

```text
usuario
│
├── "nome"   → "João"
├── "idade"  → 25
└── "cidade" → "Itabirito"
```

---

# 2. Sintaxe

A estrutura básica de um dicionário é:

```python
dicionario = {
    chave: valor,
    chave: valor,
    chave: valor
}
```

Exemplo:

```python
pessoa = {
    "nome": "Carlos",
    "idade": 30,
    "profissao": "Analista"
}
```

As chaves e os valores são separados por:

```python
:
```

E os diferentes pares são separados por:

```python
,
```

---

# 3. Criando um Dicionário

Podemos criar um dicionário vazio:

```python
dados = {}
```

Ou:

```python
dados = dict()
```

Depois podemos adicionar informações.

```python
dados["nome"] = "João"
dados["idade"] = 25
```

Resultado:

```python
print(dados)
```

```text
{'nome': 'João', 'idade': 25}
```

---

# 4. Acessando valores

Para acessar um valor, utilizamos sua chave:

```python
usuario = {
    "nome": "João",
    "idade": 25
}

print(usuario["nome"])
```

Saída:

```text
João
```

Outro exemplo:

```python
print(usuario["idade"])
```

Saída:

```text
25
```

> 💡 Pense na chave como uma "etiqueta" que identifica o valor.

---

# 5. Dicionário x Lista

Essa diferença é muito importante.

## Lista

Uma lista utiliza índices:

```python
usuarios = ["João", "Maria", "Carlos"]

print(usuarios[0])
```

Resultado:

```text
João
```

O acesso acontece através do índice:

```text
0 → João
1 → Maria
2 → Carlos
```

---

## Dicionário

Um dicionário utiliza chaves:

```python
usuario = {
    "nome": "João",
    "idade": 25
}

print(usuario["nome"])
```

Resultado:

```text
João
```

Aqui não precisamos saber uma posição numérica.

Utilizamos diretamente:

```python
"nome"
```

---

# 6. Chaves

As chaves são utilizadas para identificar os valores.

Exemplo:

```python
usuario = {
    "nome": "João",
    "idade": 25,
    "email": "joao@email.com"
}
```

As chaves são:

```text
nome
idade
email
```

Os valores são:

```text
João
25
joao@email.com
```

---

# 7. Regras para as chaves

As chaves de um dicionário precisam ser de tipos **hashable**.

Na prática, os tipos mais comuns são:

```python
str
int
float
bool
tuple
```

Exemplos:

```python
dados = {
    "nome": "João",
    10: "dez",
    True: "verdadeiro"
}
```

Também podemos utilizar uma tupla:

```python
dados = {
    (10, 20): "coordenada"
}
```

---

## ❌ Lista como chave

Não podemos utilizar uma lista como chave:

```python
dados = {
    [1, 2, 3]: "valores"
}
```

Isso gera:

```text
TypeError: unhashable type: 'list'
```

Isso acontece porque listas são mutáveis.

---

# 8. Valores podem ser de qualquer tipo

Os valores de um dicionário podem ser praticamente qualquer objeto Python.

Por exemplo:

```python
dados = {
    "nome": "João",
    "idade": 25,
    "ativo": True,
    "notas": [8, 9, 10],
    "endereco": {
        "cidade": "Itabirito",
        "estado": "MG"
    }
}
```

Podemos ter:

```text
String
Integer
Float
Boolean
Lista
Tupla
Outro dicionário
Objetos
```

---

# 9. Adicionando elementos

Podemos adicionar um novo par:

```python
usuario = {
    "nome": "João"
}

usuario["idade"] = 25
```

Agora:

```python
print(usuario)
```

Resultado:

```text
{'nome': 'João', 'idade': 25}
```

Outro exemplo:

```python
usuario["cidade"] = "Itabirito"
usuario["profissao"] = "Analista de Suporte"
```

---

# 10. Alterando valores

Se a chave já existir, podemos simplesmente atribuir um novo valor.

```python
usuario = {
    "nome": "João",
    "idade": 25
}

usuario["idade"] = 26
```

Agora:

```python
print(usuario)
```

Resultado:

```text
{'nome': 'João', 'idade': 26}
```

> ⚠️ A mesma sintaxe utilizada para adicionar um item também serve para alterar um item.

---

# 11. Verificando se uma chave existe

Podemos utilizar:

```python
in
```

Exemplo:

```python
usuario = {
    "nome": "João",
    "idade": 25
}

print("nome" in usuario)
```

Resultado:

```text
True
```

Outro exemplo:

```python
print("email" in usuario)
```

Resultado:

```text
False
```

---

# 12. Verificando se uma chave NÃO existe

Podemos utilizar:

```python
not in
```

Exemplo:

```python
if "email" not in usuario:
    print("Email não cadastrado")
```

---

# 13. Removendo elementos

Existem várias maneiras de remover elementos de um dicionário.

As principais são:

```python
del
pop()
popitem()
clear()
```

---

# 14. `del`

Remove uma chave específica.

```python
usuario = {
    "nome": "João",
    "idade": 25,
    "cidade": "Itabirito"
}

del usuario["cidade"]
```

Agora:

```python
print(usuario)
```

Resultado:

```text
{'nome': 'João', 'idade': 25}
```

> ⚠️ Se a chave não existir, `del` gera `KeyError`.

---

# 15. `pop()`

O método `pop()` remove uma chave e **retorna o valor removido**.

```python
usuario = {
    "nome": "João",
    "idade": 25
}

idade = usuario.pop("idade")

print(idade)
```

Resultado:

```text
25
```

O dicionário agora contém:

```python
{'nome': 'João'}
```

---

## `pop()` com valor padrão

Podemos fornecer um valor padrão caso a chave não exista:

```python
email = usuario.pop("email", None)
```

Nesse caso:

```text
Se existir → remove e retorna o valor
Se não existir → retorna None
```

Isso evita um `KeyError`.

---

# 16. `popitem()`

Remove e retorna o **último par chave → valor** inserido.

```python
usuario = {
    "nome": "João",
    "idade": 25,
    "cidade": "Itabirito"
}

item = usuario.popitem()

print(item)
```

Resultado:

```text
('cidade', 'Itabirito')
```

---

# 17. `clear()`

Remove todos os elementos:

```python
usuario = {
    "nome": "João",
    "idade": 25
}

usuario.clear()
```

Resultado:

```python
{}
```

O dicionário continua existindo, mas está vazio.

---

# 18. `len()`

Podemos descobrir quantos pares existem:

```python
usuario = {
    "nome": "João",
    "idade": 25,
    "cidade": "Itabirito"
}

print(len(usuario))
```

Resultado:

```text
3
```

---

# 19. `keys()`

Retorna uma visão contendo as chaves.

```python
usuario = {
    "nome": "João",
    "idade": 25,
    "cidade": "Itabirito"
}

print(usuario.keys())
```

Podemos converter para lista:

```python
print(list(usuario.keys()))
```

Resultado:

```text
['nome', 'idade', 'cidade']
```

---

# 20. `values()`

Retorna uma visão contendo os valores.

```python
print(usuario.values())
```

Podemos transformar em lista:

```python
print(list(usuario.values()))
```

Resultado:

```text
['João', 25, 'Itabirito']
```

---

# 21. `items()`

Retorna os pares:

```text
chave → valor
```

Exemplo:

```python
print(usuario.items())
```

Podemos converter para lista:

```python
print(list(usuario.items()))
```

Resultado:

```text
[
    ('nome', 'João'),
    ('idade', 25),
    ('cidade', 'Itabirito')
]
```

Cada elemento é uma tupla:

```python
("nome", "João")
```

---

# 22. Iterando sobre um dicionário

Podemos utilizar um `for`.

## Percorrendo as chaves

```python
usuario = {
    "nome": "João",
    "idade": 25,
    "cidade": "Itabirito"
}

for chave in usuario:
    print(chave)
```

Resultado:

```text
nome
idade
cidade
```

---

# 23. Percorrendo os valores

Podemos utilizar:

```python
values()
```

Exemplo:

```python
for valor in usuario.values():
    print(valor)
```

Resultado:

```text
João
25
Itabirito
```

---

# 24. Percorrendo chave e valor

Essa é uma das formas mais importantes de trabalhar com dicionários:

```python
for chave, valor in usuario.items():
    print(chave, valor)
```

Resultado:

```text
nome João
idade 25
cidade Itabirito
```

Podemos deixar mais organizado:

```python
for chave, valor in usuario.items():
    print(f"{chave}: {valor}")
```

Resultado:

```text
nome: João
idade: 25
cidade: Itabirito
```

---

# 25. `get()`

O método `get()` permite acessar um valor sem gerar erro caso a chave não exista.

Exemplo:

```python
usuario = {
    "nome": "João",
    "idade": 25
}

print(usuario.get("nome"))
```

Resultado:

```text
João
```

Se a chave não existir:

```python
print(usuario.get("email"))
```

Resultado:

```text
None
```

---

## `get()` com valor padrão

Podemos definir um valor padrão:

```python
email = usuario.get("email", "Não informado")

print(email)
```

Resultado:

```text
Não informado
```

Isso é muito útil quando trabalhamos com dados que podem estar incompletos.

---

# 26. Diferença entre `[]` e `get()`

Essa diferença é importante.

### Usando `[]`

```python
usuario["email"]
```

Se não existir:

```text
KeyError
```

### Usando `get()`

```python
usuario.get("email")
```

Se não existir:

```text
None
```

Podemos resumir:

```text
[]     → espera que a chave exista
get()  → permite que a chave não exista
```

---

# 27. `update()`

O método `update()` permite adicionar ou atualizar vários elementos.

```python
usuario = {
    "nome": "João"
}

usuario.update({
    "idade": 25,
    "cidade": "Itabirito"
})
```

Resultado:

```python
{
    "nome": "João",
    "idade": 25,
    "cidade": "Itabirito"
}
```

---

## Atualizando uma chave existente

```python
usuario.update({
    "idade": 26
})
```

Se `"idade"` já existir, seu valor será atualizado.

---

# 28. Copiando dicionários

Podemos utilizar:

```python
copy()
```

Exemplo:

```python
usuario = {
    "nome": "João",
    "idade": 25
}

novo_usuario = usuario.copy()
```

Agora temos dois dicionários independentes:

```text
usuario
novo_usuario
```

---

# 29. Cuidado com atribuição direta

Observe:

```python
usuario = {
    "nome": "João"
}

novo_usuario = usuario
```

Isso **não cria uma cópia independente**.

As duas variáveis apontam para o mesmo objeto.

```python
novo_usuario["nome"] = "Carlos"

print(usuario)
```

Resultado:

```text
{'nome': 'Carlos'}
```

Isso acontece porque:

```python
novo_usuario = usuario
```

apenas cria outra referência para o mesmo dicionário.

---

# 30. `copy()` x `=`

### Referência

```python
b = a
```

Ambos apontam para o mesmo objeto.

### Cópia

```python
b = a.copy()
```

Cria um novo dicionário.

---

# 31. Dicionários aninhados

Um dicionário pode conter outro dicionário.

Exemplo:

```python
usuarios = {
    "usuario1": {
        "nome": "João",
        "idade": 25
    },
    "usuario2": {
        "nome": "Maria",
        "idade": 30
    }
}
```

Aqui temos:

```text
usuarios
│
├── usuario1
│   ├── nome
│   └── idade
│
└── usuario2
    ├── nome
    └── idade
```

---

# 32. Acessando dicionários aninhados

Podemos acessar usando várias chaves:

```python
print(usuarios["usuario1"]["nome"])
```

Resultado:

```text
João
```

Outro exemplo:

```python
print(usuarios["usuario2"]["idade"])
```

Resultado:

```text
30
```

---

# 33. Alterando dados aninhados

Podemos alterar diretamente:

```python
usuarios["usuario1"]["idade"] = 26
```

Agora:

```python
print(usuarios["usuario1"])
```

Resultado:

```text
{'nome': 'João', 'idade': 26}
```

---

# 34. Listas dentro de dicionários

Também podemos armazenar listas.

```python
usuario = {
    "nome": "João",
    "linguagens": [
        "Python",
        "SQL",
        "Linux"
    ]
}
```

Podemos acessar:

```python
print(usuario["linguagens"])
```

Ou um item específico:

```python
print(usuario["linguagens"][0])
```

Resultado:

```text
Python
```

---

# 35. Dicionários dentro de listas

Também podemos fazer o contrário.

```python
usuarios = [
    {
        "nome": "João",
        "idade": 25
    },
    {
        "nome": "Maria",
        "idade": 30
    }
]
```

Agora temos uma lista contendo dicionários.

Podemos acessar:

```python
print(usuarios[0]["nome"])
```

Resultado:

```text
João
```

---

# 36. Percorrendo uma lista de dicionários

Essa estrutura é muito comum em programação.

```python
usuarios = [
    {
        "nome": "João",
        "idade": 25
    },
    {
        "nome": "Maria",
        "idade": 30
    },
    {
        "nome": "Carlos",
        "idade": 35
    }
]

for usuario in usuarios:
    print(usuario["nome"])
```

Resultado:

```text
João
Maria
Carlos
```

---

# 37. Dicionários e condições

Podemos utilizar dicionários com `if`.

```python
usuario = {
    "nome": "João",
    "idade": 25
}

if usuario["idade"] >= 18:
    print("Maior de idade")
```

Resultado:

```text
Maior de idade
```

---

# 38. Verificando uma chave antes de acessar

Uma forma segura:

```python
if "email" in usuario:
    print(usuario["email"])
else:
    print("Email não cadastrado")
```

---

# 39. Dicionários com `for` + `if`

Exemplo:

```python
usuarios = {
    "João": 25,
    "Maria": 17,
    "Carlos": 30
}

for nome, idade in usuarios.items():
    if idade >= 18:
        print(nome)
```

Resultado:

```text
João
Carlos
```

---

# 40. Dictionary Comprehension

Assim como listas possuem _list comprehension_, dicionários possuem:

```python
dictionary comprehension
```

Sintaxe:

```python
{chave: valor for item in iteravel}
```

Exemplo:

```python
quadrados = {
    numero: numero ** 2
    for numero in range(1, 6)
}
```

Resultado:

```python
{
    1: 1,
    2: 4,
    3: 9,
    4: 16,
    5: 25
}
```

---

# 41. Dictionary Comprehension com condição

Podemos utilizar `if`.

```python
numeros = range(1, 11)

pares = {
    numero: numero ** 2
    for numero in numeros
    if numero % 2 == 0
}
```

Resultado:

```python
{
    2: 4,
    4: 16,
    6: 36,
    8: 64,
    10: 100
}
```

---

# 42. Criando um dicionário a partir de duas listas

Podemos utilizar `zip()`.

```python
nomes = ["João", "Maria", "Carlos"]
idades = [25, 30, 35]

usuarios = dict(zip(nomes, idades))
```

Resultado:

```python
{
    "João": 25,
    "Maria": 30,
    "Carlos": 35
}
```

---

# 43. `fromkeys()`

O método `fromkeys()` cria um dicionário utilizando uma sequência de chaves.

```python
campos = ["nome", "idade", "email"]

usuario = dict.fromkeys(campos)
```

Resultado:

```python
{
    "nome": None,
    "idade": None,
    "email": None
}
```

Podemos definir um valor padrão:

```python
usuario = dict.fromkeys(campos, "Não informado")
```

Resultado:

```python
{
    "nome": "Não informado",
    "idade": "Não informado",
    "email": "Não informado"
}
```

---

# 44. Dicionários podem ter chaves únicas

Uma chave não pode existir duas vezes no mesmo dicionário.

Exemplo:

```python
usuario = {
    "nome": "João",
    "nome": "Carlos"
}
```

O resultado será:

```python
{
    "nome": "Carlos"
}
```

O segundo valor substitui o primeiro.

> ⚠️ Portanto, chaves devem ser tratadas como identificadores únicos dentro do dicionário.

---

# 45. Ordem dos elementos

Nas versões modernas do Python, os dicionários preservam a **ordem de inserção**.

Exemplo:

```python
dados = {}

dados["a"] = 1
dados["b"] = 2
dados["c"] = 3
```

Ao percorrer:

```python
for chave in dados:
    print(chave)
```

Teremos:

```text
a
b
c
```

A ordem corresponde à ordem em que as chaves foram inseridas.

---

# 46. `setdefault()`

O método `setdefault()` retorna o valor de uma chave.

Se a chave não existir, ele cria a chave com um valor padrão.

```python
usuario = {
    "nome": "João"
}

idade = usuario.setdefault("idade", 25)
```

Agora:

```python
print(usuario)
```

Resultado:

```python
{
    "nome": "João",
    "idade": 25
}
```

Se a chave já existir:

```python
usuario.setdefault("nome", "Carlos")
```

O valor não será substituído.

---

# 47. Dicionários como estruturas de dados

Dicionários são muito utilizados para representar informações estruturadas.

Por exemplo:

```python
produto = {
    "id": 101,
    "nome": "Teclado",
    "preco": 150.90,
    "estoque": 20,
    "disponivel": True
}
```

Isso é muito mais organizado do que criar várias variáveis:

```python
id_produto = 101
nome_produto = "Teclado"
preco_produto = 150.90
estoque_produto = 20
disponivel = True
```

---

# 48. Dicionários e JSON

Dicionários possuem uma relação muito próxima com **JSON**.

Exemplo Python:

```python
usuario = {
    "nome": "João",
    "idade": 25,
    "ativo": True
}
```

Uma estrutura JSON equivalente seria:

```json
{
    "nome": "João",
    "idade": 25,
    "ativo": true
}
```

Observe uma diferença:

Python:

```python
True
```

JSON:

```json
true
```

Python:

```python
None
```

JSON:

```json
null
```

Dicionários são extremamente comuns quando trabalhamos com:

- APIs
    
- JSON
    
- bancos de dados
    
- arquivos de configuração
    
- sistemas web
    
- automação
    
- integração entre sistemas
    

---

# 49. Exemplo prático — Cadastro de usuário

```python
usuario = {
    "nome": "João",
    "idade": 25,
    "email": "joao@email.com",
    "ativo": True
}

print(f"Nome: {usuario['nome']}")
print(f"Idade: {usuario['idade']}")
print(f"Email: {usuario['email']}")
print(f"Ativo: {usuario['ativo']}")
```

Resultado:

```text
Nome: João
Idade: 25
Email: joao@email.com
Ativo: True
```

---

# 50. Exemplo prático — Controle de estoque

```python
produto = {
    "nome": "Mouse",
    "preco": 80.00,
    "estoque": 10
}
```

Podemos verificar:

```python
if produto["estoque"] > 0:
    print("Produto disponível")
else:
    print("Produto indisponível")
```

Podemos diminuir o estoque:

```python
produto["estoque"] -= 1
```

Agora:

```python
print(produto["estoque"])
```

Resultado:

```text
9
```

---

# 51. Exemplo prático — Contagem de palavras

Dicionários são muito utilizados para contar ocorrências.

```python
palavras = ["python", "sql", "python", "linux", "sql", "python"]

contador = {}

for palavra in palavras:
    if palavra in contador:
        contador[palavra] += 1
    else:
        contador[palavra] = 1

print(contador)
```

Resultado:

```python
{
    "python": 3,
    "sql": 2,
    "linux": 1
}
```

---

# 52. Forma simplificada com `get()`

Podemos escrever:

```python
palavras = ["python", "sql", "python", "linux", "sql", "python"]

contador = {}

for palavra in palavras:
    contador[palavra] = contador.get(palavra, 0) + 1

print(contador)
```

Resultado:

```python
{
    "python": 3,
    "sql": 2,
    "linux": 1
}
```

Essa técnica é muito importante.

---

# 53. Exemplo — Encontrando o maior valor

```python
notas = {
    "João": 8,
    "Maria": 9,
    "Carlos": 7
}

maior = max(notas.values())

print(maior)
```

Resultado:

```text
9
```

Para descobrir quem possui a maior nota:

```python
aluno = max(notas, key=notas.get)

print(aluno)
```

Resultado:

```text
Maria
```

---

# 54. Exemplo — Filtrando dados

```python
usuarios = {
    "João": 25,
    "Maria": 17,
    "Carlos": 30,
    "Ana": 16
}

maiores = {
    nome: idade
    for nome, idade in usuarios.items()
    if idade >= 18
}
```

Resultado:

```python
{
    "João": 25,
    "Carlos": 30
}
```

---

# 55. Exemplo completo

```python
usuarios = [
    {
        "nome": "João",
        "idade": 25,
        "ativo": True
    },
    {
        "nome": "Maria",
        "idade": 17,
        "ativo": True
    },
    {
        "nome": "Carlos",
        "idade": 30,
        "ativo": False
    }
]

for usuario in usuarios:

    if usuario["ativo"] and usuario["idade"] >= 18:
        print(f"{usuario['nome']} está ativo e é maior de idade.")
```

Resultado:

```text
João está ativo e é maior de idade.
```

Esse exemplo combina:

```text
Lista
↓
Dicionários
↓
for
↓
if
↓
Operadores lógicos
↓
Acesso por chave
```

---

# 56. Métodos mais importantes

|Método|Função|
|---|---|
|`get()`|Obtém um valor com segurança|
|`keys()`|Retorna as chaves|
|`values()`|Retorna os valores|
|`items()`|Retorna chave e valor|
|`update()`|Adiciona ou atualiza dados|
|`pop()`|Remove uma chave específica|
|`popitem()`|Remove o último item|
|`clear()`|Remove tudo|
|`copy()`|Cria uma cópia|
|`setdefault()`|Obtém ou cria uma chave|
|`fromkeys()`|Cria dicionário a partir de chaves|

---

# 57. Operações essenciais

### Criar

```python
usuario = {}
```

### Adicionar

```python
usuario["nome"] = "João"
```

### Alterar

```python
usuario["nome"] = "Carlos"
```

### Acessar

```python
usuario["nome"]
```

### Acessar com segurança

```python
usuario.get("nome")
```

### Verificar existência

```python
"nome" in usuario
```

### Remover

```python
del usuario["nome"]
```

### Remover retornando o valor

```python
usuario.pop("nome")
```

### Percorrer

```python
for chave, valor in usuario.items():
    print(chave, valor)
```

---

# 58. Erros comuns

## ❌ Acessar uma chave inexistente

```python
usuario = {
    "nome": "João"
}

print(usuario["idade"])
```

Resultado:

```text
KeyError
```

### Melhor alternativa

```python
print(usuario.get("idade"))
```

---

## ❌ Usar lista como chave

```python
dados = {
    [1, 2]: "valor"
}
```

Resultado:

```text
TypeError
```

---

## ❌ Confundir chave com índice

Errado:

```python
usuario = {
    "nome": "João"
}

print(usuario[0])
```

Dicionários não são acessados dessa forma.

Correto:

```python
print(usuario["nome"])
```

---

# 59. Dicionário é mutável

Dicionários são objetos **mutáveis**.

Isso significa que podemos modificar seu conteúdo depois de criá-lo.

```python
usuario = {
    "nome": "João"
}

usuario["idade"] = 25
```

O objeto original foi alterado.

---

# 60. Dicionário é uma estrutura chave → valor

A ideia principal que você precisa guardar é:

```text
LISTA

índice → valor

0 → João
1 → Maria
2 → Carlos
```

Enquanto:

```text
DICIONÁRIO

chave → valor

nome → João
idade → 25
cidade → Itabirito
```

---

# 🧠 Resumo mental

Quando pensar em **dicionário**, pense:

```text
dict
 │
 ├── chave
 │    └── identifica o dado
 │
 └── valor
      └── informação armazenada
```

Exemplo:

```python
usuario = {
    "nome": "João",
    "idade": 25
}
```

Podemos interpretar como:

```text
"nome"  → "João"
"idade" → 25
```

---

# 📌 O que você precisa dominar

Antes de avançar, certifique-se de saber fazer:

-  Criar um dicionário
    
-  Criar um dicionário vazio
    
-  Adicionar elementos
    
-  Alterar elementos
    
-  Acessar valores
    
-  Usar `get()`
    
-  Verificar chaves com `in`
    
-  Remover com `del`
    
-  Remover com `pop()`
    
-  Usar `keys()`
    
-  Usar `values()`
    
-  Usar `items()`
    
-  Usar `update()`
    
-  Percorrer dicionários com `for`
    
-  Trabalhar com listas dentro de dicionários
    
-  Trabalhar com dicionários dentro de listas
    
-  Trabalhar com dicionários aninhados
    
-  Entender `copy()`
    
-  Utilizar Dictionary Comprehension
    
-  Entender a diferença entre `[]` e `get()`
    

---

# 🚀 Dicionário em uma frase

> **Dicionário é uma estrutura de dados mutável que armazena informações no formato `chave → valor`, permitindo acessar os dados através de identificadores em vez de índices numéricos.**

---

# 🔥 Exemplo final para fixação

```python
usuarios = {
    1: {
        "nome": "João",
        "idade": 25,
        "ativo": True
    },
    2: {
        "nome": "Maria",
        "idade": 30,
        "ativo": False
    }
}

for id_usuario, dados in usuarios.items():

    print(f"ID: {id_usuario}")
    print(f"Nome: {dados['nome']}")
    print(f"Idade: {dados['idade']}")

    if dados["ativo"]:
        print("Status: Ativo")
    else:
        print("Status: Inativo")

    print("---")
```

Esse exemplo reúne vários conceitos importantes:

```text
Dicionário
    ↓
Dicionário aninhado
    ↓
for
    ↓
items()
    ↓
Acesso por chave
    ↓
if / else
    ↓
Boolean
    ↓
f-string
```

> 🎯 **Se você dominar esse último exemplo e conseguir explicar cada linha, já terá uma boa base para trabalhar com dicionários em Python.**