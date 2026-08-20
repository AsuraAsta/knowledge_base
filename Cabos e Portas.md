🔌 [[Revisão]]




# 🌐 Cabos de Rede e Portas de Rede

> [!info]  
> Este material aborda os fundamentos de **cabos de rede, interfaces Ethernet, conectores, portas, velocidades, duplex, switches, PoE, cabeamento estruturado e troubleshooting**.
> 
> O objetivo é construir uma base sólida para atuação em **Suporte N1, Redes, Sysadmin e Cibersegurança**.

---

# 1. O que é uma rede Ethernet

Quando conectamos um computador a um switch utilizando um cabo de rede:

```text
PC ───── cabo ───── Switch
```

não estamos simplesmente "passando internet pelo fio".

Estamos conectando **interfaces de rede** que utilizam padrões específicos de comunicação.

Podemos representar o processo de forma simplificada:

```text
Aplicação
   ↓
TCP / UDP
   ↓
IP
   ↓
Ethernet
   ↓
Meio físico
   ↓
Cabo
```

O cabo atua no **meio físico**.

A interface de rede é responsável por transformar:

```text
Dados
   ↓
Sinais elétricos
```

e também:

```text
Sinais elétricos
   ↓
Dados
```

No modelo OSI, essa comunicação está fortemente relacionada às:

- **Camada 1 — Física**
    
- **Camada 2 — Enlace**
    

---

# 2. Cabos de rede não são todos iguais

Quando alguém fala:

> "É cabo de rede."

isso não diz muita coisa.

Existem diferentes:

- categorias;
    
- velocidades suportadas;
    
- tipos de construção;
    
- distâncias máximas;
    
- níveis de blindagem;
    
- aplicações.
    

Exemplos comuns:

|Categoria|Velocidade típica|Distância típica|
|---|--:|--:|
|Cat5|100 Mbps|100 m|
|Cat5e|1 Gbps|100 m|
|Cat6|1 Gbps / 10 Gbps*|100 m|
|Cat6A|10 Gbps|100 m|
|Cat7|10 Gbps+|Depende da implementação|
|Cat8|25/40 Gbps|Distâncias menores|

> [!warning]  
> O Cat6 pode suportar **10 GbE em distâncias reduzidas**, enquanto o cenário clássico de 10 GbE até 100 metros é associado ao Cat6A.

### Regra prática

```text
Cat5e → 1 GbE
Cat6  → Excelente para redes atuais
         Pode suportar 10 GbE em distâncias menores
Cat6A → 10 GbE até 100 metros
Cat8  → Altíssimas velocidades em ambientes específicos
```

O número maior da categoria não significa automaticamente que o cabo seja melhor para qualquer situação.

O que importa é:

```text
Categoria
+
Aplicação
+
Distância
+
Equipamentos
```

---

# 3. Por que os fios são trançados?

Os cabos Ethernet de cobre utilizam **pares trançados**.

Estrutura simplificada:

```text
Par 1 → ~~~~~~~~
Par 2 → ~~~~~~~~
Par 3 → ~~~~~~~~
Par 4 → ~~~~~~~~
```

Cada par possui dois condutores trançados entre si.

O trançamento ajuda a reduzir:

- interferência eletromagnética;
    
- ruído;
    
- diafonia (**crosstalk**);
    
- interferência entre os próprios pares.
    

Esse conceito é conhecido como:

```text
Twisted Pair
```

---

# 4. UTP e STP

## UTP

**Unshielded Twisted Pair**

É um cabo de par trançado sem blindagem adicional.

Exemplo:

```text
Cat6 UTP
```

É extremamente comum em ambientes:

- residenciais;
    
- empresariais;
    
- laboratórios;
    
- homelabs.
    

---

## STP / FTP e variações

Possuem algum tipo de blindagem.

Representação simplificada:

```text
┌──────────────────────────┐
│ Blindagem                │
│  ┌────────────────────┐  │
│  │ Pares trançados    │  │
│  └────────────────────┘  │
└──────────────────────────┘
```

A blindagem pode ajudar em ambientes com maior interferência eletromagnética.

