# Recompilação Estática de Xbox 360 para Nintendo Switch

Diferente da emulação em tempo real (inviável para Xbox 360 no Tegra X1) e da decompilação manual (extremamente lenta e juridicamente arriscada), a **recompilação estática (ahead-of-time / AOT)** traduz o executável PowerPC (`default.xex`) e os shaders ATI Xenos diretamente para C++ e binários nativos ARM64/Maxwell antes da execução.

---

## Pré-requisitos e Toolchain

- **Entrada fornecida localmente pelo utilizador**: Cópia legal desencriptada do jogo de Xbox 360 contendo `default.xex`, *Title Updates*, DLCs opcionais e ficheiros de dados (ex.: `.cpk`, arquivos de níveis/áudio).
- **Toolchain Switch (devkitPro)**: `devkitA64`, `libnx`, `deko3d`, `uam` (via pacote `switch-dev`).
- **Build no Host (PC)**: `LLVM/Clang` (ex.: Clang 20), Visual Studio Build Tools (Windows), `CMake`, `Ninja`, `Python 3`.
- **Ecossistema de Recompilação**:
  - `XenonAnalyse`: Disassembly e detecção de funções/jump tables.
  - `XenonRecomp` / **`ReXGlue SDK`** (`rexglue-sdk-nx`): Tradução PowerPC → C++ compatível com ARM64.
  - `XenosRecomp` + `SPIRV-Cross` + `uam`: Pipeline de conversão de shaders Xenos → Maxwell.
  - **`reNut-NX`** (`renut_nx_ultimate_base`): Base de código comunitária "tudo em um" que consolida **200+ correções e otimizações** de mais de 20 ports de Xbox 360 — use-a como ponto de partida em vez de começar do zero.
  - **`plume` + `deko3d`**: Backend gráfico de baixo nível consumindo a camada neutra `rex::x360`.

---

## Pipeline Completo em 6 Passos

### Passo 1 — Extração e Análise Estática (`XenonAnalyse`)
1. Extraia o `default.xex` (e eventuais Title Updates) da cópia legal do utilizador no PC.
2. Execute o `XenonAnalyse` sobre o binário PowerPC para:
   - Identificar fronteiras de funções;
   - Localizar desvios indiretos e tabelas de salto (`switch` jump tables);
   - Exportar o mapeamento estrutural para ficheiros `.toml`.

### Passo 2 — Tradução PowerPC → C++ (`XenonRecomp` / `ReXGlue`)
1. O recompilador gera código C++ orientado à máquina onde cada função recebe o ponteiro global de estado da CPU convidada e o ponteiro base da memória mapeada (espaço de 512 MB da Xbox 360).
2. **Endianness**: Como o Xenon é **big-endian** e o ARM64 é **little-endian**, o código gerado aplica swaps de bytes em leituras/escritas de memória, invertendo integralmente vetores de 16 bytes.
3. **Chamadas indiretas**: Resolvidas no arranque via tabelas de *minimal perfect hash* em tempo **O(1)**.
4. **SIMD (VMX128 → NEON)**: Enquanto versões iniciais do `XenonRecomp` miravam intrínsecas x86 (AVX/SSE2), o `ReXGlue` porta a camada vetorial sobre C++ para **ARM64 NEON**, preservando comportamento de ponto flutuante.

### Passo 3 — Conversão de Shaders (`XenosRecomp` → `SPIRV-Cross` → `uam`)
1. Extraia os microcódigos de shaders da GPU ATI Xenos.
2. Converta seguindo a cadeia documentada para Switch:
   `Microcódigo Xenos` → (`XenosRecomp`) → `HLSL` → `SPIR-V` → (`SPIRV-Cross`) → `GLSL` → (`uam`) → **Binário Maxwell (`deko3d`)**.
3. **Estratégias de empacotamento**:
   - **Offline no PC / Instalador Web local** (ex.: `Gears-NX`): Traduz e empacota os ficheiros do jogo localmente no navegador sem enviar nada para a internet, gerando um `.zip` pronto para o microSD.
   - **Compilação única no 1º arranque** (ex.: `mgr-nx-deko`): Compila todos os contentores de shaders (ex.: 1202 contentores) numa tela de progresso inicial e salva o cache em `deko3d_glsl.bin` no microSD.

