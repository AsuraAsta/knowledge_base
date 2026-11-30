# 💾 Gerenciamento de Discos e Instalação do CasaOS

# Parte 1 — Gerenciando um Disco Secundário no Linux

## 01. Como ver quais discos estão conectados

Antes de formatar qualquer coisa, você precisa descobrir o identificador lógico do disco (ex: `/dev/sda`, `/dev/sdb`) para não apagar o SSD do sistema operacional por acidente.

```
lsblk -o NAME,SIZE,FSTYPE,TYPE,MOUNTPOINT,MODEL
```

- **O que o comando faz:** Lista todos os dispositivos de bloco (`list block devices`) em árvore.
    
    - `NAME`: Nome do dispositivo (`sda`, `nvme0n1`) e suas partições (`sda1`, `nvme0n1p1`).
        
    - `SIZE`: Tamanho total do disco/partição.
        
    - `FSTYPE`: Sistema de arquivos atual (`ext4`, `ntfs`, `vfat`).
        
    - `MOUNTPOINT`: Onde o disco está montado. O disco que mostra `/` é o seu sistema operacional — **nunca toque nele**.
        
    - `MODEL`: Modelo físico do fabricante do HD/SSD.
        

## 02. Como formatar uma partição

Para apagar tudo que existe na partição alvo (no nosso caso, `/dev/sda1`) e criar um sistema de arquivos nativo do Linux (`ext4`):

```
sudo mkfs.ext4 -L dados /dev/sda1
```

- **O que o comando faz:**
    
    - `mkfs.ext4` (_Make File System_): Formata a partição usando o sistema de arquivos `ext4` (padrão robusto e rápido do Linux).
        
    - `-L dados`: Define um rótulo (_Label_) amigável chamado `dados` para o disco.
        
    - `/dev/sda1`: O caminho exato da partição que será apagada e formatada.
        

## 03. Como montar o disco automaticamente no Boot (`/etc/fstab`)

No Linux, um disco formatado não aparece sozinho; você precisa criar uma pasta vazia (ponto de montagem) e configurar o sistema para "plugar" o disco nessa pasta toda vez que o servidor ligar.

### 1. Crie a pasta onde o disco vai abrir:

```
sudo mkdir -p /mnt/dados
```

- `mkdir -p`: Cria o diretório `/mnt/dados` (padrão Linux para montagens permanentes de armazenamento).
    

### 2. Descubra o UUID único da partição:

```
sudo blkid /dev/sda1
```

- `blkid`: Lê os metadados do dispositivo e mostra o **UUID** (identificador único universal). Usamos o UUID em vez de `/dev/sda1` porque, se você conectar outro HD ou pendrive no futuro, o Linux pode mudar as letras (`sda` virar `sdb`), mas o UUID nunca muda.
    

### 3. Edite a tabela de montagem do sistema (`/etc/fstab`):

```
sudo nano /etc/fstab
```

Adicione a seguinte linha no final do arquivo (usando o seu UUID):

```
UUID=df3af4e5-0937-4b43-a557-81cd379c26b3  /mnt/dados  ext4  defaults,nofail  0  2
```

- **O que cada coluna significa:**
    
    - `UUID=...`: Qual partição montar.
        
    - `/mnt/dados`: Em qual pasta ela será montada.
        
    - `ext4`: O formato do sistema de arquivos.
        
    - `defaults,nofail`: Carrega permissões padrão de leitura/escrita, e a flag `nofail` impede que o Linux trave na tela de emergência caso o HD mecânico falhe ou seja desconectado no futuro.
        
    - `0`: Desativa backup antigo de `dump`.
        
    - `2`: Define a ordem de verificação de integridade (`fsck`) no boot (`1` é reservado para o disco raiz `/`, `2` é para discos secundários).
        

### 4. Aplique a montagem e confira se funcionou:

```
sudo systemctl daemon-reload && sudo mount -a && df -h /mnt/dados
```

- `systemctl daemon-reload`: Avisa o systemd que o arquivo `/etc/fstab` foi alterado.
    
- `mount -a`: Lê o `/etc/fstab` e monta tudo que ainda não estiver montado (se houver erro de digitação, ele avisa aqui).
    
- `df -h /mnt/dados`: Mostra o espaço total, usado e livre (`disk free` em formato humano `GB/MB`) confirmando que o HD está ativo naquela pasta.
    

## 04. Como ajustar permissões e criar pastas no disco

Por padrão, uma partição recém-formatada pertence ao superusuário `root`, impedindo que seu usuário comum ou containers escrevam arquivos nela.

```
sudo chown -R asta:asta /mnt/dados && mkdir -p /mnt/dados/{samba,jellyfin} && ls -la /mnt/dados
```

- **O que cada comando faz:**
    
    - `chown -R asta:asta /mnt/dados`: Muda o dono (`change owner`) de forma recursiva (`-R`) para o usuário `asta` e grupo `asta`.
        
    - `mkdir -p /mnt/dados/{samba,jellyfin}`: Cria de uma vez as duas pastas principais para isolar os arquivos do Samba e do Jellyfin.
        
    - `ls -la /mnt/dados`: Lista todo o conteúdo da pasta mostrando permissões e o dono para confirmar que deu certo.
        

---

# Parte 2 — Instalação e Configuração do CasaOS

Com o HD de 1TB pronto em `/mnt/dados`, o próximo passo é subir o **CasaOS** (que instala automaticamente o Docker Engine e o painel web de gerenciamento):

## 05. Execute o script oficial de instalação

```
curl -fsSL https://get.casaos.io | sudo bash
```

- `curl -fsSL`: Baixa o script de instalação oficial em modo silencioso e seguindo redirecionamentos.
    
- `| sudo bash`: Executa o script diretamente como administrador para instalar o Docker, dependências e o serviço do CasaOS.
    

## 06. Acesse o painel web no navegador

Assim que o terminal exibir a mensagem de conclusão, abra o navegador em qualquer dispositivo da sua rede (ou com Tailscale ligado) e acesse:

- **Via Tailscale:** `[http://100.111.169.84](http://100.111.169.84)`
    
- **Via Rede Local:** `http://<IP_LOCAL_DO_SERVIDOR>`
    

## 07. Crie seu usuário administrador e valide o armazenamento

- Preencha o nome de usuário e senha na tela de boas-vindas do CasaOS.
    
- Abra o app **Files** no painel web, navegue até `/mnt/dados` e confirme que as pastas `samba` e `jellyfin` estão acessíveis.