# 🧩 Funções — Organizando o Código

> 🧠 **Funções** são blocos de código com um nome que executam uma tarefa específica.
> 
> A ideia é simples: **escrever uma vez e reutilizar várias vezes**.

Pense em uma função como um botão de micro-ondas:

```text
Aperta "Pipoca"
      ↓
O micro-ondas executa uma sequência de ações
      ↓
Pipoca pronta
```

Na programação:

```text
Chama a função
      ↓
A função executa sua tarefa
      ↓
Retorna um resultado, se necessário
```

---

# 🤔 Por que usar funções?

As funções ajudam a:

- **Reutilizar** código
    
- **Organizar** o programa
    
- **Dividir problemas** em partes menores
    
- **Facilitar a leitura**
    
- **Facilitar a manutenção**
    
- **Testar partes do código separadamente**
    

---

# 🧱 Anatomia de uma função

```python
def calcular_media(nota1, nota2, nota3):
    soma = nota1 + nota2 + nota3
    media = soma / 3
    return media
```

Temos:

```text
def
↓
Define a função

calcular_media
↓
Nome da função

nota1, nota2, nota3
↓
Parâmetros

return media
↓
Valor retornado
```

Para executar:

```python
resultado = calcular_media(8, 7, 9)

print(resultado)
```

Resultado:

```text
8.0
```

---

# 1. 🔹 Função sem parâmetros e sem retorno

```python
def exibir_menu():
    print("=" * 30)
    print("1. Nova tarefa")
    print("2. Ver tarefas")
    print("3. Sair")
    print("=" * 30)

exibir_menu()
```

A função simplesmente executa uma tarefa.

---

# 2. 🔹 Função com parâmetros

Parâmetros são informações que a função recebe.

```python
def saudar(nome):
    print(f"Olá, {nome}!")

saudar("João")
saudar("Maria")
```

Resultado:

```text
Olá, João!
Olá, Maria!
```

---

# 3. 🔹 Função com parâmetros e retorno

```python
def calcular_imc(peso, altura):
    imc = peso / (altura ** 2)
    return imc

resultado = calcular_imc(70, 1.75)

print(f"IMC: {resultado:.1f}")
```

O `return` devolve um valor para quem chamou a função.

```text
função
  ↓
calcula
  ↓
return
  ↓
resultado
```

---

# 📤 RETURN

`return` é utilizado para **devolver um valor**.

Exemplo:

```python
def somar(a, b):
    return a + b

resultado = somar(10, 5)

print(resultado)
```

Resultado:

```text
15
```

Sem `return`, a função não devolve esse resultado para ser utilizado dessa forma.

---

# ⚙️ Parâmetros com valor padrão

Podemos definir valores padrão:

```python
def criar_usuario(nome, perfil="visitante", ativo=True):
    print(
        f"Usuário: {nome} | "
        f"Perfil: {perfil} | "
        f"Ativo: {ativo}"
    )
```

Podemos chamar:

```python
criar_usuario("João")
```

Usará:

```text
perfil = visitante
ativo = True
```

Também podemos alterar:

```python
criar_usuario("Maria", "admin")
```

Ou alterar tudo:

```python
criar_usuario("Pedro", "editor", False)
```

---

# 📦 Função retornando vários valores

Uma função pode retornar mais de um valor:

```python
def estatisticas(numeros):
    minimo = min(numeros)
    maximo = max(numeros)
    media = sum(numeros) / len(numeros)

    return minimo, maximo, media
```

Podemos receber os resultados:

```python
lista = [4, 8, 2, 9, 1, 7]

min_val, max_val, med_val = estatisticas(lista)

print(f"Mínimo: {min_val}")
print(f"Máximo: {max_val}")
print(f"Média: {med_val:.1f}")
```

---

# 🧩 Dividindo um problema em funções

Uma boa prática é dividir um problema grande em tarefas menores.

Exemplo:

```python
def ler_notas():
    notas = []

    for i in range(3):
        nota = float(input(f"Nota {i + 1}: "))
        notas.append(nota)

    return notas


def calcular_media(notas):
    return sum(notas) / len(notas)


def verificar_aprovacao(media):
    return media >= 7.0


def exibir_resultado(media, aprovado):
    print(f"\nMédia final: {media:.1f}")

    if aprovado:
        print("Situação: APROVADO ✅")
    else:
        print("Situação: REPROVADO ❌")


notas = ler_notas()
media = calcular_media(notas)
aprovado = verificar_aprovacao(media)

exibir_resultado(media, aprovado)
```

Agora cada função possui **uma responsabilidade**:

```text
ler_notas()
↓
recebe as notas

calcular_media()
↓
calcula a média

verificar_aprovacao()
↓
verifica a situação

exibir_resultado()
↓
mostra o resultado
```

Isso deixa o código muito mais fácil de entender.

---

# 🧠 Função = responsabilidade

Uma boa função normalmente deve responder a uma pergunta simples:

```text
O que essa função faz?
```

Exemplos:

```python
calcular_media()
```

```python
validar_usuario()
```

```python
buscar_produto()
```

```python
exibir_menu()
```

O próprio nome já deve ajudar a entender sua função.

---

# 🌎 Escopo e funções

As variáveis criadas dentro de uma função normalmente pertencem ao escopo daquela função.

```python
def calcular():
    resultado = 10

    print(resultado)
```

Aqui:

```text
resultado
↓
existe dentro da função
```

Fora dela, essa variável não estará disponível da mesma forma.

Por isso, normalmente usamos:

```python
return
```

para devolver valores:

```python
def calcular():
    resultado = 10
    return resultado

valor = calcular()
print(valor)
```

---

# 🧠 Funções x repetição de código

Sem função:

```python
print("Olá, João")
print("Olá, Maria")
print("Olá, Carlos")
```

Podemos criar:

```python
def saudar(nome):
    print(f"Olá, {nome}!")
```

E reutilizar:

```python
saudar("João")
saudar("Maria")
saudar("Carlos")
```

---

# 🎯 Quando usar funções?

Use funções quando:

- ✅ Um trecho de código se repete
    
- ✅ Você quer dividir um problema grande
    
- ✅ Quer organizar melhor o programa
    
- ✅ Quer dar um nome para uma tarefa
    
- ✅ Quer reutilizar código
    
- ✅ Quer testar partes do programa separadamente
    

---

# 🏆 REGRA DE OURO

> **Função = uma tarefa específica que pode ser reutilizada.**

Memorize:

```text
def
↓
cria a função

parâmetros
↓
recebem informações

return
↓
devolve um resultado

chamada
↓
executa a função
```

Exemplo:

```python
def somar(a, b):
    return a + b

resultado = somar(10, 5)

print(resultado)
```

Leia:

> **"Crie uma função chamada `somar`, receba dois valores, some os dois e devolva o resultado."**

---

# 💡 Dica

Uma boa função geralmente faz **uma coisa bem definida**.

Em vez de criar:

```python
def fazer_tudo():
    # 100 linhas
```

é melhor dividir:

```text
ler_dados()
↓
processar_dados()
↓
validar_dados()
↓
mostrar_resultado()
```

Isso deixa o código mais organizado e mais fácil de manter.

---

# 🔗 Próximo assunto

➡️ [[Depuração (Debug) — Encontrando Erros]]