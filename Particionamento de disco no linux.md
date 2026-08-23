# 💽 Guia de Particionamento e Montagem de Discos no Linux

> [!info] OBJETIVO  
> Este documento detalha o procedimento operacional padrão (POP) para o provisionamento genérico de novas unidades de armazenamento em ambientes Linux (Ubuntu/Debian). O escopo abrange a identificação do hardware, exclusão de tabelas de partições legadas, formatação, configuração de persistência no `fstab` e ajuste de permissões.

## 1. Identificação do Hardware de Armazenamento

Antes de qualquer manipulação, é imperativo identificar corretamente a nomenclatura que o kernel do Linux atribuiu ao dispositivo de bloco físico.

```bash
lsblk
```

Esta listagem exibirá todos os discos (`sda`, `sdb`, `nvme0n1`) e suas respectivas partições. Identifique o disco alvo baseando-se em sua capacidade total.

## 2. Manipulação da Tabela de Partições

> [!danger] RISCO CRÍTICO DE PERDA DE DADOS
> 
> Os comandos a seguir são destrutivos. Certifique-se absolutamente de que o dispositivo referenciado (ex: `/dev/sda`) é o disco correto. Executar o utilitário em discos de sistema causará a perda irreversível do Sistema Operacional.

Utilize o utilitário `fdisk` para limpar as partições antigas e criar uma nova partição unificada que ocupe o espaço total do disco.

```bash
sudo fdisk /dev/sda
```

Dentro do prompt interativo do `fdisk`, utilize a seguinte sequência de operações:

|**Comando**|**Ação no Fdisk**|**Descrição Técnica**|
|---|---|---|
|`p`|Print|Exibe a tabela de partições atual para validação.|
|`d`|Delete|Apaga uma partição existente (repetir o comando até limpar o disco).|
|`n`|New|Cria uma nova partição (pressione Enter para aceitar os padrões).|
|`Y`|Remove Signature|Confirma a remoção de assinaturas de File Systems antigos, se solicitado.|
|`w`|Write|Grava as alterações permanentemente na tabela do disco e encerra.|

## 3. Formatação do Sistema de Arquivos

Com a nova partição (agora nomeada como `/dev/sda1`) criada, deve-se aplicar o sistema de arquivos. Para discos internos de dados em ambientes Linux, o padrão recomendado é o `ext4`.

```bash
sudo mkfs.ext4 /dev/sda1
```

## 4. Configuração de Montagem Persistente via FSTAB

Para que o disco não seja desmontado após a reinicialização do servidor, a montagem deve ser declarada no arquivo de controle `/etc/fstab`.

> [!warning] BOAS PRÁTICAS DE STORAGE
> 
> Nunca referencie discos no `fstab` pela nomenclatura do hardware (ex: `/dev/sda1`). A ordem de inicialização do barramento pode alterar essas letras. Utilize sempre o **UUID** (Universally Unique Identifier).

Extraia o UUID da partição recém-formatada:

```bash
sudo blkid /dev/sda1
```

Crie o Ponto de Montagem (Mount Point), que é o diretório vazio no sistema raiz onde o disco será ancorado e os dados serão acessados:

```bash
sudo mkdir -p /mnt/dados
```

Edite o arquivo de tabela de sistemas de arquivos:

```bash
sudo nano /etc/fstab
```

Adicione a seguinte sintaxe ao final do arquivo, substituindo pelo UUID coletado:

```text
UUID=SEU-UUID-AQUI  /mnt/dados  ext4  defaults  0  2
```

### Anatomia da Sintaxe do FSTAB

|**Parâmetro**|**Valor de Exemplo**|**Função**|
|---|---|---|
|**File System**|`UUID=...`|Identificador absoluto da partição alvo.|
|**Mount Point**|`/mnt/dados`|Diretório onde os dados estarão fisicamente acessíveis.|
|**Type**|`ext4`|Tipo de formatação aplicada.|
|**Options**|`defaults`|Aplica permissões padrão (rw, suid, dev, exec, auto, nouser, async).|
|**Dump**|`0`|Define se o utilitário de backup do kernel fará dump (0 = Não).|
|**Pass**|`2`|Ordem de verificação do utilitário `fsck` no boot (1 para root, 2 para demais).|

## 5. Aplicação e Validação da Montagem

Como o arquivo foi alterado com o sistema em execução, é necessário informar o `systemd` para recriar os arquivos de unidade em memória antes de montar.

```bash
sudo systemctl daemon-reload
```

Execute a montagem universal para validar e processar as inclusões do `fstab`:

```bash
sudo mount -a
```

Para auditar a integridade da montagem, utilize a ferramenta de validação de árvore de diretórios:

```bash
findmnt /mnt/dados
```

> [!success] VALIDAÇÃO CONCLUÍDA
> 
> O comando acima retornará a estrutura confirmando a origem do hardware (`/dev/sda1`), o ponto de montagem atual e as flags de leitura/escrita (`rw`).

## 6. Ajuste de Propriedade e Permissões

Por padrão, diretórios montados com privilégios administrativos pertencem ao usuário `root`. É necessário transferir a propriedade (Ownership) do volume montado para o usuário de operação do servidor (ex: UID 1000) para permitir operações de gravação regulares e implantação de serviços.

```bash
sudo chown -R 1000:1000 /mnt/dados
```