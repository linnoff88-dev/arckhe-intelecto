# Memória ARCKHÉ AI

Espelho da memória de decisões do ecossistema (ADRs), mantida em `_estado_arte/decisoes.json` e publicada nos três repos de memória.

## Onde consultar

- [arckhe-intelecto](https://linnoff88-dev.github.io/arckhe-intelecto/)
- [arckhe-segundo-cerebro](https://linnoff88-dev.github.io/arckhe-segundo-cerebro/)
- [arckhe-decisao-que-sobrevive](https://linnoff88-dev.github.io/arckhe-decisao-que-sobrevive/guia/)

Fonte única de curadoria: `NUCLEOS.md`.

## ADR-001 — 2026-12-22 — Adaptacao de 5 pendentes (22/12) e fechamento dos 12 de 21/12

**Decisão:** Executar as 11 fases completas em todos os pendentes, com evidencia por fase e validacao 200.

**Evidência:** _fases_11_hoje.txt: 17 repos, 0 falhas nas fases 1-10; 51/51 URLs 200.

## ADR-002 — 2026-12-22 — Dois repos sinalizados como SUJO por link externo de source

**Decisão:** Remover apenas o link externo em arckhe-teste-voz-sozinho e arckhe-voz-que-escuta, preservando o nome funcional do produto.

**Evidência:** 5 arquivos alterados, commit/push duplo; --full: sujos=0.

## ADR-003 — 2026-12-22 — 162 READMEs genericos e entry points sem referencias cruzadas

**Decisão:** Substituir stubs por README real (capa -> rota funcional, arquivos reais, 3 irmaos do nucleo) e reforcar entry points; nunca substituir conteudo real por resumo.

**Evidência:** 183 READMEs elevados e publicados (183/183 push duplo); stubs 162 -> 0; media 62,2 -> 66,4; nota A 58 -> 206.

## ADR-004 — 2026-12-22 — Avaliacao binaria PRONTO/SUJO nao media densidade de conhecimento

**Decisão:** Adotar rubrica 0-100 em 5 eixos e manifesto arckhe/v1 projetado de NUCLEOS.md + planilhas, com avaliador compartilhado em _template/brand/capa/.

**Evidência:** _estado_arte/manifestos.json (1125), rubrica.csv, mapa_lacunas.md; fonte unica preservada.

## ADR-005 — 2026-12-22 — Repos isolados mesmo dentro de um mesmo nucleo

**Decisão:** Projetar grafo de conhecimento com referencias locais e 3 irmaos recomendados por repo; links sempre diretos a rota funcional.

**Evidência:** _estado_arte/grafo_conhecimento.json: 1125 nos, 4843 arestas, 15 nucleos.

## ADR-006 — 2026-12-22 — Mutations automaticas precisam de limites e supervisao

**Decisão:** Codificar os 7PA como gates executaveis: interno e reversivel pode N3; externo/irreversivel fica no maximo N2 com aprovacao explicita.

**Evidência:** _estado_arte/governanca_7pa.py + relatorio_7pa.json.

## ADR-007 — 2026-12-22 — Imagens de capa quebradas em guias apos adaptacao (ex.: arckhe-dublarv5)

**Decisão:** Corrigir md_to_html para imagens aninhadas [![alt](src)](href), nao reescrever src para /guia/, reparar guias preservando conteudo rico e resolver imagens 404 contra assets reais; adotar auditoria_guia.py como gate.

**Evidência:** 63 imagens corrompidas -> 0, 41 img-404 -> 0, auditoria_guia.py --full: 0 defeitos em 1125 repos.

## ADR-008 — 2026-12-23 — 22 novos pendentes na fila diaria

**Decisão:** Adaptar os 22 com 11 fases completas + contrato arckhe/v1, rubrica e auditoria de guia antes do commit; registrar nos nucleos N2/N3/N7/N10/N11/N13/N14/N15.

**Evidência:** _fases_11_hoje.txt: 22 repos, 0 falhas fases 1-10; 66/66 URLs 200.

## ADR-009 — 2026-12-24 — 15 novos pendentes na fila diaria

**Decisão:** Adaptar os 15 com 11 fases + contrato/rubrica/auditoria antes do commit; normalizar raiz stub para url=guia/; registrar nos nucleos N2/N7/N10/N12/N14/N15.

**Evidência:** _fases_11_hoje.txt: 15 repos, 0 falhas fases 1-10; 45/45 URLs 200.

## ADR-010 — 2026-12-25 — 9 novos pendentes na fila diaria

**Decisão:** Adaptar os 9 com 11 fases + contrato/rubrica/auditoria antes do commit; stub raiz -> guia/ em casa-que-avisa e mosaico-terminais; capa no README de mosaico-terminais; registrar nos nucleos N5/N6/N7/N10/N11/N14/N15.

**Evidência:** _fases_11_hoje.txt: 9 repos, 0 falhas fases 1-10; 27/27 URLs 200.

## ADR-011 — 2026-12-26 — Verificacao de sincronia local/GitHub e 6 pendentes

**Decisão:** Adaptar 6 novos (5 + 2027-transformacao), alinhar main em 27 repos defasados e publicar guias PT/EN/ES pendentes de hardnessai e hermes21c; adotar verificar_sincronia.py como checagem de fechamento.

**Evidência:** 1177/1177 worktree limpo, HEAD == master == main, Pages ativo, 0 problemas; _fases_11_hoje.txt: 6 repos, 0 falhas.

## ADR-012 — 2026-12-26 — 3 novos pendentes e 1 SUJO em arckhe-webbridge

**Decisão:** Adaptar deepseek-no-seu-pc, model8 e short-tira nas 11 fases; aplicar corrigir_marca_composta.py apply ao SUJO (3 exemplos de URL em READMEs) e publicar push duplo.

**Evidência:** 1181 repos, fila 0 pendentes, sujos=0, 9/9 URLs 200 dos 3 novos.

## ADR-013 — 2026-12-27 — 6 novos pendentes na fila diaria

**Decisão:** Adaptar 40bilhoes, ia-na-pratica, magnitude, paineis2027, perdeu-ia-2027 e toque-sem-sensor nas 11 fases + contrato/rubrica/auditoria antes do commit; registrar nos nucleos N6/N11/N13/N14/N15.

**Evidência:** 1187 repos, _fases_11_hoje.txt: 6 repos, 0 falhas fases 1-10; 18/18 URLs 200.

## ADR-014 — 2026-12-28 — 6 novos pendentes e raiz legitima em app/

**Decisão:** Adaptar grande-sono, inss-de-obra, onde-doi-clinica, preparar-ia-2027, revisor-que-barra e vip-club-pro; stub raiz -> guia/ nos 2 sem guia upstream; preservar redirect raiz -> app/ em onde-doi-clinica e aceitar rota funcional local no gate F5; capa no README de onde-doi-clinica.

**Evidência:** 1193 repos, _fases_11_hoje.txt: 6 repos, 0 falhas fases 1-10; 18/18 URLs 200.

## ADR-015 — 2027-01-02 — 43 novos pendentes e secondary rate limit prolongado

**Decisão:** Adaptar o lote de 43 nas 11 fases + contrato/rubrica/auditoria antes do commit; normalizar 3 raizes stub -> guia/, corrigir img-404 em robo-pernas-rodas; criar remotos com backoff adaptativo de 120 s ate liberacao; registrar nos nucleos N2/N3/N6/N7/N8/N9/N10/N11/N12/N13/N14/N15.

**Evidência:** 1236 repos, _fases_11_hoje.txt: 43 repos, 0 falhas fases 1-10; 129/129 URLs 200.