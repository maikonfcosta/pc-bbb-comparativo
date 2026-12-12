# PC BBB & Upgrade Lab (2026)

Página interativa estática com comparativo visual entre o notebook atual (**Positivo `R732512AI-15`** — AMD Ryzen 7 5825U, 32 GB DDR4, NVMe 512 GB, Radeon Vega 8) e configurações de PC de mesa no perfil **BBB (Bom, Bonito e Barato)**, além de simulador de upgrades para rodar jogos atuais sem gargalo.

**Demo ao vivo (Vercel):** https://pc-bbb-comparativo.vercel.app

---

## Cenários Comparados

| Perfil | CPU | GPU | RAM / SSD | Faixa PIX (BR) | Foco |
|---|---|---|---|---|---|
| **Notebook Atual** | Ryzen 7 5825U (15W) | Vega 8 Integrada | 32 GB / 512 GB | Baseline | Dev, QA, Docker e jogos leves |
| **Desktop BBB Equivalente** | Ryzen 7 5700G (65W) | Vega 8 Integrada | 32 GB / 500 GB | ~R$ 3.240 | Espelho de mesa ~35% mais rápido, pronto p/ GPU futura (fonte 650W) |
| **Desktop Gamer 2026** | Ryzen 7 5700X + AG400 | RTX 5060 8 GB *(ou RX 7600 / RTX 4060 / RX 9060 XT 16 GB)* | 32 GB / 1 TB | ~R$ 4.950 – R$ 6.950 | Jogos AAA 2025/2026 em 1080p Alto/Ultra (60–120 FPS) e 1440p |

---

## Funcionalidades
- **Vitrine visual comparativa:** 3 setups lado a lado com imagens dedicadas (`assets/`) e carregamento em 1 clique no simulador.
- **Simulador interativo ao vivo:** Seleção de CPU (`5600GT`, `5700G`, `5600`, `5700X`), GPU (`Integrada`, `RX 7600`, `RTX 4060`, `RTX 5060`, `RX 9060 XT 16 GB`), SSD (`500 GB`, `1 TB`) e RAM (`16 GB`, `32 GB`) com recálculo imediato de preço PIX, consumo em Watts e multiplicador de desempenho.
- **Alertas técnicos automáticos:** Detecta CPU sem vídeo integrado sem GPU, alerta sobre a pegadinha de Cache L3 (16 MB) / PCIe 3.0 ao combinar `5700G` com GPU dedicada e avisa sobre espaço apertado em SSD de 500 GB.
- **Benchmark estimado de jogos atuais:** Comparativo de FPS em *Path of Exile 2*, *Cyberpunk 2077*, *Monster Hunter Wilds*, *Alan Wake 2* e *CS2/Valorant* em `1080p Alto`, `1080p Ultra` e `1440p Alto`.
- **Lista peça a peça:** Links de busca direta (KaBuM!, Pichau e Terabyte) e botão para copiar o orçamento formatado.

---

## Estrutura

```text
pc-bbb-comparativo/
├── index.html
├── README.md
└── assets/
    ├── notebook-atual.jpg
    ├── desktop-bbb.jpg
    ├── desktop-gamer.jpg
    └── gpu-upgrade.jpg
```

## Como rodar localmente

Projeto 100% estático (HTML + CSS + JS puro, sem build). Basta abrir `index.html` no navegador ou servir a pasta localmente:

```bash
npx serve .
```
