# COMECE AQUI — App Receitas Manir

**O que é:** app web (PWA, instala na tela inicial do iPhone) com as receitas das pastas **Receitas Doces** e **Receitas Salgadas** do Instagram do Manir — foto, ingredientes, modo de preparo e link do post. Duas abas (Doces / Salgados); dentro de Salgados, seletor Entradas / Pratos principais / Acompanhamentos. Filtros por tipo de prato, ingrediente, restrição, preparo, tempo e dificuldade — cada filtro ligado estreita a lista.
**Status (27/11/2026):** v1 publicada em https://mdonato17.github.io/receitas-manir/ — 937 receitas de 891 posts (588 doces · 349 salgados: 154 pratos principais, 87 entradas, 108 acompanhamentos).
**Pendente (ordem do Manir: "as que não achar pode deixar de lado, depois retomamos"):** 158 posts sem receita na legenda, no vídeo nem na tela (muitos dizem "comente X que eu mando na DM" ou "receita no link da bio") — lista em `_captura/pendentes.json`. Busca nas DMs NÃO foi feita.

## Onde estão as coisas
- `index.html` → o app inteiro; as receitas ficam DENTRO dele, entre `REC:INICIO` e `REC:FIM`
- `fotos/` → foto de cada post (600 px)
- `apple-touch-icon.png`, `icon-*.png` → ícone (desenho em `_captura/icone.svg`)
- `_captura/` (fora do git, ~12 GB) → lista dos posts, vídeos, transcrições, texto de tela, lotes extraídos e scripts (`baixar.py`, `ocr.py`, `transcrever.py`, `montar.py`, `PROMPT-EXTRACAO.md`)

## Para atualizar
Ler as pastas de novo → `baixar.py` → `ocr.py` → `transcrever.py` → agentes com o `PROMPT-EXTRACAO.md` → `montar.py` → commit e push.