> [!warning]  
> Blindagem não é mágica. Uma infraestrutura blindada montada incorretamente pode apresentar problemas de aterramento e interferência.

---

# 5. RJ45 e 8P8C

O conector utilizado em redes Ethernet é popularmente chamado de:

```text
RJ45
```

No mercado e no dia a dia técnico, esse termo é extremamente comum.

Tecnicamente, a interface Ethernet mais comum utiliza o conector modular:

```text
8P8C
```

Na prática você frequentemente ouvirá:

> "Crimpou o RJ45?"

E todo mundo entenderá o que foi dito.

---

# 6. Os 8 fios do cabo Ethernet

Um cabo Ethernet tradicional possui:

```text
8 condutores
↓
4 pares
```

As cores utilizadas são:

```text
Branco/Laranja
Laranja

Branco/Verde
Verde

Branco/Azul
Azul

Branco/Marrom
Marrom
```

A ordem depende do padrão de pinagem utilizado.

Os dois padrões mais importantes são:

```text
T568A
T568B
```

---

# 7. T568A e T568B

Os padrões definem a ordem dos fios no conector.

## T568B

É extremamente utilizado em instalações Ethernet.

|Pino|Cor|
|--:|---|
|1|Branco/Laranja|
|2|Laranja|
|3|Branco/Verde|
|4|Azul|
|5|Branco/Azul|
|6|Verde|
|7|Branco/Marrom|
|8|Marrom|

---

## T568A

|Pino|Cor|
|--:|---|
|1|Branco/Verde|
|2|Verde|
|3|Branco/Laranja|
|4|Azul|
|5|Branco/Azul|
|6|Laranja|
|7|Branco/Marrom|
|8|Marrom|

---

# 8. Cabo direto e cabo crossover

## Cabo direto

Utiliza o mesmo padrão nas duas extremidades.

Exemplo:

```text
T568B
  ↓
Cabo
  ↓
T568B
```

Ou:

```text
T568A
  ↓
Cabo
  ↓
T568A
```

---

## Cabo crossover

Utiliza padrões diferentes nas duas extremidades.

Exemplo:

```text
T568A
  ↓
Cabo
  ↓
T568B
```

Historicamente, isso era usado para conectar equipamentos do mesmo tipo.

Exemplo:

```text
PC ─── crossover ─── PC
```

ou:

```text
Switch ─── crossover ─── Switch
```

---

# 9. Auto-MDI/MDI-X

Equipamentos modernos normalmente possuem:

```text
Auto-MDI/MDI-X
```

Essa tecnologia permite que a interface detecte automaticamente como os pares devem ser tratados.

Por isso, atualmente, normalmente podemos conectar:

```text
PC ───── cabo comum ───── Switch
```

sem precisar pensar constantemente em crossover.

> [!info]  
> O conhecimento sobre crossover continua importante para entender redes legadas e para compreender como as interfaces Ethernet funcionam, mas deixou de ser uma preocupação frequente em equipamentos modernos.

---

# 10. O que é uma porta de rede?

A porta Ethernet é a interface física através da qual o equipamento se comunica com a rede.

Exemplo:

```text
┌───────────────┐
│ Computador    │
│               │
│ NIC           │
│   ┌────────┐  │
│   │ RJ45   │  │
│   └────────┘  │
└───────────────┘
```

A interface responsável pela comunicação Ethernet é normalmente chamada de:

```text
NIC
```

ou:

```text
Network Interface Controller
```

Também encontramos o termo:

```text
Network Interface Card
```

---

# 11. NIC

A NIC é a interface responsável pela comunicação de rede.

Podemos imaginar:

```text
PC
│
├── CPU
├── RAM
├── SSD
└── NIC
     │
     └── Ethernet
           │
           └── Cabo
```

Um computador pode possuir diferentes interfaces de rede:

```text
Ethernet
Wi-Fi
Bluetooth
```

Por exemplo:

```text
Ethernet NIC
Wi-Fi NIC
```

---

# 12. O que acontece quando conectamos o cabo?

Imagine:

```text
PC
 │
 │ Cabo
 │
Switch
```

Quando o cabo é conectado, as interfaces iniciam processos para verificar se existe comunicação física e quais capacidades podem ser utilizadas.

