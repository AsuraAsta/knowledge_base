
# 🧱 Servidor - Apagando e Configurando Portas no UFW

> [!info] O Objetivo: Parede de Fogo (Firewall)
> Prática guiada: configuração de firewall (UFW) em um servidor Linux — bloqueio total de entrada, liberação seletiva de portas/serviços e restrição por sub-rede (LAN).

## 🛠️ Fase 1 — Instalação e Preparação do Terreno
O UFW não faz nada até você mandar. Aqui instalamos o pacote e cravamos as leis universais do castelo: bloquear tudo que tenta entrar, permitir tudo que sai.

```bash
sudo apt update
sudo apt install ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

## 🛟 Fase 2 — O Salva-Vidas (Garantindo o Acesso)
**ANTES** de ligar o muro de choque, você **TEM** que garantir que a sua porta de administração (SSH) seja um VIP — senão você se tranca do lado de fora do seu próprio servidor igual um imbecil.

```bash
sudo ufw allow 49022/tcp
```

> [!note] Porta Customizada
> `49022` foi a porta SSH customizada que você configurou para fugir dos bots. Se um dia estiver mexendo num servidor novo ou padrão, lembre-se que a porta original é a `22/tcp`.

## ⚡ Fase 3 — Ligando o Disjuntor
Com o salva-vidas configurado, ativamos o serviço e mandamos ele subir junto com o boot do sistema.

```bash
sudo ufw enable
```

## 🧹 Fase 4 — A Auditoria e a Faxina (Limpando o Lixo)
Se você cometeu a atrocidade de deixar serviços como banco de dados expostos, precisa limpar as regras. Primeiro, pedimos a lista numerada:

```bash
sudo ufw status numbered
```
Isso mostra todas as regras com um índice `[ 1 ]`, `[ 2 ]`, etc. Para apagar, usamos a guilhotina cirúrgica:

```bash
sudo ufw delete NUMERO_DA_REGRA
```

> [!danger] REGRA DE OURO PARA NÃO FAZER MERDA
> Apague sempre do número **MAIOR** para o número **MENOR**. Se você apagar a regra 1, a regra 2 vira a nova 1 — e você acaba apagando a regra errada na sequência, fodendo o seu firewall.

## 🚧 Fase 5 — A Cerca VIP (Restrição por Sub-rede)
Com o lixo apagado e só o SSH liberado, devolvemos o acesso ao Samba e ao MySQL — mas dessa vez restrito **APENAS** à rede da sua casa (sua LAN), para ninguém de fora ter a menor chance de bisbilhotar.

```bash
sudo ufw allow from 192.168.2.0/24 to any app Samba
sudo ufw allow from 192.168.2.0/24 to any port 3306/tcp
```

## 🏆 Fase 6 — O Selo de Qualidade Sysadmin
Verificação final. Rode o `sudo ufw status` e chore de emoção vendo tudo limpo, seguro e restrito estritamente ao que precisa funcionar.