# 🐳 Deploy de Servidor Samba Isolado via Docker

> [!info] OBJETIVO
> Este documento estabelece o Procedimento Operacional Padrão (POP) para a orquestração de um servidor Samba (SMB/CIFS) em ambiente Linux utilizando containers Docker. O foco desta documentação abrange o isolamento do serviço, o hardening de portas atreladas à interface de rede, restrições via `hosts allow` e o mapeamento de Listas de Controle de Acesso (ACLs) independentes do host.

## 1. Arquitetura da Solução e Hardening

A implantação utiliza a imagem oficial `dperson/samba`. Para mitigar vetores de ataque e exposição indevida do serviço, a arquitetura implementa duas camadas de segurança críticas:

1. **Port Binding Específico:** As portas do protocolo (139 e 445) não são expostas em `0.0.0.0` (todas as interfaces), mas sim restritas ao IP físico local do servidor (`192.168.2.139`).
2. **Filtro de Camada de Aplicação:** O parâmetro interno do Samba (`hosts allow`) é configurado para realizar o drop de qualquer pacote que não origine da sub-rede local definida (`192.168.2.0/24`).

## 2. Preparação do Diretório de Dados (Bind Mount)

Pressupõe-se que a unidade de armazenamento (HD) já esteja particionada e montada no host. Antes do deploy do container, as pastas alvo devem ser criadas e o *Ownership* deve ser ajustado para garantir que o daemon do Docker possua privilégios de I/O.

```bash
# Criação da estrutura de diretórios para o roteamento do Samba
sudo mkdir -p /mnt/samba_hd/private /mnt/samba_hd/arquivos

# Transferência de propriedade para o usuário operacional (UID/GID 1000)
sudo chown -R 1000:1000 /mnt/samba_hd
```

## 3. Matriz de Controle de Acesso (ACLs)

O ecossistema provisionado divide os diretórios com base no princípio do menor privilégio. Usuários do Samba são gerenciados pelo motor do container, não possuindo vínculo com o `/etc/passwd` do host.

| **Share (Pasta)** | **Visibilidade na Rede** | **Base de Acesso** | **Usuários Permitidos** | **Exceção de Escrita (Write List)** | **Perfil do Diretório** |
| ----------------- | ------------------------ | ------------------ | ----------------------- | ----------------------------------- | ----------------------- |
| `private`         | Sim                      | Somente Leitura    | `asta`                  | `asta`                              | Confidencial/Restrito   |
| `arquivos`        | Sim                      | Somente Leitura    | `asta`, `user`          | `asta`                              | Público para Leitura    |

## 4. Manifesto de Orquestração (docker-compose)

Crie o arquivo de infraestrutura como código (IaC) no diretório designado para o serviço:

```bash
mkdir -p ~/docker/samba
cd ~/docker/samba
nano docker-compose.yml
```

Insira o escopo abaixo, ajustando as senhas provisórias para credenciais fortes antes do deploy.

```yaml
services:
  samba:
    image: dperson/samba
    container_name: samba_homelab
    restart: unless-stopped
    environment:
      - USERID=1000
      - GROUPID=1000
    ports:
      # Hardening: Exposição exclusiva na interface da rede local
      - "192.168.2.139:139:139/tcp"
      - "192.168.2.139:445:445/tcp"
      - "192.168.2.139:137:137/udp"
      - "192.168.2.139:138:138/udp"
    volumes:
      # Bind Mount: Mapeamento do HD físico para a raiz do servidor SMB
      - /mnt/samba_hd:/share
    command:
      # --- DIRETRIZES DE SEGURANÇA GLOBAIS ---
      - '-g'
      - 'hosts allow = 192.168.2.0/24 127.0.0.1'
      
      # --- PROVISIONAMENTO DE USUÁRIOS (SAMBA ENGINE) ---
      - '-u'
      - 'asta;InsiraSenhaAdminAqui'
      - '-u'
      - 'user;InsiraSenhaLeitorAqui'
      
      # --- APLICAÇÃO DAS REGRAS DE COMPARTILHAMENTO ---
      # Sintaxe base: nome;/caminho;visível;readonly;convidado;valid_users;admins;write_list
      
      # Compartilhamento 1: Restrito ao Admin
      - '-s'
      - 'private;/share/private;yes;no;no;asta;asta;asta'
      
      # Compartilhamento 2: Leitura unificada, gravação restrita
      - '-s'
      - 'arquivos;/share/arquivos;yes;yes;no;asta,user;asta;asta'
```

## 5. Execução e Homologação

Para iniciar a stack e instanciar o container em background, execute:

```bash
docker compose up -d
```

> [!warning] DIAGNÓSTICO DE INICIALIZAÇÃO
>
> É imperativo verificar o output de inicialização do serviço para certificar-se de que não houve quebra na sintaxe do ponto de montagem ou na declaração das flags no parâmetro `command`.
>
> Utilize: `docker logs samba_homelab`

Para homologar a implantação, utilize a ferramenta cliente de SMB em um terminal externo (ex: Arch Linux) operando na mesma sub-rede, validando as restrições da ACL do usuário de nível mais baixo (`user`):

```bash
# Realiza a listagem dos shares utilizando credencial de usuário de leitura
smbclient -L //192.168.2.139 -U user
```

> [!success] RESULTADO ESPERADO
>
> O serviço deve recusar acesso do usuário `user` à partição `private`, permitindo navegação exclusiva em `arquivos` sem privilégios de gravação. O acesso subsequente com o usuário `asta` deve garantir controle total sobre a árvore de diretórios.
