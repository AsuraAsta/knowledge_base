# 🐘 Deploy Seguro de PostgreSQL via Docker no Ubuntu Server

> [!info] Objetivo e Arquitetura
> Este documento detalha o processo de implantação de uma instância do PostgreSQL via Docker, focando em segurança e persistência de dados. A arquitetura utiliza uma imagem Alpine, isolamento de rede interna do Docker, restrição de bind de portas para o `localhost` (`127.0.0.1`) e acesso externo exclusivo via Túnel SSH (Local Port Forwarding).

---

## 🛠️ Fase 1 - Preparação do Sistema de Arquivos e Redes

Antes de instanciar o banco de dados, é necessário criar a estrutura de diretórios no host para garantir a persistência dos dados e criar a rede virtual do Docker.

Utilize a expansão de chaves (*Brace Expansion*) do Bash:

```bash
# Criação da estrutura de pastas para persistência e configuração
mkdir -p ~/docker/{samba,postgres,mysql}/{data,config}

# Criação da rede do Docker
docker network create homelab_net
```

> [!warning] Boas Práticas de Persistência
> Nunca armazene dados de banco de dados diretamente na camada efêmera do container. Em caso de recriação ou falha do serviço, os dados podem ser perdidos caso não estejam mapeados para o host.

## 🔐 Fase 2 - Variáveis de Ambiente

As credenciais do banco de dados não devem ser inseridas diretamente no `docker-compose.yml`.

Crie o arquivo `.env`:

```bash
cd ~/docker/postgres
nano .env
```

Insira:

```env
POSTGRES_USER=asta_admin
POSTGRES_PASSWORD=SuaSenhaForteAqui123!
POSTGRES_DB=homelab_db
```

> [!danger] Proteção do Arquivo
> Restrinja as permissões do arquivo `.env`:
>
> ```bash
> chmod 600 .env
> ```
>
> Inclua também o `.env` no `.gitignore`.

## 🏗️ Fase 3 - Docker Compose

Crie o arquivo:

```bash
nano docker-compose.yml
```

Utilize a configuração:

```yaml
services:
  postgres_db:
    image: postgres:16-alpine
    container_name: postgres_db
    restart: unless-stopped
    env_file:
      - .env
    volumes:
      - ./data:/var/lib/postgresql/data
    ports:
      - "127.0.0.1:5432:5432"
    networks:
      - homelab_net

networks:
  homelab_net:
    external: true
```

### Detalhamento dos Parâmetros

| Parâmetro                      | Descrição                                                                 |
| ------------------------------ | ------------------------------------------------------------------------- |
| `image: postgres:16-alpine`    | Utiliza a imagem PostgreSQL 16 baseada em Alpine.                         |
| `restart: unless-stopped`      | Reinicia o serviço automaticamente, exceto quando parado manualmente.     |
| `volumes:`                     | Mapeia `./data` para `/var/lib/postgresql/data`, garantindo persistência. |
| `ports: "127.0.0.1:5432:5432"` | Restringe a porta 5432 ao `localhost` do host.                            |
| `networks: homelab_net`        | Conecta o container à rede interna criada anteriormente.                  |

## 🚀 Fase 4 - Inicialização e Validação

Inicie o serviço em segundo plano:

```bash
docker compose up -d
```

Valide:

```bash
docker ps
sudo ss -tulpan | grep 5432
```

> [!success] Resultado Esperado
> A porta `5432` deve estar associada ao IP `127.0.0.1`, impedindo o acesso direto pela rede externa.

## 🚇 Fase 5 - Acesso Remoto via Túnel SSH

Como o PostgreSQL não está exposto diretamente na rede, o acesso remoto deverá ser feito através de um túnel SSH.

No cliente:

```bash
ssh -L 5432:127.0.0.1:5432 usuario_do_servidor@<IP_DO_SERVIDOR_UBUNTU> -p 49022
```

> [!info] Observação
> Mantenha a sessão SSH aberta enquanto estiver utilizando o banco de dados.

### Configuração no DBeaver

Utilize:

* **Host:** `localhost` ou `127.0.0.1`
* **Port:** `5432`
* **Database:** valor definido em `POSTGRES_DB`
* **User:** valor definido em `POSTGRES_USER`
* **Password:** valor definido em `POSTGRES_PASSWORD`

O tráfego será encaminhado pelo túnel SSH até o `127.0.0.1:5432` do servidor.
