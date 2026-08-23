# 🐳 Servidor - Instalação do Docker Engine (Ubuntu 26.04)

> [!info] Visão Geral
> Este documento cobre a instalação do Docker Engine via repositório oficial em um servidor Ubuntu 26.04 LTS (Resolute Raccoon), incluindo remoção de pacotes conflitantes, configuração do repositório, instalação dos componentes e validação pós-instalação.

## Fase 1 — Remoção de Pacotes Conflitantes

Remove instalações antigas ou parciais de Docker/containerd que possam conflitar com o pacote oficial.

```bash
for pkg in docker.io docker-doc docker-compose podman-docker containerd runc; do sudo apt-get remove $pkg -y; done
```

## Fase 2 — Configuração do Repositório Oficial

```bash
sudo apt-get update
sudo apt-get install ca-certificates curl -y
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
  
  
  
  
  
  cat /etc/apt/sources.list.d/docker.list
```

> [!info] Codename da distribuição
> O comando detecta automaticamente o codename via `$VERSION_CODENAME` (`resolute`, no caso do Ubuntu 26.04), garantindo compatibilidade sem necessidade de apontar manualmente para uma versão anterior do Ubuntu.

## Fase 3 — Instalação dos Componentes

```bash
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```

| Pacote | Função |
| :--- | :--- |
| `docker-ce` | Motor principal do Docker (daemon) |
| `docker-ce-cli` | Interface de linha de comando |
| `containerd.io` | Runtime de containers utilizado pelo Docker |
| `docker-buildx-plugin` | Suporte a builds avançados (multi-plataforma) |
| `docker-compose-plugin` | Suporte ao comando `docker compose` |

## Fase 4 — Validação da Instalação

```bash
sudo docker --version
sudo docker compose version
sudo docker run hello-world
```

> [!success] Resultado esperado
> A execução de `docker run hello-world` deve baixar uma imagem mínima de teste e exibir a mensagem `"Hello from Docker!"`, confirmando que o daemon está operacional e consegue baixar imagens do registro público.

## Fase 5 — Execução sem Privilégios de Root

```bash
sudo usermod -aG docker asta
```

Após a execução, é necessário encerrar e reabrir a sessão (ou executar `newgrp docker`) para que a associação ao grupo seja aplicada.

Validação:

```bash
docker run hello-world
```

Execução sem `sudo` bem-sucedida confirma que o grupo foi aplicado corretamente.

> [!warning] Implicação de segurança do grupo `docker`
> Pertencer ao grupo `docker` equivale, na prática, a possuir acesso root no sistema — qualquer usuário desse grupo pode montar o sistema de arquivos do host dentro de um container e ler ou modificar qualquer arquivo. A adição de usuários a este grupo deve ser criteriosa.

---

## ✅ Status

> [!success] Docker Engine Instalado
> Docker CE, CLI, containerd, Buildx e Compose Plugin instalados e validados via container de teste. Usuário `asta` habilitado para uso sem `sudo`.

## Próximos Passos Recomendados

- Configurar a chain `DOCKER-USER` no UFW para evitar que portas publicadas por containers ignorem as regras do firewall (o Docker manipula o `iptables` diretamente, contornando o UFW por padrão)
- Definir política de bind de portas por serviço (`127.0.0.1` ou IP da LAN, evitando exposição em `0.0.0.0` sem necessidade)
- Planejar estrutura de diretórios para `docker-compose.yml` dos serviços que serão implantados