Simplificando:

```text
Existe sinal?
   ↓
Sim
   ↓
Qual velocidade?
   ↓
Qual duplex?
   ↓
Qual configuração?
   ↓
Link estabelecido
```

Um dos mecanismos envolvidos é a:

```text
Autonegociação
```

---

# 13. Autonegociação

A autonegociação permite que as interfaces determinem capacidades comuns.

Exemplo:

```text
PC → "Suporto 10/100/1000 Mbps"

Switch → "Também suporto"
```

Resultado:

```text
1000 Mbps
```

Outro exemplo:

```text
PC → suporta até 1 Gbps
Switch → suporta apenas 100 Mbps
```

Resultado:

```text
100 Mbps
```

A conexão normalmente utiliza a melhor capacidade suportada pelos dois lados.

---

# 14. Velocidade da porta não é velocidade da internet

Esse conceito é fundamental.

Você pode ter:

```text
Porta Ethernet = 1 Gbps
```

e:

```text
Internet = 300 Mbps
```

Isso não significa que a porta esteja limitada a 300 Mbps.

São conceitos diferentes.

Podemos ter:

```text
PC
 │
 │ 1 Gbps
 ↓
Switch
 │
 │ 1 Gbps
 ↓
Roteador
 │
 │ 1 Gbps
 ↓
ONT
 │
 ↓
ISP
 │
 ↓
Internet = 300 Mbps
```

A rede interna pode operar a:

```text
1 Gbps
```

mesmo que o plano de internet seja:

```text
300 Mbps
```

---

# 15. Fast Ethernet e Gigabit Ethernet

Duas velocidades fundamentais:

## Fast Ethernet

```text
100 Mbps
```

Associada a:

```text
100BASE-TX
```

---

## Gigabit Ethernet

```text
1000 Mbps
```

Associada a:

```text
1000BASE-T
```

Portanto:

```text
100 Mbps → Fast Ethernet
1 Gbps   → Gigabit Ethernet
```

---

# 16. 10 Gigabit Ethernet

Também podemos encontrar:

```text
10GBASE-T
```

que representa:

```text
10 Gbps
```

Um exemplo:

```text
Servidor
   │
   │ 10 GbE
   ↓
Switch 10G
   │
   ↓
NAS
```

Em homelabs, 10 GbE começa a ser interessante para:

- NAS;
    
- servidores;
    
- backups;
    
- grandes transferências;
    
- armazenamento em rede;
    
- ambientes com múltiplos serviços.
    

---

# 17. Utilização dos pares em Ethernet

Uma característica importante:

### Fast Ethernet

Tradicionalmente utiliza:

```text
2 pares
```

### Gigabit Ethernet

Utiliza:

```text
4 pares
```

Portanto:

```text
100 Mbps
→ 2 pares

1 Gbps
→ 4 pares
```

Isso explica muitos problemas reais de infraestrutura.

---

# 18. Exemplo de defeito em pares

Imagine:

```text
Par 1 ✓
Par 2 ✓
Par 3 ✗
Par 4 ✗
```

O equipamento pode conseguir estabelecer:

```text
100 Mbps
```

mas não:

```text
1 Gbps
```

Resultado:

```text
Internet funciona
Ping funciona
Sistema funciona

MAS...

Link = 100 Mbps
```

Esse é um dos motivos clássicos para encontrar uma máquina que funciona normalmente, mas está negociando uma velocidade abaixo da esperada.

---

# 19. LED da porta

As portas Ethernet normalmente possuem LEDs.

Exemplo:

```text
[ LED ] [ LED ]
```

Dependendo do equipamento, eles podem indicar:

- link;
    
- atividade;
    
- velocidade.
    

Um comportamento comum:

```text
LED apagado
→ sem link

LED aceso
→ link ativo

LED piscando
→ tráfego
```

> [!warning]  
> O comportamento dos LEDs varia entre fabricantes. Para diagnóstico preciso, consulte a documentação do equipamento.

---

# 20. Duplex

Outro conceito fundamental é:

```text
Duplex
```

Temos:

## Half-duplex

Transmissão em uma direção por vez.

```text
A → B

ou

B → A
```

