# 📋 Listas em Python

## O que são listas?

Uma **lista** é uma estrutura de dados utilizada para **armazenar vários valores dentro de uma única variável**.

Em Python, as listas são criadas utilizando **colchetes `[]`**.

```python
frutas = ["maçã", "banana", "laranja"]
```

Nesse exemplo, a variável `frutas` contém três elementos:

```text
maçã
banana
laranja
```

As listas são muito utilizadas porque permitem **armazenar, acessar, modificar, adicionar e remover dados**.

---

# 📌 Sintaxe básica

```python
lista = [elemento1, elemento2, elemento3]
```

Exemplo:

```python
numeros = [10, 20, 30, 40, 50]
```

Uma lista também pode armazenar diferentes tipos de dados:

```python
dados = ["João", 25, 1.75, True]
```

Nesse caso, temos:

```text
"João" → str
25     → int
1.75   → float
True   → bool
```

> 💡 Embora uma lista possa armazenar diferentes tipos de dados, é comum organizar listas de forma que seus elementos tenham alguma relação entre si.

---

# 🔢 Índices

Cada elemento de uma lista possui uma **posição**, chamada de índice.

Em Python, os índices começam em `0`.

```python
frutas = ["maçã", "banana", "laranja"]
```

Podemos representar:

```text
Índice:    0         1          2
           ↓         ↓          ↓
         maçã      banana    laranja
```

Para acessar um elemento:

```python
print(frutas[0])
```

### Saída

```text
maçã
```

Outro exemplo:

```python
print(frutas[2])
```

### Saída

```text
laranja
```

> ⚠️ **Atenção:** o primeiro elemento de uma lista sempre está no índice `0`.

---

# 🔙 Índices negativos

Python também permite acessar os elementos utilizando índices negativos.

```python
frutas = ["maçã", "banana", "laranja"]
```

A estrutura fica:

```text
Índice positivo:   0          1          2
                   ↓          ↓          ↓
                 maçã       banana    laranja

Índice negativo:  -3         -2         -1
                   ↓          ↓          ↓
                 maçã       banana    laranja
```

Podemos acessar o último elemento utilizando `-1`:

```python
print(frutas[-1])
```

### Saída

```text
laranja
```

---

# ✏️ Alterando elementos

As listas são **mutáveis**, ou seja, podemos alterar seus elementos depois que a lista foi criada.

```python
frutas = ["maçã", "banana", "laranja"]

frutas[1] = "uva"

print(frutas)
```

### Saída

```text
["maçã", "uva", "laranja"]
```

Antes:

```text
["maçã", "banana", "laranja"]
```

Depois:

```text
["maçã", "uva", "laranja"]
```

---

# 📏 `len()` — Tamanho da lista

A função `len()` retorna a quantidade de elementos existentes na lista.

```python
frutas = ["maçã", "banana", "laranja"]

print(len(frutas))
```

### Saída

```text
3
```

Outro exemplo:

```python
numeros = [10, 20, 30, 40, 50]

print(len(numeros))
```

Resultado:

```text
5
```

> 💡 `len()` conta a quantidade de elementos. Ele não retorna o último índice.

Por exemplo:

```python
frutas = ["maçã", "banana", "laranja"]
```

Temos:

```text
Quantidade de elementos → 3
Último índice            → 2
```

---

# ➕ `append()` — Adicionando elementos

O método `append()` adiciona um elemento **no final da lista**.

```python
frutas = ["maçã", "banana"]

frutas.append("laranja")

print(frutas)
```

### Saída

```text
["maçã", "banana", "laranja"]
```

Podemos adicionar vários elementos, um por vez:

```python
frutas.append("uva")
frutas.append("morango")
```

Resultado:

```text
["maçã", "banana", "laranja", "uva", "morango"]
```

---

# 📍 `insert()` — Adicionando em uma posição específica

O `insert()` permite adicionar um elemento em uma posição específica.

```python
frutas = ["maçã", "banana", "laranja"]

frutas.insert(1, "uva")

print(frutas)
```

### Saída

