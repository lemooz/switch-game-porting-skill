# Switch Game Porting Skill (`switch-game-porting`)

Skill especializada para auxiliar agentes de IA (Antigravity, Claude Code, Cursor, etc.) no planejamento, arquitetura, build e otimização de **ports comunitários de jogos de Xbox 360 e PC para a Nintendo Switch (Switch 1 / Horizon OS)**.

Baseada em pesquisa técnica aprofundada cobrindo:
- Recompilação estática AOT de Xbox 360 (`XenonAnalyse`, `XenonRecomp`, `XenosRecomp`, `ReXGlue SDK`, `reNut-NX`, `plume`, `deko3d`, `uam`)
- Source ports nativos, engenharia reversa e camadas de tradução para PC (`devkitA64`, `libnx`, `deko3d`, `Wine-NX`, `Switchdeck` / L4T Linux + Box64/Proton/DXVK-Sarek)
- Arquitetura comparada (`Tegra X1` vs. `Xenon/Xenos` vs. `PC x86`), revisões da Switch e os 5 limites estruturais do hardware
- Playbook prático de otimização (registradores ARM64, pré-compilação de shaders, `uam` Maxwell GM20x, resolução dinâmica, frame pacing, `BC7`/`ASTC`, perfil 460,8 MHz e `sys-clk`)
- Guardrails legais e checklist de viabilidade

## Estrutura

```text
switch-game-porting/
├── SKILL.md                              # Fluxo principal e matriz de decisão
├── README.md                             # Documentação do repositório
├── .gitignore                            # Proteção contra commit de assets/dumps
├── references/
│   ├── architecture-and-limits.md        # Hardware comparado, revisões e 5 limites
│   ├── xbox360-static-recomp.md          # Pipeline de 6 passos para Xbox 360
│   ├── pc-porting-and-wrappers.md        # Source ports, RE, Wine-NX e Switchdeck
│   └── optimization-playbook.md          # Técnicas de otimização CPU/GPU/RAM/SD
└── resources/
    └── feasibility-checklist.md          # Template de triagem e viabilidade de port
```

## Instalação Local (Antigravity)

Clone ou copie esta pasta diretamente para o diretório global de skills:

- **Windows**: `%USERPROFILE%\.gemini\config\skills\switch-game-porting`
- **macOS / Linux**: `~/.gemini/config/skills/switch-game-porting`

Ou no escopo de um projeto específico:
- `<seu-repositorio>/.agents/skills/switch-game-porting`

## Aviso Legal

Esta skill destina-se exclusivamente a engenharia de software, preservação e interoperabilidade com cópias obtidas legalmente pelo próprio utilizador. Nunca distribua ativos comerciais, executáveis originais (`default.xex`, `.exe`, `.iso`) ou conteúdo protegido por direitos autorais.
