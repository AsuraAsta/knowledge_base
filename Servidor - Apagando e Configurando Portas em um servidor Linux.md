# 🧱 Hardening de Firewall com UFW — Homelab

> [!info] Visão Geral
> Este documento cobre a configuração completa do UFW (Uncomplicated Firewall) em um servidor homelab Ubuntu, cobrindo política padrão, liberação segura de SSH, ativação do serviço, auditoria de regras, restrição de serviços internos por sub-rede e validação final.

## Fase 1 — Instalação e Configuração de Políticas Padrão

O UFW é uma camada de abstração sobre o `iptables`/`nftables` do kernel. Por padrão, não bloqueia nem libera nada até que políticas explícitas sejam definidas.

```bash
sudo apt update
sudo apt install ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

> [!info] Justificativa das políticas padrão
> `deny incoming` bloqueia qualquer conexão externa não autorizada explicitamente. `allow outgoing` permite que o próprio servidor inicie conexões (atualizações de pacotes, consultas DNS, chamadas de API), reduzindo o risco de bloquear serviços legítimos por padrão.

## Fase 2 — Liberação da Porta de Administração (SSH)

> [!danger] Ordem crítica de execução
> A porta de acesso administrativo deve ser liberada **antes** da ativação do firewall (Fase 3). Inverter essa ordem encerra a própria sessão SSH usada para configurar o firewall, exigindo acesso físico ao servidor para reverter.

```bash
sudo ufw allow 49022/tcp
```

> [!info] Porta customizada
> `49022` é a porta SSH customizada configurada neste ambiente para reduzir ruído de scans automatizados. Em servidores com porta padrão, a regra equivalente seria `sudo ufw allow OpenSSH` ou `sudo ufw allow 22/tcp`.

> [!info] Compatibilidade IPv6
> Caso o servidor possua endereço IPv6 público (ambiente dual-stack), o UFW replica automaticamente a regra para IPv6 (`49022/tcp (v6)`). Recomenda-se manter ambas as entradas para evitar falhas de conectividade assimétricas entre protocolos.

## Fase 3 — Ativação do Serviço

```bash
sudo ufw enable
```

Este comando ativa o firewall imediatamente e garante persistência através de reinicializações do sistema.

## Fase 4 — Auditoria e Remoção de Regras Obsoletas

```bash
sudo ufw status numbered
```

Exibe todas as regras ativas com índice numérico. Para remover uma regra específica:

```bash
sudo ufw delete NUMERO_DA_REGRA
```

> [!warning] Ordem de exclusão
> Ao remover múltiplas regras, a exclusão deve ocorrer sempre do número **maior para o menor**. Remover a regra `[1]` primeiro reindexa automaticamente a regra `[2]` para `[1]`, causando exclusão da regra incorreta em sequência.

## Fase 5 — Restrição de Serviços Internos por Sub-rede

```bash
sudo ufw allow from 192.168.2.0/24 to any app Samba
sudo ufw allow from 192.168.2.0/24 to any port 3306/tcp
```

> [!warning] Pré-requisito do perfil de aplicação
> A referência `app Samba` só é válida se o pacote `samba` estiver instalado, pois é ele quem registra o perfil em `/etc/ufw/applications.d/`. Caso o perfil não exista, utilize as portas explícitas:
> ```bash
> sudo ufw allow from 192.168.2.0/24 to any port 445/tcp
> sudo ufw allow from 192.168.2.0/24 to any port 139/tcp
> sudo ufw allow from 192.168.2.0/24 to any port 137,138/udp
> ```

> [!warning] Reavaliação da exposição do MySQL
> Expor a porta `3306/tcp` mesmo restrita à LAN aumenta a superfície de ataque desnecessariamente se o banco de dados for consumido apenas por serviços rodando no próprio host (ex.: containers Docker). Nesses casos, a alternativa mais segura é manter o MySQL vinculado a `127.0.0.1` (bind-address local) ou a uma rede interna do Docker, sem expor a porta ao UFW. A regra de LAN só se justifica quando outro dispositivo da rede local precisa se conectar diretamente ao banco.

## Fase 6 — Validação Final

```bash
sudo ufw status verbose
```

> [!success] Resultado esperado
> A saída deve listar exclusivamente as regras intencionalmente configuradas, com política padrão `deny (incoming)` e `allow (outgoing)`, sem entradas órfãs ou de testes anteriores.

## Resumo das Regras Aplicadas

| Serviço | Porta/Protocolo | Origem | Finalidade |
|---|---|---|---|
| SSH | 49022/tcp | Anywhere | Acesso administrativo remoto |
| Samba | 445/tcp, 139/tcp, 137-138/udp | 192.168.2.0/24 | Compartilhamento de arquivos na LAN |
| MySQL | 3306/tcp | 192.168.2.0/24 | Acesso ao banco de dados pela LAN |

## Próximos Passos Recomendados

- Habilitar logging do UFW para auditoria contínua: `sudo ufw logging on`
- Avaliar se o acesso SSH precisa estar aberto para `Anywhere` ou se pode ser restrito à LAN/VPN, caso o acesso remoto externo não seja uma necessidade ativa
- Considerar uma VPN (ex.: WireGuard) como camada adicional para acesso remoto a serviços internos, evitando exposição direta de portas de administração à internet