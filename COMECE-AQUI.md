# COMECE AQUI — App Receitas Manir

**O que é:** app web (PWA, instala na tela inicial do iPhone) com as receitas das pastas **Receitas Doces** e **Receitas Salgadas** do Instagram do Manir — foto, ingredientes, modo de preparo e link do post. Duas abas (Doces / Salgados); dentro de Salgados, seletor Entradas / Pratos principais / Acompanhamentos. Filtros por tipo de prato, ingrediente, restrição, preparo, tempo e dificuldade — cada filtro ligado estreita a lista.
**Status (28/11/2026):** publicada em https://mdonato17.github.io/receitas-manir/ — 1.084 receitas (704 doces · 380 salgados: 162 pratos principais, 92 entradas, 126 acompanhamentos). Inclui o blog inteiro da Zaineb (zainebsoven.com, 141 receitas) e 6 receitas de blogs de outros criadores, traduzidas e em g/ml, com crédito e link do original.
**Pendente:** 147 posts sem receita (lista em `_captura/pendentes.json`). 12 deles têm a receita num blog que bloqueia leitura automática com verificação anti-robô (lista em `_captura/blogs/links_achados.json`) — não contornar; o Manir pode abrir à mão. Busca nas DMs NÃO foi feita.

## Onde estão as coisas
- `index.html` → o app inteiro; as receitas ficam DENTRO dele, entre `REC:INICIO` e `REC:FIM`
- `fotos/` → foto de cada post (600 px)
- `apple-touch-icon.png`, `icon-*.png` → ícone (desenho em `_captura/icone.svg`)
- `_captura/` (fora do git, ~12 GB) → lista dos posts, vídeos, transcrições, texto de tela, lotes extraídos e scripts (`baixar.py`, `ocr.py`, `transcrever.py`, `montar.py`, `PROMPT-EXTRACAO.md`)

## Para atualizar
Ler as pastas de novo → `baixar.py` → `ocr.py` → `transcrever.py` → agentes com o `PROMPT-EXTRACAO.md` → `montar.py` → commit e push.
