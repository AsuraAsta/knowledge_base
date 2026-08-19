
# 💽 Servidor - Monitoramento de Saúde de Discos (SATA e NVMe)

> [!info] O Fim da Cegueira de Hardware
> Este guia cobre desde a verificação rápida via interface gráfica (para quem tem preguiça), até o diagnóstico avançado raiz via terminal para discos SATA e SSDs NVMe. O hardware avisa antes de morrer; você só precisa saber escutar.

## 🖥️ Fase 1 — O Jeito Nutella (Interface Gráfica / GUI)
O método mais rápido para uma visão geral na sua máquina local com interface. Pode não funcionar com todos os controladores NVMe.

1. Abra o menu de aplicativos e procure por **Discos** (`gnome-disks`).
2. Selecione o drive desejado na lateral esquerda.
3. Clique nos três pontos verticais (canto superior direito).
4. Selecione **Dados e Testes S.M.A.R.T...**

> [!warning] TELA CINZA?
> Se a opção estiver cinza (bloqueada), o seu controlador da placa-mãe não passa os dados pela interface. Engula o choro, feche a janelinha e vá para o terminal abaixo.

---

## 💻 Fase 2 — O Padrão Ouro (Terminal com `smartctl`)
O pacote `smartmontools` é a ferramenta universal e obrigatória para leitura de dados S.M.A.R.T. no Linux. Funciona tanto para discos SATA jurássicos quanto para os NVMe modernos.

**Instalação do pacote:**
```bash
sudo apt update && sudo apt install smartmontools -y
```

**Liste os discos disponíveis (para descobrir quem é `sda`, `sdb`, `nvme0n1`):**
```bash
lsblk
```

**Verificação rápida do status de saúde (O Veredito):**
```bash
sudo smartctl -H /dev/sda
```
*(Para NVMe, aponte para o controlador: `sudo smartctl -H /dev/nvme0`)*

**Cuspir o relatório completo do disco na tela:**
```bash
sudo smartctl -a /dev/sda
```

### 🧪 Testes de Diagnóstico (Self-Tests)

**Teste Curto (Short Self-Test):**
Dura uns 2 minutos. Verifica a parte elétrica, mecânica e componentes críticos da flash.
```bash
sudo smartctl -t short /dev/sda
```

**Teste Longo (Extended Self-Test):**
Pode durar horas. Varredura completa e brutal em toda a superfície do disco caçando setor ferrado.
```bash
sudo smartctl -t long /dev/sda
```

**Ver o resultado do último teste que você rodou:**
```bash
sudo smartctl -l selftest /dev/sda
```

---

## ⚡ Fase 3 — O Especialista (NVMe com `nvme-cli`)
Para SSDs NVMe de alta performance, a ferramenta dedicada entrega dados cirúrgicos e muito mais detalhados que o `smartctl` genérico.

**Instalação do pacote:**
```bash
sudo apt install nvme-cli -y
```

**Puxar o relatório de saúde específico do protocolo NVMe:**
```bash
sudo nvme smart-log /dev/nvme0
```

**Ver informações gerais do dispositivo (firmware, recursos suportados):**
```bash
sudo nvme id-ctrl /dev/nvme0
```

---

## 🔑 Fase 4 — Traduzindo o S.M.A.R.T. (O que realmente importa)
Não adianta ler o log se você não sabe interpretar os hexadecimais. Fique de olho nestes atributos:

| Atributo | Significado | O que indica na prática |
| :--- | :--- | :--- |
| **Reallocated Sectors** | Setores defeituosos remapeados. | Valores altos = disco deteriorando. Prepare o bolso. |
| **Pending Sectors** | Setores aguardando remapeamento. | Sinal de alerta clássico. |
| **Uncorrectable Sectors**| Setores com erros irrecuperáveis. | **CRÍTICO**. Perda de dados eminente. |
| **Power On Hours** | Horas totais de uso do disco. | Indica a quilometragem do guerreiro. |
| **Temperature** | Temperatura atual. | Ideal: abaixo de 50°C. Se passar de 70°C, tá fritando e vai estrangular a performance (*Thermal Throttling*). |
| **Wear Leveling (NVMe)** | Desgaste das células de memória SSD. | Indica a saúde percentual das células flash. |

---

## 🚦 Fase 5 — Interpretando o Terminal

> [!success] ✅ PASSED
> Disco saudável, sem problemas físicos detectados pelo controlador. Vida que segue.

> [!warning] 🔶 Pre-fail
> Atributo em estado de alerta. O disco ainda funciona, mas começou a tossir sangue. Monitore com frequência.

> [!danger] ❌ FAILED!
> Problema crítico detectado. O hardware VAI morrer (ou já morreu parcialmente). Aja como se o servidor fosse explodir daqui a 5 minutos. **Faça backup imediatamente** e troque a peça.