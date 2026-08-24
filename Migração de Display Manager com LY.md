# 🖥️ Migração de Display Manager SDDM para Ly com Animação Matrix

## 📋 Contexto e Objetivo

Este documento registra o procedimento completo de substituição do display manager SDDM pelo Ly (TUI display manager) em ambiente EndeavourOS (Arch-based), incluindo a configuração da animação de login estilo CMatrix.

> [!info] O que é um Display Manager
> Display Manager (DM) é o serviço responsável por apresentar a tela de login gráfica/TUI e iniciar a sessão do usuário (X11 ou Wayland), invocando o Window Manager ou Desktop Environment selecionado. O systemd gerencia qual DM está ativo através do symlink `/etc/systemd/system/display-manager.service`.

---

## 🔻 Fase 1 - Removendo o Display Manager Anterior (SDDM)

Antes de instalar um novo DM, é necessário desabilitar o atual para evitar conflito de dois serviços disputando a mesma TTY.

```bash
# Verifica qual DM está atualmente configurado como padrão
ls -l /etc/systemd/system/display-manager.service

# Desabilita o SDDM e remove o symlink de display-manager.service
sudo systemctl disable sddm -f
```

> [!warning] Sobre a flag -f
> A flag `-f` (force) remove o symlink mesmo que ele aponte para uma unit diferente da que está sendo desabilitada. Use com atenção — ela ignora avisos de inconsistência que o systemd normalmente mostraria.

---

## 📦 Fase 2 - Instalando o Ly via AUR

```bash
yay -S ly
```

Após a instalação, é fundamental verificar quais arquivos de unit systemd o pacote realmente entregou, em vez de assumir o nome padrão `ly.service`:

```bash
pacman -Ql ly | grep systemd
```

Resultado esperado: