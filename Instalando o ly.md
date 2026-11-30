# 🟩 Ly — Instalação e Configuração com Efeito Matrix

Aqui está o passo a passo completo para instalar, configurar e ativar o `ly` com efeito Matrix no CachyOS / Arch Linux:

## 01. Instalar o `ly`

Instale o pacote oficial pelo `pacman`:

```
sudo pacman -S ly
```

_Verificação:_ O comando termina sem erros e instala o binário `/usr/bin/ly` e o arquivo `/etc/ly/config.ini`.

## 02. Descobrir qual Display Manager está ativo

Antes de ativar o `ly`, descubra qual gerenciador de login atual está segurando o boot (no CachyOS recente costuma ser o `plasmalogin.service` ou `sddm.service`):

```
systemctl status display-manager.service
```

_Verificação:_ Observe o nome do serviço na primeira linha da saída (ex: `● plasmalogin.service` ou `● sddm.service`).

## 03. Trocar o Display Manager pelo `ly`

Desative o serviço encontrado no passo anterior, libere o TTY2 e habilite o `ly`:

```
sudo systemctl disable plasmalogin.service
sudo systemctl disable getty@tty2.service
sudo systemctl enable ly@tty2.service
```

_(Nota: substitua_ `_plasmalogin.service_` _pelo serviço que apareceu no seu passo 2. Se_ `_ly@tty2.service_` _não existir na sua build, use_ `_sudo systemctl enable ly.service_`_).Verificação:_ Rode `systemctl is-enabled ly@tty2.service` e confirme que o retorno é `enabled`.

## 04. Ativar o efeito Matrix e a cor verde

Abra o arquivo de configuração principal com o `nano`:

```
sudo nano /etc/ly/config.ini
```

Localize (`Ctrl + W`) e altere as seguintes chaves no arquivo para ativar a animação e definir o verde vivo (`0x0000FF00`) com ponta branca (`0x00FFFFFF`):

```
animation = matrix
cmatrix_fg = 0x0000FF00
cmatrix_head_col = 0x00FFFFFF
```

Salve com `Ctrl + O`, aperte `Enter` e saia com `Ctrl + X`.

_Verificação:_ Rode `grep -E "^(animation|cmatrix_fg|cmatrix_head_col)" /etc/ly/config.ini` e confirme que as três linhas estão sem `#` e com os valores corretos.

## 05. Reiniciar e validar

Reinicie o sistema para carregar o novo Display Manager:

```
sudo reboot
```

_Verificação:_ O sistema deve iniciar direto na tela de login do `ly` com os caracteres verdes do Matrix caindo no fundo, sem nenhuma tela gráfica sobrepondo. _(Em caso de emergência, aperte_ `_Ctrl + Alt + F3_` _para abrir um terminal e reativar o serviço antigo)._