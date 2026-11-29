# 🚀 Tutorial de Instalação e Configuração do Rofi no KDE Plasma (EndeavourOS)

## Fase 1 — Conceito

O Rofi é um aplicativo de menu/launcher para sistemas Linux, utilizado como substituto ou complemento de lançadores nativos de ambientes gráficos. Diferente de daemons residentes, o Rofi é executado sob demanda: ele não escuta atalhos de teclado por conta própria. O disparo do aplicativo através de uma combinação de teclas depende de um componente externo responsável pelo gerenciamento de atalhos globais do sistema.

No ambiente KDE Plasma, esse componente é o **kglobalaccel**, serviço responsável por registrar e associar combinações de teclas a ações e comandos em todo o sistema.

> [!info] Sobre o KRunner
> O KDE Plasma já possui um lançador nativo, o KRunner, que por padrão pode estar associado à combinação **Alt+Espaço**. Antes de configurar o atalho do Rofi, é necessário verificar e, se aplicável, remover essa associação para evitar conflito de atalhos.

## KDE Plasma / Wayland

---

## 1. 📦 Instalação

Instale a versão com suporte nativo ao Wayland e uma Nerd Font para os ícones da barra de busca renderizarem corretamente:

```
sudo pacman -S rofi-wayland ttf-jetbrains-mono-nerd
```

- _Verificação:_ Rode `rofi -show drun -show-icons` para confirmar que o lançador abre (pressione `Esc` para fechar).
    

---

## 2. ⌨️ Definir como Lançador Principal (`Alt + Space`)

No KDE Plasma, o atalho `Alt + Space` pertence ao KRunner por padrão e precisa ser liberado antes de apontar para o Rofi.

### 1. Desativar no KRunner

- Acesse **Configurações do Sistema** > **Teclado** > **Atalhos**.
    
- Busque por `KRunner`, desmarque o atalho `Alt+Space` em **Mostrar o KRunner** e clique em **Aplicar**.
    

### 2. Vincular ao Rofi

- Na mesma tela, clique em **Adicionar novo** > **Comando ou Script...**.
    
- **Comando:** `rofi -show drun -show-icons`
    
- **Nome:** `Rofi Launcher`
    
- Clique em **Adicionar**, selecione o item criado, clique em **+ Adicionar atalho personalizado**, pressione `Alt + Space` e clique em **Aplicar**.
    
- _Verificação:_ Pressione `Alt + Space` na área de trabalho; o Rofi deve abrir no centro da tela.
    

---

## 3. 🎨 Customização Visual (Tema Neutro Translúcido)

### 📁 Criar estrutura de pastas

```
mkdir -p ~/.config/rofi/themes
```

### ⚙️ Arquivo principal (`~/.config/rofi/config.rasi`)

```
nano ~/.config/rofi/config.rasi
```

Cole o conteúdo abaixo, salve (`Ctrl + O`, `Enter`) e saia (`Ctrl + X`):

```
configuration {
    modi: "drun,run,window";
    show-icons: true;
    icon-theme: "Papirus-Dark";
    font: "JetBrainsMono Nerd Font 11";
    display-drun: " ";
    display-run: " ";
    display-window: " ";
    drun-display-format: "{name}";
    sidebar-mode: false;
    hover-select: true;
    me-select-entry: "";
    me-accept-entry: "MousePrimary";
}

@theme "~/.config/rofi/themes/neutral-glass.rasi"
```

### 🪟 Arquivo de tema (`~/.config/rofi/themes/neutral-glass.rasi`)

```
nano ~/.config/rofi/themes/neutral-glass.rasi
```

Cole o conteúdo abaixo, salve (`Ctrl + O`, `Enter`) e saia (`Ctrl + X`):

```
* {
    bg-glass:       rgba(15, 17, 23, 0.78);
    bg-input:       rgba(255, 255, 255, 0.06);
    bg-selected:    rgba(255, 255, 255, 0.14);
    border-glass:   rgba(255, 255, 255, 0.16);
    text-main:      rgba(245, 247, 250, 0.95);
    text-muted:     rgba(245, 247, 250, 0.45);

    background-color: transparent;
    text-color:       @text-main;
    margin:           0px;
    padding:          0px;
    spacing:          0px;
}

window {
    location:         center;
    anchor:           center;
    width:            560px;
    border-radius:    16px;
    background-color: @bg-glass;
    border:           1px solid;
    border-color:     @border-glass;
    padding:          18px;
}

mainbox {
    spacing:  14px;
    children: [ inputbar, listview ];
}

inputbar {
    background-color: @bg-input;
    border:           1px solid;
    border-color:     rgba(255, 255, 255, 0.08);
    border-radius:    10px;
    padding:          12px 14px;
    spacing:          10px;
    children:         [ prompt, entry ];
}

prompt {
    text-color: @text-muted;
    font:       "JetBrainsMono Nerd Font 12";
}

entry {
    placeholder:       "Buscar aplicativo...";
    placeholder-color: @text-muted;
    cursor:            text;
}

listview {
    columns:      1;
    lines:        7;
    fixed-height: false;
    dynamic:      true;
    scrollbar:    false;
    spacing:      6px;
}

element {
    padding:       10px 12px;
    spacing:       12px;
    border-radius: 10px;
    orientation:   horizontal;
}

element normal.normal,
element alternate.normal {
    background-color: transparent;
    text-color:       @text-main;
}

element selected.normal {
    background-color: @bg-selected;
    border:           1px solid;
    border-color:     rgba(255, 255, 255, 0.18);
    text-color:       #ffffff;
}

element-icon {
    size:             26px;
    vertical-align:   0.5;
}

element-text {
    vertical-align:   0.5;
    text-color:       inherit;
}
```

- _Verificação:_ Pressione `Alt + Space` e confirme que a janela abre com fundo escuro translúcido, bordas arredondadas e ícones alinhados.
    

---

## 4. 🔧 Ajustes Rápidos no Tema

- **Opacidade do fundo:** Altere o último valor (`0.78`) em `bg-glass: rgba(15, 17, 23, 0.78);` (valores entre `0.65` e `0.90`).
    
- **Largura da janela:** Altere `width: 560px;` no bloco `window`.
    
- **Quantidade de itens visíveis:** Altere `lines: 7;` no bloco `listview`.