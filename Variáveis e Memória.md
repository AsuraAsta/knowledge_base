# 💾 Variáveis e Memória

# 🧠 O que é memória no computador?

Quando um programa está sendo executado, ele precisa de um lugar para **guardar informações temporariamente**.

Esse lugar é a **memória RAM**.

Uma forma simples de imaginar a memória é como uma **grande lousa**, onde o programa pode guardar valores e consultá-los depois.

```text
Memória RAM
│
├── espaço → valor
├── espaço → valor
├── espaço → valor
└── espaço → valor
```

---

# 📦 O que é uma variável?

Uma **variável** é um nome utilizado para representar um valor que o programa precisa armazenar e utilizar.

Em vez de pensar em um endereço de memória difícil de lembrar, usamos um nome:

```python
idade = 25
nome = "Ana"
preco = 19.99
```

Podemos pensar:

```text
idade → 25
nome  → "Ana"
preco → 19.99
```

> 💡 Variáveis permitem que o programa **guarde, consulte e altere informações** durante sua execução.

---

# ✏️ Criando e lendo variáveis

Para criar uma variável, fazemos uma **atribuição**:

```python
pessoas_na_sala = 10
```

Depois podemos utilizar esse valor:

```python
print(pessoas_na_sala)
```

Resultado:

```text
10
```

---

# 🔄 Atualizando uma variável

Uma variável pode mudar de valor.

```python
placar = 0

placar = placar + 1

print(placar)
```

Resultado:

```text
1
```

O programa:

```text
1. Lê o valor atual de placar
2. Soma 1
3. Guarda o novo valor em placar
```

Também podemos usar:

```python
placar += 1
```

Que é uma forma abreviada de:

```python
placar = placar + 1
```

---

# ⚠️ O que significa `=`?

Em programação:

```python
idade = 25
```

O `=` normalmente significa **atribuição**.

Leia como:

> "Guarde o valor 25 dentro da variável idade."

Não significa necessariamente "é igual" como na matemática.

---

# 🔢 Tipos de dados

Uma variável pode armazenar diferentes tipos de dados.

|Tipo|Exemplo|Descrição|
|---|---|---|
|`int`|`42`|Número inteiro|
|`float`|`3.14`|Número decimal|
|`str`|`"Olá"`|Texto|
|`bool`|`True`|Verdadeiro ou falso|
|`list`|`[1, 2, 3]`|Lista de valores|

Exemplo:

```python
idade = 25
altura = 1.75
nome = "João Silva"
ativo = True
numeros = [1, 2, 3]
```

---

# 🔍 Verificando o tipo

Em Python, podemos utilizar:

```python
type(idade)
```

Exemplo:

```python
idade = 25

print(type(idade))
```

Resultado:

```text
<class 'int'>
```

---

# 🔒 Constantes

Às vezes temos valores que **não deveriam ser alterados** durante o programa.

Em Python não existe uma constante obrigatória como em algumas linguagens, mas usamos uma **convenção**: escrever o nome em letras maiúsculas.

```python
PI = 3.14159
TAXA_IMPOSTO = 0.15
MAX_TENTATIVAS = 3
```

Exemplo:

```python
area = PI * raio ** 2
imposto = valor * TAXA_IMPOSTO
```

> 💡 Em Python, letras maiúsculas indicam que aquele valor deve ser tratado como uma constante por convenção.

---

# 🌎 Escopo

**Escopo** define onde uma variável pode ser acessada.

## Variável local

Existe dentro de determinado bloco ou função.

```python
def minha_funcao():
    x = 10
    print(x)

minha_funcao()
```

O `x` existe dentro da função.

Tentar utilizá-lo fora dela:

```python
print(x)
```

pode gerar erro porque `x` é uma variável local.

---

## 🌍 Variável global

Uma variável criada fora de uma função pode ser acessada dentro dela:

```python
y = 50

def outra_funcao():
    print(y)

outra_funcao()
```

Resultado:

```text
50
```

> 💡 Em programas maiores, evite utilizar variáveis globais sem necessidade. Prefira passar informações para funções através de parâmetros.

---

# 🏷️ Boas práticas para nomear variáveis

Prefira nomes que expliquem claramente o que está sendo armazenado.

### ❌ Ruim

```python
x = 25
a = "João"
temp = 1500
```

Não sabemos imediatamente o que esses valores representam.

### ✅ Melhor

```python
idade_usuario = 25
nome_cliente = "João"
salario_mensal = 1500
```

Agora o código fica muito mais fácil de entender.

---

# 📝 Convenção comum em Python

Uma prática comum é utilizar:

```text
letras minúsculas
+
_
```

Exemplos:

```python
nome_cliente
idade_usuario
salario_mensal
quantidade_produtos
```

Evite:

```python
NomeCliente
Nomecliente
nomecliente
nc
x1
```

quando um nome mais descritivo puder ser utilizado.

---

# 🧠 Exemplo completo

```python
nome = "João"
idade = 25
salario = 2500.00
ativo = True

idade = idade + 1

print(nome)
print(idade)
print(salario)
print(ativo)
```

Podemos pensar:

```text
nome
↓
"João"

idade
↓
25
↓
26

salario
↓
2500.00

ativo
↓
True
```

---

# 🎯 Quando usar variáveis?

Use variáveis quando precisar:

- ✅ Guardar informações
    
- ✅ Reutilizar valores
    
- ✅ Fazer cálculos
    
- ✅ Alterar valores durante a execução
    
- ✅ Tornar o código mais legível
    
- ✅ Armazenar resultados intermediários
    

---

# 🏆 REGRA DE OURO

> **Variável = um nome utilizado para armazenar e trabalhar com um valor.**

Memorize:

```text
variável
   ↓
guarda um valor
   ↓
pode ser lido
   ↓
pode ser utilizado
   ↓
pode ser alterado
```

Exemplo:

```python
idade = 25

idade = idade + 1

print(idade)
```

Resultado:

```text
26
```

> 💡 **Dica:** ao criar uma variável, pense: **"Se outra pessoa olhar esse código, ela vai entender o que essa variável representa?"** Se a resposta for não, escolha um nome melhor.

---

# 🔗 Próximo assunto

➡️ [[Operadores e Expressões]]