---

## Full-duplex

Transmissão simultânea nas duas direções.

```text
A ↔ B
```

Em redes Ethernet modernas, normalmente trabalhamos com:

```text
Full Duplex
```

---

# 21. Duplex mismatch

Um problema clássico é o:

```text
Duplex Mismatch
```

Exemplo:

```text
PC
↓
Full Duplex

Switch
↓
Half Duplex
```

Isso pode provocar:

- colisões;
    
- retransmissões;
    
- perda de desempenho;
    
- erros.
    

Embora menos comum nas redes modernas, é um conceito muito importante para troubleshooting e entendimento de redes.

---

# 22. Porta física ≠ porta TCP/UDP

Esse é um dos conceitos mais importantes para quem está entrando em redes e segurança.

Quando alguém fala:

```text
Porta Ethernet
```

está falando de uma interface física.

Exemplo:

```text
RJ45
```

Quando alguém fala:

```text
Porta 443
```

está falando de uma porta lógica utilizada por protocolos como TCP ou UDP.

São conceitos completamente diferentes.

---

# 23. Exemplo de porta física

```text
┌───────────────┐
│ Computador    │
│               │
│   RJ45        │
└───────────────┘
```

Essa é uma:

```text
Interface física
```

---

# 24. Exemplo de porta lógica

Um serviço HTTPS pode estar utilizando:

```text
IP: 192.168.1.10
TCP: 443
```

Portanto:

```text
RJ45 ≠ TCP 443
```

Uma é:

```text
Física
```

Outra é:

```text
Lógica
```

Essa diferença será importantíssima posteriormente em:

- firewalls;
    
- segurança;
    
- análise de tráfego;
    
- troubleshooting;
    
- redes TCP/IP.
    

---

# 25. Porta do switch

Um switch possui diversas portas Ethernet.

Exemplo:

```text
                SWITCH
        ┌──────────────────┐
PC1 ────┤ Port 1           │
PC2 ────┤ Port 2           │
PC3 ────┤ Port 3           │
Servidor┤ Port 4           │
        └──────────────────┘
```

Cada porta é uma interface capaz de participar da comunicação Ethernet.

---

# 26. MAC Address Table

O switch aprende associações entre:

```text
MAC Address
     ↓
Porta
```

Exemplo:

```text
AA:BB:CC:11:22:33 → Port 1
AA:BB:CC:44:55:66 → Port 2
```

Essa estrutura é conhecida como:

```text
MAC Address Table
```

Ela é fundamental para o funcionamento do switching Ethernet.

---

# 27. Como o switch encaminha um frame?

Imagine que um frame possua:

```text
MAC de destino:
AA:BB:CC:44:55:66
```

O switch consulta sua tabela:

```text
MAC Address Table

AA:BB:CC:44:55:66
        ↓
      Port 2
```

Então ele encaminha o frame para:

```text
Port 2
```

Por isso o switch consegue encaminhar tráfego de maneira muito mais eficiente que um hub.

---

# 28. Hub vs Switch

## Hub

Um hub recebe uma transmissão e replica para várias portas.

```text
A
 ↓
Hub
 ├──→ B
 ├──→ C
 └──→ D
```

---

## Switch

Um switch utiliza informações como MAC Address para encaminhar o tráfego pela porta apropriada.

```text
A
 ↓
Switch
 ↓
Porta B
```

### Comparação

|Característica|Hub|Switch|
|---|---|---|
|Inteligência|Muito baixa|Maior|
|MAC Table|Não|Sim|
|Encaminhamento seletivo|Não|Sim|
|Uso atual|Praticamente obsoleto|Padrão|

---

# 29. Access Port

Quando começamos a estudar VLANs, surge o conceito de:

```text
Access Port
```

Uma porta de acesso normalmente está associada a uma determinada VLAN.

Exemplo:

```text
PC
 │
 ↓
Switch
 │
Porta 10
 │
VLAN 20
```

O computador está conectado a uma porta pertencente à:

```text
VLAN 20
```

---

# 30. Trunk Port

Uma porta trunk normalmente transporta múltiplas VLANs.

Exemplo:

```text
Switch A
   │
   │ Trunk
   │
Switch B
```

