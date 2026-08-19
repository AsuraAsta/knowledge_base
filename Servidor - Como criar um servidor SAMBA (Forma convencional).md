
# 📁 Servidor - Como criar um servidor SAMBA (Forma convencional e insegura)

> [!danger] AVISO DE GAMBIARRA (CHMOD 777)
> Este guia descreve a criação de um servidor de arquivos com permissões escancaradas a nível de sistema operacional (`chmod 777`) e controle rudimentar apenas via Samba. Isso **NÃO** deve ser usado em produção numa empresa séria, apenas no seu laboratório para entender o funcionamento do serviço.

## 🛠️ Fase 1 — Preparação de Usuários e Diretórios
O primeiro passo é criar os usuários no sistema e as pastas físicas onde os arquivos ficarão armazenados no servidor.

Criando os usuários no Linux:
```bash
sudo adduser oliveira
sudo adduser giovanna
```

Criando a estrutura física das pastas:
```bash
sudo mkdir -p /arquivos/estoque
sudo mkdir -p /arquivos/gestao
sudo mkdir -p /arquivos/publico
```

Definindo permissões totais nas pastas a nível de sistema (A famosa atrocidade do 777):
```bash
sudo chmod 777 -R /arquivos/estoque
sudo chmod 777 -R /arquivos/gestao
sudo chmod 777 -R /arquivos/publico
```

---

## ⚙️ Fase 2 — Instalação e Senhas de Rede
O usuário de sistema e o usuário do Samba são coisas separadas. Precisamos instalar o serviço e atrelar senhas de rede a eles.

Atualiza os repositórios e instala o Samba:
```bash
sudo apt update && sudo apt install samba -y
```

Define as senhas específicas para o acesso via rede:
```bash
sudo smbpasswd -a oliveira
sudo smbpasswd -a giovanna
```

---

## 📝 Fase 3 — Configuração do Arquivo `smb.conf`

> [!warning] REGRA DE OURO DO SYSADMIN
> Antes de editar, SEMPRE faça um backup do arquivo original.

```bash
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bkp
sudo nano /etc/samba/smb.conf
```

**Cole o conteúdo abaixo no final do arquivo.** *(Nota: Configuração corrigida para refletir os diretórios reais criados no Passo 1).*

```ini
[global]
   workgroup = ESCRITORIO
   netbios name = ubuntuserver

# --- Parâmetros Locais ---

[Gestao]
   comment = Arquivos Privados da Gestão
   path = /arquivos/gestao
   browseable = no
   writable = yes
   guest ok = no
   valid users = giovanna

[Estoque]
   comment = Arquivos de Estoque
   path = /arquivos/estoque
   browseable = yes
   writable = yes
   guest ok = no
   valid users = oliveira, giovanna
   read list = oliveira

[Publico]
   comment = Pasta de Arquivos Geral
   path = /arquivos/publico
   browseable = yes
   writable = yes
   guest ok = yes
   public = yes
   create mask = 0777
   directory mask = 0777
```

Para aplicar as mudanças, dê um tapa no daemon:
```bash
sudo systemctl restart smbd nmbd
```

---

## 🛡️ Fase 4 — Configuração do Firewall
Para que o Samba seja visível, as portas `137`, `138` (UDP) e `139`, `445` (TCP) precisam respirar.

**Se for no seu Debian/Ubuntu com UFW:**
```bash
sudo ufw allow samba
sudo ufw status
```

**Se esbarrar com um Fedora/RHEL (Firewalld):**
```bash
sudo firewall-cmd --permanent --add-service=samba
sudo firewall-cmd --reload
```

---

## 🔍 Fase 5 — Validação e Monitoramento (O Check de Qualidade)

O Samba depende de dois motores: o `smbd` (trata os arquivos) e o `nmbd` (trata os nomes na rede). 

Checa se estão rodando em verde (*active/running*):
```bash
sudo systemctl status smbd nmbd
```

**O comando mais importante do Samba (`testparm`):**
Verifica a sintaxe do arquivo de configuração e acusa se você digitou alguma merda antes mesmo de alguém tentar acessar.
```bash
testparm
```

Mostra quais usuários e IPs estão acessando o servidor neste exato momento:
```bash
sudo smbstatus
```

---

## 💻 Fase 6 — Teste de Acesso (Client)

Descubra o IP do Servidor:
```bash
hostname -I
```

*   **No Windows:** Aperte `Win + R` e digite: `\\IP_DO_SERVIDOR` (Ex: `\\192.168.2.138`).
*   **No Linux:** No gerenciador de arquivos, vá em "Outros Locais" (ou conecte pelo terminal) em: `smb://IP_DO_SERVIDOR`.

---

> [!info] 💡 Notas e Fofocas de Sysadmin
> *   **Gestao**: Está com `browseable = no`, ou seja, ela fica oculta na rede. Você precisa digitar o caminho direto para acessar (Ex: `\\IP\Gestao`).
> *   **Estoque**: O parâmetro `read list = oliveira` faz com que o coitado do Oliveira tenha apenas permissão de leitura, mesmo que o parâmetro `writable` esteja configurado como `yes` logo acima.
> *   **Publico**: Aberto para todos sem senha, com permissões máximas de criação na rede (`0777`). O paraíso dos ransomwares.
> *   **Check-list Rápido**: Se não conseguir escrever, olhe primeiro a permissão física (`chmod/chown`) e depois cheque se lembrou de definir a senha de rede com o `smbpasswd`.