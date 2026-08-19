# ⚙️ Funções em Python

## O que são funções?

Funções são **blocos de código reutilizáveis** que executam uma determinada tarefa.

Em vez de escrever o mesmo código várias vezes, podemos criar uma função uma única vez e **chamá-la sempre que precisarmos**.

Pense assim:

> _"Vou criar uma função para calcular a média. Sempre que precisar calcular uma média, basta chamar essa função."_

As funções ajudam a deixar o código:

- Mais organizado.
    
- Mais fácil de entender.
    
- Mais fácil de reutilizar.
    
- Mais fácil de testar.
    
- Mais fácil de manter.
    

---

# 📌 Sintaxe básica

Para criar uma função em Python, utilizamos a palavra-chave `def`.

```python
def nome_da_funcao():
    # código da função
```

### 🔎 Estrutura

- `def` → informa ao Python que estamos criando uma função.
    
- `nome_da_funcao` → nome que identificará a função.
    
- `()` → espaço onde podemos colocar os parâmetros.
    
- `:` → indica o início do bloco da função.
    
- **Indentação** → define o código que pertence à função.
    

---

# 🧪 Exemplo 1 — Criando uma função simples

```python
def saudacao():
    print("Olá, seja bem-vindo!")
```

Nesse momento, a função foi apenas **criada**.

Para executar a função, precisamos chamá-la:

```python
saudacao()
```

### Saída

```text
Olá, seja bem-vindo!
```

### Como funciona?

Primeiro criamos:

```python
def saudacao():
    print("Olá, seja bem-vindo!")
```

Depois chamamos:

```python
saudacao()
```

Podemos chamar a mesma função várias vezes:

```python
saudacao()
saudacao()
saudacao()
```

### Saída

```text
Olá, seja bem-vindo!
Olá, seja bem-vindo!
Olá, seja bem-vindo!
```

---

# 📥 Parâmetros

Uma função pode receber informações para trabalhar.

Essas informações são chamadas de **parâmetros**.

```python
def saudacao(nome):
    print("Olá,", nome)
```

Agora podemos passar um valor para a função:

```python
saudacao("João")
```

### Saída

```text
Olá, João
```

Podemos utilizar valores diferentes:

```python
saudacao("João")
saudacao("Maria")
saudacao("Carlos")
```

### Saída

```text
Olá, João
Olá, Maria
Olá, Carlos
```

---

# 🧠 Parâmetro vs argumento

Esses dois conceitos são parecidos, mas existe uma diferença.

### Parâmetro

É a variável definida na criação da função:

```python
def saudacao(nome):
    print("Olá,", nome)
```

Nesse caso:

```text
nome → parâmetro
```

### Argumento

É o valor enviado quando chamamos a função:

```python
saudacao("João")
```

Nesse caso:

```text
"João" → argumento
```

> 💡 **Resumo:** parâmetro é o que a função **recebe na definição**. Argumento é o valor que **passamos na chamada**.

---

# 📥 Vários parâmetros

Uma função pode receber vários parâmetros.

```python
def apresentar(nome, idade):
    print("Nome:", nome)
    print("Idade:", idade)
```

Chamando a função:

```python
apresentar("João", 25)
```

### Saída

```text
Nome: João
Idade: 25
```

Podemos trabalhar com vários valores:

```python
def somar(a, b):
    print(a + b)
```

Chamando:

```python
somar(10, 20)
```

### Saída

```text
30
```

---

# 🔙 `return`

O `return` é utilizado para **retornar um valor** para quem chamou a função.

```python
def somar(a, b):
    return a + b
```

Agora podemos armazenar o resultado:

```python
resultado = somar(10, 20)

print(resultado)
```

### Saída

```text
30
```

### Diferença entre `print()` e `return`

`print()` apenas **mostra uma informação na tela**:

```python
def somar(a, b):
    print(a + b)
```

Já `return` **devolve o valor**:

```python
def somar(a, b):
    return a + b
```

Com `return`, podemos utilizar o resultado em outras operações:

```python
resultado = somar(10, 20)

dobro = resultado * 2

print(dobro)
```

### Saída

```text
60
```

> 💡 **Regra importante:** `print()` exibe um valor. `return` devolve um valor para o programa.

---

# 🧪 Exemplo 2 — Função para verificar maioridade

```python
def verificar_idade(idade):

    if idade >= 18:
        return "Maior de idade"
    else:
        return "Menor de idade"
```

Podemos chamar:

```python
resultado = verificar_idade(20)

print(resultado)
```

### Saída

```text
Maior de idade
```

Também podemos utilizar diretamente:

```python
print(verificar_idade(15))
```

### Saída

```text
Menor de idade
```

---

# 🧪 Exemplo 3 — Função para calcular média

```python
def calcular_media(nota1, nota2, nota3):
    media = (nota1 + nota2 + nota3) / 3
    return media
```

Chamando:

```python
resultado = calcular_media(8, 7, 9)

print(resultado)
```

### Saída

```text
8.0
```

Podemos utilizar o resultado em uma condição:

```python
media = calcular_media(8, 7, 9)

if media >= 6:
    print("Aprovado!")
else:
    print("Reprovado!")
```

### Saída

```text
Aprovado!
```

---

# ⚙️ Parâmetros com valores padrão

Podemos definir um valor padrão para um parâmetro.

```python
def saudacao(nome="Visitante"):
    print("Olá,", nome)
```

Se não passarmos nenhum argumento:

```python
saudacao()
```

### Saída

```text
Olá, Visitante
```

Se passarmos um argumento:

```python
saudacao("João")
```

### Saída

```text
Olá, João
```

O valor padrão só será utilizado quando nenhum argumento for fornecido.

---

# 🔢 Argumentos nomeados

Podemos informar explicitamente qual valor pertence a cada parâmetro.

```python
def apresentar(nome, idade):
    print("Nome:", nome)
    print("Idade:", idade)
```

Podemos chamar:

```python
apresentar(nome="João", idade=25)
```

Também podemos alterar a ordem:

```python
apresentar(idade=25, nome="João")
```

O resultado será o mesmo:

```text
Nome: João
Idade: 25
```

---

# 📦 Funções com listas

Uma função também pode receber uma lista como argumento.

```python
def mostrar_numeros(numeros):

    for numero in numeros:
        print(numero)
```

Podemos chamar:

```python
lista = [10, 20, 30, 40]

mostrar_numeros(lista)
```

### Saída

```text
10
20
30
40
```

---

# 🔄 Funções com `for`

Funções podem combinar diferentes estruturas da linguagem.

```python
def somar_lista(numeros):

    total = 0

    for numero in numeros:
        total += numero

    return total
```

Chamando:

```python
numeros = [10, 20, 30, 40]

resultado = somar_lista(numeros)

print(resultado)
```

### Saída

```text
100
```

---

# 🔄 Funções com `while`

Também podemos utilizar `while` dentro de funções.

```python
def contagem_regressiva(numero):

    while numero > 0:
        print(numero)
        numero -= 1

    print("Fim!")
```

Chamando:

```python
contagem_regressiva(5)
```

### Saída

```text
5
4
3
2
1
Fim!
```

---

# 🧩 Funções dentro de funções

Uma função também pode chamar outra função.

```python
def somar(a, b):
    return a + b


def mostrar_resultado():
    resultado = somar(10, 20)
    print("Resultado:", resultado)
```

Chamando:

```python
mostrar_resultado()
```

### Saída

```text
Resultado: 30
```

Isso permite dividir um programa em **pequenas partes responsáveis por tarefas específicas**.

---

# 🧠 Escopo de variáveis

Uma variável criada dentro de uma função normalmente pertence ao **escopo local** daquela função.

```python
def exemplo():
    mensagem = "Olá!"
    print(mensagem)
```

