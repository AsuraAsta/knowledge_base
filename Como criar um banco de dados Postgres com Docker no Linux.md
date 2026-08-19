# 🐘 PostgreSQL com Docker no Debian — Guia Completo

---
## Fase 1 — O Lote de Terra _(Isolamento de Namespace)_

> [!info] Organização do ambiente  
> Evite espalhar arquivos de configuração diretamente pela sua pasta de usuário.
> 
> Cada serviço deve possuir seu próprio diretório. Dessa forma, a estrutura do homelab fica organizada e facilita a manutenção dos containers, volumes e arquivos de configuração.

### Criando o diretório do PostgreSQL

O primeiro passo é criar a pasta do projeto e entrar nela:

```bash
# Cria a pasta do projeto, caso ela ainda não exista
mkdir -p ~/docker/postgres

# Entra no diretório do projeto
cd ~/docker/postgres
```

### Estrutura criada

Após executar os comandos, você terá:

```text
~/docker/
└── postgres/
    └── docker-compose.yml
```

> [!tip] Por que organizar por serviço?  
> Manter cada aplicação em seu próprio diretório facilita:
> 
> - encontrar os arquivos de configuração;
>     
> - realizar backups;
>     
> - versionar os arquivos com Git;
>     
> - fazer manutenção;
>     
> - recriar serviços com Docker Compose;
>     
> - manter o homelab organizado à medida que novos serviços forem adicionados.
>







## 📐 Fase 2 — Desenhando a Planta Baixa

Crie o arquivo de orquestração:

```bash
nano docker-compose.yml
```

Cole exatamente a estrutura abaixo, respeitando religiosamente os espaços em branco da margem esquerda:

```yaml
services:
  db-postgres:
    image: postgres:16-alpine
    container_name: postgres-homelab
    restart: unless-stopped
    environment:
      POSTGRES_USER: asta
      POSTGRES_PASSWORD: "SuaSenhaSeguraAqui!"
      POSTGRES_DB: db_homelab
    ports:
      # O SEGREDO DA SEGURANÇA: Bind cravado no IP local!
      # (IP_DO_DEBIAN:PORTA_EXT:PORTA_INT)
      - "192.168.2.138:5432:5432"
    volumes:
      # Criação do cofre físico para os dados não sumirem
      # se o contêiner morrer
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

Salve e saia:

- `Ctrl + O`
- `Enter`
- `Ctrl + X`

---

## 🚀 Fase 3 — O Mestre de Obras (Subindo o Serviço)

Mande o Docker ler o arquivo YAML, baixar a imagem Alpine, criar a rede e iniciar o serviço em segundo plano:

```bash
docker compose up -d
```

---

## 🔍 Fase 4 — A Auditoria de Sysadmin

Verifique se a configuração de segurança realmente funcionou:

```bash
docker ps
```

> [!danger] Risco de Segurança
>
> Na coluna **PORTS**, você deve ver algo parecido com:
>
> ```text
> 192.168.2.138:5432->5432/tcp
> ```
>
> Se aparecer:
>
> ```text
> 0.0.0.0:5432->5432/tcp
> ```
>
> o serviço estará acessível por qualquer interface de rede da máquina, aumentando significativamente a superfície de exposição.

---

## 🖥️ Fase 5 — O Acesso do Gerente (Cliente)

O PostgreSQL não possui interface gráfica nativa no Debian. Para administrá-lo:

### Utilizando DBeaver ou pgAdmin

1. Abra o **DBeaver** ou **pgAdmin** no Windows.
2. Crie uma nova conexão PostgreSQL.
3. Preencha os campos:

| Campo | Valor |
|---------|---------|
| Host | `192.168.2.138` |
| Porta | `5432` |
| Usuário | `asta` |
| Senha | Definida no YAML |
| Banco | `db_homelab` |

4. Clique em **Conectar**.

Pronto. O acesso ocorrerá pela rede local (LAN).

---

# 🧠 Conceito: A Sujeira no Sistema vs. O Isolamento Cirúrgico

Uma dúvida comum:

> Por que não instalar o PostgreSQL diretamente no Debian usando `apt install postgresql`?

## Comparativo

| 🐾 Bare Metal (`apt install`) | 📦 Docker (Cattle) |
|-------------------------------|--------------------|
| O banco espalha arquivos pelo sistema (`/etc`, usuários, serviços e dependências). | O banco roda isolado dentro de um contêiner. |
| Atualizações e remoções podem deixar resíduos. | Ambiente descartável e reproduzível. |
| Possíveis conflitos com outros serviços instalados. | Isolamento completo entre aplicações. |
| Recuperação costuma exigir manutenção manual. | Basta recriar o contêiner. |
| Dependência direta do sistema operacional. | Independência da aplicação em relação ao host. |
| Mais difícil replicar em outro servidor. | Portabilidade praticamente instantânea. |

> [!tip] Desempenho
>
> Contêineres compartilham o kernel do sistema operacional e possuem overhead extremamente baixo quando comparados a máquinas virtuais completas.

---

# 🏗️ Arquitetura: O Traidor (iptables) e o Colete à Prova de Balas (Bind)

Agora vamos entender por que alteramos o mapeamento de portas.

> [!info] Networking
>
> O Linux utiliza mecanismos de filtragem de tráfego como o `iptables` (e ferramentas como UFW atuam sobre ele).
>
> Em uma configuração típica, o firewall controla quais conexões externas podem acessar os serviços do servidor.

---

## O Problema

Imagine que o PostgreSQL fosse publicado desta forma:

```yaml
ports:
  - "5432:5432"
