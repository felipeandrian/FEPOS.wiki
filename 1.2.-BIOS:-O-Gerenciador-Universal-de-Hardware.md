
-----

#  BIOS: O Gerenciador Universal de Hardware 

Este guia desmembra a arquitetura e o ciclo de vida do BIOS, o *firmware* que dá início a qualquer sistema x86 e que serve como a API de hardware fundamental para o FEP OS.

-----

## I. Fundamentos do BIOS e a Arquitetura x86

### 1.1. Natureza e Missão do BIOS

O BIOS (Basic Input/Output System) é um *firmware* residente em memória não volátil (Flash, historicamente ROM) na placa-mãe.

  * **Finalidade:** Trazer o sistema de um estado elétrico "inicial" (após reset) para um estado funcional mínimo.
  * **Serviços:** Oferece rotinas padronizadas para inicializar o hardware e serviços de I/O via interrupções (`INT XXh`) até que um SO assuma o controle.
  * **Assinatura x86:** O BIOS opera inicialmente em **Modo Real (16-bit)**, usando endereçamento segmentado.

### 1.2. O Ciclo de Vida do Reset e o Vetor Fixo

O início do boot é regido por uma convenção de hardware da Intel que garante que todas as CPUs x86 comecem no mesmo local:

1.  **Vetor de Reset:** O endereço físico onde a CPU é forçada a começar a executar após um *hard reset* é sempre **`0xFFFF0`**.
2.  **Estado Pós-Reset:** A CPU define os registradores de segmento e ponteiro para alcançar este endereço:
      * `CS = 0xF000h` (Code Segment)
      * `IP = 0xFFF0h` (Instruction Pointer)

#### Cálculo do Endereço Físico:

O endereço físico (real) é calculado pela fórmula do Modo Real:

$$\text{Físico} = (CS \times 16) + IP$$
$$\text{Físico} = (0xF000 \times 16) + 0xFFF0 = 0xF0000 + 0xFFF0 = \mathbf{0xFFFF0}$$

  * **Por que o Topo da Memória?** O endereço `0xFFFF0` cai nos últimos 16 bytes do espaço de endereçamento de $1\text{MB}$ (`0x00000`–`0xFFFFF`). O BIOS é mapeado no topo desse espaço, garantindo que o ponto de entrada sempre caia na memória ROM do BIOS.

-----

## II. Fluxo de Execução e Salto do BIOS (O "Trampolim")

### 2.1. O Conteúdo do Vetor de Reset

Em `0xFFFF0` só há espaço para poucas instruções. O BIOS não está inteiramente ali; é apenas uma **ponte** ou **trampolim**:

  * **Função:** O fabricante do BIOS coloca uma instrução de **salto longo (far jump)** nesse ponto fixo.
  * **Finalidade:** Esse salto (`JMP F000:E05B` conceptual) leva a CPU para o endereço onde realmente reside o corpo principal do código do BIOS (ex.: `0xFE05B`).
  * **Garantia:** O que é **fixo e universal** é o ponto de partida (`0xFFFF0`); o destino do salto é uma **escolha de implementação** do fabricante.

### 2.2. O Ciclo de Inicialização Pós-Salto

Após o salto, o BIOS executa o código real:

1.  **POST (Power-On Self-Test):** O código principal realiza a verificação de hardware, inicializa controladores (memória, IRQs, timers) e lê as configurações do CMOS.
2.  **Configuração de Tabelas:** Preenche as áreas de memória baixa que o SO dependerá:
      * **IVT e BDA.**

-----

## III. Mapeamento da Memória Baixa (0x00000 a 0xC0000)

O BIOS estabelece um mapa de memória fundamental que o FEP OS utiliza:

```
0xFFFFF  ──────────────────────────────────────────────
         │              BIOS ROM (firmware)            │
0xFFFF0  │  Reset Vector (JMP para o corpo principal)  │ ← Ponto de entrada
         └─────────────────────────────────────────────
0xF0000  ──────────────────────────────────────────────
         │            Área mapeada para BIOS           │
         └─────────────────────────────────────────────
0xC0000  ──────────────────────────────────────────────
         │         Option ROMs (Placa de Vídeo, etc)   │
0xB8000  ──────────────────────────────────────────────
         │      Vídeo Texto (VRAM)                     │ 
0xA0000  ──────────────────────────────────────────────
         │      Vídeo Gráfico (VGA Framebuffer)        │
         └─────────────────────────────────────────────
0x07C00  ──────────────────────────────────────────────
         │      Setor de Boot (FEP OS KERNEL)          │
         └─────────────────────────────────────────────
0x00400  ──────────────────────────────────────────────
         │  BIOS Data Area (BDA)                       │
         │  Variáveis do sistema (cursor, portas, etc.)│
         └─────────────────────────────────────────────
0x00000  ──────────────────────────────────────────────
         │  Interrupt Vector Table (IVT)               │
         │  256 vetores x 4 bytes                      │
         └─────────────────────────────────────────────
```

### 3.1. IVT (Interrupt Vector Table)

  * **Localização:** `0x00000` a `0x003FF`.
  * **Conteúdo:** Contém 256 ponteiros (vetores) de 4 bytes (`Segmento:Offset`) que apontam para as rotinas de serviço (`Interrupt Handlers`).

### 3.2. BDA (BIOS Data Area)

  * **Localização:** `0x00400` a `0x004FF`.
  * **Uso:** Variáveis de estado do sistema (ex: status do teclado, endereço do vídeo, estado das portas seriais). O SO pode ler esta área para obter informações dinâmicas.

-----

## IV. Serviços do BIOS e a Transferência de Controle

### 4.1. Mecanismo de Serviços (`INT XXh`)

O BIOS oferece serviços essenciais que o FEP OS usa como sua API de hardware:

| Interrupção (INT) | Função Principal | Utilitários (Exemplos) |
| :--- | :--- | :--- |
| **INT 10h** | Vídeo | `print_string`, `cls` (limpar tela) |
| **INT 13h** | Disco | Carregar setores do FS |
| **INT 16h** | Teclado | `read_char` (leitura de entrada do shell) |
| **INT 19h** | Bootstrap | Rotina que é executada para iniciar o boot (o BIOS a chama internamente). |

### 4.2. Transferência Final

Após o POST, o BIOS tenta carregar o Setor de Boot (seu `bootloader`) usando `INT 13h` (leitura de disco) e o coloca em `0x7C00`.

  * O BIOS executa `JMP 0x0000:0x7C00`.
  * Neste momento, o **FEP OS assume o controle total**. Sua primeira instrução (`main`) deve configurar os registradores de segmento (`DS`, `ES`, `SS`) para estabelecer seu ambiente de execução.

-----
