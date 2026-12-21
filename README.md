# Central do FFC — Banco de Dados

Banco de dados puro (JSON) com todos os jogadores, clubes, técnicos, elencos,
fichas, transferências, estatísticas, jogos e tabelas coletados para o
**Reconstruindo o Feira**, o **Carreira** e o **Scores** da Central do FFC.
Sem HTML, sem lógica de jogo: só dados.

Atualizado em 2026-12-21. Índice com contagens e URLs: `dados/index.json`.

## Como consumir (API)

Os mesmos arquivos são servidos pelo site, como endpoints JSON:

```
GET https://centraldoffc.vercel.app/dados/index.json
GET https://centraldoffc.vercel.app/dados/jogadores.json
GET https://centraldoffc.vercel.app/dados/clubes.json
GET https://centraldoffc.vercel.app/dados/tecnicos.json
... (um endpoint por arquivo em dados/)
```

Exemplo:

```js
const jogadores = await (await fetch('https://centraldoffc.vercel.app/dados/jogadores.json')).json();
```

## Arquivos (`dados/`)

| Arquivo | Conteúdo | Registros |
|---|---|---|
| `index.json` | Índice: arquivos, contagens, tamanhos e URLs | — |
| `jogadores.json` | Todos os jogadores (mercado + Feira 2027 + base do Feira), campo `origem` | 20.699 |
| `jogadores-mercado.json` | Mercado do Reconstruindo: nome, posição, clube, idade, valor (EUR), foto | 20.647 |
| `feira-2027.json` | Elenco oficial do Feira Forte Club 2027 | 30 |
| `base-feira.json` | Sub-20 do Feira (Calangos do Sertão) | 22 |
| `feira-supabase-jogadores.json` | Export da tabela `jogadores` do Supabase (Scores/Gerenciar) | 30 |
| `clubes.json` | Clubes do Carreira enriquecidos com dados do Reconstruindo (técnico, caixa, orçamento) | 2.384 |
| `clubes-reconstruindo.json` | Clubes do Reconstruindo (escudo, divisão, técnico, orçamento/caixa) | 562 |
| `tecnicos.json` | Técnicos (nome, clube, país, foto) | 982 |
| `ligas.json` | Competições: Série A/B/C/D, 27 estaduais, copas, ligas de fora (clubes por liga) | 172 |
| `elencos-baianao-2027.json` | Elencos curados dos clubes do Baianão 2027 (Scores) | 9 clubes |
| `fichas-feira.json` | Fichas de jogadores do Feira (Scores) | — |
| `transferencias.json` | Histórico de transferências por jogador (Scores) | — |
| `estatisticas-jogadores.json` | Estatísticas por clube/temporada da carreira | 261 jogadores |
| `estatisticas-2025.json` / `2026` / `2027` | Estatísticas por temporada (Scores) | — |
| `fotos-2026.json` | Fotos do elenco do Feira 2026 | 29 |
| `jogos-serie-b-2026.json` | Jogos da Série B do Baiano 2026 | 51 |
| `tabela-serie-b-2026.json` | Tabela/mata-mata da Série B 2026 | — |
| `tabela-baianao-2027-fbf.json` | Tabela oficial FBF do Baianão 2027 | — |

## Esquema (principais campos)

**Jogador** (`jogadores*.json`): `id`, `nome`, `pos` (GOL/ZAG/LE/LD/VOL/MC/MEI/PE/PD/ATA),
`setor`, `det` (posição detalhada), `clube`, `uf`, `paisClube`, `divisao`, `idade`,
`valorEUR` (valor de mercado real em euros; `0` = custo zero/sem valor publicado),
`foto` (URL ou `null`), `overall` (força interna dos jogos, estimativa — não é dado oficial),
`origem` (`mercado` | `feira-2027` | `base-feira`).

**Clube** (`clubes.json`): `nome`, `pais`, `uf`, `cidade`, `divisao`, `nivel` (1–10, interno),
`escudo` (URL), `orc` (orçamento anual estimado, R$ milhões), `caixa` (caixa de contratações
no jogo, R$ milhões), `tecnico`, `orcTipo` (como o orçamento foi obtido).

**Técnico** (`tecnicos.json`): `id`, `nome`, `clube`, `pais`, `foto`, `ov` (interno), `valorEUR`.

Os arquivos do Scores mantêm o formato original do site (com `_como_editar`/`fonte` quando havia).

## Fontes

- Jogadores/clubes/técnicos: Transfermarkt (API pública), ogol (indexado/manual — bloqueia robôs),
  elenco oficial do Feira e reel oficial do sub-20 (@feirafc).
- Baianão/Série B: **FBF é a fonte oficial** — ver `FONTES.md`.
- Valores: só valor de mercado real publicado; sem valor publicado = custo zero. Nada inventado:
  sem foto real, `foto: null`; sem idade confirmada, `idade: null`.
- Orçamentos de clubes: divulgados quando existem; o resto é estimativa rotulada em `orcTipo`.
- `overall`/`nivel`/`ov` são estimativas internas dos jogos, não dados oficiais.

## Atualização

Os dados nascem no repositório do site (`centraldoffc/centraldoffc`):
`web/public/games/dados.js`, `web/public/games/clubes-carreira.js` e `web/src/data/*.json`,
mais a tabela `jogadores` do Supabase. Ao atualizar lá, regenerar este banco e republicar
os JSONs em `web/public/dados/` do site (é o que alimenta os endpoints acima).

## Expansão 2026-12-21 (modo carreira)

Elencos completados via Transfermarkt API (teto 30/clube): 20.699 jogadores,
775 clubes com elenco (602 com 25+), Brasil A/B completos, C 16/20 e D 39/96
com 25+ (restante é elenco curto na fonte), 115 clubes estaduais, Argentina e
ligas grandes completas. Campos novos em parte dos jogadores:
`nacionalidade`, `pe`, `alturaCm`, `contratoAte`. Clubes ganharam
`estadio`/`capacidade` (381 principais), `tecnico` (928) e `caixa` (2.368,
estimativa = 15% do orçamento, parâmetro de jogo). `ligas.json` lista 172
competições; estaduais agrupam os clubes do banco por UF (não é a lista
oficial de participantes) e copas/continentais aguardam lista oficial.
Foto segue 73%: a fonte não publica foto de ~5,6 mil jogadores.

`jogadores.json` virou manifesto das partes `jogadores-1/2/3.json` (limite de tamanho do GitHub): baixe as três e concatene.
