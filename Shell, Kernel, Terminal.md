

# 🧠 Arquitetura Linux - Do Teclado ao Kernel (Shell, Terminal e Syscalls)

> [!info] A Teoria da Casca de Cebola
> Como o computador entende o que você digita — da tecla pressionada até o hardware executar algo. Todo sistema Linux funciona em camadas. Você (usuário) está na camada mais externa e o hardware físico está no núcleo. Cada camada só conversa com a vizinha, nunca pula etapas. Entender essa cadeia é a base para parar de decorar comandos e começar a entender como os sistemas são hackeados ou consertados.

## 🗺️ O Fluxo da Informação

O Obsidian vai renderizar o gráfico abaixo automaticamente. É assim que a informação viaja quando você aperta o `Enter`:

```mermaid
flowchart LR
    A["Você (Usuário)"] -->|Digita o comando| B["Terminal<br>(ex: Kitty)"]
    B -->|Envia Texto| C["Shell<br>(ex: Zsh / Bash)"]
    C -->|Faz Syscalls| D["Kernel<br>(Linux)"]
    D -->|Impulsos Elétricos| E["Hardware<br>(CPU/RAM/Disco)"]
```

---

## 🦾 1. Hardware (O Músculo Cego)
Placa-mãe, CPU, RAM, disco. Peças físicas que só entendem impulsos elétricos: 0 e 1. O hardware é burro. Ele não sabe o que é um "arquivo", uma "pasta" ou a "internet" — esses são conceitos abstratos que o software inventa para organizar o caos elétrico de um jeito que faça sentido para o cérebro humano.

---

## 🧠 2. Kernel (O Deus do Sistema)
O Kernel (núcleo) é o programa supremo com acesso direto e absoluto ao hardware. Absolutamente NADA acontece nas peças físicas sem a permissão do Kernel. 

> [!danger] KERNEL SPACE vs. USER SPACE (Conceito de Segurança)
> Por segurança, a CPU trabalha com anéis de privilégio (*Protection Rings*). 
> *   **Kernel Space (Ring 0):** Onde o Kernel opera. Tem acesso total à memória e ao hardware. Se um malware (como um *Rootkit*) entra aqui, game over, ele se torna invisível para o antivírus.
> *   **User Space (Ring 3):** Modo restrito onde rodam os programas comuns (seu navegador, o Zsh, o Kitty, o banco de dados). Eles não podem encostar no hardware. Eles precisam pedir "por favor" ao Kernel.

**O que o Kernel gerencia na prática:**
*   **Processos (Scheduler):** Decide qual programa usa a CPU e por quanto tempo (fatia de tempo).
*   **Memória:** Dá um pedaço de RAM pra cada processo e levanta muros virtuais entre eles. Se um programa tenta ler a RAM do outro, o Kernel mata ele (*Segmentation Fault*).
*   **Drivers:** Fala a "língua" alienígena de cada placa de vídeo ou rede e traduz para um padrão que o sistema entenda.
*   **Sistema de Arquivos:** Transforma blocos magnéticos do HD no conceito visual de "pastas".

### 🚪 Chamadas de Sistema (Syscalls)
Se um programa no *User Space* não pode tocar no HD, como o comando `ls` lê uma pasta? Através de **System Calls (Syscalls)**. É a "porta de atendimento" do Kernel. 

**Exemplo prático do comando `ls`:**
1. O Shell chama a syscall `execve()`: *"Kernel, executa esse binário `/usr/bin/ls` pra mim"*.
2. O programa `ls` chama a syscall `getdents()`: *"Kernel, me dá a lista de arquivos desse diretório"*.
3. O Kernel vai no HD, pega os dados e devolve.
4. O `ls` formata em texto e usa a syscall `write()`: *"Kernel, desenha essas letras na tela"*.

