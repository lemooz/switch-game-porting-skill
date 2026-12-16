# Checklist de Viabilidade de Port para Nintendo Switch

Use este template antes de iniciar a implementação de um novo port de Xbox 360 ou PC para a Nintendo Switch.

## 1. Identificação do Alvo
- **Título**:
- **Plataforma de origem**: `[ ] Xbox 360` | `[ ] PC (Open-Source)` | `[ ] PC (Fechado)`
- **Engine / SDK conhecido**: (ex.: Unreal Engine 3, id Tech 4, XDK `2.0.xxxxx`, DirectX 9/11, OpenGL, SDL2)
- **Via técnica escolhida**:
  - `[ ]` Source Port Nativo (`devkitA64` + `libnx` + `deko3d`/GLES)
  - `[ ]` Recompilação Estática Xbox 360 (`XenonAnalyse` + `ReXGlue` + `XenosRecomp` + `reNut-NX` + `deko3d`)
  - `[ ]` Recompilação Estática x86 / Engine Clean-Room
  - `[ ]` Camada de Tradução (`Wine-NX` ou `Switchdeck` L4T)

## 2. Compliance e Risco Legal
- [ ] O utilizador possui cópia legal original do jogo?
- [ ] O repositório do port contém **zero** arquivos comerciais (`.xex`, `.iso`, `.exe`, texturas, sons, vídeos)?
- [ ] O `.gitignore` bloqueia dumps, binários compilados e pasta `game/`?
- [ ] Existe plano de distribuição via código-fonte/ferramentas + instalador local (CLI ou web) que consome apenas os arquivos locais do utilizador?
- [ ] Se houver engenharia reversa de código fechado, o risco de DMCA foi avaliado explicitamente?

## 3. Análise de Arquitetura e Gargalos Previstos
- **CPU / Threading**: O jogo é fortemente dependente de 1 thread principal? (Risco de exigir OC a 1428–1785 MHz)
- **GPU / Draw Calls**: O jogo abusa de transparências/alpha blending, MSAA ou >1000 draw calls/frame? (Risco de gargalo na LPDDR4 sem eDRAM)
- **Memória RAM**: Cabe confortavelmente em ~3–3,5 GB (Full RAM / Title Takeover / forwarder 39-bit)?
- **Shaders**: Quantidade estimada de shaders e estratégia de pré-compilação (`offline no PC` vs. `1º boot no Switch` com `uam`)?
- **Armazenamento**: Algum arquivo individual excede 4 GB (impacto em cartões FAT32)?

## 4. Plano Técnico Mínimo (MVP)
- [ ] Base de código definida (ex.: `reNut-NX` para Xbox 360, ou fork limpo de source port PC).
- [ ] Toolchain verificada (`devkitA64`, `libnx`, `deko3d`, `uam`, `CMake`, `Ninja`, `Clang`).
- [ ] Arranque configurado fora do Applet Mode (Title Takeover ou forwarder 39-bit).
- [ ] Meta realista de entrega definida (ex.: `720p @ 30 FPS` com escala interna 80–90%, perfil GPU 460,8 MHz oficial, e perfil `sys-clk` documentado se necessário).
