# 🔄 `for` — Laço de Repetição

## O que é o `for`?

O `for` é uma estrutura de repetição utilizada para **executar um bloco de código várias vezes**.

Ele pode ser usado para:

- Repetir uma ação um determinado número de vezes.
    
- Percorrer cada item de uma lista.
    
- Percorrer os caracteres de uma string.
    
- Processar dados de uma coleção.
    
- Realizar cálculos com vários valores.
    

Pense assim:

> _"Para cada aluno da sala, chamar o nome."_

Nesse caso, o `for` passa por cada aluno e executa uma determinada ação.

---

# 📌 Sintaxe básica

A estrutura básica do `for` é:

```python
for variavel in sequencia:
    # código executado para cada item
```

### 🔎 Estrutura

- `for` → inicia o laço de repetição.
    
- `variavel` → recebe o valor atual de cada item.
    
- `in` → indica que vamos percorrer uma sequência.
    
- `sequencia` → pode ser uma lista, string, `range()` ou outra coleção.
    
- `:` → indica o início do bloco de código.
    
- **Indentação** → define quais comandos pertencem ao `for`.
    

> ⚠️ **Atenção:** Python utiliza **indentação** para definir o bloco de código. O padrão recomendado é utilizar **4 espaços**.

---

# 🧪 Exemplos práticos

## Exemplo 1 — Percorrendo uma lista

Podemos utilizar o `for` para acessar cada elemento de uma lista.

```python
frutos = ["maçã", "banana", "laranja"]

for fruto in frutos:
    print(fruto)
```

### Saída

```text
maçã
banana
laranja
```

### Como funciona?

O `for` percorre a lista item por item:

```text
1ª repetição → maçã
2ª repetição → banana
3ª repetição → laranja
```

A variável `fruto` recebe o valor de cada elemento durante cada repetição.

---

## Exemplo 2 — Usando `range()` para repetir N vezes

O `range()` pode ser utilizado para gerar uma sequência de números.

```python
for i in range(5):
    print("Repetição número", i)
```

### Saída

```text
Repetição número 0
Repetição número 1
Repetição número 2
Repetição número 3
Repetição número 4
```

> 💡 **Importante:** `range(5)` gera números de `0` até `4`. O número `5` **não é incluído**.

### Estrutura

```python
range(5)
```

Gera:

```text
0 → 1 → 2 → 3 → 4
```

Portanto, o código será executado **5 vezes**.

---

## Exemplo 3 — `range()` com início e fim

Podemos definir onde a sequência começa e onde termina.

```python
for numero in range(1, 6):
    print(numero)
```

### Saída

```text
1
2
3
4
5
```

Nesse caso:

```python
range(1, 6)
```

significa:

> Comece no `1` e vá até antes do `6`.

Portanto:

```text
1 → 2 → 3 → 4 → 5
```

> 💡 O segundo valor do `range()` **não é incluído**.

---

## Exemplo 4 — Percorrendo uma string

Uma string também pode ser percorrida utilizando um `for`.

```python
palavra = "Python"

for letra in palavra:
    print(letra)
```

### Saída

```text
P
y
t
h
o
n
```

O Python percorre cada caractere da string individualmente.

```text
1ª repetição → P
2ª repetição → y
3ª repetição → t
4ª repetição → h
5ª repetição → o
6ª repetição → n
```

---

## Exemplo 5 — Somando números de uma lista

O `for` também pode ser utilizado para realizar cálculos com os elementos de uma lista.

```python
numeros = [10, 20, 30, 40]
total = 0

for numero in numeros:
    total += numero

print("Total:", total)
```

### Saída

```text
Total: 100
```

### Como funciona?

O valor de `total` começa em:

```python
total = 0
```

Depois, o `for` percorre cada número:

```text
0 + 10 = 10
10 + 20 = 30
30 + 30 = 60
60 + 40 = 100
```

No final:

```python
total = 100
```

---

# 🔢 `range()` em detalhes

O `range()` é muito utilizado junto com o `for`.

Podemos utilizá-lo de três formas principais.

### Apenas o fim

```python
range(5)
```

Resultado:

```text
0, 1, 2, 3, 4
```

---

### Início e fim

```python
range(1, 6)
```

Resultado:

```text
1, 2, 3, 4, 5
```

---

### Início, fim e passo

Também podemos definir de quanto em quanto a sequência irá avançar.

```python
for numero in range(0, 10, 2):
    print(numero)
```

### Saída

```text
0
2
4
6
8
```

Nesse caso:

```python
range(inicio, fim, passo)
```

- `inicio` → onde começa.
    
- `fim` → onde termina, sem incluir esse valor.
    
- `passo` → quanto será incrementado a cada repetição.
    

---

# 🧠 `for` + condição

Também podemos utilizar condicionais dentro de um `for`.

```python
numeros = [1, 2, 3, 4, 5, 6]

for numero in numeros:
    if numero % 2 == 0:
        print(numero)
```

### Saída

```text
2
4
6
```

Nesse exemplo, o `for` percorre todos os números da lista e o `if` verifica quais são pares.

---

# 🎯 Quando usar o `for`?

Utilize o `for` principalmente:

- 🔹 Quando você sabe **quantas vezes** precisa repetir uma ação.
    
- 🔹 Para **percorrer listas**.
    
- 🔹 Para percorrer **strings**.
    
- 🔹 Para processar cada item de uma coleção.
    
- 🔹 Para realizar **cálculos** com vários valores.
    
- 🔹 Para analisar ou filtrar dados.
    
- 🔹 Para executar uma determinada ação para cada elemento de uma sequência.
    

---

# 📚 Resumo

|Elemento|Função|
|---|---|
|`for`|Cria um laço de repetição|
|`in`|Indica a sequência que será percorrida|
|`range()`|Gera uma sequência de números|
|`variavel`|Armazena o item atual da repetição|
|`:`|Inicia o bloco de código|
|Indentação|Define o código pertencente ao `for`|

### Estrutura básica

```python
for variavel in sequencia:
    # código executado para cada item
```

### Exemplo simples

```python
nomes = ["João", "Maria", "Carlos"]

for nome in nomes:
    print(nome)
```

### Ideia principal

> 💡 **O `for` permite percorrer uma sequência e executar um bloco de código para cada item encontrado.**