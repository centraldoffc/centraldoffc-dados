# Aldery Studios — Banco de Dados

Banco de dados puro (JSON) com todos os jogadores, clubes, técnicos, elencos,
fichas, transferências, estatísticas, jogos e tabelas coletados para o
**Reconstruindo o Feira**, o **Copero BR**, o **Manager Central** e o **Scores**.
Mantido pela **Aldery Studios LLC** (Aldery Studios Limited Liability Company).
Sem HTML, sem lógica de jogo: só dados.

Atualizado em 2026-12-26. Índice com contagens e URLs: `dados/index.json`.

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
| `jogadores.json` | Todos os jogadores (mercado + Feira 2027 + base do Feira), campo `origem` | 20.698 |
| `jogadores-mercado.json` | Mercado do Reconstruindo: nome, posição, clube, idade, valor (EUR), foto | 20.646 |
| `feira-2027.json` | Elenco oficial do Feira Forte Club 2027 | 31 |
| `base-feira.json` | Sub-20 do Feira (Calangos do Sertão) | 22 |
| `base-clubes.json` | Base dos 2.384 clubes (grande/médio/pequeno): categorias por porte, competições confirmadas, elencos pesquisados com fonte e jovens reais do banco; sem elenco público = estrutura modelo, sem nome inventado | 2.384 clubes |
| `feira-supabase-jogadores.json` | Export da tabela `jogadores` do Supabase (Scores/Gerenciar) | 31 |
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
`origem` (`mercado` | `feira-2027` | `base-feira`), `noClubeDesde`/`noClubeDesdeFonte`
(chegada real ao clube atual — data ou ano — só quando há ficha confiável:
Transfermarkt, `estatisticas-jogadores.json` ou `transferencias.json`; ausente =
sem registro confiável, não inventar tempo de clube/carinho; `noClubeDesdeMinimo`
= chegou naquele ano ou antes). Correção 22/12/2026: 19.431/20.698 com fonte.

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

## Expansão 2026-12-21 (Manager Central: patrocínios, regulamentos, finanças)

- `patrocinios.json` — master/fornecedor dos 20 da Série A e masters dos 20 da
  Série B (2026), Baianão 2027, naming rights das ligas, veículos de imprensa
  esportiva e faixas estimadas rotuladas. Valor só quando divulgado na
  imprensa. Aviso: a MP 1.394/2026 proibiu bets e seu patrocínio (marcas
  retiradas até 05/10/2026) — status de vários contratos é incerto.
- `regulamentos.json` — formato das ligas (32): Brasil A/B/C/D no formato
  CBF 2026 (C/D em transição até 2028), Copa do Brasil, Baianão conforme a
  FBF, estadual genérico rotulado e principais ligas do exterior; fonte por
  liga, "formato simplificado" onde varia.
- `financas.json` — referências públicas do Banco Central (Selic 13,75% em
  09/12/2026, CDI 13,65%, crédito livre PJ 25,08% a.a. e capital de giro
  25,17% a.a. em out/2026, Pronampe/BNDES), parâmetros de empréstimo
  bancário p/ o jogo (estimativa) e salários médios por divisão
  (ANRESF/CBF Academy 2026 via ESPN) + faixas estimadas rotuladas.
- `rede-social.json` — perfis reais da rede social do Manager (torcedores,
  organizada, páginas e rivais do Feira): foto só de perfil público do
  Instagram (coletada em 21/12/2026, reduzida pra avatar) e seguidores do
  dia da coleta; perfil privado/sem foto fica sem foto.
- `regulamentos.json` ganhou o acesso à Série D: 96 clubes, vagas das
  federações pelo Ranking Nacional das Federações (SP 4; RJ, MG, RS, PR, SC,
  BA, GO e CE 3; demais 2) pros melhores do estadual sem divisão A, B ou C,
  estadual de um ano classificando pro ano seguinte (CBF, REC Série D 2026).

## Expansão 2026-12-21 (Manager Central: mídia e torcida por clube)

- `midia-clubes.json` — para os 2.384 clubes: porte/seguidores estimados
  (jogo), página central do clube, torcida organizada, rivais, veículos de
  comunicação, presidente, Instagram oficial, páginas de torcida e contagem
  de jogadores com foto. Camadas honestas em `nivelDados`: **completo (118)**
  e **parcial (45)** foram coletados em fonte pública em 21/12/2026 (Baianão
  10, Série A/B/C completas, principais D/estaduais e ligas grandes do
  exterior — presidente já é o de 2027 quando houve eleição); **base
  (2.221)** traz central + organizada genérica **rotulada** + veículos reais
  da UF/país. Nenhum @ real é inventado: @ só quando visto em fonte.
  Foto de jogador continua em `jogadores-1/2/3.json` (15.110/20.699 com
  foto); @ de jogador não é coletado em massa. Lacunas conhecidas: @ oficial
  do Porto não confirmado; fan accounts do exterior sem @ confirmado;
  foto do @nunnofranca não é retornada pelo Instagram.

## Expansão 2026-12-26 (base de todos os clubes)

- `base-clubes.json` ganhou `clubesBase` com os **2.384 clubes** do banco:
  porte grande (262), médio (1.288) e pequeno (834) pelo nível interno de
  `clubes.json`; categorias Sub-20/Sub-17/Sub-15/Sub-13 conforme o porte.
- Nome real só onde há fonte: **651 clubes** com jovem real nos dados
  (2.812 nomes nas categorias), **64** com competição de base confirmada nas
  listas pesquisadas e **7** com elenco Sub-20 pesquisado com fonte
  (Bahia, Vitória, Fluminense de Feira, Feira Forte, Flamengo, Vasco e
  São Paulo). Jovem do banco é atleta real cadastrado no clube com idade
  até 20 anos, agrupado pela idade — não é lista oficial de inscritos.
- Categoria sem elenco/competição pública fica
  `estrutura_modelo_sem_elenco_publico`: estrutura do jogo por porte,
  sem inventar jogador, competição ou categoria confirmada.

## Rodada ogol 2026-12-26 (fichas + detecção de carreira)

- `fichas-ogol.json` — fichas conferidas no **ogol** (fonte principal de fichas;
  coleta manual/curada, sem contornar o bloqueio a robôs; nome+clube+temporada,
  nunca nome sozinho; sem ficha confiável, campo em branco). Primeira rodada:
  **42 jogadores com ficha ogol** de 20.698 (Feira 2027: 5/30 localizados —
  Jardel, Felipe Manoel, Lucaneta, Kaynan, Giva; principais de Bahia/Vitória
  20/20; demais via notícias de transferência). Campos novos nos jogadores
  conferidos: `ogolId`, `ogolUrl`, `nomeCompleto`, `dataNascimento`, `pesoKg`,
  `posicaoOgol`, `ogolAtualizadoEm`; idade recalculada do nascimento ogol.
- Detecção de mudanças de carreira (snapshot pré-rodada × ogol dez/2026):
  **29 movimentações aplicadas** com `noClubeDesde: "2027"`, `noClubeDesdeFonte:
  "ogol"` (saídas sem destino viram `clube: "Sem clube"` + `situacaoOgol`).
  Ex.: Everton Ribeiro e Marinho sem clube; Bruno Rodrigues Cruzeiro→Grêmio;
  barca do Coritiba (7 saídas, Renato Marques→Criciúma pela ficha);
  Dudu Miraíma Vitória→São Bernardo (empréstimo, clube atual na ficha).
- Rumores do ogol (7) ficam registrados em `fichas-ogol.json` e **não** alteram
  clube. Movimentações de jogadores sem registro nome+clube no banco
  (Alex Silva, Luiz Filipe, Santi Moreno, Breno Bora, Iago Santos,
  Nathan Pescador, Thiago Galhardo, Osvaldo) também só registradas — sem
  inventar ficha/overall. Samuel Xavier→Vitória não tinha notícia no ogol
  até 26/12/2026 (só imprensa), por isso não aplicado.