```text
["maçã", "uva", "banana", "laranja"]
```

A estrutura é:

```python
lista.insert(indice, valor)
```

Nesse exemplo:

```python
frutas.insert(1, "uva")
```

Significa:

> Adicione `"uva"` no índice `1`.

---

# ➕ `extend()` — Adicionando várias listas

O `extend()` permite adicionar vários elementos de outra coleção ao final da lista.

```python
frutas = ["maçã", "banana"]

outras_frutas = ["laranja", "uva"]

frutas.extend(outras_frutas)

print(frutas)
```

### Saída

```text
["maçã", "banana", "laranja", "uva"]
```

### Diferença entre `append()` e `extend()`

Com `append()`:

```python
frutas.append(["laranja", "uva"])
```

Resultado:

```text
["maçã", "banana", ["laranja", "uva"]]
```

Com `extend()`:

```python
frutas.extend(["laranja", "uva"])
```

Resultado:

```text
["maçã", "banana", "laranja", "uva"]
```

> 💡 `append()` adiciona **um único elemento**.
> 
> `extend()` adiciona **os elementos de outra coleção**.

---

# ❌ `remove()` — Removendo por valor

O método `remove()` remove um elemento pelo seu **valor**.

```python
frutas = ["maçã", "banana", "laranja"]

frutas.remove("banana")

print(frutas)
```

### Saída

```text
["maçã", "laranja"]
```

> ⚠️ Se o valor não existir na lista, o Python gera um erro.

---

# 🗑️ `pop()` — Removendo por índice

O `pop()` remove um elemento utilizando seu índice.

```python
frutas = ["maçã", "banana", "laranja"]

frutas.pop(1)

print(frutas)
```

### Saída

```text
["maçã", "laranja"]
```

Também podemos utilizar `pop()` sem informar um índice:

```python
frutas.pop()
```

Nesse caso, o Python remove o **último elemento**.

```python
frutas = ["maçã", "banana", "laranja"]

frutas.pop()

print(frutas)
```

Resultado:

```text
["maçã", "banana"]
```

---

# 🗑️ `del` — Removendo elementos

Também podemos utilizar `del` para remover um elemento.

```python
frutas = ["maçã", "banana", "laranja"]

del frutas[1]

print(frutas)
```

### Saída

```text
["maçã", "laranja"]
```

Podemos utilizar `del` para remover uma parte da lista:

```python
numeros = [1, 2, 3, 4, 5]

del numeros[1:4]

print(numeros)
```

Resultado:

```text
[1, 5]
```

---

# 🔎 Verificando se um elemento existe

Podemos utilizar o operador `in` para verificar se determinado valor está presente na lista.

```python
frutas = ["maçã", "banana", "laranja"]

print("banana" in frutas)
```

### Saída

```text
True
```

Também podemos verificar quando um elemento não existe:

```python
print("uva" in frutas)
```

Resultado:

```text
False
```

Podemos utilizar isso com `if`:

```python
frutas = ["maçã", "banana", "laranja"]

if "banana" in frutas:
    print("Banana está na lista!")
```

### Saída

```text
Banana está na lista!
```

---

# 🔍 `index()` — Encontrando a posição

O método `index()` retorna o índice de determinado elemento.

```python
frutas = ["maçã", "banana", "laranja"]

posicao = frutas.index("banana")

print(posicao)
```

### Saída

```text
1
```

> ⚠️ Se o elemento não existir, `index()` gera um erro.

---

# 🔢 `count()` — Contando elementos

O método `count()` informa quantas vezes determinado valor aparece na lista.

```python
numeros = [1, 2, 2, 3, 2, 4]

print(numeros.count(2))
```

### Saída

```text
3
```

Nesse caso, o número `2` aparece três vezes.

---

# 🔄 Percorrendo uma lista com `for`

Podemos utilizar um `for` para percorrer todos os elementos de uma lista.

```python
frutas = ["maçã", "banana", "laranja"]

for fruta in frutas:
    print(fruta)
```

### Saída

```text
maçã
banana
laranja
```

Esse é um dos usos mais comuns de listas.

