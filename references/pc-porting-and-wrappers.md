# Ports de PC para Nintendo Switch: Source Ports, Engenharia Reversa e Wrappers

No ecossistema de PC, a estratégia depende diretamente da disponibilidade do código-fonte e do orçamento de desempenho aceitável.

---

## Via 1 — Source Ports Nativos (Melhor Desempenho e Segurança Legal)

Aplicável quando o código-fonte do jogo ou de uma engine compatível é aberto (GPL, MIT, BSD, etc.) ou licenciado.

### Fluxo de Porting
1. **Ambiente**: Configurar `devkitPro` (`devkitA64`, `libnx`, `deko3d`, `switch-dev`) + `CMake`/`Ninja`.
2. **Adaptação Gráfica**:
   - Se o projeto usa OpenGL/SDL2, pode iniciar em **OpenGL ES 3.2** ou `switch-mesa` para prototipação rápida, migrando para **`deko3d`** quando precisar eliminar overhead de CPU.
   - Compilar shaders GLSL/HLSL offline para SPIR-V (`glslc`) e/ou binário Maxwell (`uam`), pois compiladores pesados de shader não devem rodar em runtime na Switch.
3. **Sistemas & Input**:
   - Substituir teclado/mouse/XInput por APIs de gamepad da `libnx` (Joy-Con / Pro Controller).
   - Adaptar áudio (OpenAL, FMOD, SDL2_mixer) para o subsistema de áudio do Horizon OS.
   - Adaptar chamadas de filesystem para caminhos `sdmc:/switch/<jogo>/` (atenção a case-sensitivity e limite de 4 GB em FAT32).
4. **Assets & Memória**:
   - Suportar texturas comprimidas modernas como **BC7 (BPTC)** ou **ASTC** (ex.: `dhewm3` suporta BC7 com melhor qualidade que DXT3–5 na mesma pegada de memória).
   - Implementar *streaming* de níveis e liberação agressiva de recursos para caber nos ~3–3,5 GB livres.
5. **Build & Otimização**:
   - Gerar `.nro` com `LTO` (`--with-lto`), revisar bugs de alinhamento/endianness/tipos de 64-bit (`ARM64`), ajustar temporização (ex.: correções de 60 Hz no `dhewm3`) e distribuir o `.nro` sem os assets comerciais.

### Exemplos Notáveis
- **`dhewm3` (Doom 3)**: Source port nativo com suporte a BC7, controles e temporização refinada a 60 Hz.
- **OpenLara (Tomb Raider I–III)**: Engine open-source recompilada nativamente com `libnx`/`deko3d`.
- **Engines & Clássicos**: `LÖVE 2D` (`love-nx`), `Godot` (builds comunitários), `OpenMW`, `FNA`, `eduke32`, `Chocolate Doom NX`, `DXX-Switch`, `fheroes2`.

---

## Via 2 — Engenharia Reversa / Reconstrução em C++ e Recompilação x86

- **Engenharia Reversa / Motores Reconstruídos**: Exemplos incluem `DevilutionX` (Diablo/Hellfire, exigindo `.mpq` originais), `fallout-ce-switch` / `fallout2-ce-switch`, e `re3-nx` (GTA III / Vice City com `librw`).
- **Recompilação Estática x86 → C → ARM64**: Em alguns clássicos de PC fechados (ex.: **Silent Hill 2 PC**, port nativo com suporte a texturas HD do *Enhanced Edition*), ferramentas específicas recompilam o executável x86 para C e reimplementam DirectX/áudio sobre SDL2, OpenGL/Vulkan e FFmpeg.
- **Aviso Crítico**: A reconstrução manual a partir de disassembly (IDA Pro / Ghidra) tem custo de engenharia altíssimo e **risco jurídico severo** se o código reconstruído derivar diretamente de propriedade intelectual comercial (caso `re3-nx` / Take-Two DMCA em 2021).

---

## Via 3 — Camadas de Tradução em Tempo Real (Binários Windows Fechados)

Quando não existe código-fonte nem port nativo, existem duas abordagens comunitárias — ambas com overhead expressivo de CPU e RAM.

### Opção A: `Wine-NX` (Nativo no Horizon OS, sem Linux)
- **Arquitetura**: Carregador PE AArch64 integrado à `libnx` executando binários Windows diretamente no Horizon OS.
- **Gráficos**: APIs Win32 + Direct3D 9 encaminhadas via **WineD3D** sobre **Mesa 20.1 (`nouveau` OpenGL)**.
- **Limitações atuais**:
  - **Sem suporte a Vulkan**;
  - Estágio experimental (ex.: *Need for Speed Underground 2* rodou apenas em cenário experimental controlado);
  - Não pode coexistir `deko3d` com o framebuffer de consola padrão da `libnx`;
  - Altamente sensível a E/S bloqueante (remover `fflush()` síncrono para microSD e uma chamada IPC redundante elevou a demo GDI de ~2 para 7–9 FPS).

### Opção B: `Switchdeck` (Linux L4T — Kubuntu Noble ou Fedora 44)
- **Arquitetura**: Execução em partição Linux L4T usando **Box64** ou **FEX** (tradução x86/x64 → ARM64) + **Proton** + **DXVK-Sarek / VKD3D** (DirectX → Vulkan 1.2).
- **Armadilha crítica (Jogos 32-bit)**: O tradutor **FEX falha em jogos 32-bit** com erros gráficos severos (explosões de vértices causadas por bugs do driver NVIDIA para Tegra X1). Use **Proton não-FEX** e o patch de extensões Vulkan no Proton.
- **Otimização obrigatória de RAM no Switchdeck**:
  - `SD_GAMEMODE=1`: encerra `steamwebhelper` (recupera >1 GB de RAM).
  - `SD_GAMEMODE=2`: encerra também serviços KDE e rede para máxima RAM livre.
  - `SD_ZRAM=1` ou `2`: habilita 1–2 GB de ZRAM.
  - `SD_SWAP=1`: habilita 4 GB de swap.

---

## Resumo de Escolha para Jogos de PC

| Situação | Melhor Caminho |
| :--- | :--- |
| Código-fonte aberto ou engine aberta existe | **Source Port Nativo** (`devkitA64` + `libnx` + `deko3d`/GLES) |
| Jogo clássico 32-bit fechado, quer rodar no Horizon OS | Avaliar viabilidade de engine clean-room; `Wine-NX` apenas para experimentação |
| Biblioteca Steam / Windows moderna ou fechada | **Switchdeck (L4T Linux)** com Box64 + DXVK-Sarek + `SD_GAMEMODE` + `SD_ZRAM` |
