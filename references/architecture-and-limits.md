# Arquitetura Comparada, Revisões e Limites da Nintendo Switch

## Comparativo de Hardware: Xbox 360 vs. Nintendo Switch (Switch 1)

Apesar de a Nintendo Switch possuir 8× mais memória RAM física total do que a Xbox 360, as diferenças de arquitetura de CPU, ausência de eDRAM dedicada e largura de banda compartilhada explicam os gargalos mais comuns em ports de sétima geração e PC.

| Especificação | Xbox 360 (`Xenon` + `Xenos`) | Nintendo Switch (`Tegra X1` / Erista & X1+ / Mariko) | Impacto Prático no Porting |
| :--- | :--- | :--- | :--- |
| **CPU e Arquitetura** | IBM Xenon PowerPC, 3 núcleos simétricos @ 3,2 GHz, 6 threads (SMT 2 vias), execução *in-order*, **big-endian** | 4× ARM Cortex-A57 (+ 4× A53 desativados); **3 núcleos disponíveis para apps** (1 reservado ao Horizon OS); clock de fábrica bloqueado a **1020 MHz** (portátil e dock); **little-endian** | Swaps de endianness + lógica principal single-thread pesada tornam 1020 MHz insuficiente em títulos exigentes (ex.: Unreal Engine 3). |
| **Unidade Vetorial / SIMD** | 2× VMX128 por núcleo com arquivo de registradores dedicado (128×128-bit, 1 por thread) | ARMv8 **NEON** | Tradução vetorial exige preservação estrita do comportamento matemático e de ponto flutuante. |
| **GPU** | ATI Xenos @ 500 MHz, shaders unificados (superset DX9.0c / SM 3.0+), ~240 GFLOPS | NVIDIA **Maxwell (GM20x)**, 256 núcleos CUDA (2 SMMs), 16 ROPs; **307,2 / 384 / 460,8 MHz** portátil (~236 GFLOPS) e **768 MHz** dock (~393 GFLOPS) | Competitiva em clocks altos, desde que se evite overhead de driver usando **`deko3d`** diretamente. |
| **Memória e Banda** | 512 MB GDDR3 unificados (22,40 GB/s) + **10 MB eDRAM** na GPU @ **32 GB/s** (Z-buffer, alpha blending, MSAA) | 4 GB LPDDR4 unificados CPU/GPU (~3–3,5 GB utilizáveis em Full RAM); 2× 32-bit, até **25,6 GB/s** @ 1600 MHz (**1331,2 MHz** stock em portátil) | Sem eDRAM, cenas com muita transparência, overdraw e MSAA pressionam severamente a banda LPDDR4. |
| **Cache L2** | 1 MB L2 @ 1,6 GHz (51,2 GB/s, partilhável com GPU) | 256 KB L2 na GPU; 2,5 MiB L2 no SoC | Menor cache L2 da GPU aumenta a sensibilidade à frequência da RAM. |
| **Armazenamento & FS** | DVD / HDD interno | 32 GB (25,9 GB livres) ou 64 GB (OLED) + microSD até 2 TB; FAT32 (limite 4 GB/ficheiro) ou exFAT | Latência de leitura do microSD gera engasgos durante streaming de níveis e shaders não cacheados. |

---

## Revisões da Nintendo Switch

- **HAC-001 (V1 / Erista)**: SoC Tegra X1 original; 32 GB internos; tela 6,2″ 720p; clock CPU stock 1020 MHz.
- **HAC-001(-01) (V2 / Mariko, 2019)**: SoC Tegra X1+ de menor consumo e melhor eficiência térmica/energética (permite clocks sustentados até 1785 MHz com menor aquecimento e melhor bateria).
- **Switch Lite (2019)**: Somente portátil (sem dock), hardware base equivalente ao Mariko.
- **Switch OLED (2021)**: Mesmo SoC Mariko do V2, tela OLED 7″ 720p, 64 GB internos.

