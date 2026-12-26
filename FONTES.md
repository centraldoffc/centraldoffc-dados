# Fontes dos dados do Scores

## Fonte oficial preferencial: FBF

- Baianão Série A 2027: https://www.fbf.org.br/competicoes/1/2027
- Baianão Série B 2026: https://www.fbf.org.br/competicoes/2/2026

Em qualquer divergência de tabela, jogos, datas, horários, estádios, placares,
mata-mata ou artilharia, vale a FBF. Robôs (365scores, ge) e bases manuais só
preenchem o que a FBF não publica; nunca inventar o que nenhuma fonte mostra.

## Conferência de 20/12/2026

### Baianão 2027
- A FBF publicou a **tabela básica** (Conselho Técnico de 21/10/2026): 10 clubes,
  turno único, 9 rodadas, semifinal e final em jogo único, início em 9 de janeiro
  e final em 7 de março de 2027.
- Confrontos, mandos e rodadas que o site mostra (via 365) **batem** com a tabela
  básica da FBF.
- **Tabela detalhada publicada** (PDF em documentos/geral, emissão 21/10/2026,
  atualização 20/12/2026): 1ª a 4ª rodada com data, hora e estádio exatos
  (estreia do Feira: Vitória x Feira FC, 09/01/2027 às 16h, Manoel Barradas);
  5ª a 8ª rodada só com janela de datas (23–24/01, 30–31/01, 6–7/02, 13–14/02),
  hora a definir e estádio definido exceto mandos de Jacuipense e SSA;
  9ª rodada em 21/02/2027 com horário uniforme a definir; semifinais
  27 ou 28/02/2027 e final 6 ou 7/03/2027, tudo a definir.
  Dados gravados em `tabela-2027-fbf.json`; os robôs (`web/api/jogos.js` e
  `web/api/time.js`) sobrescrevem data/hora/estádio do 365 com o oficial nos
  jogos agendados e mostram a janela onde a FBF ainda não definiu o dia.
  Quando a FBF detalhar as rodadas seguintes, atualizar o JSON.

### Série B 2026 (`jogos-2026.json`, `tabela-2026.json`)
- Confirmado na página da FBF: final Fluminense de Feira x SSA FC — ida 26/07/2026
  SSA 1–2 Fluminense e volta 02/08/2026 Fluminense 2–0 SSA, no Alberto Oliveira,
  Fluminense campeão (acesso de Fluminense e SSA).
- Artilharia oficial da FBF (documento atualizado em 03/08/2026): Zé Gatinha 10
  gols, Tiago Recife 9 — igual ao site. Totais do site: 51 jogos, 176 gols.
- A FBF não publica assistências; cartões e jogos sem sofrer gol seguem só das
  súmulas guardadas no site.
- Conferência completa em 20/12/2026 contra os PDFs oficiais da FBF
  (resultados/classificação, artilharia e rankings, atualizados em 03/08/2026):
  os 51 placares, a classificação da 1ª fase, o mata-mata e os totais
  (176 gols) já batiam. Correções de autores/minutos aplicadas em
  `jogos-2026.json`: Redenção 3–2 Jacobina (Felipinho 28', Gustavo Silva 29',
  Felipinho 78' e 90'; era Kayke 28' e Felipinho 74'/79'); Jacobina 0–6
  Fluminense (Jô 36' e gol contra de Dávisson 56'; era gol contra 20' e
  Diego Bolt 56'); Leônico 0–6 Redenção (Jou Silva 37', estava "Jorge");
  Camaçari 1–3 Leônico (Fabrício Nascimento 40' e Luty 71'; estavam "FB" e
  "Geferson"); SSA 1–0 Jacobina (Ruan Levine 16', estava sem minuto);
  Grapiúna 0–6 Leônico (Nickson 3, Rander 2, Glauberson 1 — autores certos,
  minutos não registrados em nenhuma fonte: exibidos sem minuto, 3 em cada
  tempo pelo intervalo 0–3 e pela divisão 1T/2T da artilharia da FBF).
  Grapiúna 0–7 Feira conferido: autores certos (Ronan 37', Brito 63' de
  pênalti e 67', Flávio 77', Alvinho 78' e 88', Gianlucas 82').
- A página da competição lista súmula em PDF para 50 dos 51 jogos (host
  conteudo.cbf.com.br); SSA 3–1 Barreiras, semifinal volta de 18/07/2026,
  é o único sem súmula (link 0.pdf). Os PDFs das súmulas não abriram a partir
  do ambiente de conferência em 20/12/2026, então autores/minutos foram
  validados pela artilharia oficial completa (totais e divisão 1T/2T) e
  cruzados com ogol/RSSSF/imprensa; divergências restantes são do próprio
  PDF da FBF: ele omite João Grilo (1 gol, Fluminense 3–0 Leônico) e lista
  o gol de pênalti de Wellington (Camaçari 1–3 Leônico, 90+7') na página de
  gols contra, com total inconsistente (01, mas 1T 01 + 2T 01). O site
  mantém os dois gols creditados aos autores.

## ogol — fonte principal de fichas (desde 2026-12-26)

- Fichas de jogadores: **ogol.com.br** é a fonte principal (Transfermarkt
  considerado desatualizado). Coleta manual/curada com fonte anotada
  (`ogolId`/`ogolUrl` no registro), sem contornar bloqueio a robôs.
- Identidade = nome + clube + temporada, nunca nome sozinho; homônimo sem
  confirmar clube/temporada é descartado. Sem ficha confiável, campo em
  branco/null — nunca inventar.
- Transferência só muda o clube no banco quando o ogol confirma
  (anúncio/oficial/ficha com temporada nova); rumor fica registrado em
  `dados/fichas-ogol.json` sem alterar o clube.
