# 📝 Algoritmos — Planejando a Solução

# 🧠 O que é um algoritmo?

Um algoritmo é uma **sequência finita de passos** utilizada para resolver um problema.

Todo programa de computador possui uma lógica que pode ser representada como um conjunto de instruções que devem ser executadas em determinada ordem.

> 💡 Uma receita de bolo é um algoritmo.  
> Uma lista de passos para trocar um pneu é um algoritmo.  
> Até as instruções de um shampoo — "ensaboe, enxágue, repita" — seguem uma lógica de algoritmo.

---

# ✅ Características de um bom algoritmo

Um bom algoritmo normalmente possui algumas características importantes:

- **Finito** → possui um começo e um fim.
    
- **Claro** → cada passo deve ser bem definido.
    
- **Correto** → deve resolver o problema proposto.
    
- **Eficiente** → deve evitar trabalho desnecessário.
    

---

# ✍️ Formas de escrever um algoritmo

Existem várias formas de representar uma solução antes de transformá-la em código.

## 1. 🗣️ Linguagem natural

É a forma mais simples.

Você descreve os passos utilizando linguagem comum:

```text
Problema: Verificar se uma pessoa pode votar

1. Perguntar a idade da pessoa
2. Se a idade for maior ou igual a 16:
   → Exibir "Pode votar"
3. Senão:
   → Exibir "Não pode votar ainda"
```

É ótima para começar a organizar o raciocínio.

---

## 2. 💻 Pseudocódigo

O pseudocódigo utiliza uma estrutura parecida com programação, mas sem depender de uma linguagem específica.

```text
INÍCIO
    LEIA idade

    SE idade >= 16 ENTÃO
        ESCREVA "Pode votar"
    SENÃO
        ESCREVA "Não pode votar ainda"
    FIM SE
FIM
```

> 💡 O pseudocódigo serve para **planejar a lógica antes de escrever o código real**.

---

## 3. 🔀 Fluxograma

É uma representação visual do algoritmo usando **caixas, símbolos e setas**.

Exemplo:

```text
[INÍCIO]
    ↓
[Ler idade]
    ↓
[idade >= 16?]
   ↙       ↘
 SIM       NÃO
 ↓           ↓
["Pode      ["Não pode
 votar"]      votar"]
   ↘       ↙
      ↓
    [FIM]
```

O fluxograma ajuda a visualizar o **caminho que o programa irá seguir**.

---

# 🧪 Exemplo prático — Algoritmo de troco

### Problema

Uma máquina precisa calcular o troco corretamente.

### Algoritmo

```text
1. Receber o valor do produto
2. Receber o valor pago pelo cliente
3. Calcular:

   troco = valor_pago - valor_produto

4. Se o troco for maior que 0:
   → Entregar o troco

5. Se o troco for igual a 0:
   → Informar que não existe troco

6. Se o troco for menor que 0:
   → Informar quanto ainda falta pagar
```

---

# 💻 Transformando o algoritmo em Python

```python
preco = float(input("Preço do produto: R$ "))
pago = float(input("Valor pago: R$ "))

troco = pago - preco

if troco > 0:
    print(f"Troco: R$ {troco:.2f}")

elif troco == 0:
    print("Valor exato. Sem troco.")

else:
    print(f"Falta R$ {abs(troco):.2f}")
```

Observe que primeiro pensamos na **solução** e depois transformamos essa solução em código.

```text
Problema
   ↓
Algoritmo
   ↓
Pseudocódigo / Fluxograma
   ↓
Código
```

---

# 🧠 Como pensar em algoritmos

Quando receber um problema, siga esta sequência:

## 1. 🔎 Entenda o problema

Pergunte:

> **O que precisa ser resolvido?**

Não pense no código ainda.

---

## 2. 📥 Identifique as entradas

Descubra quais informações o programa precisa receber.

Exemplos:

```text
Nome
Idade
Preço
Quantidade
Data
```

---

## 3. 📤 Identifique as saídas

Pergunte:

> **O que o programa precisa produzir?**

Exemplos:

```text
Resultado de uma conta
Mensagem
Relatório
Valor do troco
```

---

## 4. 📝 Escreva os passos

Antes do código, escreva a solução em linguagem natural:

```text
1. Receber o preço
2. Receber o valor pago
3. Calcular o troco
4. Verificar o resultado
5. Mostrar a mensagem
```

---

## 5. 🔧 Refine

Agora analise cada passo.

Pergunte:

> **Está claro o suficiente para outra pessoa executar?**

Se não estiver, divida o passo em partes menores.

---

## 6. 💻 Codifique

Somente depois de entender a lógica, transforme-a em código.

```text
Problema
   ↓
Entendimento
   ↓
Entradas
   ↓
Saídas
   ↓
Passos
   ↓
Algoritmo
   ↓
Código
```

---

# 🧩 Dividindo problemas grandes

Um problema muito grande pode parecer difícil porque está sendo tratado como uma única coisa.

Uma técnica muito útil é **dividir o problema em partes menores**.

Exemplo:

```text
Sistema de cadastro de usuários
          ↓
 ┌────────┼────────┐
 ↓        ↓        ↓
Cadastrar Consultar Excluir
usuário   usuário  usuário
```

Cada parte pode possuir seu próprio algoritmo.

> 💡 **Quebre problemas grandes em problemas menores.**

---

# ⚠️ Algoritmo x Código

Não são exatamente a mesma coisa.

### Algoritmo

É a **lógica da solução**.

```text
1. Receber dois números
2. Somar os números
3. Mostrar o resultado
```

### Código

É a implementação dessa lógica em uma linguagem:

```python
a = int(input("Primeiro número: "))
b = int(input("Segundo número: "))

resultado = a + b

print(resultado)
```

A lógica continua sendo a mesma, mesmo que você escreva em outra linguagem.

---

# 🌎 O algoritmo é independente da linguagem

A mesma solução pode ser implementada em:

```text
Python
JavaScript
Java
C
C++
C#
Go
Rust
```

A sintaxe muda.

A **lógica da solução** continua sendo a mesma.

---

# 🧠 Modelo mental

Sempre que receber um problema, pense:

```text
❓ Qual é o problema?
        ↓
📥 O que entra?
        ↓
⚙️ O que precisa ser feito?
        ↓
📤 O que deve sair?
        ↓
📝 Quais são os passos?
        ↓
💻 Como transformar isso em código?
```

---

# ✅ Quando usar algoritmos?

Algoritmos são úteis:

- ✅ Antes de começar um programa
    
- ✅ Para resolver problemas complexos
    
- ✅ Para dividir problemas grandes em partes menores
    
- ✅ Para organizar o raciocínio
    
- ✅ Para explicar uma solução para outra pessoa
    
- ✅ Para encontrar problemas na lógica antes de escrever o código
    

---

# 🎯 Resumindo

```text
ALGORITMO
    ↓
Sequência de passos
    ↓
Resolve um problema
    ↓
Tem uma lógica
    ↓
Pode ser transformado em código
```

> 🧠 **Primeiro descubra como resolver o problema. Depois pense em como escrever o código.**

---

# 🔗 Próximo assunto

➡️ [[Variáveis e Memória]]