# Protocolo do artigo SBRC 2027 — Trilha Principal

> **Status: protocolo congelado (2026-12-01), decisões do plano com o usuário.** Artigo em pt-BR, 14 págs., modelo SBC, submissão via JEMS3 até 18/jan/2027 (registro até 11/jan; resultados 15/mar; evento 17–21/mai, Foz do Iguaçu). Plano B: salão de ferramentas/workshops co-localizados após resultados (resubmissão de rejeitado é permitida — Código de Conduta SBC, Art. 1º, III, p.ú., III).

## Decisões

| Decisão | Escolha |
|---|---|
| Destino | Trilha Principal (plano B: salão de ferramentas) |
| Avaliação | H1 + H2 mínimas + H3 cronometrado de graça |
| Idioma | pt-BR |
| Coleta | Dogfooding: a própria escrita do artigo instrumentada como experimento |

## Enquadramento (tópicos da chamada Trilha Principal)

- IA/ML e IA Agêntica aplicada a redes e sistemas distribuídos
- Systems & Networking for AI (infraestrutura de suporte a agentes)
- Experiência operacional, implantação e reprodutibilidade (artefatos; SBRC 2027 tem Comitê Técnico de Artefatos)
- Segurança, privacidade e confiança / Sistemas de registro distribuído
- Economia, políticas públicas e governança (regulação — Portaria CNPq 2.664/2026)

Framing: problema de **perímetro** — onde interceptar proveniência de uso de IAG num ecossistema distribuído e heterogêneo de agentes, com logs append-only, portabilidade e ponto cego estrutural; comparação de mecanismos contra requisito regulatório concreto. Não é tool report.

## Contribuições

1. **C1** Decomposição operacional do Art. 9º, I, "c"–"f" em requisitos verificáveis (ferramenta×finalidade×fase; declaração nos próprios textos; vedação em pareceres).
2. **C2** Framework comparativo de 5 pipelines de captura (PA–PE, `pesquisa-implementacao-portaria-iag.md` §6) contra a norma; tese: Portaria é declaratória, não preventiva — captura burlável por construção; papel do sistema = custo da declaração honesta + evidência de diligência.
3. **C3** Instrumento open-source: skill `iag-disclosure` (4 gates, log append-only, `[UNVERIFIED]`, `render`/`import`).
4. **C4** Avaliação H1–H3 (abaixo).
5. **C5** Meta-conformidade: artigo escrito sob os 4 gates; `ai-log.jsonl` + declaração gerada como artefato; seção "Disponibilidade de Artefatos" → github.com/haquiticos/iag-disclosure.

Lacuna a fechar no instrumento durante a escrita: Código de Conduta SBC Art. 2º, III exige "onde foi empregada" (seção) — adicionar campo opcional `local` em `declare.py log`/`render` (Portaria não pede; SBC sim; material para a discussão).

## Hipóteses e métricas

Ground truth de cada sessão = transcript completo do omp (`~/.omp/agent/sessions/`, JSONL tipado com modelo+timestamp+conteúdo por turno).

| # | Hipótese | Métrica | Protocolo |
|---|---|---|---|
| H1 | Log contemporâneo (PC) + backfill (PB) capturam cobertura alta vs. ground truth | % das interações do transcript presentes no log, por via | 3 sessões de escrita reais do artigo; instrumentar PC (log contemporâneo) e PB (import) simultaneamente; conciliar por timestamp/modelo |
| H2 | Declaração da trilha supera declaração de memória em completude | escore cego item a item do inciso "c" (ferramenta, finalidade, fase) + rubrica Cwik estendida | 2 braços por sessão: `render` da trilha vs. reconstrução de memória 2 semanas após; avaliador cego |
| H3 | Custo: log contemporâneo domina custo marginal por sessão | minutos/sessão de anotação (nº de `log` por sessão) | cronometrar cada `declare.py log` (contagem × duração média) |

Análise planejada (3 sessões × 2 vias × 2 braços): N pequeno, desenho intra-sujeito, relatar IC/intervalo e não p-valor. Limitações declaradas: ponto cego fora do perímetro (1 uso controlado fora do agente por sessão, para medir a cegueira); problema reflexo (a skill que gera a declaração é ela própria uso de IAG que entra na declaração — meta-declaração); N=3.

## Cronograma

| Janela | Entrega |
|---|---|
| 01–07 dez | Protocolo congelado; instrumentação PC+PB ativa desde esta sessão; `local` no declare.py |
| 08–21 dez | Escrita com coleta (sessões 1–3); backfill PB ao fim de cada sessão |
| 22 dez–04 jan | Análise H1–H3; esqueleto LaTeX completo (SBC, 14 págs.) |
| 05–11 jan | Manuscrito integral; registro no JEMS até 11/jan |
| 12–18 jan | Revisão dupla-cega interna; checklist Art. 9º, II; declaração final; submissão até 18/jan |
| pós 15/mar | Plano B se rejeitado: salão de ferramentas / workshops |

## Riscos

| Risco | Mitigação |
|---|---|
| Fit na trilha principal (~300 submissões, 30–35% aceitos) | Framing de perímetro/sistemas, não tool report; plano B interno ao SBRC |
| H2 exige intervalo de 2 semanas entre trilha e memória | Braço de memória da sessão 1 vence ~15/dez; calendarizado dentro do cronograma |
| Dupla exigência de declaração (Portaria × Código SBC) | Fechar com o campo `local`; declarar os dois regimes no artigo |