---

# 🔄 Percorrendo uma lista com índice

Também podemos utilizar `range()` e `len()`.

```python
frutas = ["maçã", "banana", "laranja"]

for i in range(len(frutas)):
    print(i, frutas[i])
```

### Saída

```text
0 maçã
1 banana
2 laranja
```

Porém, quando não precisamos do índice, normalmente é mais simples utilizar:

```python
for fruta in frutas:
    print(fruta)
```

---

# 🔢 Listas com números

Podemos armazenar números em listas:

```python
numeros = [10, 20, 30, 40, 50]
```

Podemos percorrer:

```python
for numero in numeros:
    print(numero)
```

### Saída

```text
10
20
30
40
50
```

---

# ➕ Somando valores de uma lista

Podemos utilizar a função `sum()` para somar os valores.

```python
numeros = [10, 20, 30, 40]

total = sum(numeros)

print(total)
```

### Saída

```text
100
```

Também podemos fazer manualmente com um `for`:

```python
numeros = [10, 20, 30, 40]

total = 0

for numero in numeros:
    total += numero

print(total)
```

Resultado:

```text
100
```

---

# 📊 Maior e menor valor

Python possui funções que facilitam encontrar valores extremos.

### `max()`

Retorna o maior valor:

```python
numeros = [10, 50, 20, 40, 30]

print(max(numeros))
```

Resultado:

```text
50
```

### `min()`

Retorna o menor valor:

```python
print(min(numeros))
```

Resultado:

```text
10
```

---

# 🔃 Ordenando listas

O método `sort()` ordena os elementos da própria lista.

```python
numeros = [5, 2, 8, 1, 3]

numeros.sort()

print(numeros)
```

### Saída

```text
[1, 2, 3, 5, 8]
```

Podemos ordenar de forma decrescente:

```python
numeros.sort(reverse=True)

print(numeros)
```

### Saída

```text
[8, 5, 3, 2, 1]
```

---

# 🔄 `reverse()`

O método `reverse()` inverte a ordem dos elementos.

```python
frutas = ["maçã", "banana", "laranja"]

frutas.reverse()

print(frutas)
```

### Saída

```text
["laranja", "banana", "maçã"]
```

> 💡 `reverse()` apenas inverte a ordem.
> 
> `sort()` organiza os valores de acordo com a ordenação.

---

# ✂️ Slicing — Fatiando listas

Podemos pegar apenas uma parte da lista utilizando **slicing**.

```python
numeros = [0, 1, 2, 3, 4, 5]
```

Podemos fazer:

```python
print(numeros[1:4])
```

### Saída

```text
[1, 2, 3]
```

A estrutura é:

```python
lista[inicio:fim]
```

O índice final não é incluído.

---

## Exemplos de slicing

```python
numeros = [0, 1, 2, 3, 4, 5]

print(numeros[:3])
print(numeros[2:])
print(numeros[1:5])
```

### Saída

```text
[0, 1, 2]
[2, 3, 4, 5]
[1, 2, 3, 4]
```

---

# 📋 Copiando listas

É importante tomar cuidado ao copiar listas.

Se fizermos:

```python
lista1 = [1, 2, 3]

lista2 = lista1
```

As duas variáveis passam a referenciar a **mesma lista**.

Então:

```python
lista2.append(4)

print(lista1)
```

Resultado:

```text
[1, 2, 3, 4]
```

Para criar uma cópia independente, podemos utilizar:

```python
lista1 = [1, 2, 3]

lista2 = lista1.copy()

lista2.append(4)

print(lista1)
print(lista2)
```

### Saída

```text
[1, 2, 3]
[1, 2, 3, 4]
```

---

# 📦 Listas dentro de listas

Uma lista pode conter outras listas.

Isso é conhecido como **lista aninhada**.

```python
matriz = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
```

Podemos acessar os elementos utilizando dois índices:

```python
print(matriz[0][1])
```

### Saída

```text
2
```

A lógica é:

```text
matriz[linha][coluna]
```

Por exemplo:

```python
matriz[1][2]
```

