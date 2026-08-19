# 🐍 Variáveis e Tipos de Dados em Python

## O que são variáveis?

Uma variável é um **espaço na memória utilizado para armazenar um valor**.

Podemos pensar em uma variável como uma **caixa com um nome**, onde guardamos uma informação.

Por exemplo:

```python
nome = "João"
idade = 25
altura = 1.75
```

Nesse exemplo:

- `nome` armazena `"João"`.
    
- `idade` armazena `25`.
    
- `altura` armazena `1.75`.
    

A variável permite que possamos **armazenar, acessar e modificar informações durante a execução do programa**.

---

# 📌 Criando uma variável

Em Python, não precisamos declarar previamente o tipo da variável.

Basta utilizar:

```python
nome = "João"
```

O símbolo `=` é utilizado para **atribuir um valor** à variável.

### Estrutura

```python
variavel = valor
```

Exemplos:

```python
nome = "João"
idade = 25
cidade = "Itabirito"
```

---

# 🔄 Alterando o valor de uma variável

Uma variável pode ter seu valor alterado durante a execução do programa.

```python
idade = 20

print(idade)

idade = 21

print(idade)
```

### Saída

```text
20
21
```

A variável `idade` inicialmente armazenava `20`.

Depois recebeu um novo valor:

```python
idade = 21
```

Agora ela armazena `21`.

---

# 🧠 Regras para nomes de variáveis

Existem algumas regras importantes para nomear variáveis em Python.

### ✅ Pode utilizar:

- Letras.
    
- Números.
    
- `_` (underscore).
    

Exemplos:

```python
nome = "João"
idade25 = 25
nome_completo = "João Palheiros"
```

### ❌ Não pode:

- Começar o nome com um número.
    
- Utilizar espaços.
    
- Utilizar palavras reservadas do Python.
    

Exemplo inválido:

```python
2nome = "João"
```

Também não devemos utilizar:

```python
nome completo = "João"
```

O correto seria:

```python
nome_completo = "João"
```

---

# 📚 Convenção para nomes de variáveis

Em Python, é comum utilizar o padrão **snake_case**.

Exemplo:

```python
nome_completo = "João Palheiros"
data_nascimento = "10/05/2000"
numero_telefone = "99999-9999"
```

Evite nomes pouco descritivos:

```python
x = 25
y = "João"
z = 1.75
```

Prefira:

```python
idade = 25
nome = "João"
altura = 1.75
```

> 💡 **Boa prática:** dê nomes que expliquem claramente o que a variável representa.

---

# 🧩 O que são tipos de dados?

Tipos de dados determinam **qual tipo de informação está sendo armazenada** em uma variável.

Python possui diversos tipos de dados.

Os principais são:

|Tipo|Nome|Exemplo|
|---|---|---|
|`str`|String|`"Python"`|
|`int`|Inteiro|`25`|
|`float`|Decimal|`1.75`|
|`bool`|Booleano|`True` / `False`|
|`list`|Lista|`[1, 2, 3]`|
|`tuple`|Tupla|`(1, 2, 3)`|
|`dict`|Dicionário|`{"nome": "João"}`|
|`set`|Conjunto|`{1, 2, 3}`|
|`None`|Ausência de valor|`None`|

---

# 🔤 `str` — String

`str` representa **textos**.

Os textos são escritos entre aspas simples ou duplas.

```python
nome = "João"
cidade = 'Itabirito'
linguagem = "Python"
```

Podemos verificar o tipo:

```python
print(type(nome))
```

### Saída

```text
<class 'str'>
```

---

# 🔢 `int` — Números inteiros

`int` representa números inteiros, sem casas decimais.

Exemplos:

```python
idade = 25
quantidade = 10
ano = 2026
numero = -5
```

Podemos verificar:

```python
print(type(idade))
```

### Saída

```text
<class 'int'>
```

---

# 🔢 `float` — Números decimais

`float` representa números que possuem casas decimais.

```python
altura = 1.75
peso = 80.5
temperatura = 25.8
```

Podemos verificar:

```python
print(type(altura))
```

### Saída

```text
<class 'float'>
```

> ⚠️ Em Python, utilizamos **ponto** para representar números decimais.
> 
> Correto:
> 
> ```python
> altura = 1.75
> ```
> 
> Incorreto:
> 
> ```python
> altura = 1,75
> ```

