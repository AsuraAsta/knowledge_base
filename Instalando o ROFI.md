# 🚀 Tutorial de Instalação e Configuração do Rofi no KDE Plasma (EndeavourOS)

## Fase 1 — Conceito

O Rofi é um aplicativo de menu/launcher para sistemas Linux, utilizado como substituto ou complemento de lançadores nativos de ambientes gráficos. Diferente de daemons residentes, o Rofi é executado sob demanda: ele não escuta atalhos de teclado por conta própria. O disparo do aplicativo através de uma combinação de teclas depende de um componente externo responsável pelo gerenciamento de atalhos globais do sistema.

No ambiente KDE Plasma, esse componente é o **kglobalaccel**, serviço responsável por registrar e associar combinações de teclas a ações e comandos em todo o sistema.

> [!info] Sobre o KRunner
> O KDE Plasma já possui um lançador nativo, o KRunner, que por padrão pode estar associado à combinação **Alt+Espaço**. Antes de configurar o atalho do Rofi, é necessário verificar e, se aplicável, remover essa associação para evitar conflito de atalhos.

## Fase 2 — Pré-requisitos

| Item | Descrição |
|---|---|
| Distribuição | EndeavourOS (baseado em Arch Linux) |
| Ambiente gráfico | KDE Plasma |
| Tipo de sessão | X11 ou Wayland (verificação necessária) |
| Privilégios | Acesso a `sudo` ou AUR helper (`paru`/`yay`) |

Para identificar o tipo de sessão em uso:

```bash
loginctl show-session $(loginctl | grep $(whoami) | awk '{print $1}') -p Type
```

## Fase 3 — Instalação do Rofi

De acordo com o tipo de sessão identificado na fase anterior, utilize o pacote correspondente:

```bash
# Sessão X11
sudo pacman -S rofi
```

```bash
# Sessão Wayland
paru -S rofi-wayland
```

> [!warning] Compatibilidade com Wayland
> O pacote `rofi` da distribuição oficial possui suporte limitado a sessões Wayland. Nesses casos, recomenda-se o uso do fork mantido pela comunidade, `rofi-wayland`, disponível via AUR.

## Fase 4 — Preparação do Diretório de Configuração

O Rofi utiliza um arquivo de configuração no formato RASI, localizado por padrão em `~/.config/rofi/config.rasi`. Como esse diretório não existe por padrão, ele deve ser criado antes de qualquer edição de arquivo:

```bash
mkdir -p ~/.config/rofi
```

Validação da criação do diretório:

```bash
ls -la ~/.config/rofi
```

> [!danger] Erro comum
> Tentar criar o arquivo `config.rasi` diretamente com um editor de texto (`nano`, `vim`) sem que o diretório pai exista resultará em erro do tipo "Arquivo ou diretório inexistente". O diretório deve sempre ser criado previamente com `mkdir -p`.

## Fase 5 — Remoção do Conflito de Atalho (KRunner)

1. Acessar **Configurações do Sistema → Atalhos → Atalhos Globais**
2. Localizar o item **KRunner**
3. Verificar se a combinação **Alt+Espaço** está associada a esse item
4. Caso esteja, remover a associação ou substituí-la por outra combinação (exemplo: Meta+R)
5. Aplicar as alterações

## Fase 6 — Criação do Atalho Customizado para o Rofi

1. Em **Configurações do Sistema → Atalhos**, acessar a seção **Atalhos Personalizados**
2. Clicar em **Adicionar Novo → Comando ou Script...**
3. Definir um nome identificador, por exemplo: `Rofi Launcher`
4. No campo de comando, inserir:

```bash
rofi -show drun
```

5. Na aba de gatilho (Trigger), capturar a combinação **Alt+Espaço**
6. Aplicar as alterações

> [!success] Resultado esperado
> Ao pressionar Alt+Espaço, o Rofi deve ser exibido em modo `drun` (aplicativos instalados), substituindo a chamada anterior do KRunner nessa combinação.

## Fase 7 — Teste Manual

Antes de depender exclusivamente do atalho configurado, recomenda-se validar a execução do comando diretamente via terminal:

```bash
rofi -show drun
```

## Fase 8 — Personalização Visual (Introdução)

O Rofi permite personalização completa de sua interface através de arquivos de tema no formato **RASI** (Rofi Advanced Style Information), armazenados no arquivo `~/.config/rofi/config.rasi` criado na Fase 4.

A personalização segue uma hierarquia de widgets fixa, onde cada elemento da interface pode ser estilizado individualmente:

| Widget | Função |
|---|---|
| `window` | Janela principal do Rofi |
| `mainbox` | Container que organiza os demais elementos |
| `inputbar` | Barra de entrada de texto |
| `prompt` | Rótulo exibido antes do campo de busca |
| `entry` | Campo de digitação da busca |
| `listview` | Lista de resultados exibidos |
| `element` | Cada item individual da lista |
| `element-icon` | Ícone de cada item |
| `element-text` | Texto de cada item |

Cada `element` possui estados combinados de seleção e paridade de linha (`normal`, `alternate`, `selected`, `active`, `urgent`), que devem ser definidos individualmente para garantir consistência visual em toda a listagem — a omissão de algum desses estados resulta na aplicação do tema padrão embutido do Rofi para os itens não cobertos.

> [!info] Ferramenta de apoio
> O comando `rofi -dump-theme` exibe a estrutura RASI do tema atualmente em uso, servindo como referência para identificar nomes de seções e propriedades disponíveis para customização.

A definição do arquivo de tema é feita através de blocos de propriedades (cor de fundo, cor de texto, bordas, espaçamento, tipografia) associados a cada um dos widgets listados acima, permitindo controle total sobre a aparência final do lançador.


 nano ~/.config/rofi/config.rasi


configuration {
    modi: "drun,run,window";
    show-icons: true;
    icon-theme: "Papirus";
    drun-display-format: "{icon} {name}";
    location: 0;
    disable-history: false;
    hide-scrollbar: true;
    display-drun: "drun";
}

@theme "/dev/null"

window {
    width: 35%;
    border-radius: 12px;
    background-color: rgba(30, 32, 40, 0.65); /* Fundo escuro translúcido */
    padding: 20px;
}

mainbox {
    background-color: transparent;
    children: [inputbar, listview];
    spacing: 15px;
}

inputbar {
    background-color: transparent;
    padding: 10px;
    children: [prompt, entry];
}

prompt {
    background-color: transparent;
    text-color: #ffffff;
    padding: 0 10px 0 0;
}

entry {
    background-color: transparent;
    text-color: #ffffff;
}

listview {
    background-color: transparent;
    columns: 1;
    lines: 7;
    spacing: 4px;
}

element {
    background-color: transparent;
    padding: 10px;
    border-radius: 6px;
    text-color: #cccccc;
}

element selected {
    background-color: rgba(255, 255, 255, 0.1);
    text-color: #ffffff;
}

element-icon {
    background-color: transparent;
    size: 24px;
    padding: 0 12px 0 0;
}

element-text {
    background-color: transparent;
    text-color: inherit;
    vertical-align: 0.5;
}