> [!tip] O PODER DO STRACE (Troubleshooting Avançado)
> Você pode ver a Matrix rodando ao vivo com o comando `strace`. Ele rastreia todas as syscalls de um programa.
> Tente rodar: `strace -e openat cat /etc/os-release`
> *Isso mostra exatamente como o comando `cat` abriu o arquivo a nível de Kernel.*

---

## 🗣️ 3. Shell (O Tradutor)
O Shell "envolve" o kernel (daí o nome *Shell* = Concha/Casca) e serve de intérprete. Ele pega o texto humano que você digitou (`cd`, `apt update`), valida se a sintaxe faz sentido, traduz em *Syscalls* pro Kernel, recebe a resposta e cospe na sua tela.
*O Shell é só um programa normal rodando no User Space. Ele não tem superpoderes, é apenas bom de lábia.*

**A Guerra dos Shells:**
| Shell | Perfil do Sysadmin |
| :--- | :--- |
| **Bash** | Padrão em 90% dos servidores mundiais. Raiz, indestrutível, universal. Todo script de automação (`.sh`) DEVE ser escrito nele. |
| **Zsh** | O favorito dos Devs. Permite customização extrema, temas e autocompletar puxando do histórico. |
| **Fish** | O moderninho. Vem com tudo pronto de fábrica, mas quebra a compatibilidade com scripts clássicos. |

> [!warning] O MISTÉRIO DO `$PATH`
> O Shell usa a variável de ambiente `$PATH` para saber onde procurar programas. É uma lista de pastas separadas por dois-pontos.
> Se você digita `docker` e recebe `command not found`, não significa que não está instalado, significa que a pasta do binário não está dentro do seu `$PATH`. O Shell teve preguiça de procurar no resto do HD.

---

## 📺 4. Emulador de Terminal (A Televisão)
Muita gente de TI confunde Shell com Terminal.
O Terminal (ex: **Kitty**, Alacritty, GNOME Terminal) é só o programa gráfico. É a "televisão" burra. 
1. Ele captura as teclas que seu dedo aperta.
2. Manda pro Shell.
3. Recebe o texto de volta do Shell e colore a tela pra ficar bonito.

**A Mágica do PTY (Pseudo-Terminal):**
Como o Terminal (gráfico) conversa com o Shell (texto puro)? O sistema cria um cabo virtual chamado **PTY** (`/dev/pts/X`). É por isso que se o Kitty travar e a janela fechar, um processo que você mandou pro fundo (usando `nohup` ou `&`) continua rodando no servidor — o processo está amarrado ao Shell/Kernel, e não à janelinha da interface gráfica.

---

## 🛠️ 5. Dotfiles (As Engrenagens da Customização)
No Linux, os programas guardam configurações em arquivos ocultos (que começam com um ponto `.`). Como eles geralmente ficam na sua pasta pessoal (`~/`), são chamados de **Dotfiles**.

| Arquivo/Pasta | O que faz na prática |
| :--- | :--- |
| `~/.bashrc` ou `~/.zshrc` | O "RC" vem de *Run Commands*. É o script que roda invisível toda vez que você abre o terminal. Aqui entram seus alias, cores de prompt e o comando pra chamar a arte do Neofetch/Fastfetch. |
| `~/.config/` | O diretório padrão moderno. Em vez de sujar a pasta `home` com 50 arquivos `.nome`, os programas civilizados (como o Kitty e o Starship) guardam suas pastas de configuração aqui dentro. |

---

> [!success] RESUMO DO FLUXO COMPLETO (O CICLO DA VIDA)
> Você digita `apt install htop` no **Kitty** ➡️ O Kitty manda esse texto pro **Zsh/Bash** via cabo virtual (PTY) ➡️ O Shell confere se você tem poder, traduz e dispara as *Syscalls* ➡️ O **Kernel Linux** recebe o pedido, bloqueia a RAM, aciona a placa de rede, baixa o pacote e salva no HD ➡️ O Kernel avisa o Shell que terminou ➡️ O Shell manda o texto de sucesso pro Kitty ➡️ O Kitty desenha as letras verdes brilhantes na sua cara.