---

# ✅ `bool` — Booleano

O tipo `bool` representa apenas dois valores:

```python
True
False
```

Ou seja:

```text
True  → verdadeiro
False → falso
```

Exemplo:

```python
maior_de_idade = True
esta_chovendo = False
usuario_logado = True
```

Podemos utilizar valores booleanos em condicionais:

```python
usuario_logado = True

if usuario_logado:
    print("Usuário autenticado!")
```

### Saída

```text
Usuário autenticado!
```

---

# 📦 `list` — Lista

Uma lista é utilizada para armazenar **vários valores dentro de uma única variável**.

```python
frutas = ["maçã", "banana", "laranja"]
```

Uma lista pode armazenar diferentes tipos de dados:

```python
dados = ["João", 25, 1.75, True]
```

Podemos acessar os elementos utilizando seus índices.

```python
frutas = ["maçã", "banana", "laranja"]

print(frutas[0])
```

### Saída

```text
maçã
```

> 💡 Em Python, os índices começam em `0`.

Portanto:

```text
0 → maçã
1 → banana
2 → laranja
```

---

# 📦 `tuple` — Tupla

Uma tupla é semelhante a uma lista, porém seus valores **não podem ser alterados depois de criada**.

```python
coordenadas = (10, 20)
```

Podemos acessar seus valores:

```python
print(coordenadas[0])
```

### Saída

```text
10
```

Uma diferença importante:

```python
lista = [10, 20, 30]
```

pode ser modificada.

Já:

```python
tupla = (10, 20, 30)
```

não pode ter seus elementos alterados diretamente.

---

# 🗂️ `dict` — Dicionário

Um dicionário armazena informações no formato:

```text
chave → valor
```

Exemplo:

```python
pessoa = {
    "nome": "João",
    "idade": 25,
    "cidade": "Itabirito"
}
```

Podemos acessar um valor através da chave:

```python
print(pessoa["nome"])
```

### Saída

```text
João
```

Outro exemplo:

```python
print(pessoa["idade"])
```

### Saída

```text
25
```

---

# 🧩 `set` — Conjunto

Um `set` é uma coleção de valores **sem elementos duplicados**.

```python
numeros = {1, 2, 3, 4}
```

Se tentarmos adicionar valores repetidos:

```python
numeros = {1, 2, 2, 3, 3, 4}

print(numeros)
```

O Python manterá apenas os valores únicos.

### Resultado

```text
{1, 2, 3, 4}
```

---

# ⭕ `None` — Ausência de valor

`None` representa a **ausência de um valor**.

```python
resultado = None
```

Isso é diferente de:

```python
resultado = 0
```

`0` é um número.

Já `None` significa que **não existe um valor definido**.

Podemos verificar:

```python
print(type(resultado))
```

### Saída

```text
<class 'NoneType'>
```

---

# 🔎 Descobrindo o tipo de uma variável

Podemos utilizar a função `type()` para descobrir o tipo de um valor.

```python
nome = "João"
idade = 25
altura = 1.75
ativo = True

print(type(nome))
print(type(idade))
print(type(altura))
print(type(ativo))
```

### Saída

```text
<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>
```

---

# 🔄 Conversão de tipos

Em Python, podemos converter um tipo de dado para outro.

Isso é chamado de **conversão de tipos** ou **type casting**.

---

## `int()`

Converte um valor para inteiro.

```python
numero = "25"

numero = int(numero)

print(numero)
print(type(numero))
```

### Saída

```text
25
<class 'int'>
```

---

## `float()`

Converte um valor para decimal.

```python
numero = "10.5"

numero = float(numero)

print(numero)
```

### Saída

```text
10.5
```

---

## `str()`

Converte um valor para texto.

```python
idade = 25

idade_texto = str(idade)

print(idade_texto)
print(type(idade_texto))
```

### Saída

```text
25
<class 'str'>
```

---

## `bool()`

Converte um valor para booleano.

```python
numero = 10

resultado = bool(numero)

print(resultado)
```

### Saída

```text
True
```

---

# 📥 Variáveis e `input()`

A função `input()` permite receber informações do usuário.

```python
nome = input("Digite seu nome: ")

print("Olá,", nome)
```

Se o usuário digitar:

```text
João
```

O programa exibirá:

