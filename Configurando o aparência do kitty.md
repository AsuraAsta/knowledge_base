# 🐱 Kitty — Personalização e Configuração de Tema

## 01. Backup e preparação

```
mkdir -p ~/.config/kitty
cp ~/.config/kitty/kitty.conf ~/.config/kitty/kitty.conf.bak
nvim ~/.config/kitty/meu-tema.conf
```

Se o `kitty.conf` ainda não existir, o `cp` reclama. É só criar um arquivo vazio com `touch ~/.config/kitty/kitty.conf`.

## 02. Conectar o arquivo do tema

No final do `~/.config/kitty/kitty.conf`, adicione:

```
include meu-tema.conf
```

Se o `kitty.conf` já tiver `foreground`, `background`, `font_size` ou `background_opacity`, apague ou comente essas linhas, porque elas podem sobrescrever o tema.

## 03. Montar o tema

Cada bloco abaixo vai dentro do `meu-tema.conf`.

### Cores principais

```
# Fundo preto-esverdeado
background              #040a06
# Cor do texto digitado
foreground              #5dbb63
# Cor da seleção com o mouse
selection_background    #1a4d2e
selection_foreground    #d8f5dc
# Cursor e links
cursor                  #b8e6a0
cursor_text_color       #040a06
url_color               #5fd6c4
```

### Translucidez

```
# 1.0 = sólido, 0.0 = invisível
background_opacity          0.75
# Permite ajustar ao vivo com Ctrl+Shift+A
dynamic_background_opacity  yes
# Desfoque do que está atrás da janela
background_blur             32
```

### Fonte, espaçamento e cursor

```
font_family             Hack Nerd Font
font_size               11.0
window_padding_width    12
cursor_shape            beam
cursor_blink_interval   0.6
```

A fonte precisa ser uma **Nerd Font** para os ícones do Powerlevel10k aparecerem. Confira as instaladas com `fc-list | grep -i "nerd"`.

### Abas e bordas

```
active_border_color     #3fae95
inactive_border_color   #1f3a2a
tab_bar_style           powerline
tab_bar_background      #07110b
active_tab_foreground   #04100a
active_tab_background   #4fcf7a
inactive_tab_foreground #7fb28a
inactive_tab_background #0f1f15
```

### Paleta ANSI (as 16 cores)

Os programas não pedem "verde 2f9e55", pedem "cor 2". O kitty decide qual tom mostrar. É por isso que mudar a paleta muda o terminal inteiro.

```
# Preto. color8 é a cor de comentários, mantenha legível
color0  #0a120c
color8  #46664d

# "Vermelho": erros, mantido distinto do verde normal
color1  #6b8f3a
color9  #9bbd4f

# "Verde"
color2  #2f9e55
color10 #4fcf7a

# "Amarelo"
color3  #8fb04a
color11 #b5d56a

# "Azul"
color4  #2a7a66
color12 #3fae95

# "Magenta"
color5  #4a8f6e
color13 #74c49a

# "Ciano"
color6  #2fa89a
color14 #5fd6c4

# "Branco"
color7  #9cc9a4
color15 #d4efd8
```

## 04. Recarregar e testar

Aperte **Ctrl+Shift+F5** para recarregar sem fechar o terminal. Se houver erro de sintaxe, o kitty mostra um aviso.

### Testar as cores de verdade

```
for i in {0..15}; do print -P "%K{$i}  $i  %k"; done
ls -la --color=always
```

Você deve conseguir distinguir todos os 16 tons. Se algum estiver ilegível, aumente o brilho da cor com aquele número.

## 05. Ajustar a opacidade ao vivo

Com `dynamic_background_opacity yes`:

|Atalho|Efeito|
|---|---|
|`Ctrl+Shift+A`, depois `L`|Mais translúcido|
|`Ctrl+Shift+A`, depois `M`|Mais sólido|
|`Ctrl+Shift+A`, depois `1`|Opacidade máxima|
|`Ctrl+Shift+A`, depois `D`|Volta ao valor do arquivo|

Quando achar o ponto ideal, fixe o valor no `background_opacity`. Referência: abaixo de `0.50`, o que está atrás da janela atrapalha a leitura.

## 06. Problemas comuns

|Sintoma|Causa provável|O que fazer|
|---|---|---|
|Mudei e nada aconteceu|Outro valor sobrescreve depois|`grep -n opacity ~/.config/kitty/*.conf`|
|Erro ao recarregar|Comentário no fim da linha|Mova o comentário para linha própria|
|Ícones quebrados no prompt|Fonte sem suporte a ícones|Use uma Nerd Font|
|Blur não funciona|Efeito desligado no KWin|Configurações → Efeitos da Área de Trabalho → Desfoque|
|Texto ilegível|Contraste baixo ou opacidade baixa|Suba o brilho da cor ou a opacidade|

## 07. Ferramentas úteis

- `kitty --debug-config` mostra a configuração **efetiva** e os erros.
    
- `kitten themes` abre um navegador de temas prontos, bom para estudar paletas de outras pessoas.
    
- `diff ~/.config/kitty/kitty.conf.bak ~/.config/kitty/kitty.conf` mostra o que você mudou.
    

## 08. Resumo rápido

1. Faça backup do `kitty.conf`.
    
2. Crie um arquivo de tema separado.
    
3. Conecte com `include` no `kitty.conf`.
    
4. Defina cores, opacidade, fonte e a paleta ANSI.
    
5. Recarregue com `Ctrl+Shift+F5` e teste.
    
6. Ajuste a opacidade ao vivo e fixe o valor que gostar.




### Cursor e animação

```
# --- Cursor ---
cursor_shape                beam
# Espessura da barra (padrao 1.5). Maior = mais grosso
cursor_beam_thickness       3.0
# Piscar a cada 0.6s, suave
cursor_blink_interval       0.6 ease-in-out
# Para de piscar apos 15s parado, pra nao cansar a vista
cursor_stop_blinking_after  15.0

# --- Rastro do cursor ---
# Tempo da animacao em segundos. 0 desliga o rastro
cursor_trail                180
# Quanto o cursor precisa andar (em celulas) pra disparar o rastro
cursor_trail_decay          0.1 0.4
cursor_trail_start_threshold 2
# Cor do rastro. Se omitir, usa a cor do cursor
cursor_trail_color          #4fcf7a
```