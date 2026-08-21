# 👋 안녕하세요! Digital IC Design & Verification Engineer를 준비하고 있는 편도훈입니다.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=Linkedin&logoColor=white)](https://www.linkedin.com/in/dohun-pyun)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=Gmail&logoColor=white)](mailto:pyundohoon@gmail.com)
[![Velog](https://img.shields.io/badge/Velog-20C997?style=flat-square&logo=Velog&logoColor=white)](https://velog.io/@kyle019/posts)

---

## 🚀 About Me

- 🎯 **관심 분야**: RTL Design, Design Verification, SystemVerilog/UVM, SoC Integration, FPGA Prototyping
- 💻 **설계 경험**: Verilog/SystemVerilog 기반 RTL 설계 및 FPGA 구현
- 🔍 **검증 경험**: Directed Test, Constrained Random Verification, Assertion, Functional Coverage, Scoreboard
- 🔗 **SoC 경험**: AXI4-Lite 기반 PS–PL 통신 및 BRAM/SPI Peripheral Integration
- 💡 **목표**: RTL 설계와 검증 환경을 함께 이해하며, 신뢰성 높은 Digital IP와 SoC를 개발하는 엔지니어가 되는 것입니다.

---

## 🛠 Tech Stack

### Hardware Description & Verification

![Verilog](https://img.shields.io/badge/Verilog-00599C?style=flat-square&logoColor=white)
![SystemVerilog](https://img.shields.io/badge/SystemVerilog-00599C?style=flat-square&logoColor=white)
![UVM](https://img.shields.io/badge/UVM-8A2BE2?style=flat-square&logoColor=white)

### FPGA & EDA Tools

![Vivado](https://img.shields.io/badge/AMD_Vivado-C60000?style=flat-square&logoColor=white)
![Questa](https://img.shields.io/badge/QuestaSim-0071C5?style=flat-square&logoColor=white)

### Programming & Development

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

### Protocol & Architecture

![AMBA](https://img.shields.io/badge/AMBA-AXI4--Lite%20%7C%20APB3-blue?style=flat-square)
![FPGA](https://img.shields.io/badge/FPGA-Zynq--7000-orange?style=flat-square)

---

# 📂 Project Experience

## 1. 🔍 APB3 Slave IP Design Verification

> **SystemVerilog 기반 계층형 Verification Environment를 구축하고  
> Directed Test에서 Constrained Random Verification까지 확장한 프로젝트**

### 📌 Overview

APB3 Slave IP의 Protocol 및 Read/Write 동작을 검증하기 위해  
SystemVerilog 기반 Verification Environment를 직접 구성했습니다.

초기 Directed Test에서 시작하여 Constrained Random Test, Scoreboard,
Functional Coverage, Assertion을 적용했으며, 이후 UVM 구조로 확장할 수 있도록
Driver / Monitor / Interface 기반의 계층형 검증 환경을 구성했습니다.

### 🏗 Verification Architecture

```text
                  Test
                   │
                   ▼
              Generator
                   │
                Mailbox
                   │
                   ▼
                Driver
                   │
                   ▼
              APB Interface
                   │
                   ▼
             ┌───────────┐
             │    DUT    │
             │ APB Slave │
             └───────────┘
                   │
                   ▼
                Monitor
                 /    \
                /      \
               ▼        ▼
          Scoreboard   Coverage
               │
               ▼
          PASS / FAIL

        + SystemVerilog Assertion
```

### 🔧 Verification Flow

**1️⃣ Directed Test**

기본 APB 동작을 검증하기 위한 테스트를 구성했습니다.

- Reset 동작 검증
- APB Write Transaction
- APB Read Transaction
- Invalid Address Access
- PSLVERR 발생 조건 확인

```text
RESET
  ↓
WRITE
  ↓
READ
  ↓
DATA Compare
  ↓
PASS / FAIL
```

---

**2️⃣ Constrained Random Verification**

Directed Test만으로 확인하기 어려운 다양한 Transaction 조합을 검증하기 위해
SystemVerilog Randomization을 적용했습니다.

```systemverilog
rand bit        write;
rand bit [31:0] addr;
rand bit [31:0] data;
```

다양한 Address / Data / Read / Write Transaction을 생성하고
Scoreboard에서 DUT 결과와 Reference Model을 비교하도록 구성했습니다.

---

**3️⃣ Hierarchical Verification Environment**

검증 환경을 기능별 Class로 분리했습니다.

```text
apb_transaction
      │
      ▼
apb_generator
      │
      ▼
apb_driver
      │
      ▼
apb_interface
      │
      ▼
     DUT
      │
      ▼
apb_monitor
   │       │
   ▼       ▼
Scoreboard Coverage
```

주요 구성 요소

- `Transaction`
- `Generator`
- `Driver`
- `Monitor`
- `Scoreboard`
- `Coverage`
- `Interface`
- `Environment`
- `Test`

이를 통해 UVM의

```text
Sequence Item
Sequence
Driver
Monitor
Agent
Scoreboard
Environment
Test
```

구조로 확장할 수 있도록 Verification Environment를 설계했습니다.

---

### ✅ Verification Features

- Directed Test
- Constrained Random Verification
- Transaction 기반 Testbench
- Mailbox 기반 Component 통신
- Virtual Interface
- Driver / Monitor 구조
- Reference Model 기반 Scoreboard
- Functional Coverage
- SystemVerilog Assertion
- Regression Test

### 📊 Result

```text
Directed Test       PASS
Random Transaction  PASS
Scoreboard          PASS
Functional Coverage 100%
Assertion Failure   0
```

### 🔗 Repository

[APB3 Slave Design Verification Repository](본인_APB_REPOSITORY_URL)

---

## 2. 🔗 Zynq-7000 PS–PL–BRAM SoC Integration

> **ARM Cortex-A9 PS와 FPGA PL을 AXI 기반으로 연결하고  
> BRAM에 저장된 데이터를 SPI를 통해 OLED로 전달하는 SoC Integration 프로젝트**

### 📌 Overview

Zynq-7000 FPGA를 활용하여 PS(Processing System)와 PL(Programmable Logic)을
연동하는 SoC 시스템을 구현했습니다.

ARM Cortex-A9에서 생성한 Command/Data를 BRAM에 저장하고,
PL 영역의 Custom RTL Controller가 BRAM 데이터를 읽어
SPI Protocol을 통해 OLED Display로 전달하도록 구성했습니다.

### 🏗 System Architecture

```text
                Zynq-7000 SoC

┌───────────────────────────────────────────┐
│                                           │
│        PS (ARM Cortex-A9)                 │
│                                           │
│        C Application                      │
│              │                            │
│              │ AXI                        │
│              ▼                            │
│     AXI BRAM Controller                   │
│              │                            │
│              ▼                            │
│        Dual-Port BRAM                     │
│              │                            │
│   ───────────┼────────── PS / PL Boundary │
│              │                            │
│              ▼                            │
│       Custom RTL Controller               │
│              │                            │
│              │ SPI                        │
│              ▼                            │
│         OLED Display                      │
│                                           │
└───────────────────────────────────────────┘
```

### 🔧 주요 구현 내용

#### 1️⃣ PS → BRAM Data Transfer

ARM Cortex-A9에서 C 코드로 OLED Command와 Display Data를 생성하고
AXI를 통해 BRAM에 저장했습니다.

```text
ARM CPU
   │
   │ AXI
   ▼
AXI BRAM Controller
   │
   ▼
Dual-Port BRAM
```

PS에서 BRAM Write 이후 Read-back을 수행하여
데이터가 정상적으로 저장되었는지 검증했습니다.

---

#### 2️⃣ AXI4-Lite Control Register

PS에서 PL의 Custom IP를 제어하기 위한
AXI4-Lite Register Interface를 구성했습니다.

```text
REG0 → Start
REG1 → Start Address
REG2 → Data Length
REG3 → Command Count
```

이를 통해 Software에서 Hardware Controller의 동작을 제어하도록 구현했습니다.

---

#### 3️⃣ BRAM → SPI Data Path

PL 영역에서는 BRAM 데이터를 읽은 뒤 SPI Controller에 전달하여
OLED로 전송하도록 Data Path를 구성했습니다.

```text
BRAM
 │
 ▼
BRAM Read Controller
 │
 ▼
Handshake
 │
 ▼
SPI Byte Controller
 │
 ▼
OLED
```

BRAM Read Latency와 SPI 데이터 소비 속도의 차이를 해결하기 위해
Handshake 구조를 적용했습니다.

---

#### 4️⃣ Tick Enable 기반 SPI Clock 제어

초기에는 PL Clock을 분주하여 별도의 SPI Clock처럼 사용했지만,
Clock Domain 문제를 줄이기 위해 **Tick Enable 방식**으로 구조를 변경했습니다.

```text
Before

PL CLK
  │
Clock Divider
  │
  ▼
SPI CLK Domain


After

PL CLK ──────────────────────────────┐
                                    │
Clock Counter → Tick Enable ────────┤
                                    ▼
                              SPI Controller
```

하나의 Clock Domain을 유지하면서 특정 시점에만 SPI FSM을 동작시키도록 구성하여
Clock 관리 구조를 단순화했습니다.

---

### 🔍 Debugging & Verification

초기 시스템에서는 OLED가 정상적으로 동작하지 않았고,
복합적인 SoC 구조로 인해 어느 구간에서 문제가 발생하는지 확인하기 어려웠습니다.

이를 해결하기 위해 Data Path를 단계별로 분리하여 검증했습니다.

```text
PS Software
    │
    ▼
BRAM Write / Read-back
    │
    ▼
AXI Interface
    │
    ▼
PL Controller
    │
    ▼
BRAM Read
    │
    ▼
SPI
    │
    ▼
OLED
```

### 🛠 Debugging Method

- RTL Testbench
- Vivado Simulation
- AXI/BRAM Read-back
- ILA (Integrated Logic Analyzer)
- SPI Signal Waveform 분석
- FSM State 분석
- VALID / READY Handshake 분석

ILA를 활용하여 실제 FPGA 내부의

```text
CS
DC
SCLK
SDA
```

신호를 확인하고 SPI Timing을 분석했습니다.

---

### 💡 Key Learning

이 프로젝트를 통해 단순한 RTL Module 구현을 넘어

- PS / PL Integration
- AXI4-Lite Register Interface
- AXI BRAM Controller
- BRAM Data Path
- SPI Protocol
- FSM 설계
- Handshake
- Clock / CDC 문제
- FPGA On-Chip Debugging

등 **SoC 내부의 Hardware / Software / Memory / Peripheral 연결 구조**를 경험했습니다.

### 🔗 Repository

[Zynq PS–PL–BRAM SoC Project Repository](본인_SOC_REPOSITORY_URL)

---

# 📚 Currently Learning

현재 Digital IC Design / Verification 역량을 확장하기 위해 다음 내용을 학습하고 있습니다.

- SystemVerilog → UVM Verification
- AXI / APB Protocol
- RTL Synthesis & STA
- CDC / RDC
- SoC IP Integration
- RISC-V Pipeline Architecture
- FPGA Prototyping

---

## 🎯 Career Interests

```text
Digital IC / SoC

├── RTL Design
│   ├── IP Design
│   ├── SoC Integration
│   └── FPGA Prototyping
│
└── Design Verification
    ├── SystemVerilog
    ├── UVM
    ├── Assertion
    ├── Functional Coverage
    └── Protocol Verification
```

RTL 구조와 실제 Hardware 동작을 이해하면서,
**설계 의도와 Protocol Specification을 체계적으로 검증할 수 있는
Digital IC Design & Verification Engineer**를 목표로 하고 있습니다.

---

## 📊 GitHub Stats

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=본인GitHubID&show_icons=true&hide_border=true" alt="GitHub Stats" width="48%" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=본인GitHubID&layout=compact&hide_border=true" alt="Top Languages" width="48%" />
</div>

---

## 📫 Contact

반도체 **RTL Design / Design Verification / SoC Architecture** 분야에 관심을 가지고 공부하고 있습니다.

📧 Email : `pyundohoon@gmail.com`  
📝 Velog : [기술 블로그](본인_벨로그_주소)  
💼 LinkedIn : [LinkedIn](www.linkedin.com/in/dohun-pyun)
