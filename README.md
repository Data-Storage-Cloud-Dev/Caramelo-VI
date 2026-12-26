<p align="center">
  <img src="docs/logo.jpg" alt="Caramelo-VI" width="560">
</p>

<h1 align="center">Caramelo-VI</h1>

Build personalizada para **Windows 11 x64**, otimizada para **RTX 4060 Ti 16 GB VRAM + AMD Ryzen 5 5600GT (Zen 3) + 32 GB RAM**, baseada em **larp-more-better v0.9.1** (`larp-frontier`) com presets de alta fidelidade e melhorias inspiradas em **VODKA** e **PengVIn**.

> **Nenhum arquivo proprietário, código de jogo, asset, save ou binário de SDK proprietário está incluído neste repositório.** Forneça sua própria cópia legal do título Xbox Series (GDK).

## Destaques desta build (`Caramelo-VI`)

- **Compilação dedicada para AMD Zen 3 (`-C target-cpu=znver3` + Fat LTO `--profile release-znver3`)**: binário `bin\larp.exe` otimizado diretamente para o **Ryzen 5 5600GT** (6C/12T Zen 3, AVX2).
- **Launcher Desktop nativo em Rust + D3D12 (`larp-launcher.exe`)**: 9 abas completas (*Home, Graphics, Display/HDR, Controls, Overlay, Experimental, Launch, Mods, Tools*), sem depender de WebView2.
- **Presets dedicados para RTX 4060 Ti 16 GB + 32 GB RAM** (já aparecem automaticamente em **Graphics → Graphics preset**):
  - **`Caramelo-VI RTX 4060 Ti 16GB`**: equilíbrio ideal entre máxima fidelidade e fluidez — DLSS Quality (Transformer Model K), Ray Reconstruction, Streamline FG 2×, Reflex Boost, Beer RR (`crisp`), 16× AF, `hair_tile_shadows`, `D16_S8` depth-bias, 16 GB VRAM sem cap de 8 GB e modo de memória aproveitando 32 GB RAM.
  - **`Caramelo-VI 4060 Ti 16GB (Max Fidelity)`**: foco máximo em fidelidade visual (DLAA nativo + Ray Reconstruction Quality + `rt_ultra = rr` + Ultra GI + `sun_shadow_sharpness = 200` + Ultra volumetrics/water/shadows).
- **Zero replacement shaders simplificados**: tradução nativa com Beer RR raw reflections, `hair_shadows`, `gi_probes`, `distant_shadow`, `sun_alpha`, `window_rooms`, RenoDX HDR, `mimalloc` + **Large Pages 2 MB** e **12 GiB+ mip-pressure recovery**.
- **Instalador verificado de runtimes oficiais**: script `scripts\get-runtimes.ps1` (baixando Agility SDK, NVIDIA DLSS, Ray Reconstruction e Streamline diretamente dos publicadores oficiais com verificação SHA-256 + assinatura digital).

## Como instalar e usar

1. Baixe `Caramelo-VI-win64-znver3.zip` e `SHA256SUMS.txt` na aba **[Releases](https://github.com/Data-Storage-Cloud-Dev/Caramelo-VI/releases)**.
2. Extraia em uma pasta dedicada em um disco NTFS (fora da pasta do jogo).
3. *(Primeira vez — para DLSS / Ray Reconstruction / Streamline / Agility SDK)* Execute no PowerShell dentro da pasta extraída:
   ```powershell
   .\scripts\get-runtimes.ps1
   ```
   *(Opcionalmente, você também pode copiar as pastas `D3D12`, `dlss` e `streamline` da sua instalação atual para dentro de `bin\`.)*
4. Abra **`larp-launcher.exe`**.
5. Selecione a pasta dos seus arquivos legais do título.
6. Em **Graphics → Graphics preset**, escolha **`Caramelo-VI RTX 4060 Ti 16GB`** (ou **`Caramelo-VI 4060 Ti 16GB (Max Fidelity)`**).
7. Na aba **Home**, aprove a configuração única do **NVIDIA Shader Heap (2048 MiB)** e **Large Pages (2 MB)** (requer 1 confirmação UAC de administrador; Large Pages exige reiniciar o Windows uma vez).
8. Clique em **Play**!

## Licença e Créditos (GPL-3.0-or-later)

Este projeto é distribuído sob **GPL-3.0-or-later** ([LICENSE](LICENSE)) e constrói sobre o trabalho da comunidade:
- **[larp-more-better](https://github.com/larp-more-better/larp-more-better)** (`v0.9.1`) e **[larp-frontier](https://git.gtahub.st/cuddlyblanket/larp-frontier)** (`CuddlyBlanket`) — base do motor Windows D3D12, tradutor nativo de shaders, Beer RR, RenoDX HDR, Large Pages e launcher nativo em Rust/D3D12.
- **[VODKA](https://vodka.build/)** (`skuza` e contribuidores) — otimizações de shaders, correções de estabilidade RTX e script verificado de download de runtimes (`get-runtimes.ps1`).
- **[PengVIn](https://radicle.dev)** (`v0.3.3`) — referência de fidelidade gráfica e controles visuais.
- Demais contribuidores listados em [CREDITS.md](CREDITS.md) e [THIRD-PARTY.txt](packaging/frontier-launcher/THIRD-PARTY.txt).