```text
Olá, João
```

> ⚠️ **Importante:** o `input()` sempre retorna uma `str`.

Por exemplo:

```python
idade = input("Digite sua idade: ")
```

Mesmo que o usuário digite:

```text
25
```

a variável `idade` será uma string:

```python
print(type(idade))
```

### Resultado

```text
<class 'str'>
```

Se quisermos trabalhar com o valor como número, precisamos converter:

```python
idade = int(input("Digite sua idade: "))
```

Agora:

```python
print(type(idade))
```

### Resultado

```text
<class 'int'>
```

---

# 🧮 Variáveis em operações matemáticas

Podemos utilizar variáveis em cálculos.

```python
numero1 = 10
numero2 = 5

soma = numero1 + numero2
subtracao = numero1 - numero2
multiplicacao = numero1 * numero2
divisao = numero1 / numero2

print(soma)
print(subtracao)
print(multiplicacao)
print(divisao)
```

### Saída

```text
15
5
50
2.0
```

---

# 🔄 Operadores de atribuição

Podemos atualizar o valor de uma variável utilizando operadores de atribuição.

### `+=`

```python
numero = 10

numero += 5

print(numero)
```

Resultado:

```text
15
```

É equivalente a:

```python
numero = numero + 5
```

---

### `-=`

```python
numero = 10

numero -= 3

print(numero)
```

Resultado:

```text
7
```

---

### `*=`

```python
numero = 10

numero *= 2

print(numero)
```

Resultado:

```text
20
```

---

### `/=`

```python
numero = 10

numero /= 2

print(numero)
```

Resultado:

```text
5.0
```

---

# 🧠 Mutabilidade

Alguns tipos de dados podem ser modificados depois de criados, enquanto outros não.

### Mutáveis

Podem ser alterados:

```text
list
dict
set
```

Exemplo:

```python
frutas = ["maçã", "banana"]

frutas.append("laranja")

print(frutas)
```

Resultado:

```text
["maçã", "banana", "laranja"]
```

### Imutáveis

Não podem ser alterados diretamente:

```text
int
float
str
bool
tuple
```

Por exemplo:

```python
nome = "João"

nome = "Maria"
```

Nesse caso, não estamos alterando a string `"João"`.

Estamos fazendo a variável `nome` passar a **referenciar outro valor**.

---

# 🎯 Quando usar cada tipo?

|Tipo|Utilização|
|---|---|
|`str`|Textos|
|`int`|Números inteiros|
|`float`|Números decimais|
|`bool`|Verdadeiro ou falso|
|`list`|Coleção de valores que pode ser alterada|
|`tuple`|Coleção de valores que não deve ser alterada|
|`dict`|Dados organizados em chave e valor|
|`set`|Valores únicos, sem duplicação|
|`None`|Ausência de valor|

---

# 📚 Resumo

### Variável

```python
nome = "João"
```

Armazena uma informação.

### String

```python
nome = "João"
```

Texto.

### Inteiro

```python
idade = 25
```

Número inteiro.

### Float

```python
altura = 1.75
```

Número decimal.

### Booleano

```python
ativo = True
```

Verdadeiro ou falso.

### Lista

```python
frutas = ["maçã", "banana"]
```

Coleção de valores.

### Tupla

```python
coordenadas = (10, 20)
```

Coleção imutável.

### Dicionário

```python
pessoa = {
    "nome": "João",
    "idade": 25
}
```

Dados organizados por chave e valor.

### Set

```python
numeros = {1, 2, 3}
```

Coleção de valores únicos.

---

# 💡 Ideia principal

> **Variáveis armazenam valores e os tipos de dados determinam que tipo de informação essas variáveis representam.**

Pense na estrutura desta forma:

```text
VARIÁVEL
   ↓
nome = "João"
   ↓
valor → "João"
   ↓
tipo → str
```

Outro exemplo:

```text
VARIÁVEL
   ↓
idade = 25
   ↓
valor → 25
   ↓
tipo → int
```

E:

```text
VARIÁVEL
   ↓
altura = 1.75
   ↓
valor → 1.75
   ↓
tipo → float
```

> 🧠 **Em Python, entender variáveis e tipos de dados é fundamental, pois praticamente todo programa utiliza informações armazenadas em variáveis para realizar operações, tomar decisões e processar dados.**