> Em desempenho stock, todos os modelos se comportam de forma quase idêntica; as diferenças aparecem na margem térmica/energética sob overclock (`sys-clk`) e na autonomia de bateria.

---

## Os 5 Limites Estruturais de Ports na Switch

### 1. Restrição de Memória do Applet Mode e Espaço de Endereçamento
- Abrir o Homebrew Menu pelo ícone do Álbum (**Applet Mode**) limita o app a ~**200 MB** de RAM, causando crashes imediatos em jogos 3D ou recompilados.
- **Solução obrigatória**: Executar via **Title Takeover** (segurar `R` ao lançar um título instalado) ou via **forwarder configurado explicitamente com espaço de endereçamento de 39 bits** (ex.: **Sphaira**, recomendado pelo `Gears-NX`).
- **Atenção a alocações grandes**: Mesmo em Full RAM (~3–3,5 GB), alocações volumosas (ex.: decodificadores de vídeo) podem impedir a criação de novas threads. Além disso, atualizações do Horizon OS (como a v21.0.0) reduzem marginalmente a memória livre (~10 MB a menos para módulos de sistema).
- Em ports de Xbox 360, o runtime precisa mapear o espaço de endereçamento de 512 MB do convidado dentro do processo do Switch sem fragmentação crítica.

### 2. Estrangulamento da CPU a 1020 MHz (Stock)
- Mesmo em dock, a CPU permanece em **1020 MHz** de fábrica.
- Motores da sétima geração com laço principal fortemente single-thread (ex.: no `gears2-nx`, o loop principal da Unreal Engine + UnrealScript consome **70% a 90%** da thread de jogo) caem para **12–17 FPS** em 1020 MHz, tornando o overclock de CPU (**1428 MHz** ou **1785 MHz**) praticamente obrigatório para alcançar ~27–30 FPS estáveis.
- Alguns títulos menos dependentes de single-thread (ex.: *Gears of War 1*, *Need for Speed: Most Wanted 2005*, *F.E.A.R.*) atingem ~30 FPS em clocks stock, com quedas localizadas (ex.: 25 FPS em combates densos de *F.E.A.R.*).

### 3. Saturação de Draw Calls e Latência de microSD
- Mesmo com CPU a 1785 MHz, cenas geometricamente densas saturam a GPU Maxwell e a banda LPDDR4: na floresta do Nível 2 de *Gears of War 2* (**1000–1300 draw calls/frame**), o tempo de GPU sobe para **36–50 ms** e o FPS cai pontualmente para **17–19 FPS**.
- Streaming contínuo de assets e leitura de shaders sob demanda no microSD causam quedas momentâneas (~17 FPS) e picos de **~2,2 ms por shader** na primeira compilação.

### 4. Limites Energéticos e Térmicos
- O `sys-clk` restringe por segurança a GPU a **460 MHz em bateria**, libera **768 MHz com carregadores USB comuns** e exige o **carregador oficial da Nintendo** para frequências superiores.
- Em testes prolongados (26–30 min no `gears2-nx` a `1785 / 614.4 / 1600 MHz`), o SoC estabilizou entre **33 °C e 43 °C** sem *thermal throttling*, porém baterias degradadas em modo portátil podem sofrer quedas de tensão sob carga elevada.

### 5. Compatibilidade de SDK e Riscos Legais
- Cada jogo de Xbox 360 foi compilado contra uma revisão específica do **XDK** (ex.: `2.0.5632`, `2.0.11164`), exigindo mapeamento manual de símbolos/hooks em `.toml`.
- No lado de PC (Switchdeck), tradutores como **FEX** falham com artefatos severos em jogos **32-bit** (exigindo Proton não-FEX).
- **Risco jurídico**: Custom firmware viola os termos de serviço da Nintendo (risco de banimento da consola), e distribuir código reconstruído de jogos proprietários sem licença acarreta risco de DMCA/processo judicial (precedente: Take-Two contra `re3` e `re3-nx` em fev/2021, encerrado em acordo em abr/2023). Distribua **somente** ferramentas, camadas de compatibilidade e instaladores locais.
