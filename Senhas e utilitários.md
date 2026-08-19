# 🔐 Acessos Pessoais e Sistemas Corporativos

> [!danger] RISCO CRÍTICO DE SEGURANÇA
> Este documento armazena credenciais e endereços de infraestrutura em texto claro. Certifique-se de que o cofre do Obsidian esteja devidamente criptografado em repouso. É terminantemente contraindicado o uso de sincronização em nuvens públicas sem criptografia ponta a ponta (E2EE).

## 🗂️ Gestão e ERP

| Sistema | Usuário | Senha / Código | Observações |
| :--- | :--- | :--- | :--- |
| **Winthor** | `joao.palheiros` | `30504011A3b@` | - |
| **Winthor (Código)** | `joao` | `30504011A3b@` | Código de Acesso: `3455` |
| **Promax** | `joaoadm` | `⚠️ Etropus@1` | - |

## 🖥️ Sistemas e Acessos Internos

| Plataforma | Usuário / Parâmetro | Senha | Observações |
| :--- | :--- | :--- | :--- |
| **Totvs** | - | `Totvs#123456789#` | - |
| **Gestão Admin** | `Admin` | `ms@farid123` | - |
| **Palm Farid** | `Palm` | `@farid25+` | - |
| **Grupos Promax** | `01010503` | - | Código de verificação de grupos. |
| **Winthor Caixa** | Fiscal: `8889` <br> Caixa: `8890` | ⚠️ *Preencher* | - |
| **Sitef** | `ti.adm@faridnet.com.br` | `123Farid!@#$%` | - |

## 🌐 Infraestrutura e Redes

| Recurso | Endereço / Servidor | Usuário | Senha |
| :--- | :--- | :--- | :--- |
| **VPS** | - | ⚠️ *Preencher* | `e9.vf4?f76` |
| **VPN (Acesso Remoto)** | `https://186.248.159.82:4443/` <br> Servidor: `winsrvrds01` | - | - |

> [!info] ATUALIZAÇÃO DE POLÍTICAS (GPO)
> Ao acessar o servidor via VPN, utilize o comando abaixo para forçar a atualização das políticas de grupo locais:
> ```cmd
> gpupdate /force
> ```

## 💳 Financeiro e Controles Pessoais

> [!warning] LÓGICA DE GERAÇÃO DA SENHA PIX
> A senha não é estática. Ela é calculada dinamicamente com base na data da transação, seguindo a regra matemática abaixo:
> - **Primeira parte:** `Dia atual + 20`
> - **Segunda parte:** `Mês atual + 11`