Podemos transportar:

```text
VLAN 10
VLAN 20
VLAN 30
```

Isso é muito utilizado na comunicação entre:

- switches;
    
- switches e firewalls;
    
- switches e roteadores;
    
- switches e hypervisors;
    
- equipamentos de infraestrutura.
    

---

# 31. Interface UP e DOWN no Linux

No Linux podemos verificar interfaces com:

```bash
ip link
```

Podemos encontrar algo como:

```text
enp3s0: <BROADCAST,MULTICAST,UP,LOWER_UP>
```

Nesse exemplo:

```text
UP
```

indica que a interface está habilitada.

Já:

```text
LOWER_UP
```

indica que o enlace físico inferior está ativo.

Esse conceito é muito importante:

```text
Interface habilitada
≠
Link físico necessariamente ativo
```

Podemos ter:

```text
UP
```

mas:

```text
LOWER_UP ausente
```

indicando ausência de link físico detectado.

---

# 32. Verificando velocidade e duplex no Linux

Uma ferramenta extremamente importante:

```bash
ethtool
```

Exemplo:

```bash
ethtool enp3s0
```

Saída conceitual:

```text
Speed: 1000Mb/s
Duplex: Full
Link detected: yes
```

Isso responde perguntas fundamentais:

```text
Qual velocidade?
Qual duplex?
Existe link físico?
```

---

# 33. Troubleshooting de uma conexão lenta

Imagine que um usuário abra um chamado:

> "Minha máquina está com internet lenta."

Não devemos assumir imediatamente que o problema é a internet.

Primeiro devemos investigar.

### Pergunta 1

Existe link físico?

```bash
ip link
```

### Pergunta 2

Qual a velocidade?

```bash
ethtool enp3s0
```

Imagine encontrar:

```text
Speed: 100Mb/s
```

quando o esperado seria:

```text
1000Mb/s
```

Agora temos uma pista concreta.

---

# 34. Cadeia física para investigação

Quando uma interface negocia uma velocidade inferior ao esperado, devemos analisar o caminho físico:

```text
NIC
 ↓
Patch Cord
 ↓
Tomada / Keystone
 ↓
Cabo horizontal
 ↓
Patch Panel
 ↓
Patch Cord
 ↓
Switch
```

Qualquer elemento dessa cadeia pode ser responsável pelo problema.

---

# 35. Problemas físicos comuns

## Cabo defeituoso

Pode causar:

- link instável;
    
- negociação em 100 Mbps;
    
- perda de pacotes;
    
- erros;
    
- desconexões.
    

---

## Conector mal crimpado

Pode existir um problema de contato em um ou mais condutores.

---

## Keystone mal terminado

Muito comum em infraestrutura estruturada.

---

## Patch cord defeituoso

Também extremamente comum.

---

## Porta do switch com problema

Uma porta específica pode apresentar:

- flapping;
    
- erros;
    
- negociação incorreta;
    
- ausência de link.
    

---

# 36. Link Flapping

O termo:

```text
Link Flapping
```

descreve uma interface alternando repetidamente entre estados.

Exemplo:

```text
UP
 ↓
DOWN
 ↓
UP
 ↓
DOWN
 ↓
UP
```

As possíveis causas incluem:

- cabo;
    
- conector;
    
- porta do switch;
    
- NIC;
    
- driver;
    
- energia;
    
- negociação;
    
- problemas físicos.
    

No Linux podemos investigar logs utilizando ferramentas como:

```bash
journalctl
```

e:

```bash
dmesg
```

---

# 37. Erros e contadores da interface

Outra ferramenta importante:

```bash
ip -s link
```

Ela permite visualizar estatísticas da interface.

Podemos encontrar informações relacionadas a:

```text
RX
TX
errors
dropped
```

Exemplo conceitual:

```text
RX errors
TX errors
RX dropped
TX dropped
```

Esses contadores ajudam a identificar problemas de:

- camada física;
    
- interface;
    
- drivers;
    
- configuração;
    
- congestionamento;
    
- comunicação.
    

---

# 38. O cabo não determina sozinho a velocidade

A velocidade final da conexão depende do conjunto.