```

Nesse cenário, o Docker escutaria em **todas as interfaces de rede** do host.

Dependendo da configuração da rede, firewall e roteador, isso pode aumentar a exposição do serviço e facilitar tentativas de acesso não autorizadas.

---

## A Solução: Bind de IP

Na configuração utilizamos:

```yaml
ports:
  - "192.168.2.138:5432:5432"
```

Isso significa:

> Escute apenas conexões destinadas ao endereço IP local `192.168.2.138`.

Dessa forma, o serviço fica restrito à rede local onde esse IP existe.

---

## Fluxo da Comunicação

```mermaid
flowchart LR
    WAN["🌐 Internet (WAN)"] -.->|"❌ sem acesso direto"| Router["📡 Roteador"]
    Hacker["🕵️ Atacante externo"] -.-> WAN
    Router -->|"✅ Rede Local"| LAN["🏠 Rede Local (LAN)"]
    LAN --> Bind["🔒 Bind: 192.168.2.138:5432"]
    Bind --> PG["🐘 PostgreSQL (Container)"]
```

---

# 🛠️ Prática: O Resumo da Ópera

> [!success] Missão Cumprida
>
> Você possui uma estrutura moderna baseada em contêineres com foco em isolamento, persistência e facilidade de manutenção.

## Benefícios Obtidos

- [x] **Portabilidade**  
      O PostgreSQL está encapsulado dentro de um contêiner.

- [x] **Segurança**  
      O serviço está vinculado apenas ao IP da rede local.

- [x] **Persistência**  
      Os dados permanecem armazenados no volume Docker.

- [x] **Facilidade de Recuperação**  
      O contêiner pode ser recriado sem perda dos dados.

### Volume Persistente

```yaml
postgres_data:/var/lib/postgresql/data
```

Mesmo que o contêiner seja removido, os dados continuam armazenados no volume.

---

> [!note] Resultado Final
>
> Você acabou de transformar um serviço que normalmente seria instalado diretamente no sistema operacional em uma aplicação isolada, portátil, reproduzível e muito mais simples de administrar.
>
> Bem-vindo ao mundo da infraestrutura baseada em contêineres. 🚀

---