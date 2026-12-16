# Playbook de Otimização na Nintendo Switch

Aplique estas otimizações de forma iterativa, sempre medindo antes e depois com telemetria consistente (mesma cena, mesma rota, mesmos clocks).

---

## 1. Renderização Direta com `deko3d` (Maior Impacto de Driver/CPU)

- **Evite camadas intermediárias pesadas**: `switch-mesa` (OpenGL) e `NXVK` (Vulkan no Horizon OS, com OpenGL via `zink`) aceleram protótipos, mas introduzem overhead de CPU significativo.
- **Use `deko3d` diretamente**: Construída a partir de engenharia reversa da API oficial **NVN**, oferece acesso de baixo nível à GPU Maxwell e omite validações em builds *release*.
- **Não empilhe Vulkan sobre `deko3d`**: A comunidade documentou ganhos expressivos migrando de Mesa/NVK para `deko3d` puro (ex.: *SwitchWaker*, *SwitchWakerHD*, `Gears-NX`, `gears2-nx`, `mgr-nx-deko` via `renut`/`plume`).
- **Atenção**: `deko3d` exige controle exclusivo do display — não inicialize o framebuffer de consola padrão da `libnx` junto com `deko3d`.

---

## 2. Pré-Compilação de Shaders e Otimizações do Compilador `uam`

- **Elimine stuttering de shaders**: Compilar shaders sob demanda durante o gameplay adiciona **~2,2 ms+** por shader novo (telemetria `gears2-nx`).
  - **Opção A (Ideal)**: Traduzir e empacotar shaders offline no PC (ou via instalador web local, como no `Gears-NX`).
  - **Opção B**: Compilar todos os shaders uma única vez numa tela de progresso no primeiro boot e salvar cache no microSD (ex.: `deko3d_glsl.bin` no `mgr-nx-deko`).
- **Otimizações específicas do `uam` para Maxwell GM20x**:
  - Escalonamento **dual-issue**;
  - Remoção de verificações de limites (*bounds checks*) em acessos a SSBO, operações atômicas e imagens;
  - Uso de instruções **`LDG`/`STG`** para SSBOs;
  - Preferência por **`MOV Rd, RZ`** em vez de `MOV32I Rd, 0`;
  - Aritmética **sem sinal (unsigned)** no cálculo de tamanhos de SSBO;
  - Alinhamento de programas de shader a múltiplos de **64 bytes**.
- **Simplificação de passes pesados**: Reduza trabalho de GPU em passes de **MSAA** (sem eDRAM, MSAA custa caro na LPDDR4), resolução de depth buffer, alocação de render targets e shaders com transparência densa (ex.: folhagem/grama).

---

## 3. Otimização de CPU (ARM Cortex-A57) e E/S

- **Persistência de Registradores (Recompilação Estática)**: Mantenha os registradores do processador convidado (PowerPC) nos registradores físicos do ARM64 entre chamadas de função, evitando *spills* constantes para a memória.
  - *Impacto real medido (`gears2-nx` v0.8.0 → v1.0.0 a `1785/614.4/1600 MHz`)*: média subiu de **24,9 → 27,3 FPS**, e tempo abaixo de 24 FPS caiu de **43% → 15%**.
- **Registradores temporários locais**: Mapeie registradores temporários para variáveis locais C++ (padrão do `XenonRecomp`) para liberar o alocador de registradores do Clang/GCC.
- **Flags de compilação**: Ative **LTO** (`--with-lto`) e, quando houver workload representativo, **PGO (Profile-Guided Optimization)**.
- **Multithreading consciente dos 3 núcleos**: O Horizon OS reserva 1 núcleo; distribua lógica, física, áudio e submissão de GPU pelos 3 núcleos restantes. Atribua **prioridades mais altas** às threads de **áudio** e **comando de GPU** para evitar *audio cracking* e bolhas no pipeline gráfico.
- **Zero E/S síncrona no loop principal**: Nunca deixe `fflush()`, logs síncronos em microSD ou chamadas IPC redundantes no caminho crítico (no `Wine-NX`, remover `fflush()` + 1 IPC elevou a demo GDI de ~2 para 7–9 FPS).

---

## 4. Resolução Interna, Frame Pacing, Geometria e Memória

- **Resolução dinâmica / Escala interna**:
  - Alvos típicos: **720p portátil / 1080p dock** com escala interna reduzida (ex.: `UnleashedRecomp-NX` usa **90% portátil** e **80% dock** por padrão; **60%** = `768×432p` entrega ~45 FPS; *Dead Space 3* usa **540p** em stock; `mgr-nx-deko` oferece modo **360p**).
- **Trava de 30 FPS (Frame Pacing)**: Um teto sólido a **30 FPS** com pacing uniforme oferece experiência muito superior a taxas oscilantes entre 25 e 50 FPS.
- **Culling & Batching**: Implemente frustum/occlusion culling agressivo, redução de LOD e batching de draw calls (manter bem abaixo de ~1000 draw calls/frame em cenas abertas).
- **Texturas e Streaming**: Prefira **ASTC** ou **BC7 (BPTC)**; comprima áudio; faça *streaming* assíncrono de níveis e libere assets fora de cena para evitar esgotar os ~3–3,5 GB de RAM ou falhar na criação de threads.

---

## 5. Gestão de Clocks (Perfil Oficial vs. `sys-clk`)

1. **Primeiro, solicite o perfil oficial portátil de 460,8 MHz na GPU** diretamente no código do port (como fazem `Gears-NX` e `UnleashedRecomp-NX` v1.0.0). Isso dá ganho imediato de GPU sem exigir overclock externo.
2. **Quando CPU ou banda de RAM forem o gargalo**, documente perfis `sys-clk` recomendados por título:
   - Perfil moderado: CPU `1428 MHz` / GPU `614,4 MHz` / RAM `1600 MHz`
   - Perfil pesado: CPU `1785 MHz` / GPU `614,4–768 MHz` / RAM `1600 MHz` (lembre que 768 MHz exige carregador)
3. **Boost em loadings**: Variantes do `sys-clk` aplicam OC automático durante telas de carregamento monitorando a saturação do Núcleo #3.
4. **Transparência nos benchmarks**: Sempre reporte FPS médio, 1% low / fração abaixo de 24 FPS, resolução interna e se o teste rodou em **clocks stock** ou **OC**.
