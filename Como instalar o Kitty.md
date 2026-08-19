
# 🐱 Terminal - Instalação e Customização do Kitty

> [!info] O Terminal Turbinado na GPU
> O Kitty é um terminal focado em performance que utiliza a **GPU** (Placa de Vídeo) para renderização em vez da CPU. Ideal para quem trabalha com muitos processos simultâneos (Bancos de dados, Servidores, Docker) e não quer o terminal travando ou engasgando.

## 📦 Fase 1 — Instalação (Debian/Ubuntu/Mint)

**Via Repositório (Jeito Estável e Simples):**
```bash
sudo apt update && sudo apt install kitty -y
```

**Via Script Oficial (Se quiser a versão mais arriscada e atual):**
```bash
curl -L [https://sw.kovidgoyal.net/kitty/installer.sh](https://sw.kovidgoyal.net/kitty/installer.sh) | sh /dev/stdin
```

---

## 🎨 Fase 2 — Configuração e Personalização (O Tema Neon)
Ao contrário de terminais Nutella com interfacezinha de botões, o Kitty guarda as configurações como um Sysadmin raiz: em um arquivo de texto oculto.

Crie a pasta de configuração e o arquivo:
```bash
mkdir -p ~/.config/kitty
nano ~/.config/kitty/kitty.conf
```

**Código de Personalização (Tema Roxo Neon):**
Copie e cole isso dentro do arquivo `kitty.conf`:

```ini
# --- Configurações Visuais ---
font_family      Monospace
font_size        12.0
background_opacity 0.85
background       #0a0a0a
foreground       #cf94ff

# --- Cursor e Cores ---
cursor           #bf00ff
cursor_shape     block
color2           #800080
color10          #bf00ff

# --- Layouts de Janela ---
enabled_layouts  grid, tall, fat, stack
window_padding_width 10

# --- Atalhos ---
# Recarregar configuração do Kitty: Ctrl+Shift+F5
```
*(Salve com `Ctrl+O`, `Enter` e feche com `Ctrl+X`)*.

---

## ⚙️ Fase 3 — Definir como Terminal Padrão
Para que o sistema abra o Kitty maravilhosamente quando você esmagar as teclas `Ctrl + Alt + T`.

**Passo A (Forçando no núcleo do Sistema):**
Instale o Kitty na lista de alternativas do sistema operacional:
```bash
sudo update-alternatives --install /usr/bin/x-terminal-emulator x-terminal-emulator /usr/bin/kitty 50
```

Abra o menu de seleção e escolha o número correspondente ao Kitty:
```bash
sudo update-alternatives --config x-terminal-emulator
```

**Passo B (Na Interface Gráfica do Linux Mint):**
1. Vá no menu do sistema em **Aplicativos Preferenciais**.
2. Na aba de "Sistema" ou "Terminal", selecione o **Kitty** no menu suspenso.

---

## ⌨️ Fase 4 — Cheat Sheet: Atalhos de Produtividade (Canivete Suíço)

O Kitty usa o conceito de *Multiplexer* nativo. Você não precisa abrir vários programas, você divide a tela dele mesmo. Pare de usar o mouse e aprenda os combos:

| Comando / Atalho | O que faz na prática |
| :--- | :--- |
| `Ctrl + Shift + Enter` | **O Mais Importante:** Abre uma nova janela do terminal dividindo a tela atual (Split). |
| `Ctrl + Shift + L` | Altera o Layout da tela (muda de janelas lado a lado para cima/baixo, etc). |
| `Ctrl + Shift + ]` ou `[` | Navega o foco do teclado entre as janelas divididas na mesma aba. |
| `Ctrl + Shift + T` | Abre uma **nova Aba** superior limpa (Tab). |
| `Ctrl + Shift + Setas (Dir/Esq)` | Navega rapidamente entre as abas abertas. |
| `Ctrl + Shift + W` | Fecha a janela atual (ou a aba, se só tiver uma janela). |
| `Ctrl + Shift + =` ou `-` | Aumenta ou diminui o zoom da fonte rapidamente. |
| `Ctrl + Shift + Backspace` | Reseta o tamanho da fonte para o padrão. |
| `Ctrl + Shift + F5` | Recarrega as configurações do `kitty.conf` em tempo real sem precisar fechar tudo. |

> [!success] FLUXO DE TRABALHO
> Com esses atalhos, você deixa uma aba rodando o monitoramento do servidor (`htop`), divide a tela da segunda aba com o banco de dados e os logs do Docker e vira o Neo na Matrix.