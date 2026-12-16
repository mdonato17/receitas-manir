# COMECE AQUI — App Receitas Manir

**O que é:** app web (PWA, instala na tela inicial do iPhone) com as receitas das pastas **Receitas Doces** e **Receitas Salgadas** do Instagram do Manir — foto, ingredientes, modo de preparo e link do post. Duas abas (Doces / Salgados); dentro de Salgados, seletor Entradas / Pratos principais / Acompanhamentos. Filtros por tipo de prato, ingrediente, restrição, preparo, tempo e dificuldade — cada filtro ligado estreita a lista.
**Status (16/12/2026, v2):** publicada em https://mdonato17.github.io/receitas-manir/ (commit f094836) — **3.247 receitas (1.523 doces · 1.724 salgados)**: as 1.084 da v1 + **2.163 novas** (1.819 de posts do Instagram, 344 da playlist "Receitas" do YouTube). Capa em todas (foto real do post/vídeo, nenhuma gerada por IA). Barra de proteínas no topo dos salgados: carne bovina 33→247, frango 23→192, porco 4→75, peixe/frutos do mar 48→344, ovos 6→28. Filtro novo "Chef / criador" e link "Ver o vídeo" nas do YouTube. Chefs que mais entraram: Felipe Caputo 435, Igor Rocha 205, Diuly Mentz & Gui 167, Eduardo Prado (MasterChef Júnior) 153, Teia Gastronomia 106. Fontes v2: Salvos (Doces, Salgadas, Técnicas culinárias), ~40 chefs que ele segue, playlist do YouTube, canal do Eduardo Prado. Drinks ficaram fora (17).
**Pendente v2:** Leo Paixão rendeu poucas receitas (perfil de restaurante, quase sem receita escrita) · 54 receitas fracas deixadas de fora (`_captura/v2/fracas_fora.json`) · 849 posts dos chefs sem receita no texto nem na fala · vídeos do YouTube sem receita na descrição não foram cobertos (o baixador do YouTube está bloqueado — beco registrado em 15/12 no `pre-voo-producao.md`).
**Status anterior (28/11/2026, v1):** publicada em https://mdonato17.github.io/receitas-manir/ — 1.084 receitas (704 doces · 380 salgados: 162 pratos principais, 92 entradas, 126 acompanhamentos). Inclui o blog inteiro da Zaineb (zainebsoven.com, 141 receitas) e 6 receitas de blogs de outros criadores, traduzidas e em g/ml, com crédito e link do original.
**Pendente:** 147 posts sem receita (lista em `_captura/pendentes.json`). 12 deles têm a receita num blog que bloqueia leitura automática com verificação anti-robô (lista em `_captura/blogs/links_achados.json`) — não contornar; o Manir pode abrir à mão. Busca nas DMs NÃO foi feita.

## Onde estão as coisas
- `index.html` → o app inteiro; as receitas ficam DENTRO dele, entre `REC:INICIO` e `REC:FIM`
- `fotos/` → foto de cada post (600 px)
- `apple-touch-icon.png`, `icon-*.png` → ícone (desenho em `_captura/icone.svg`)
- `_captura/` (fora do git, ~12 GB) → lista dos posts, vídeos, transcrições, texto de tela, lotes extraídos e scripts (`baixar.py`, `ocr.py`, `transcrever.py`, `montar.py`, `PROMPT-EXTRACAO.md`)

## Para atualizar
**v2 (16/12):** scripts em `_captura/v2/` — `receptor.py` (servidor local que recebe os dados do navegador) → `preparar_ig.py` → `baixar_v2.py` → `ocr_v2.py` → `transcrever_v2.py` → `montar_lotes.py` → agentes com `PROMPT-EXTRACAO-V2.md` / `PROMPT-YOUTUBE.md` / `PROMPT-PREPARO.md` → `montar_v2.py` → `ui_v2.py` (só se o index for refeito) → commit e push. A v1 está congelada em `_captura/v2/base_v1.json`.
**v1:**
Ler as pastas de novo → `baixar.py` → `ocr.py` → `transcrever.py` → agentes com o `PROMPT-EXTRACAO.md` → `montar.py` → commit e push.
