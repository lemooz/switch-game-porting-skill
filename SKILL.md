---
name: switch-game-porting
description: "Auxilia no planejamento, arquitetura, build e otimização de ports comunitários de jogos de Xbox 360 e PC para Nintendo Switch (Switch 1 / Horizon OS). Use esta skill ao avaliar a viabilidade de um port, escolher entre recompilação estática (ReXGlue, XenonRecomp, XenosRecomp, reNut-NX), source ports, engenharia reversa ou camadas de tradução (Wine-NX, Switchdeck), configurar toolchains (devkitPro, devkitA64, libnx, deko3d, uam), traduzir código PowerPC/x86 e shaders Xenos/DirectX para ARM64/Maxwell, ou diagnosticar gargalos de CPU, GPU, RAM e microSD na Nintendo Switch."
category: game-dev
tags: [nintendo-switch, xbox-360, pc-porting, static-recompilation, rexglue, xenonrecomp, xenosrecomp, renut-nx, deko3d, devkitpro, devkita64, libnx, uam, wine-nx, switchdeck, arm64, homebrew]
source: custom
---

# Nintendo Switch Game Porting (Xbox 360 & PC)

Esta skill fornece um fluxo estruturado de engenharia para avaliar, arquitetar, compilar e otimizar ports comunitários de jogos de **Xbox 360** e **PC** para a **Nintendo Switch (Switch 1 — SoC Tegra X1 / Horizon OS)**.

## Regras Inegociáveis (Compliance e Escopo)

1. **Zero distribuição de ativos protegidos**: Nunca incluir, commitar ou distribuir `default.xex`, `.iso`, `.exe`, texturas, áudios, vídeos ou binários originais de jogos comerciais. O repositório do port deve conter **apenas** código de compatibilidade, scripts de build, patches, manifestos `.toml` e instaladores locais (CLI ou web) que consomem a cópia legal fornecida pelo próprio utilizador.
2. **Sem contornar DRM ou pirataria**: Assumir sempre que o utilizador possui cópia legítima desencriptada dos seus próprios jogos e opera em ambiente homebrew autorizado pelo próprio.
3. **Sem promessas irreais de emulação**: Emular Xbox 360 ou x86 moderno no Tegra X1 em tempo real via Horizon OS é inviável para títulos pesados. Priorizar **recompilação estática (AOT)** ou **source port nativo em ARM64**.

---

## Fluxo de Trabalho Recomendado

Ao receber um pedido para portar, planejar ou otimizar um jogo para Nintendo Switch, siga estas 5 etapas:

### Etapa 1 — Triagem e Escolha da Via Técnica

Identifique a plataforma de origem e o que existe disponível (código-fonte, engine aberta, binário `.xex` ou binário Windows PE) usando a matriz abaixo:

| Cenário de Origem | Via Recomendada | Exige Decompilação? | Referência |
| :--- | :--- | :--- | :--- |
| **PC com código-fonte aberto** ou engine aberta (ex.: dhewm3, OpenLara, Godot, LÖVE 2D) | **Source Port Nativo** (`devkitA64` + `libnx` + `deko3d`/GLES/SDL2) | Não | [pc-porting-and-wrappers.md](./references/pc-porting-and-wrappers.md) |
| **Xbox 360 comercial** (`default.xex` + assets legais) | **Recompilação Estática AOT** (`XenonAnalyse` → `ReXGlue`/`XenonRecomp` → `XenosRecomp`/`uam` → `reNut-NX`/`deko3d`) | Não (requer hooks XDK em `.toml`) | [xbox360-static-recomp.md](./references/xbox360-static-recomp.md) |
| **PC clássico fechado** sem fonte, interesse em port nativo de alta fidelidade | **Recompilação Estática x86→C** ou **Engenharia Reversa / Clean-Room** (alto risco legal — ver caso `re3-nx`) | Sim (se engenharia reversa) | [pc-porting-and-wrappers.md](./references/pc-porting-and-wrappers.md) |
| **PC Windows fechado** sem port nativo | **Camada de Tradução**: `Wine-NX` (Horizon OS, experimental 32-bit/D3D9) ou `Switchdeck` (L4T Linux + Box64/Proton + DXVK-Sarek) | Não | [pc-porting-and-wrappers.md](./references/pc-porting-and-wrappers.md) |

Antes de escrever código, preencha ou valide com o utilizador o checklist de viabilidade:
- [feasibility-checklist.md](./resources/feasibility-checklist.md)

### Etapa 2 — Verificação de Arquitetura e Limites de Hardware

