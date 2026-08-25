Modelos OSI (7 camadas) e a compreensão teórica de cada camada, TCP/IP (4 ou 5 camadas) e o mapeamento direto com o modelo OSI.

# 🌐 Modelos OSI e TCP/IP

# 1. Conceito

Quando você acessa um servidor web, parece simples:

```text
Seu PC → Internet → Servidor
```

Mas por baixo disso existem várias coisas acontecendo:

```text
Aplicação
   ↓
Transporte
   ↓
IP
   ↓
Ethernet/Wi-Fi
   ↓
Meio físico
```

O objetivo dos modelos em camadas é **separar responsabilidades**.

Por exemplo, o HTTP não precisa saber como um cabo Ethernet transmite sinais elétricos. O HTTP simplesmente entrega seus dados para uma camada inferior e essa camada cuida da próxima etapa.

É exatamente essa separação que permite que:

- Windows converse com Linux
    
- Intel converse com Realtek
    
- Linux converse com Cisco
    
- Wi-Fi converse com Ethernet
    
- Chrome converse com Nginx
    

sem todo mundo precisar conhecer a implementação interna do outro.

# 2. Modelo OSI — 7 camadas

O **OSI (Open Systems Interconnection)** possui 7 camadas.

De cima para baixo:

```text
7 - Aplicação
6 - Apresentação
5 - Sessão
4 - Transporte
3 - Rede
2 - Enlace
1 - Física
```

Uma forma simples de memorizar:

```text
Aplicação
Apresentação
Sessão
Transporte
Rede
Enlace
Física
```

A regra básica é:

> **Quanto mais baixo, mais próximo do hardware. Quanto mais alto, mais próximo da aplicação.**

# 3. Camada 1 — Física

É a camada mais baixa.

Aqui estamos falando de **bits sendo transmitidos através de algum meio físico**.

Pode ser:

- Cabo de cobre
    
- Fibra óptica
    
- Rádio
    
- Wi-Fi
    
- Sinais elétricos
    
- Sinais luminosos
    
- Frequências de rádio
    

A preocupação da camada 1 não é saber quem está recebendo os dados.

Ela simplesmente transporta:

```text
0 1 0 1 1 0 0 1...
```

### Exemplos

- Cabo Ethernet
    
- Fibra óptica
    
- Conectores
    
- Sinais elétricos
    
- Frequências de rádio
    
- Interfaces físicas
    

### Pergunta da camada 1

> **Existe conectividade física?**

No Linux, você pode verificar coisas relacionadas a isso com:

```bash
ip link
```

# 4. Camada 2 — Enlace

Agora entramos no mundo das **redes locais**.

A camada 2 trabalha principalmente com:

- Endereços MAC
    
- Frames (quadros)
    
- Switches
    
- Ethernet
    
- VLANs
    
- ARP
    

Aqui temos uma diferença importante:

### Camada 2 → MAC

### Camada 3 → IP

Um endereço MAC identifica uma interface dentro do contexto da rede local.

Exemplo:

```text
00:1A:2B:3C:4D:5E
```

Um switch trabalha principalmente na camada 2.

Ele recebe um frame e verifica o MAC de destino para decidir para qual porta encaminhá-lo.

### Pergunta da camada 2

> **Para qual dispositivo da rede local devo entregar esse frame?**

# 5. Camada 3 — Rede

Agora chegamos ao famoso **IP**.

A camada 3 é responsável principalmente por:

- Endereçamento lógico
    
- Roteamento
    
- Pacotes
    
- Comunicação entre redes diferentes
    

Exemplo:

```text
192.168.1.10
```

Imagine:

```text
PC
192.168.1.10
     |
     v
192.168.1.1
Roteador
     |
     v
10.0.0.1
     |
     v
Servidor
10.0.0.50
```

O roteador trabalha principalmente na camada 3.

Ele olha para o **IP de destino** e decide para onde o pacote deve seguir.

No Linux:

```bash
ip addr
```

mostra endereços IP.

```bash
ip route
```

mostra a tabela de roteamento.

### Pergunta da camada 3

> **Qual caminho o pacote deve seguir até a rede de destino?**

# 6. Camada 4 — Transporte

Aqui começa uma parte extremamente importante para quem quer ser Sysadmin.

A camada 4 é responsável pela comunicação **fim a fim entre aplicações**.

Os principais protocolos são:

```text
TCP
UDP
```

E aqui aparecem as famosas **portas**.

Por exemplo:

```text
192.168.1.10:443
```

Temos:

```text
IP   → 192.168.1.10
Porta → 443
```

O IP ajuda a encontrar o **host**.

A porta ajuda a encontrar o **serviço/aplicação** naquele host.

Por exemplo:

```text
192.168.1.10:22
```

SSH.

```text
192.168.1.10:80
```

HTTP.

```text
192.168.1.10:443
```

HTTPS.

### TCP

O TCP fornece mecanismos como:

- Confiabilidade
    
- Controle de fluxo
    
- Retransmissão
    
- Ordenação
    
- Controle de congestionamento
    
- Estabelecimento de conexão
    

### UDP

O UDP é mais simples:

- Não estabelece conexão como TCP
    
- Não garante entrega
    
- Não garante ordenação
    
- Possui menor overhead
    

### Pergunta da camada 4

> **Como os dados devem chegar à aplicação correta e como essa comunicação será transportada?**

# 7. Camada 5 — Sessão

Essa é uma das camadas que mais confunde quem está começando.

A camada de sessão trata do **controle das sessões de comunicação**.

Ela pode lidar conceitualmente com:

- Estabelecimento de sessão
    
- Manutenção
    
- Sincronização
    
- Encerramento
    

Por exemplo, imagine uma comunicação que precisa manter uma sessão entre dois sistemas.

A camada de sessão representa essa organização lógica da comunicação.

### Importante

Na prática moderna, as responsabilidades das camadas 5 e 6 **não aparecem necessariamente como protocolos separados**.

Por isso você não deve sair procurando um "protocolo da camada 5" para cada conexão.

O modelo OSI é principalmente uma **abstração para estudar redes**.

# 8. Camada 6 — Apresentação

A camada de apresentação trata de **como os dados são representados**.

Entre suas funções estão:

- Codificação
    
- Conversão de formatos
    
- Criptografia
    
- Descriptografia
    
- Compressão
    
- Descompressão
    

Por exemplo:

```text
Dados
  ↓
Codificação
  ↓
Transmissão
```

Exemplos de conceitos associados:

- UTF-8
    
- ASCII
    
- JPEG
    
- PNG
    
- Compressão
    
- Criptografia
    

Novamente, em redes modernas essas responsabilidades podem estar distribuídas entre diferentes protocolos e bibliotecas.

# 9. Camada 7 — Aplicação

É a camada mais próxima das aplicações.

Aqui estão os protocolos que fornecem serviços utilizados diretamente pelos programas.

Exemplos:

```text
HTTP
HTTPS
DNS
SSH
SMTP
FTP
DHCP
SMB
```

Por exemplo:

Quando você abre:

```text
https://google.com
```

o navegador está utilizando protocolos da camada de aplicação.

### Pergunta da camada 7

> **Qual serviço de rede a aplicação precisa utilizar?**

# 10. Agora entra o TCP/IP

O **modelo TCP/IP** é mais próximo da arquitetura realmente utilizada na Internet.

Existem representações de **4 ou 5 camadas**.

A versão de **4 camadas** é:

```text
4 - Aplicação
3 - Transporte
2 - Internet
1 - Acesso à Rede
```

Outra representação divide a camada de acesso à rede em duas, chegando a **5 camadas**:

```text
5 - Aplicação
4 - Transporte
3 - Rede
2 - Enlace
1 - Física
```

As duas formas são usadas dependendo do material.

# 11. Mapeamento OSI → TCP/IP

|OSI|TCP/IP|Função|
|---|---|---|
|7 — Aplicação|Aplicação|Serviços de rede|
|6 — Apresentação|Aplicação|Representação dos dados|
|5 — Sessão|Aplicação|Controle das sessões|
|4 — Transporte|Transporte|Comunicação fim a fim|
|3 — Rede|Internet/Rede|IP e roteamento|
|2 — Enlace|Acesso à Rede/Enlace|Frames e MAC|
|1 — Física|Acesso à Rede/Física|Transmissão dos bits|

A principal diferença é:

```text
OSI

7 Aplicação
6 Apresentação
5 Sessão
4 Transporte
3 Rede
2 Enlace
1 Física
```

Enquanto TCP/IP:

```text
4 Aplicação
3 Transporte
2 Internet
1 Acesso à Rede
```

Portanto:

```text
OSI 7 ─┐
OSI 6 ─┼── TCP/IP Aplicação
OSI 5 ─┘

OSI 4 ───── TCP/IP Transporte

OSI 3 ───── TCP/IP Internet

OSI 2 ─┐
       ├──── TCP/IP Acesso à Rede
OSI 1 ─┘
```

# 12. Exemplo real — você acessando um servidor HTTPS

Imagine:

```text
Seu PC
   ↓
https://192.168.1.100
```

## Camada 7 — Aplicação

O navegador utiliza:

```text
HTTPS
```

Ele possui os dados que você quer enviar.

## Camada 4 — Transporte

O HTTPS utiliza TCP.

Por exemplo:

```text
Destino:
192.168.1.100:443
```

O TCP trabalha com:

```text
IP de destino
Porta 443
Controle de conexão
Sequenciamento
Confirmações
```

## Camada 3 — Rede

Agora entra o IP:

```text
192.168.1.100
```

Seu computador precisa descobrir como chegar até esse endereço.

Ele consulta a tabela de rotas:

```bash
ip route
```

Se o destino estiver em outra rede, o pacote será enviado para o gateway.

## Camada 2 — Enlace

Agora o computador precisa entregar o frame para o próximo dispositivo da rede local.

Entram:

```text
MAC
Ethernet
Switch
ARP
```

Por exemplo:

```text
MAC origem
    ↓
MAC destino
    ↓
Frame Ethernet
```

## Camada 1 — Física

Finalmente:

```text
Frame
 ↓
Bits
 ↓
Sinal elétrico/óptico/radiofrequência
 ↓
Meio físico
```

E isso viaja pela rede.

# 13. Encapsulamento

Quando os dados descem pelas camadas, cada camada adiciona suas próprias informações.

Aplicação:

```text
Dados
```

Transporte:

```text
TCP Header
+
Dados
```

Rede:

```text
IP Header
+
TCP Header
+
Dados
```

Enlace:

```text
Ethernet Header
+
IP Header
+
TCP Header
+
Dados
+
Ethernet Trailer
```

Conceitualmente:

```text
Dados
  ↓
Segmento
  ↓
Pacote
  ↓
Frame
  ↓
Bits
```

|Camada|Unidade de dados|
|---|---|
|Aplicação|Dados|
|Transporte|Segmento (TCP) / Datagrama (UDP)|
|Rede|Pacote|
|Enlace|Frame|
|Física|Bits|

# 14. Como isso ajuda no Troubleshooting

Quando alguém fala:

> "O sistema não funciona."

Você pensa **por camadas**.

### L1 — Física

```text
Existe link?
Cabo está conectado?
Interface está UP?
```

```bash
ip link
```

### L2 — Enlace

```text
Existe comunicação na rede local?
MAC está funcionando?
ARP está resolvendo?
VLAN está correta?
```

### L3 — Rede

```text
Tenho IP?
Tenho rota?
Consigo chegar ao destino?
```

```bash
ip addr
ip route
ping 192.168.1.100
```

### L4 — Transporte

```text
A porta está acessível?
```

```bash
nc -vz 192.168.1.100 443
```

### L7 — Aplicação

```text
O serviço está funcionando?
O Nginx está OK?
O DNS está correto?
O certificado está válido?
A aplicação está respondendo?
```

E você pode analisar o tráfego:

```bash
tcpdump
```

# 15. A forma que você deve pensar

Não decore OSI como uma lista de prova.

Pense assim:

```text
L7 → O que estou tentando fazer?
L6 → Como os dados são representados?
L5 → Como a sessão é organizada?
L4 → Como a comunicação entre aplicações acontece?
L3 → Para qual IP/rede isso precisa ir?
L2 → Para qual dispositivo da rede local?
L1 → Como os bits estão sendo transmitidos?
```

E no seu dia a dia de Linux:

```text
L7 → nginx / SSH / DNS / Samba
L4 → TCP / UDP / portas
L3 → IP / rotas
L2 → Ethernet / MAC / ARP / VLAN
L1 → interface / cabo / Wi-Fi / sinal
```

> [!info]  
> OSI é principalmente um **modelo didático e conceitual**; TCP/IP é a **arquitetura prática que sustenta a Internet**.

O valor real de aprender os dois é conseguir olhar para um problema e descobrir **em qual camada ele está acontecendo**, em vez de ficar chutando comando.