A variável `mensagem` existe dentro da função:

```python
exemplo()
```

Mas não podemos simplesmente utilizá-la fora da função:

```python
print(mensagem)
```

Isso causará um erro porque `mensagem` é uma variável local.

---

# 🌎 Variáveis globais

Uma variável criada fora de uma função pode ser acessada dentro dela.

```python
nome = "João"

def mostrar_nome():
    print(nome)
```

Chamando:

```python
mostrar_nome()
```

### Saída

```text
João
```

> 💡 Apesar de ser possível utilizar variáveis globais, geralmente é melhor passar os valores necessários como **parâmetros**, pois isso torna as funções mais independentes e reutilizáveis.

---

# 🎯 Por que utilizar funções?

As funções ajudam a evitar a repetição de código.

### ❌ Sem função

```python
print("Olá, João")
print("Olá, Maria")
print("Olá, Carlos")
```

Se tivermos muitos usuários, podemos acabar repetindo muito código.

### ✅ Com função

```python
def saudacao(nome):
    print("Olá,", nome)


saudacao("João")
saudacao("Maria")
saudacao("Carlos")
```

A lógica foi criada apenas uma vez.

---

# 📚 Boas práticas para criar funções

### 1. Dê nomes claros

Prefira:

```python
def calcular_media():
```

Em vez de:

```python
def funcao1():
```

---

### 2. Uma função deve ter uma responsabilidade clara

É melhor criar funções pequenas e específicas.

```python
def calcular_media():
    ...
```

```python
def verificar_aprovacao():
    ...
```

Do que colocar várias responsabilidades em uma única função gigante.

---

### 3. Evite repetir código

Se você perceber que está copiando o mesmo código várias vezes, talvez seja um bom momento para criar uma função.

---

### 4. Utilize parâmetros

Em vez de criar funções que dependem de valores fixos:

```python
def somar():
    return 10 + 20
```

Prefira:

```python
def somar(a, b):
    return a + b
```

Assim a função pode ser reutilizada com diferentes valores.

---

# 🎯 Quando usar funções?

Utilize funções principalmente:

- 🔹 Quando um bloco de código será utilizado várias vezes.
    
- 🔹 Quando quiser **organizar melhor o programa**.
    
- 🔹 Para evitar repetição de código.
    
- 🔹 Para dividir um programa grande em partes menores.
    
- 🔹 Para facilitar testes e manutenção.
    
- 🔹 Quando uma determinada tarefa possui uma lógica própria.
    
- 🔹 Quando quiser tornar o código mais reutilizável.
    

---

# 📚 Resumo

|Elemento|Função|
|---|---|
|`def`|Cria uma função|
|`()`|Define os parâmetros da função|
|Parâmetro|Informação recebida pela função|
|Argumento|Valor enviado para a função|
|`return`|Retorna um valor|
|`print()`|Exibe uma informação|
|Escopo local|Variável existente dentro da função|
|Valor padrão|Valor utilizado quando nenhum argumento é informado|

### Estrutura básica

```python
def nome_da_funcao(parametro):
    # código
    return resultado
```

### Exemplo completo

```python
def calcular_soma(numero1, numero2):

    resultado = numero1 + numero2

    return resultado


valor = calcular_soma(10, 20)

print(valor)
```

### Saída

```text
30
```

---

# 💡 Ideia principal

> **Uma função é um bloco de código reutilizável criado para executar uma tarefa específica.**

A estrutura principal que você precisa lembrar é:

```text
def → cria a função
   ↓
parâmetros → recebe informações
   ↓
código → executa uma tarefa
   ↓
return → devolve um resultado
```

Exemplo:

```python
def multiplicar(a, b):
    return a * b


resultado = multiplicar(5, 10)

print(resultado)
```

### Saída

```text
50
```

> 🧠 **Pense em uma função como uma "máquina": você coloca informações nela, ela executa uma tarefa e pode devolver um resultado.**