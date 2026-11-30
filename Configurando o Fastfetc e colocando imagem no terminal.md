# 🖥️ Fastfetch — Configuração com Imagem e Inicialização Automática

O fastfetch é um programa que mostra informações do sistema. Para ele aparecer sozinho, você só precisa de uma linha no arquivo de inicialização do seu shell (`~/.zshrc` no zsh, `~/.bashrc` no bash), porque esse arquivo é lido toda vez que um terminal abre. A imagem é configurada no arquivo do próprio fastfetch, o `config.jsonc`.

**Requisito:** a imagem real só aparece em terminais que suportam um protocolo gráfico, como o **kitty**, WezTerm e Ghostty. Em terminais sem isso, o fastfetch mostra ASCII.

---

## 01. Instalar

```bash
# Arch / EndeavourOS / CachyOS
sudo pacman -S --needed fastfetch imagemagick

# Debian / Ubuntu (versões recentes)
sudo apt install fastfetch imagemagick
```

O ImageMagick serve para redimensionar a imagem no passo 3.

## 02. Criar o arquivo de configuração

```bash
mkdir -p ~/.config/fastfetch
fastfetch --gen-config
```

Isso cria o arquivo `~/.config/fastfetch/config.jsonc`, que é onde você controla tudo.

## 03. Preparar a imagem

Coloque a imagem na pasta do fastfetch e diminua o tamanho. Uma imagem de vários MB deixa a abertura do terminal lenta.

```bash
cd ~/.config/fastfetch/
mv logo.png logo-original.png        # guarda o original
magick logo-original.png -resize 500x logo.png
ls -lh                               # confira o tamanho
```

O resultado deve ficar na casa de algumas centenas de KB, no máximo.

## 04. Configurar a imagem

Abra o arquivo (`nvim ~/.config/fastfetch/config.jsonc` ou o editor que preferir) e deixe assim:

```jsonc
{
  "$schema": "https://github.com/fastfetch-cli/fastfetch/raw/dev/doc/json_schema.json",
  "logo": {
    "type": "kitty-direct",
    "source": "/home/SEU_USUARIO/.config/fastfetch/logo.png",
    "width": 34,
    "padding": { "top": 1, "left": 2, "right": 3 }
  },
  "display": {
    "separator": "   "
  },
  "modules": [
    "title",
    "separator",
    "os",
    "kernel",
    "uptime",
    "shell",
    "wm",
    "theme",
    "terminal",
    "cpu",
    "gpu",
    "memory",
    "disk",
    "localip"
  ]
}
```

### O que cada parte faz:

- **`type`:** como a imagem é enviada ao terminal. `kitty-direct` é o mais confiável no kitty.
- **`source`:** o caminho da imagem. Use o caminho **completo** (troque `SEU_USUARIO` pelo seu usuário) e evite o `~`.
- **`width`:** a largura em colunas do terminal, não em pixels. Maior número, imagem maior. A altura é calculada sozinha, então não use `height`, que pode distorcer.
- **`padding`:** espaço em volta da imagem.
- **`modules`:** a lista do que aparece. Apague uma linha para tirar o módulo, mas o **último item não pode ter vírgula**.

## 05. Testar antes de automatizar

```bash
fastfetch --config ~/.config/fastfetch/config.jsonc --show-errors
```

Se a imagem apareceu, está tudo certo. Se apareceu o ASCII do sistema, veja a seção de problemas no fim.

## 06. Abrir junto com o terminal

Faça backup do arquivo antes de editar:

```bash
cp ~/.zshrc ~/.zshrc.bak
```

Adicione estas linhas no **topo** do `~/.zshrc`, antes de qualquer outra coisa:

```zsh
if [[ -o interactive && -t 1 && -z "$FASTFETCH_RAN" ]]; then
    export FASTFETCH_RAN=1
    fastfetch --config ~/.config/fastfetch/config.jsonc
fi
```

### O que cada condição faz:

- **`-o interactive`:** só roda em terminais que você usa de verdade, e não em scripts.
- **`-t 1`:** confirma que a saída é um terminal real, o que a imagem exige.
- **`-z "$FASTFETCH_RAN"`:** evita repetir quando você abre um shell dentro de outro.

**Por que no topo?** Se você usa o Powerlevel10k, ele tem o "instant prompt", que captura a saída do terminal no início do arquivo. Qualquer coisa que imprima depois disso gera o aviso gigante e quebra a imagem. Colocando o fastfetch antes, os dois convivem bem.

Se você usa **bash**, o processo é o mesmo no `~/.bashrc`, trocando `-o interactive` por `[[ $- == *i* ]]`.

Para ver o resultado, abra uma **janela nova** do terminal ou rode `exec zsh`.

---

## 07. Problemas comuns

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| Aparece o ASCII do sistema, sem imagem | Caminho errado ou arquivo inexistente | `ls -la ~/.config/fastfetch/` e confira o nome |
| Idem, mas o arquivo existe | Formato diferente da extensão | `file ~/.config/fastfetch/logo.png` |
| Imagem distorcida | `height` junto com `width` | Remova o `height` |
| Erro de sintaxe | Vírgula sobrando ou faltando no JSON | `fastfetch --show-errors` |
| Aviso do p10k voltou | A chamada saiu do topo do `.zshrc` | Mova o bloco para a linha 1 |
| Abertura do terminal lenta | Imagem muito pesada | Reduza com `magick` |

## 08. Resumo rápido

1. Instale `fastfetch` e `imagemagick`.
2. Gere a config com `fastfetch --gen-config`.
3. Reduza a imagem com `magick`.
4. Configure o bloco `"logo"` com `kitty-direct` e o caminho completo.
5. Teste com `fastfetch --show-errors`.
6. Coloque o bloco de inicialização no **topo** do `.zshrc`.

## 09. O que estudar a seguir

A **ordem de carregamento dos arquivos de inicialização do shell** (`.zshenv`, `.zprofile`, `.zshrc`) e a diferença entre shell interativo e não interativo. Essa base explica por que a posição de uma linha no `.zshrc` muda o resultado.

Quer que eu te mande referências para estudar isso direito (docs do fastfetch, wiki do Arch sobre zsh, man pages) ou o seu cérebro de N1 já deu tela azul por hoje? Se preferir, também posso transformar este tutorial em um arquivo para guardar no seu Notion.