Resultado:

```text
6
```

---

# 🔄 Percorrendo listas aninhadas

Podemos utilizar dois `for`:

```python
matriz = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

for linha in matriz:
    for numero in linha:
        print(numero)
```

### Saída

```text
1
2
3
4
5
6
7
8
9
```

---

# 🧠 Listas são mutáveis

Uma das características mais importantes das listas é que elas são **mutáveis**.

Isso significa que podemos alterar seus elementos.

```python
nomes = ["João", "Maria", "Carlos"]

nomes[0] = "Pedro"

print(nomes)
```

### Saída

```text
["Pedro", "Maria", "Carlos"]
```

Podemos também adicionar:

```python
nomes.append("Ana")
```

Ou remover:

```python
nomes.remove("Maria")
```

---

# 🎯 Quando usar listas?

Utilize listas quando precisar:

- 🔹 Armazenar vários valores em uma única variável.
    
- 🔹 Trabalhar com uma coleção de dados.
    
- 🔹 Adicionar ou remover elementos.
    
- 🔹 Percorrer vários valores com `for`.
    
- 🔹 Ordenar informações.
    
- 🔹 Filtrar dados.
    
- 🔹 Armazenar resultados.
    
- 🔹 Trabalhar com dados que podem ser modificados durante a execução.
    

---

# 📚 Principais métodos de listas

|Método|Função|
|---|---|
|`append()`|Adiciona um elemento no final|
|`insert()`|Adiciona um elemento em uma posição|
|`extend()`|Adiciona vários elementos|
|`remove()`|Remove um elemento pelo valor|
|`pop()`|Remove um elemento pelo índice|
|`clear()`|Remove todos os elementos|
|`index()`|Retorna o índice de um elemento|
|`count()`|Conta quantas vezes um elemento aparece|
|`sort()`|Ordena a lista|
|`reverse()`|Inverte a ordem|
|`copy()`|Cria uma cópia da lista|

---

# 📚 Funções úteis para listas

|Função|Função|
|---|---|
|`len()`|Retorna a quantidade de elementos|
|`sum()`|Soma os valores|
|`max()`|Retorna o maior valor|
|`min()`|Retorna o menor valor|
|`sorted()`|Retorna uma nova lista ordenada|
|`list()`|Converte um objeto para lista|

---

# 🧪 Exemplo completo

```python
notas = [8, 7, 9, 6, 10]

print("Notas:", notas)

print("Quantidade:", len(notas))

print("Maior nota:", max(notas))

print("Menor nota:", min(notas))

print("Total:", sum(notas))

media = sum(notas) / len(notas)

print("Média:", media)

if media >= 6:
    print("Aluno aprovado!")
else:
    print("Aluno reprovado!")
```

### Saída

```text
Notas: [8, 7, 9, 6, 10]
Quantidade: 5
Maior nota: 10
Menor nota: 6
Total: 40
Média: 8.0
Aluno aprovado!
```

---

# 🧠 Resumo

Uma lista:

```python
frutas = ["maçã", "banana", "laranja"]
```

Possui:

```text
Índice
   ↓
0 → maçã
1 → banana
2 → laranja
```

Podemos:

```text
Acessar       → frutas[0]
Alterar       → frutas[0] = "uva"
Adicionar     → frutas.append("morango")
Inserir       → frutas.insert(1, "uva")
Remover       → frutas.remove("banana")
Remover índice→ frutas.pop(1)
Contar        → len(frutas)
Procurar      → "banana" in frutas
Ordenar       → frutas.sort()
Inverter      → frutas.reverse()
```

---

# 💡 Ideia principal

> **Uma lista é uma coleção ordenada e mutável de elementos.**

A estrutura básica é:

```python
lista = [valor1, valor2, valor3]
```

E o acesso acontece através dos índices:

```python
lista[0]
lista[1]
lista[2]
```

> 🧠 **Pense em uma lista como uma sequência de caixas numeradas começando pelo `0`. Cada caixa guarda um valor e você pode acessar, alterar, adicionar ou remover esses valores conforme necessário.**