
# 🐧 Comandos LINUX (O Guia Definitivo do Sysadmin)

> [!info] O Básico não basta
> Decorar `cd` e `ls` é obrigação. O que separa o suporte N1 do Analista de Infra/Sec é saber procurar texto em logs, matar processos e auditar portas de rede. Leia o manual (`man comando`) se tiver dúvida.

## 📂 Navegação e Manipulação (O Jardim de Infância)
| Comando | O que faz na prática | Exemplo de Uso |
| :--- | :--- | :--- |
| `pwd` | *Print Working Directory*. Mostra o caminho completo de onde você está. | `pwd` |
| `ls -la` | Lista tudo no diretório, incluindo arquivos ocultos (que começam com `.`) e permissões. | `ls -la /var/log` |
| `cd` | *Change Directory*. Navega entre pastas. | `cd ~` (vai pra home) / `cd ..` (volta uma) |
| `mkdir` | Cria um diretório (pasta) novo. | `mkdir ~/scripts` |
| `touch` | Cria um arquivo vazio (bom pra testes). | `touch script.sh` |
| `cp -r` | Copia arquivos. O `-r` (recursivo) copia pastas inteiras. | `cp -r /origem /destino` |
| `mv` | Move arquivos de lugar. É a gambiarra oficial do Linux para **renomear**. | `mv arquivo_velho.txt nome_novo.txt` |

> [!danger] A ARMA CARREGADA
> `rm -rf arquivo/pasta`: Apaga sem perguntar e não tem lixeira. Se rodar isso no lugar errado, já pode atualizar o LinkedIn.

---

## 📖 Leitura, Edição e A Busca Implacável
Aqui é onde você para de ser cego e começa a achar os erros do sistema.

| Comando | O que faz na prática | Exemplo de Uso |
| :--- | :--- | :--- |
| `cat` | Cospe todo o conteúdo de um arquivo na tela de uma vez. | `cat /etc/os-release` |
| `less` | Mostra o texto paginado (civilizado). Setas para navegar, `q` para sair. | `less /var/log/syslog` |
| `tail -f` | **O melhor amigo do suporte.** Cospe as últimas linhas em tempo real. Deixe rodando ao simular erros. | `tail -f /var/log/auth.log` |
| `nano` | Editor de texto raiz no terminal. | `nano /etc/ssh/sshd_config` |
| `grep` | **[AVANÇADO]** Caçador de palavras. Filtra textos gigantes buscando um termo específico. | `cat arquivo.log \| grep "ERROR"` |
| `find` | **[AVANÇADO]** Procura arquivos perdidos pelo HD baseado em nome, data ou tamanho. | `find / -name "arquivo_sumido.txt"` |

---

## ⚙️ Processos, Serviços e Sistema
Se o servidor travar ou um serviço cair, é aqui que você resolve.

| Comando | O que faz na prática | Exemplo de Uso |
| :--- | :--- | :--- |
| `top` / `htop` | O Gerenciador de Tarefas do Linux. Mostra CPU e RAM (Instale o `htop` que é colorido e melhor). | `htop` |
| `kill` | Dá um tiro na cabeça de um processo travado usando o ID dele (PID). | `kill 1234` ou `kill -9 1234` (forçado) |
| `killall` | Mata todos os processos com um nome específico. | `killall x11vnc` |
| `systemctl` | **[AVANÇADO]** O Mestre dos Serviços. Inicia, para, reinicia e habilita coisas no boot. | `sudo systemctl restart ssh` |

---

## 🛡️ Permissões e Administração
| Comando | O que faz na prática | Exemplo de Uso |
| :--- | :--- | :--- |
| `sudo` | *SuperUser DO*. O Modo Deus. Executa comandos como root. | `sudo apt update` |
| `chmod` | Altera permissões matemáticas (Read/Write/Execute). | `chmod +x script.sh` (Torna executável) |
| `chown` | Muda o Dono/Grupo de um arquivo ou diretório. | `chown asta:asta /pasta` |
| `apt` | Gerenciador de pacotes da base Debian. | `sudo apt install htop -y` |

---

## 🌐 Redes (O Kit Cibersegurança)
Você não brinca de redes sem saber usar isso aqui no terminal.

| Comando | O que faz na prática | Exemplo de Uso |
| :--- | :--- | :--- |
| `ip a` | Mostra os seus IPs e placas de rede. Esqueça o `ifconfig`, ele é coisa de velho. | `ip a` |
| `ping` | Dispara pacotes para testar se um IP ou site está respondendo e medindo a latência. | `ping 8.8.8.8` |
| `ss -tlnp` | **[AVANÇADO]** O Raio-X. Mostra quais portas TCP estão abertas e escutando no seu servidor. | `sudo ss -tlnp` |
| `curl` | Baixa arquivos ou testa se uma página web (HTTP) está respondendo via terminal. | `curl -I https://google.com` |

---

## 📊 Armazenamento
| Comando | O que faz na prática | Exemplo de Uso |
| :--- | :--- | :--- |
| `df -h` | *Disk Free*. Mostra o espaço livre no HD de forma legível (*Human readable*). | `df -h` |
| `free -h` | Mostra o uso atual da memória RAM e do Swap. | `free -h` |