Exemplo:

```text
PC = 1 Gbps
Cabo = Cat6
Switch = 100 Mbps
```

Resultado:

```text
100 Mbps
```

Outro exemplo:

```text
PC = 10 Gbps
Cabo = Cat6
Switch = 1 Gbps
```

Resultado:

```text
1 Gbps
```

Portanto, a capacidade real depende de:

```text
NIC
+
Cabo
+
Conectores
+
Patch Panel
+
Switch
+
Configuração
```

---

# 39. Gargalo de rede

Imagine:

```text
PC
 │
 │ 1 Gbps
 ↓
Switch
 │
 │ 100 Mbps
 ↓
Roteador
```

Existe um gargalo:

```text
1 Gbps
   ↓
100 Mbps
```

O tráfego daquela rota será limitado pelo elo mais lento.

Esse conceito é fundamental para:

- redes;
    
- servidores;
    
- storage;
    
- troubleshooting;
    
- arquitetura de infraestrutura.
    

---

# 40. PoE

Uma tecnologia muito importante em redes modernas é:

```text
PoE
```

**Power over Ethernet**

Ela permite transmitir:

```text
Dados
+
Energia
```

pelo mesmo cabo Ethernet.

Exemplo:

```text
Switch PoE
      │
      │
      └──── Cabo Ethernet ──── IP Camera
                                  │
                                  └── Energia
```

---

# 41. Aplicações do PoE

PoE é muito utilizado para:

- Access Points;
    
- câmeras IP;
    
- telefones IP;
    
- equipamentos IoT;
    
- alguns dispositivos industriais.
    

Exemplo:

```text
Switch PoE
├── Porta 1 → PC
├── Porta 2 → PC
├── Porta 3 → Access Point
└── Porta 4 → Câmera IP
```

---

# 42. Padrões PoE

Existem diferentes padrões IEEE para PoE.

Alguns exemplos:

```text
802.3af → PoE
802.3at → PoE+
802.3bt → versões de maior potência
```

A diferença entre eles está principalmente nas capacidades de fornecimento de energia e nas aplicações suportadas.

> [!warning]  
> Não trate PoE como simplesmente "energia passando no cabo". É uma tecnologia padronizada, com negociação e limites específicos.

---

# 43. Cabeamento estruturado

Em um ambiente profissional, não devemos pensar apenas:

```text
PC → Cabo → Switch
```

A infraestrutura normalmente se parece mais com:

```text
PC
 ↓
Patch Cord
 ↓
Tomada
 ↓
Cabo Horizontal
 ↓
Patch Panel
 ↓
Patch Cord
 ↓
Switch
```

Esse modelo faz parte do conceito de:

```text
Cabeamento estruturado
```

---

# 44. Patch Panel

O patch panel normalmente fica instalado no rack.

Exemplo:

```text
┌──────────────────────────────┐
│        PATCH PANEL           │
│ 01  02  03  04  05  06 ...  │
└──────────────────────────────┘
```

Ele ajuda na:

- organização;
    
- identificação;
    
- manutenção;
    
- administração;
    
- distribuição dos cabos.
    

A ideia é permitir que a infraestrutura seja organizada e facilmente administrável.

---

# 45. Rack

Um rack pode concentrar diversos equipamentos de rede e infraestrutura.

Exemplo:

```text
Internet
   ↓
Firewall
   ↓
Router
   ↓
Switch
   ↓
Patch Panel
   ↓
Cabeamento
```

Também podemos encontrar:

- servidores;
    
- UPS;
    
- organizadores de cabos;
    
- patch panels;
    
- switches;
    
- appliances;
    
- equipamentos de telecomunicações.
    

---

# 46. Fibra óptica

Até aqui estamos falando principalmente de:

```text
Cabos de cobre
```

Mas redes também utilizam:

```text
Fibra óptica
```

A principal diferença é o meio de transmissão.

### Cobre

Transmite:

```text
Sinais elétricos
```

### Fibra

Transmite:

```text
Sinais ópticos
```

A fibra é especialmente interessante para:

- longas distâncias;
    
- alta capacidade;
    
- backbone;
    
- ambientes com muita interferência eletromagnética.
    