Valide se o título cabe nos 5 limites estruturais da Switch 1 (Tegra X1 / Erista e X1+ / Mariko):
1. **Memória e Applet Mode**: Nunca testar ports pesados em Applet Mode (~200 MB). Exigir **Title Takeover** ou forwarder com **espaço de endereçamento de 39 bits** (ex.: Sphaira) para acessar ~3–3,5 GB de RAM.
2. **CPU Stock (1020 MHz)**: 4x Cortex-A57 (3 núcleos para o app, 1 reservado ao OS). Motores single-thread pesados (ex.: Unreal Engine 3 / UnrealScript) frequentemente exigem OC de CPU até **1785 MHz** via `sys-clk`.
3. **Ausência de eDRAM e Banda LPDDR4**: Diferente da Xbox 360 (10 MB eDRAM @ 32 GB/s), a Switch compartilha LPDDR4 (até 25,6 GB/s @ 1600 MHz). Cenas com transparências intensas e >1000 draw calls saturam GPU e banda.
4. **Latência de microSD e Shaders**: Compilar shaders em runtime causa engasgos (~2,2 ms+ por shader). Pré-compilar sempre offline ou no primeiro arranque.
5. **Térmica/Energia e Revisões**: Solicitar nativamente o perfil oficial de **460,8 MHz** em portátil antes de depender de `sys-clk` (768 MHz exige carregador).

Detalhes completos de specs comparadas e limites: [architecture-and-limits.md](./references/architecture-and-limits.md)

### Etapa 3 — Configuração do Ambiente de Build

Toolchain padrão de cross-compilação para Horizon OS:
- **devkitPro**: `devkitA64`, `libnx`, `deko3d`, `uam` (via `pacman`, pacote `switch-dev`)
- **Build & Scripts**: `CMake`, `Ninja`, `Python 3`, `LLVM/Clang` (ex.: Clang 20 + VS Build Tools no Windows)
- **Para Xbox 360**: `ReXGlue SDK` (`rexglue-sdk-nx`), `XenonAnalyse`, `XenonRecomp`, `XenosRecomp`, `SPIRV-Cross`, e base comunitária **`reNut-NX`** (`renut_nx_ultimate_base` — reúne 200+ correções de 20+ ports).

### Etapa 4 — Implementação da Camada de Plataforma e Renderização

- **API Gráfica**: Prefira **`deko3d`** diretamente (via backend `plume`/`renut` em ports 360 ou renderizador nativo). Evite empilhar Vulkan (`NXVK`) ou OpenGL (`switch-mesa`) sobre cargas pesadas 3D quando o overhead de CPU for crítico. Lembre que `deko3d` exige controlo exclusivo do ecrã (não coexiste com o framebuffer de consola padrão da `libnx`).
- **Endianness & SIMD (Xbox 360)**: PowerPC Xenon é **big-endian** com **VMX128**; Switch ARM64 é **little-endian** com **NEON**. Garanta swaps de endianness corretos (incluindo inversão integral de vetores de 16 bytes) e preservação semântica de ponto flutuante.
- **Shaders**: Converta Xenos/HLSL → SPIR-V → GLSL (`SPIRV-Cross`) → binário Maxwell (`uam`) e armazene em cache (ex.: `deko3d_glsl.bin`) no microSD (`sdmc:/switch/<jogo>/`).
- **Áudio, Input e Filesystem**: Mapeie XInput/teclado para `libnx` (Joy-Con/Pro Controller), priorize threads de áudio e comandos de GPU no Horizon OS, e remova qualquer `fflush()` síncrono ou logging bloqueante no microSD.

### Etapa 5 — Profiling, Otimização e Validação

Aplique o playbook de otimização em ordem de impacto: [optimization-playbook.md](./references/optimization-playbook.md)
1. **CPU**: Persistência de registradores do convidado (PPC) nos registradores físicos ARM64 entre chamadas de função, variáveis locais para registradores temporários, **LTO** (`--with-lto`) e **PGO**.
2. **Shaders & `uam`**: Pré-compilação offline/first-boot + flags Maxwell GM20x (dual-issue, sem bounds checks em SSBO/imagens, `LDG`/`STG`, alinhamento a 64 bytes).
3. **GPU & Frame Pacing**: Escala de resolução interna (90%/80%/60% ou 540p/360p), teto travado em **30 FPS** para frame pacing estável, texturas **ASTC** ou **BC7**, culling/batching.
4. **Clocks**: Ativar modo oficial **460,8 MHz** em portátil; documentar perfis `sys-clk` (ex.: `1785 / 614.4–768 / 1600 MHz`) com transparência sobre desempenho stock vs. OC.

### Critérios de Validação antes de Declarar Pronto

- [ ] Build gera `.nro` limpo com `devkitA64` sem warnings críticos de ABI/alinhamento.
- [ ] `.gitignore` bloqueia todos os assets/dumps comerciais; nenhum ficheiro protegido está no Git.
- [ ] Arranque verificado fora do Applet Mode (Title Takeover ou forwarder 39-bit).
- [ ] Cache de shaders pré-compilado (sem engasgos de compilação em gameplay).
- [ ] Telemetria documentada separando claramente **clocks de fábrica** vs. **overclock (`sys-clk`)**, resolução interna e média/mínimos de FPS.