### Passo 4 — Vinculação ao XDK e Hooks de Sistema (`rex::x360` + `reNut-NX`)
1. Identifique a revisão exata do **Xbox 360 SDK (XDK)** usada pelo jogo (ex.: `2.0.5632`, `2.0.11164`).
2. Vincule manualmente no manifesto `.toml` os endereços das funções Direct3D do jogo e ajuste o layout do dispositivo gráfico.
3. Implemente/ajuste hooks específicos para:
   - **Gráficos**: Chamadas D3D capturadas passam por `rex::x360` → `renut` → `plume` → `deko3d`.
   - **Áudio**: Prioridade alta de thread no Horizon OS para evitar *underruns* e engasgos.
   - **Threads & Temporização**: Mapeamento de threads do jogo para threads Horizon OS (3 núcleos disponíveis) + correções de timing.
   - **Filesystem**: Redirecionamento de caminhos da Xbox 360 para `sdmc:/switch/<jogo>/game/`.

### Passo 5 — Cross-Compilação para ARM64 (`devkitA64` + `libnx`)
1. Compile o C++ recompilado + runtime `reNut-NX`/`ReXGlue` com `devkitA64`, `libnx` e `deko3d` via `CMake` + `Ninja`.
2. Ative otimizações de build essenciais:
   - Persistência de registradores convidados (PPC) em registradores físicos ARM64 entre chamadas;
   - **LTO** (Link-Time Optimization) e, quando viável, **PGO** (Profile-Guided Optimization).
3. Saída: executável nativo **`.nro`** + pacote de shaders compilados.

### Passo 6 — Instalação e Execução na Switch
1. Coloque na estrutura do microSD:
   ```text
   sdmc:/switch/<jogo>/
   ├── <jogo>.nro
   ├── deko3d_glsl.bin   # cache de shaders
   └── game/             # dados originais fornecidos pelo utilizador
   ```
2. Inicie **sempre** com acesso total à memória: **Title Takeover** ou forwarder com **espaço de endereçamento de 39 bits** (ex.: Sphaira).

---

## Estudos de Caso e Benchmarks Comunitários (Referência até Dez/2026)

> Nota: Números oriundos de telemetria dos autores, READMEs e testes comunitários (não benchmarks laboratoriais padronizados).

| Jogo | Projeto / Stack | Desempenho e Clocks Reportados | Notas Técnicas |
| :--- | :--- | :--- | :--- |
| **Gears of War** | `Gears-NX` (`ReXGlue` + `reNut`/`deko3d`) | Alvo 720p @ 30 FPS portátil (1080p dock) com **GPU 460,8 MHz oficial** (sem OC externo; quedas em cenas densas) | Instalador web local; forwarder 39-bit (Sphaira). |
| **Gears of War 2** | `gears2-nx` (`ReXGlue` + `deko3d`) | **27,3 FPS médios** (mediana 29,9) a `1785 / 614.4 / 1600 MHz`; 24–28 FPS combate; **12–17 FPS stock** | Persistência de registradores elevou média de 24,9 → 27,3 FPS; floresta Nível 2 (1000–1300 draw calls) cai para 17–19 FPS. |
| **Metal Gear Rising: Revengeance** | `mgr-nx-deko` (`ReXGlue` + `Renut`/`plume`/`deko3d`) | 55–60 FPS menus, 40–52 FPS gameplay @ 720p (`1785 / 768 MHz`); inclui trava a 30 FPS e modo interno 360p | 1202 contentores de shaders pré-compilados no 1º boot (`deko3d_glsl.bin`). |
| **Sonic Unleashed** | `UnleashedRecomp-NX` | ~27–28 FPS médios stock (30–40 em jogo) com GPU 460 MHz oficial; 40–50 FPS com `sys-clk`; ~45 FPS a 60% de escala | Escala interna padrão: 90% portátil (720p), 80% dock (1080p). |
| **Dead Space (série)** | Port comunitário 360 | 30 FPS estáveis: **540p stock**, **720p com OC** | Referência de uso de redução de resolução para manter 30 FPS sem OC. |
| **F.E.A.R.** | Port comunitário 360 | 30 FPS em clocks stock; quedas para 25 FPS em tiroteios pesados | Gargalo predominantemente de **CPU**. |
| **Need for Speed: Most Wanted (2005)** & **Mass Effect** | `nfsmw-nx` / `masseffect-nx` | *NFSMW*: 30 FPS em clocks de fábrica | Projetos de referência estrutural para a camada Switch do SDK, instalador e renderizador nativo. |
| **Call of Duty: Black Ops II** | Port nativo 360 | Campanha, multiplayer e zombies funcionais | Demonstra suporte completo a subsistemas de rede/modos. |
| **X-Men Origins: Wolverine** | `XMOW-nx` (`ReXGlue` + base `gears2-nx`) | Protótipo inicial (5–18 FPS em builds WIP) | Exemplo de reutilização direta de camada `deko3d` de outro port. |