---

# 47. Interfaces de fibra e módulos

Em switches e outros equipamentos podemos encontrar interfaces como:

```text
SFP
SFP+
SFP28
QSFP+
QSFP28
```

De maneira simplificada, podemos pensar em:

|Interface|Velocidade típica|
|---|--:|
|SFP|1 GbE|
|SFP+|10 GbE|
|SFP28|25 GbE|
|QSFP+|40 GbE|
|QSFP28|100 GbE|

> [!warning]  
> Essas associações são um mapa mental inicial. A velocidade exata depende do módulo, protocolo e equipamento utilizado.

---

# 48. Como pensar em rede profissionalmente

O mais importante não é decorar comandos.

É desenvolver uma **linha de raciocínio para troubleshooting**.

Quando alguém disser:

> "Meu computador está sem rede."

Não pense imediatamente:

> "A internet caiu."

Pense em camadas.

```text
1. Existe link físico?
        ↓
2. Qual velocidade?
        ↓
3. Qual duplex?
        ↓
4. Existem erros?
        ↓
5. A interface está UP?
        ↓
6. Existe endereço IP?
        ↓
7. Existe gateway?
        ↓
8. Consigo alcançar o gateway?
        ↓
9. DNS funciona?
        ↓
10. Consigo acessar recursos externos?
```

---

# 🧠 Mapa mental geral

```text
                         REDE
                           │
             ┌─────────────┴─────────────┐
             │                           │
           FÍSICO                      LÓGICO
             │                           │
       ┌─────┼─────┐             ┌──────┼──────┐
       │     │     │             │      │      │
     Cabo   NIC   Switch          IP    TCP    DNS
       │     │     │             │      │
     RJ45    │   MAC Table        │    UDP
     UTP     │   VLAN             │
     STP     │   Access            │
     Cat5e   │   Trunk             │
     Cat6    │                     │
     Cat6A   │                     │
     PoE     │                     │
             │                     │
          Ethernet               Routing
```

---

# 🛠️ Ferramentas fundamentais no Linux

Para começar a enxergar a rede pelo ponto de vista do sistema operacional, você deve conhecer:

```bash
ip link
ip addr
ip -s link
ethtool
ss
ping
arp
ip route
```

### `ip link`

Mostra interfaces de rede e seus estados.

```bash
ip link
```

### `ip addr`

Mostra endereços IP associados às interfaces.

```bash
ip addr
```

### `ip -s link`

Mostra estatísticas da interface.

```bash
ip -s link
```

### `ethtool`

Mostra informações da interface Ethernet.

```bash
ethtool enp3s0
```

### `ss`

Mostra sockets e conexões.

```bash
ss
```

### `ping`

Testa conectividade.

```bash
ping 8.8.8.8
```

### `ip route`

Mostra a tabela de roteamento.

```bash
ip route
```

---

# 🎯 Ordem recomendada de estudo

Para dominar esse assunto sem tentar engolir a internet inteira de uma vez:

## Fundamentos

```text
Ethernet
MAC Address
NIC
RJ45 / 8P8C
T568A
T568B
UTP
STP
Cat5e
Cat6
Cat6A
```

## Depois

```text
100 Mbps
1 Gbps
10 Gbps
Autonegociação
Duplex
MDI/MDI-X
PoE
```

## Depois disso

```text
Switching
MAC Address Table
VLAN
Access Port
Trunk Port
STP
LACP
```

## Linux

```text
ip link
ip addr
ip -s link
ethtool
ss
ping
ip route
```

---

> [!success]  
> **Objetivo do aprendizado**
> 
> Você não deve sair dessa matéria apenas sabendo dizer que "Cat6 é melhor que Cat5e".
> 
> O objetivo é conseguir olhar para um problema de rede e pensar:
> 
> ```text
> Existe link?
> Qual a velocidade?
> Qual o duplex?
> Existem erros?
> O cabo está correto?
> A porta está correta?
> A interface está ativa?
> Existe IP?
> Existe gateway?
> O problema é físico ou lógico?
> ```
> 
> Essa mudança de mentalidade é o que transforma troubleshooting baseado em tentativa e erro em **diagnóstico técnico**.