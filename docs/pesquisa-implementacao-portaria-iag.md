# Implementando a conformidade com o Art. 9º, I, "c"–"f" da Portaria CNPq nº 2.664/2026 num fluxo de escrita de artigo assistido por agentes de IA

> **Nota de descoberta (fase de mapeamento de vias; nenhuma via foi escolhida).** Gerada em **2026-11-02** por pesquisa em fontes primárias e **observação direta de artefatos locais deste ambiente**. Constrói sobre `docs/pesquisa-skills-portaria.md` (que mapeou a Portaria e o catálogo de skills; aqui NÃO se repete o levantamento dela — as 4 skills de declaração da §3.1 daquela nota são re-analisadas apenas quanto ao **mecanismo de captura**, que lá não foi investigado). Metodologia: (i) releitura do texto integral da Portaria no DOU nesta sessão (https://www.in.gov.br/web/dou/-/portaria-cnpq-n-2.664-de-6-de-marco-de-2026-691779232); (ii) leitura dos `SKILL.md` completos e do cabeçalho do script de cada skill (raw.githubusercontent.com + API de contents do GitHub — fonte primária, não resumo de terceiros); (iii) leitura das docs oficiais de logging/observabilidade dos provedores (LiteLLM, Helicone, Langfuse, OpenRouter) e do Claude Code (hooks, data usage, claude-directory); (iv) observação direta dos artefatos de sessão do ambiente (`~/.omp/agent/sessions/*.jsonl`, `~/.omp/agent/history.db`, `~/.omp/stats.db`, `~/.omp/agent/agent.db` — schemas e amostras lidos); (v) arXiv API e PMC para related work. **Escopo definido pelo usuário em entrevista (2026-11-02):** produto final = **artigo** para o special issue JBCS "Responsible, Ethical and Sustainable AI 2026" (`docs/cfp.md`, deadline 01/12/2026); solução-alvo **genérica** (qualquer pesquisador brasileiro; adoção = critério de sucesso); pipeline-alvo = captura contínua → geração da declaração; **comparação de políticas de periódicos (Springer/Elsevier/IEEE/ACL) fora do escopo por decisão do usuário** — ai-declaration.org e W3C PROV entram apenas como padrões de mecanismo.

---

## 1. O que o Art. 9º, I, "c"–"f" exige (texto exato, relido no DOU nesta sessão)

Fonte primária única: DOU — https://www.in.gov.br/web/dou/-/portaria-cnpq-n-2.664-de-6-de-marco-de-2026-691779232 (texto transcrito da leitura de 2026-11-02).

| Inciso | Texto literal (DOU) | Fonte (URL) |
|---|---|---|
| **I, "c"** | "declarar o uso de ferramentas de Inteligência Artificial Generativa - IAG, de qualquer espécie e em qualquer fase do desenvolvimento da pesquisa (concepção, redação, análise de dados, submissão) especificando nos respectivos textos e exposições eletrônicas, a ferramenta utilizada e a finalidade;" | DOU (URL acima) |
| **I, "d"** | "é vedada a submissão de conteúdo gerado por IAG como se fosse de autoria humana, sendo os autores integralmente responsáveis pelo conteúdo final, inclusive por eventuais plágios ou imprecisões geradas pela IAG;" | DOU |
| **I, "e"** | "é vedada a inserção de projetos de pesquisa de terceiros em ferramentas de IAG para elaboração de pareceres científicos;" | DOU |
| **I, "f"** | "responsabilizar-se integralmente pelo conteúdo final da pesquisa, inclusive por eventuais plágios ou imprecisões geradas pela IAG;" | DOU |

### 1.1 Decomposição operacional do que a declaração (inciso "c") precisa conter

| Elemento exigido | Derivação do texto | Fonte (URL) |
|---|---|---|
| Ferramenta utilizada, de **qualquer espécie** (não só chat de LLM: inclui agentes, assistentes de código, IAG embutida em editores/gerenciadores de referência) | "ferramentas de IAG, de qualquer espécie" | DOU |
| **Finalidade** de cada uso | "especificando … a ferramenta utilizada e a finalidade" | DOU |
| **Fase** do desenvolvimento da pesquisa (concepção, redação, análise de dados, submissão) — enumeradas a título exemplificativo, pois vale "em qualquer fase" | "em qualquer fase do desenvolvimento da pesquisa (concepção, redação, análise de dados, submissão)" | DOU |
| **Local da declaração**: nos próprios produtos ("nos respectivos textos e exposições eletrônicas") — p/ artigo: seção/seção de declarações do manuscrito | "especificando nos respectivos textos e exposições eletrônicas" | DOU |
| **Cobertura total**: todo uso, em qualquer fase — não apenas usos "substanciais" | "de qualquer espécie e em qualquer fase" | DOU |
| "d": conteúdo IAG não pode entrar como autoria humana; autores respondem pelo conteúdo final | inciso "d" | DOU |
| "e": projetos de terceiros não podem ser inseridos em IAG para pareceres (relevante ao fluxo de *peer review* do special issue — `docs/cfp.md` pede revisão entre pares pelos próprios autores) | inciso "e" | DOU |
| "f": responsabilidade integral do autor pelo conteúdo final | inciso "f" | DOU |

[INFERENCE] A Portaria não especifica formato, seção nem granularidade da declaração (por ferramenta×finalidade×fase vs. agregada); a leitura conservadora do inciso "c" ("especificando … a ferramenta utilizada e a finalidade" por fase) aponta para **uma entrada por combinação ferramenta×finalidade×fase**, que é o critério de completude usado nas tabelas abaixo.

---

## 2. Via 1 — Nível agent (skills): capturam proveniência ou só geram texto?

**Resposta curta: nenhuma das 4 skills catalogadas na nota prévia (§3.1) captura proveniência automaticamente; todas geram texto declaratório. A captura, quando existe, é por convenção (dever imposto ao agente no SKILL.md), não por instrumentação.**

| Skill | Mecanismo de captura verificado | O que gera | Fonte (URL) |
|---|---|---|---|
| `alterlab-ai-use-disclosure` | **Nenhuma captura.** O autor informa o uso num `input.json` (`tools: [{name, version, provider, date, purposes, sections}]`); o script `disclosure_builder.py` (109 KB, stdlib-only, sem rede) emite a declaração + avisos `FORBIDDEN`/`AVOID`/`MISSING`, com exit code 1 quando há uso vedado (usável como *gate* pré-submissão). Mantém o conceito de "AI-use log" como template (`references/statement_templates.md`) a ser preenchido manualmente | Declaração EN/TR ajustada à política do venue + avisos | SKILL.md e docstring do script: https://github.com/alterlab-ieu/alterlab-academic-skills/blob/main/skills/writing-tools/alterlab-ai-use-disclosure/SKILL.md ; script: https://github.com/alterlab-ieu/alterlab-academic-skills/blob/main/skills/writing-tools/alterlab-ai-use-disclosure/scripts/disclosure_builder.py |
| `rseng-ai-declaration` | **Captura por convenção imposto ao agente**: o SKILL.md ordena que o agente crie/atualize o `aidecl.yaml` "in the same session" em que faz mudanças assistidas por IA ("Update the matching component in the same session as the change"), com checklist pós-sessão de 7 passos; menção a ledger opcional de invocações (`.rseng-agent-skills-usage.log`) a manter consistente. Sem scripts no diretório da skill (apenas `SKILL.md` + `references.md` — verificado via API GitHub) | `aidecl.yaml` máquina-legível (formato ai-declaration.org), nota de rodapé no README, validação por schema | SKILL.md: https://github.com/fdiblen/rseng-agent-skills/blob/main/skills/rseng-ai-declaration/SKILL.md ; listagem do diretório (sem scripts): https://api.github.com/repos/fdiblen/rseng-agent-skills/contents/skills/rseng-ai-declaration |
| `submission-disclosures` | **Entrevista + inferência do repositório**: "Interview briefly (or infer from the repo when evident — e.g. `quality_reports/`, **session logs**, a CLAUDE.md)"; com `--no-ai`, a skill deve alertar se "the repo's own session logs may contradict this". Ou seja: usa artefatos de sessão que já existem, sem capturá-los | Bloco de 4 declarações de submissão (IA, CRediT, COI, dados) para o periódico-alvo | SKILL.md: https://github.com/pedrohcgs/claude-code-my-workflow/blob/main/.claude/skills/submission-disclosures/SKILL.md |
| `reproducibility-statement` | **Nenhuma captura**; autor fornece as informações; seção "Use of AI tools" manda seguir a política do venue ("describe what was used and how outputs were verified") | Seções de disponibilidade/reprodutibilidade/declarações, incl. IA | SKILL.md: https://github.com/kalarislabs/research-agent-skills/blob/main/skills/reproducibility-statement/SKILL.md |

**Análise transversal (via 1):**
- (i) **Mecanismo de captura**: disciplina do agente (rseng, imposto por instrução no SKILL.md) ou entrada manual do autor (alterlab, reproducibility-statement, submission-disclosures).
- (ii) **Captura vs. exigência**: o *formato* gerado (aidecl.yaml) contém todos os campos do inciso "c" (ferramenta, versão, período, `purpose[]`, componentes por fase) — ver §6.b; mas o *conteúdo* depende de o agente/autores registrarem de fato. Os templates do alterlab cobrem ferramenta, versão, provedor, data, finalidade, seções e verificação (conteúdo mínimo "demanded by" das políticas listadas no SKILL.md).
- (iii) **Lacuna principal**: nenhuma instrumentação — se o agente "esquecer", o uso não entra na declaração; nenhum dos 4 gera declaração nos termos do texto CNPq (pt-BR, citando a Portaria) — lacuna já apontada na nota prévia, §4/§5.
- (iv) **Custo/complexidade**: muito baixo (instalar skill; escrever SKILL.md próprio é barato — formato aberto).
- (v) **Risco remanescente**: alto — 100% dependente da disciplina do agente/autor; não cobre uso fora do agente (chat web no navegador, IAG embutida em editores).
- **Portabilidade**: alta — formato aberto Agent Skills, adotado por Claude Code, Cursor, Gemini CLI, VS Code/Copilot, Codex, OpenCode, Goose, OpenHands (fonte: https://agentskills.io/clients; spec: https://agentskills.io/specification.md).

---

## 3. Via 2 — Nível provedor (proxy/gateway): o log serve de trilha de auditoria?

**Resposta curta: sim para "ferramenta + data/hora + conteúdo", não para "finalidade" — a finalidade não existe em nenhum log; precisa de mapeamento externo. Cobertura estruturalmente limitada ao tráfego que passa pelo proxy.**

| Sistema | O que o log registra (segundo a doc oficial) | "Finalidade" no log? | Fonte (URL) |
|---|---|---|---|
| **LiteLLM Proxy** (gateway open-source, multi-provedor) | Loga input, output e exceções de cada chamada via callbacks (Langfuse, OpenTelemetry, GCS/S3/Azure, SQS, MLflow, DataDog, DynamoDB, callbacks custom etc.); cada request recebe `x-litellm-call-id` rastreável; metadados de gasto em spend logs; opções de redação de mensagens (`litellm_settings.turn_off_message_logging`) e de desligar log por request (`no-log=true`) — **relevante: o próprio design permite ao usuário desligar o log** | Não | https://docs.litellm.ai/docs/proxy/logging |
| **Helicone** (gateway; integração via apontar `base_url` ao `gateway.helicone.ai`) | Registra requests/respostas (features: "Prompts — monitor prompt versions and inputs"; "Omit Logs — remove request and responses"; "Key Vault — remove request and responses"); **Custom Properties** permitem "label and segment your requests" — ponto natural para anotar finalidade/fase por chamada | Não nativa; simulável via Custom Properties (rótulo definido pela aplicação) | Intro/features: https://docs.helicone.ai/introduction ; Gateway: https://docs.helicone.ai/getting-started/integration-method/gateway |
| **Langfuse** (observabilidade LLM open-source, self-hostável) | "application tracing — structured logs of every request that capture **the exact prompt sent, the model's response, token usage, latency**, and any tools or retrieval steps in between"; traces com inputs/outputs/metadata aninhados; async, sem latência | Não nativa; campos `metadata`/`tags` do trace são definidos pela aplicação | https://langfuse.com/docs/observability/overview.md |
| **OpenRouter** (gateway comercial; logs nativos do provedor) | Aba **Logs** com uma linha por geração: data, **modelo**, provedor final, generation ID, status, latência, custo, tokens; **prompt/completion só ficam armazenados se o usuário ligar "Input & Output Logging" (off por default; só captura gerações feitas depois de ligar)**; sem opt-in, retém apenas metadados (tokens, latência), nunca conteúdo; orgs têm coluna "Org Member" para atribuir a geração ao membro; recuperação via API (`GET /api/v1/generation` e `/generation/content`) | Não | Logs: https://openrouter.ai/docs/guides/features/logs ; coleta de dados: https://openrouter.ai/docs/guides/privacy/data-collection |

**Três desenhos possíveis (decisão pós-descoberta):**
1. **Gateway self-hosted**: LiteLLM (ou Helicone/Langfuse self-host) entre o agente e os provedores; log completo de prompts/respostas com timestamps e modelo; sob controle do pesquisador (dados do artigo não saem para terceiros além do provedor do modelo). Fontes: LiteLLM https://docs.litellm.ai/docs/proxy/logging ; Langfuse self-hosting https://langfuse.com/self-hosting (listado como open source em https://langfuse.com/docs/observability/overview.md).
2. **Logs nativos do agente/provedor**: ex. OpenRouter com Input & Output Logging ligado (off por default — precisa de ação deliberada **antes** do início da escrita; só captura o que vier depois) ou logs locais do próprio agente (ver via 3).
3. **Híbrido**: gateway loga a chamada bruta (ferramenta+data+conteúdo); uma skill/hook adiciona a **finalidade e a fase** por chamada (ex.: tags do Langfuse, Custom Properties da Helicone, ou um `aidecl.yaml` reconciliado com o log pelo `call_id`/timestamp). [INFERENCE: o casamento log↔finalidade pode ser feito por timestamp e sessão; nenhum sistema lido faz esse casamento automaticamente.]

**Análise transversal (via 2):**
- (i) **Mecanismo de captura**: instrumentação passiva no ponto de chamada da API — a mais robusta das três vias quanto a cobertura *do tráfego roteado*.
- (ii) **Captura vs. exigência**: ferramenta ✔ (modelo exato por chamada), data/hora ✔, conteúdo ✔ (prompt/completion, onde suportado), **finalidade ✖**, **fase ✖** (só inferível por timestamps [INFERENCE]), **cobertura parcial** — uso fora do proxy (chat web, app do celular, IAG de editores/gerenciadores) não aparece.
- (iii) **Lacuna principal**: finalidade/fase ausentes do log + cegueira fora do proxy; risco adicional de o próprio log ser desligado (`no-log`, Omit Logs) ou de conteúdo não ser retido (default do OpenRouter).
- (iv) **Custo/complexidade**: médio — rodar LiteLLM/Langfuse self-host e apontar os clientes ao proxy; configuração única, manutenção baixa.
- (v) **Risco remanescente**: médio — dependente de todo o uso do artigo passar pelo proxy durante todo o projeto.
- **Portabilidade**: média-alta para gateways vendor-neutral (LiteLLM/Helicone são multi-provedor por design — https://docs.litellm.ai/docs/proxy/logging, https://docs.helicone.ai/getting-started/integration-method/gateway); baixa para logs nativos de provedor único (OpenRouter — https://openrouter.ai/docs/guides/features/logs).

---

## 4. Via 3 — Manual: recuperar o uso a partir de artefatos locais de sessão

**Resposta curta: SIM — neste ambiente os artefatos do omp permitem reconstruir ferramenta+data+conteúdo de cada interação depois da fase; no Claude Code, as docs oficiais descrevem transcript equivalente, mas com retenção de 30 dias por default. "Finalidade/fase" não é campo nativo em nenhum dos dois — só conteúdo bruto para inferir.**

### 4.1 Claude Code (formato por docs oficiais; NÃO há transcripts neste ambiente)

Verificação local: `~/.claude/projects/` **não existe** nesta máquina (só `~/.claude/skills/`) — observado em 2026-11-02; formato documentado pelas docs oficiais abaixo (qualquer claim sobre conteúdo do arquivo é da doc, não de observação).

| Aspecto | O que a doc oficial diz | Fonte (URL) |
|---|---|---|
| Localização e formato | "Claude Code clients store session transcripts locally **in plaintext** under `~/.claude/projects/`"; "Conversation transcript: messages, tool calls, and tool results, **plus the system prompt, tool definitions, and parameters of the requests Claude Code sent the model**" em `projects/<project>/<session>.jsonl` | https://code.claude.com/docs/en/data-usage (seção Data retention) e https://code.claude.com/docs/en/claude-directory (seção Application data) |
| Retenção (risco de apagamento) | "for 30 days **by default**"; ajustável por `cleanupPeriodDays`; `claude purge` deleta transcripts do projeto; env `CLAUDE_CODE_SKIP_PROMPT_HISTORY` impede a escrita; "Transcripts and history are **not encrypted at rest**" | https://code.claude.com/docs/en/data-usage ; https://code.claude.com/docs/en/claude-directory |
| Artefatos correlatos | transcripts de subagentes em `projects/<project>/<session>/subagents/`; outputs grandes em `tool-results/`; snapshots pré-edição em `file-history/<session>/`; prompts digitados (com timestamp e caminho do projeto) em `~/.claude/history.jsonl` | https://code.claude.com/docs/en/claude-directory |
| Pergunta-chave (reconstrução posterior) | O transcript contém mensagens + tool calls + resultados + parâmetros dos requests → permite reconstruir **conteúdo e data** de cada interação **enquanto o arquivo existir** (30 d default) [INFERENCE a partir da doc; sem arquivo real para teste neste ambiente] | doc acima + [INFERENCE] |

### 4.2 omp (este ambiente) — observação direta de schemas e amostras (2026-11-02)

| Artefato | Campos observados (schema real) | O que permite reconstruir | Como observar |
|---|---|---|---|
| `~/.omp/agent/sessions/<projeto>/<timestamp>_<uuid>.jsonl` (~90 pastas de projeto) | Entradas JSONL tipadas: `session` (id, timestamp ISO, cwd), `model_change` (**modelo exato**, ex. `"zai/glm-5.3-flash"`, com timestamp), `thinking_level_change`, `message` (role user/assistant, **conteúdo completo** incl. blocos `thinking`, timestamp ms, `attribution`) | **Ferramenta+data+conteúdo de cada turno** — o transcript completo fica em disco, fora de qualquer sweep de 30 dias observado | `head` do arquivo em `-orca-Carbon-IA-FAPESPA/2026-09-23T12-50-52*.jsonl` |
| `~/.omp/agent/history.db` (SQLite) | `history(id, prompt TEXTO COMPLETO, created_at (época s), cwd, session_id, use_count)` — 880 linhas; `session_recaps(session_id, cwd, recap, created_at)` — 319; `session_titles` — 116 | Índice rápido de **o que foi pedido, quando, em qual projeto**; busca full-text (`history_fts`) | schema + amostras lidas |
| `~/.omp/stats.db` (SQLite) | `messages(session_file, entry_id, model, provider, api, timestamp, duration, ttft, stop_reason, tokens input/output/cache, custos, agent_type)` — ~12,4 mil linhas, **uma linha por chamada ao modelo**; `tool_calls(session_file, tool_call_id, tool_name, model, provider, timestamp, args_chars, result_chars, is_error)` — ~12,4 mil; `user_messages(session_file, timestamp, chars, words, …métricas)` — só métricas, sem texto | Série temporal **por chamada**: qual modelo serviu cada turno, quando, quanto custou, quais ferramentas o agente rodou (nome + tamanhos, sem conteúdo de args) | schema + amostras lidas |
| `~/.omp/agent/agent.db` (SQLite) | `model_usage(model_key, last_used_at)` — apenas **último** uso por modelo (esparso); `usage_history(recorded_at, provider, …, used_fraction)` — consumo de cota, não por chamada | Só confirma *quais* provedores/modelos foram usados no período | schema + amostras lidas |
| `~/.bash_history` | Comandos de shell (8 KB, sem timestamps por default) | Ação local, sem vínculo com modelo | observado |

**Reconstrução "ferramenta + data + conteúdo" por fase (pergunta-chave):** com os JSONL de sessão do omp, sim — cada turno tem timestamp, modelo e texto completo; cruzando com `stats.db messages` (uma linha por chamada, com modelo/provedor) e com o histórico de commits do repositório do artigo, dá para demarcar o que foi produzido em cada fase (concepção/redação/análise/submissão) [INFERENCE: a atribuição de *fase* e de *finalidade* exige interpretação humana ou heurística — p.ex. classificar prompts por palavras-chave; nada nos artefatos registra "finalidade"]. No Claude Code, a mesma reconstrução é possível enquanto o transcript existir, com o risco adicional da retenção de 30 dias.

**Análise transversal (via 3):**
- (i) **Mecanismo de captura**: nenhum (passivo) — recuperação forense post-hoc de logs que o próprio ambiente já escreve.
- (ii) **Captura vs. exigência**: ferramenta ✔, data ✔, conteúdo ✔ (omp/Claude Code); **finalidade ✖** (inferência), fase ~ (via timestamps e git [INFERENCE]); cobertura: só o que passou pelo agente instrumentado.
- (iii) **Lacuna principal**: não há registro de finalidade; risco de apagamento/limpeza (30 d no Claude Code; `claude purge`; env de skip); custo humano alto de arqueologia por fase.
- (iv) **Custo/complexidade**: zero de implantação; alto de recuperação ( scripting + leitura humana).
- (v) **Risco remanescente**: alto — logs podem ser apagados, corrompidos ou nunca terem sido escritos (CLAUDE_CODE_SKIP_PROMPT_HISTORY; `--no-session-persistence`).
- **Portabilidade**: baixa — formato e localização acoplados a cada vendor (Claude Code ≠ omp ≠ outros agentes).

---

## 5. Via 4 — Outras formas

### 5.a Hooks nativos do Claude Code (captura por instrumentação leve, no próprio agente)

Docs oficiais: https://code.claude.com/docs/en/hooks (referência completa; lida nesta sessão).

| Aspecto | O que a doc garante | Fonte (URL) |
|---|---|---|
| Eventos úteis p/ registro de uso | `SessionStart`, `UserPromptSubmit` (recebe o `prompt` completo), `PreToolUse`/`PostToolUse` (recebem `tool_name`, `tool_input`, `tool_use_id`), `PostToolBatch`, `SubagentStart`/`SubagentStop` (com `agent_id`, `agent_type`, `agent_transcript_path`), `Stop` (com `last_assistant_message`), `SessionEnd` | https://code.claude.com/docs/en/hooks |
| Campos comuns de entrada | Todo hook recebe JSON no stdin com `session_id`, `prompt_id`, `transcript_path`, `cwd`, `scratchpad_dir`, `permission_mode` | https://code.claude.com/docs/en/hooks#common-input-fields |
| Onde configurar (enforcement por projeto) | `~/.claude/settings.json` (usuário), **`.claude/settings.json` de projeto — commitável no repo** (compartilhado), managed settings (org), plugins, e **frontmatter de skills/subagents** | https://code.claude.com/docs/en/hooks (Hook locations) |
| Alcance em subagentes | "Hooks from settings files, managed policy settings, and plugins also run inside subagents", com `agent_id`/`agent_type` na entrada | https://code.claude.com/docs/en/hooks |
| Uso para o inciso "c" | Um hook `PostToolUse`/`Stop`/`SessionEnd` pode **appendar um log estruturado** (JSONL próprio do projeto: timestamp, modelo do turno via transcript, tool_name, resumo do input) que depois alimenta o `aidecl.yaml`/declaração [INFERENCE: nenhum hook oficial pronto para isso foi encontrado; é um desenho a implementar — mecanismo documentado, artefato não] | docs acima + [INFERENCE] |
| Uso para o inciso "e" | `PreToolUse` pode **negar** chamadas (ex.: bloquear envio de PDF de terceiros a ferramenta de IAG durante peer review) com `permissionDecision: "deny"` + motivo | https://code.claude.com/docs/en/hooks |

Análise: (i) instrumentação nativa do agente, sem proxy; (ii) captura ferramenta+data+conteúdo no perímetro do agente, finalidade ✖ (idem via 2); (iii) lacuna: cobre só o agente instrumentado (não chat web etc.) e é específico do Claude Code; (iv) custo baixo (config JSON commitada + script jq); (v) risco: disciplina de config (hook pode ser removido), mesmo perimeter gap da via 1. **Portabilidade: baixa** (hooks são feature do Claude Code; o formato de eventos de outros agentes difere — não verificado aqui).

### 5.b Padrões de declaração/proveniência (mecanismo, não política)

**ai-declaration.org — formato `aidecl.yaml`** (fonte primária: site + spec):

| Campo do formato | Conteúdo | Mapeamento ao inciso "c" | Fonte (URL) |
|---|---|---|---|
| `ai_usage.tools[]` | `name, vendor, type (agent/assistant/…), model, version, hosting, trains_on_data, period{start,end}, purpose[]` | **ferramenta ✔ (com versão/provedor/hospedagem), finalidade ✔ (`purpose[]`), fase ~ (`period` + componentes)** | https://ai-declaration.org/ ; schema: https://github.com/ai-declaration/schema (JSON Schema Draft 2020-12, v1.0.0) |
| `ai_usage.activities/scope` | atividades tocadas (code_generation, documentation…) e flags por área | finalidade por área ✔ | idem |
| `ai_usage.components[]` | por área do projeto: `ai_involvement` narrativo com **o quê, a partir de qual input, QUANDO (datas), papel humano**; `tools_used`; `notes` de revisão | fase + finalidade por artefato ✔; evidência para incisos "d"/"f" (revisão humana registrada) | idem; exemplo detalhado no SKILL.md `rseng-ai-declaration` |
| `declaration` | `date`, `declared_by` (**sempre humano**), `reviewed_by`, `next_review`, `notes` append-only | responsabilidade (inciso "f") atribuída a humano ✔ | https://ai-declaration.org/ |
| Extras | `content_type: document` (não só software); `code_proportion` com `method: self_reported`; export JSON + **JSON-LD com @context para PROV-O/Schema.org/SPDX/Dublin Core**; validação em CI; CLI `aidecl` (pip); exemplos por tipo (incl. **research project**) | machine-readable; interoperável com PROV | https://ai-declaration.org/ ; CLI: https://github.com/ai-declaration/cli |

**W3C PROV** — "information about entities, activities, and people involved in producing a piece of data or thing"; família de documentos com modelo e serializações para intercâmbio de proveniência. Fonte: https://www.w3.org/TR/prov-overview/ (comparação com aidecl na própria página do formato: aidecl usa semântica PROV-compatível via JSON-LD — https://ai-declaration.org/).

**RO-Crate** — empacotamento leve de dados de pesquisa + metadados em schema.org/JSON-LD, com uso consolidado em proveniência de workflows (Workflow Run RO-Crate; plugin Nextflow `nf-prov` que gera provenance RO-Crate de execuções). Fontes: https://www.researchobject.org/ro-crate/ ; caso nf-prov: https://www.researchobject.org/ro-crate/nf-prov (listado em https://www.researchobject.org/ro-crate/use_cases). [INFERENCE] Como mecanismo, um "crate" do artigo poderia carregar declaração + logs + dados por versão; nenhum uso documentado de RO-Crate para declaração de uso de IAG em manuscritos foi encontrado nesta sessão.

### 5.c Política de uso de IAG no repo do artigo (AGENTS.md / CLAUDE.md) — conformidade por convenção

| Aspecto | Evidência | Fonte (URL) |
|---|---|---|
| Mecanismo | Claude Code carrega `CLAUDE.md` (ou `AGENTS.md`) "Instructions loaded every session"; suporta `rules/*.md` com escopo por path; arquivos commitáveis no repo | https://code.claude.com/docs/en/claude-directory (tabelas de arquivos e frontmatter) |
| Estado neste repo | **Nenhum** `AGENTS.md`, `CLAUDE.md` ou `.claude/` existe em `/home/ubuntu/orca/iag-disclosure` — observado em 2026-11-02 (`ls`) | observação local |
| Desenho possível | Um `AGENTS.md` no repo do artigo instruindo: (1) registrar todo uso de IAG em `aidecl.yaml`/`iag-uso.md` na mesma sessão (padrão `rseng-ai-declaration`); (2) nunca inserir manuscritos de terceiros em IAG (inciso "e"); (3) gerar a declaração pt-BR antes da submissão. Custo ~zero; multi-agente (AGENTS.md é convenção entre agentes) | mecanismo: doc acima; padrão de atualização in-session: SKILL.md `rseng-ai-declaration` |
| Análise | (ii) captura: nenhuma por si só — é o vetor de *instrução* que ativa a captura por convenção (via 1) ou os hooks (via 4.a); (iii) lacuna: enforcement é prompt-level, sem garantia; (iv) custo mínimo; (v) risco: alto se usado sozinho; **portabilidade: alta** (arquivo texto lido por agentes) | [INFERENCE sobre eficácia] |

---

## 6. Análise transversal — captura e geração por via

### Tabela A — Estágio CAPTURA (o que cada via registra de fato)

| Via | Ferramenta/modelo | Data/hora | Conteúdo (prompt/output) | Finalidade | Fase | Cobre todo uso? | Portabilidade |
|---|---|---|---|---|---|---|---|
| 1. Skills (convenção) | ✔ se registrado | ✔ se registrado | ✖ (só descrição) | ✔ se registrado (campo `purpose`) | ✔ se registrado (`period`/componentes) | ✖ — depende da disciplina do agente | **Alta** (formato aberto Agent Skills) |
| 2a. Gateway self-hosted (LiteLLM/Langfuse) | ✔ por chamada | ✔ por chamada | ✔ (prompt+completion) | ✖ (só via anotação externa/híbrido) | ~ inferência por timestamp | ✖ só tráfego roteado | **Média-alta** (multi-provedor) |
| 2b. Logs nativos (OpenRouter) | ✔ por chamada | ✔ | ~ só com Input & Output Logging ligado (default OFF) | ✖ | ~ | ✖ só tráfego do provedor | **Baixa** (acoplado ao provedor) |
| 2c. Híbrido (gateway + skill/hook anota finalidade) | ✔ | ✔ | ✔ | ✔ (anotada por humano/agente) | ✔ se anotada | ✖ fora do proxy | **Média** |
| 3. Recuperação manual (logs do agente) | ✔ (omp: observado; CC: doc) | ✔ | ✔ (transcripts completos) | ✖ (inferência humana/heurística) | ~ via timestamps + git | ✖ só o que passou pelo agente | **Baixa** (formato por vendor) |
| 4a. Hooks Claude Code | ✔ | ✔ | ✔ (tool_input; `Stop` dá mensagem final) | ✖ (a menos que o hook pergunte/anote) | ~ | ✖ só o agente | **Baixa** (feature do CC) |
| 4b. aidecl.yaml (padrão) | ✔ (schema com model/version/hosting) | ✔ (`period`) | ✖ (só descrição/proportion) | ✔ (`purpose[]`) | ✔ (`components` por área) | ✖ (o que for declarado) | **Alta** (padrão aberto, JSON-LD→PROV-O) |
| 4c. AGENTS.md/CLAUDE.md | n/a (instrução) | n/a | n/a | n/a | n/a | n/a | **Alta** (texto) |

### Tabela B — Estágio GERAÇÃO da declaração (inciso "c")

| Via | Gera a declaração? | Nos termos do texto CNPq (pt-BR, por ferramenta×finalidade×fase)? | Verificação/validação embutida |
|---|---|---|---|
| 1. Skills | **Sim** — é a função central de todas as 4 | **Não** — todas miram políticas de periódicos/agências estrangeiras (EN/TR); lacuna já registrada na nota prévia §4/§5 | `alterlab` valida contra tabela de políticas (exit 1 p/ uso vedado); `aidecl` valida contra JSON Schema |
| 2. Proxy | Não — produz *log*, não declaração | — | — |
| 3. Manual | Não — produz insumo | — | — |
| 4b. aidecl.yaml | Sim, máquina-legível (export JSON; declaração humana a partir dela) | Não (formato internacional; nenhum template pt-BR/CNPq) | JSON Schema + CI + CLI `aidecl validate` |
| (pipeline-alvo) captura (2/3/4a) → geração (1/4b com template CNPq) | **É o desenho que fecha a lacuna** | Sim, se o template for escrito para a Portaria | [INFERENCE: nenhum sistema lido faz captura→declaração-CNPq de ponta a ponta] |

### Riscos e custos consolidados

| Via | Lacuna principal | Custo de implantação | Risco de não-conformidade remanescente |
|---|---|---|---|
| 1. Skills | Sem captura automática; sem template CNPq; cego fora do agente | Muito baixo | Alto (disciplina) |
| 2. Proxy | Finalidade/fase ausentes; cego fora do proxy; log desligável | Médio (self-host) / baixo (opt-in em provedor) | Médio |
| 3. Manual | Sem finalidade; apagamento (30 d CC, purge); custo humano | Zero implantação / alto recuperação | Alto (degrada com o tempo) |
| 4a. Hooks | Específico do CC; finalidade idem; hook pode ser removido | Baixo | Médio |
| 4b. aidecl | Só registra o que for declarado (sem prova) | Baixo | Médio (é a *declaração*, não a prova) |
| 4c. AGENTS.md | Sem enforcement real | Mínimo | Alto (sozinho) |

### Dispositivo da Portaria → via(s) que cobrem

| Dispositivo | Via(s) recomendáveis na descoberta | Observação |
|---|---|---|
| **"c" — declarar uso (ferramenta+finalidade, qualquer fase, nos textos)** | Pipeline composto: captura (2c híbrido **ou** 3+4a) → geração (1 com template CNPq a escrever, ou 4b aidecl.yaml como registro-máquina + tradução p/ pt-BR) | Nenhuma via isolada cobre os 3 eixos (ferramenta+finalidade+fase) com cobertura total |
| **"d" — vedação de submeter conteúdo IAG como autoria humana + responsabilidade** | 4b (aidecl: `declared_by` humano, `reviewed_by`, proportion) + 1 (templates com frase de responsabilidade) | [INFERENCE] Nenhum mecanismo técnico *impede*; a trilha serve como **evidência de supervisão humana**, que é a defesa ex post |
| **"e" — vedação de inserir projetos de terceiros em IAG em pareceres** | 4a (hook `PreToolUse` com `deny` para uploads de PDFs de terceiros durante o ciclo de revisão) + 4c (instrução no AGENTS.md) + 1 (`rseng-honesty` — recusa de uso indevido; nota prévia §3.2) | Relevante ao compromisso de peer review do CFP (`docs/cfp.md`) |
| **"f" — responsabilidade integral pelo conteúdo final** | 1 (sentença de responsabilidade nos templates) + 4b (`reviewed_by`, verificação registrada) | Idem "d": conformidade processual/evidencial, não técnica |

### Pipelines candidatos — o espaço não é binário

Os dois desenhos discutidos na descoberta (gateway+anotação; logs nativos+template) são dois pontos da grade **ponto de captura × quem anota finalidade/fase × gerador**. Com os mecanismos das seções 2–5, o espaço comparável fecha em 5 pipelines [INFERENCE — composição de mecanismos já citados; nenhum mecanismo novo]:

| # | Pipeline | Captura | Finalidade/fase | Geração | Por que entra na comparação |
|---|---|---|---|---|---|
| **PA** | Gateway híbrido | proxy self-hosted (§3) | anotação humana/agente (hook/skill) | template CNPq (§2) + aidecl.yaml (§5.b) | Único que vê tráfego fora do agente (ferramentas roteadas pelo proxy) |
| **PB** | Logs nativos | transcript do agente (§4) | ✖ (inferência humana) | template CNPq | Custo zero de implantação; caso base de recuperação |
| **PC** | Hooks only | hooks do agente (§5.a) | pergunta de finalidade no `Stop`/`PreToolUse` | template CNPq | Instrumentação ativa sem proxy; ponto médio do espectro de custo (H3) |
| **PD** | Classificação post-hoc | logs nativos (§4) | classificador IAG rotula finalidade/fase dos prompts | template CNPq | Testa se a lacuna "finalidade não está no log" fecha sem anotação humana |
| **PE** | Zero-capture (controle) | ✖ | memória do autor, semanas depois | skill só-geradora (§2) | Braço controle metodológico do H2; é o status quo atual |

Métricas de comparação: as já definidas no §8 — cobertura vs. transcript ground truth, completude vs. inciso "c"+rubrica Cwik, custo cronometrado, portabilidade (Tabela A), risco residual.

Comparação teórica qualitativa [INFERENCE — derivada das Tabelas A/B e de "Riscos e custos consolidados"; os valores exatos vêm dos experimentos H1–H4]:

| Pipeline | Cobertura | Completude da declaração | Custo implantação | Custo/sessão | Portabilidade | Risco residual |
|---|---|---|---|---|---|---|
| PA | Alta (só o roteado pelo proxy) | Alta (finalidade anotada) | Alto | Médio (anotação) | Média | Médio |
| PB | Média (só agente; degrada com retenção) | Baixa (finalidade inferida) | Zero | Baixo | Baixa | Alto |
| PC | Média (só agente; ativa) | Média-alta (finalidade perguntada) | Baixo | Médio (interrupções) | Baixa (vendor) | Médio |
| PD | Média (só agente) | Média (acurácia do classificador a medir) | Baixo-médio | Baixo | Baixa-média | Médio (reflexo + acurácia) |
| PE | ✖ (zero captura) | Baixa (memória) | Zero | Zero | Alta | Alto (status quo) |

Leitura: PA domina cobertura/completude mas custa implantação; PB/PC/PD trocam cobertura por custo; PE é o braço controle. A comparação empírica (H1–H3) existe justamente porque esse tradeoff é qualitativo até medir.

**Duas lacunas que nenhum pipeline fecha** (tratamento: delimitação de escopo + medição do ponto cego na avaliação, não um sexto mecanismo):

1. **IAG fora do fluxo do agente** — a Portaria exige declarar ferramentas "de qualquer espécie" (§1.1): Copilot/Grammarly no editor, tradutores, IA embutida em gerenciadores de referência. Nenhum ponto de captura mapeado enxerga esses usos [INFERENCE a partir das Tabelas A/B]. A avaliação deve incluir 1–2 usos "fora do sistema" controlados para medir o ponto cego de cada pipeline; o artigo declara como limite de validade o escopo "escrita assistida por agentes".
2. **Problema reflexo do PD** — o classificador é ele próprio uso de IAG que o inciso "c" obriga a declarar; PD só fecha a lacuna da finalidade se a declaração gerada listar também o classificador [INFERENCE]. Tratar como Limitation ou como contribuição (meta-declaração: o pipeline se autodeclara no próprio output).

### O piso da responsabilidade — burla é estrutural, não defeito de projeto

Argumento (discussão de 2026-11-02): implantar a solução no laboratório não impede o pesquisador de usar outras IAs (celular, navegador, editor) — a captura é burlável. Correto, e estrutural [INFERENCE]:

- **A Portaria é regime declaratório, não preventivo.** Exige declaração (inciso "c") e atribui responsabilidade integral ("d", "f"); não exige nem menciona mecanismo técnico de captura ou bloqueio (DOU, §1). O paralelo é o autorregistro fiscal: declara-se; o CNPq apura (Arts. 17–25). A tecnologia não tem papel de polícia no desenho da norma.
- **Burla é indetectável e a não-utilização é incomprovável.** O alvo da captura é o próprio dono do ambiente; uso fora do perímetro não deixa rastro no perímetro, e provar que *nenhuma* IA foi usada é impossível em geral. Mudar de nível (skill → proxy → hook) move o perímetro, nunca o fecha — a comparação de pipelines não é "seguro vs. inseguro", é **custo de suporte à declaração honesta**.
- **Papel correto do sistema — 3 funções, nenhuma é enforcement:** (i) reduzir o custo da declaração honesta (H2); (ii) produzir evidência de diligência — defesa *ex post* do autor em apuração (Arts. 17–25); (iii) dissuadir por visibilidade. Até o hook `deny` do inciso "e" só vale dentro do perímetro do agente (o avaliador pode copiar o projeto noutra janela) — scaffolding pedagógico, não garantia.
- **Divisão de trabalho já prevista na Portaria:** a ICT deve orientar, promover cultura e dar suporte (Arts. 27–28); declarar e responder é do pesquisador (Art. 9º). Implantar no laboratório é o dever da ICT sendo cumprido — não contradiz a responsabilidade individual; é o complemento dela.
- **Assimetria probatória:** a trilha protege o diligente (prova do que foi usado e revisado) e expõe quem declara "não usei IAG" com log em contrário [INFERENCE]. Quem burla está exercendo a responsabilidade que o Art. 9º, "f" lhe atribui — e arca com o risco correspondente (infrações dos Arts. 30–33).
- **Consequência de adoção (H6):** posicionada como vigilância institucional, a ferramenta colapsa (o pesquisador contorna o que percebe como controle); posicionada como instrumento de defesa do autor — declaração completa com um comando + prova de diligência — alinha incentivos com o regime declaratório.

Reenquadramento do artigo: a contribuição não é "sistema que garante conformidade" (impossível, e a norma não pede); é o framework que mede quanto cada nível de captura **suporta** um dever declaratório cujo piso é a responsabilidade pessoal — quantificando o ponto cego residual em vez de escondê-lo.

Fora do quadro captura→geração restam duas abordagens não-tecnológicas: conformidade por rotina de laboratório (PE institucionalizado, sem software) e bloqueio preventivo de perímetro (hook `deny` do inciso "e", §6) — complementares, não substitutas. A opção nula (não usar IAG) é trivialmente conforme e fora do escopo do artigo.

Recomendação: comparar teoricamente os **5 pipelines** (não 2) antes de instrumentar qualquer um — a contribuição do artigo é exatamente o framework de comparação contra exigência regulatória, gap confirmado como aberto no §7.

---

## 7. Related work acadêmico e checagem de novidade

Trabalhos mapeados (fonte primária em cada linha):

| Trabalho | O que faz | Fonte (URL) |
|---|---|---|
| **PROV-AGENT** (Souza et al., IEEE eScience 2025; arXiv:2508.02866) | Modelo de proveniência que **estende W3C PROV** e usa MCP + data observability para integrar interações de agentes (prompts, respostas, decisões) à proveniência end-to-end de workflows científicos; sistema open-source de captura near-real-time; avaliado em edge/cloud/HPC | https://arxiv.org/abs/2508.02866 |
| **From Agent Traces to Trust** (Wang et al., survey, arXiv:2606.04990, jun/2026, rev. out/2026) | Survey de *execution provenance* e *evidence tracing* em agentes LLM; taxonomia de 6 dimensões (incl. **trace sources** e granularidade/timing da captura); aponta lacunas: **nenhum benchmark que avalie a cadeia de proveniência completa**, pouca tracagem tamper-evident/attested | https://arxiv.org/abs/2606.04990 ; recursos: https://github.com/xiaoqi-7/Agent-Tracing-Survey |
| **"Disclosure is not documentation"** (Cwik, *Research Integrity and Peer Review* 11:47, ago/2026, DOI 10.1186/s41073-026-00245-8) | Framework open-science que distingue **disclosure** (declarar) de **documentation** (documentar o workflow): 8 domínios de documentação (ferramenta/modelo+versão+data, tarefa/finalidade, input e sensibilidade, **prompts**, handling de output, verificação humana, salvaguardas de privacidade, relevância p/ manuscrito); templates, estrutura de prompt-log e exemplos de declaração no OSF (10.17605/OSF.IO/A439J); admite em Limitations a **ausência de avaliação empírica** | https://pmc.ncbi.nlm.nih.gov/articles/PMC13483690 (DOI na página) |
| **GAIDeT** (*Accountability in Research* 33(3), 2025, DOI 10.1080/08989621.2025.2544331) | Taxonomia de delegação de tarefas a IAG para pesquisa/publicação, usada como base de ferramenta de geração de declarações (CUNY AI Lab) | Paper: https://www.tandfonline.com/doi/full/10.1080/08989621.2025.2544331 ; ferramenta: https://tools.ailab.gc.cuny.edu/ai-disclosure |
| **AI Declaration Format (aidecl)** | Formato máquina-legível de declaração de uso de IA (mecanismo; ver §5.b) | https://ai-declaration.org/ |
| **When disclosure rules are not enough** (arXiv:2610.32574, out/2026) | Análise ética: quando a declaração basta e quando a delegação cognitiva ameaça o *authorial warrant* — enquadra o inciso "d" da Portaria | https://arxiv.org/abs/2610.32574 (PDF listado em busca; abs verificado) |
| Skills de declaração (nota prévia §3.1) + builders | Geradores de texto declaratório por política de venue | ver §2 |

**Checagem de novidade** [INFERENCE com base nas fontes acima]: nenhum dos trabalhos mapeados **compara níveis de captura (skill/agente vs. proxy/provedor vs. logs nativos/recuperação manual) contra uma exigência regulatória concreta de declaração de IA**. O mais próximo é Cwik 2026 (argumenta disclosure≠documentation e dá campos de documentação, mas é framework conceitual/manual, sem mecanismos de captura automatizados e sem avaliação — lacuna declarada pelo próprio autor) e o survey 2606.04990 (taxonomiza *onde* a proveniência pode ser capturada — trace sources — mas para confiança/auditoria de agentes, não para produzir declaração regulatória; aponta ausência de benchmark da cadeia completa). PROV-AGENT captura mas não gera declaração; GAIDeT/aidecl estruturam a declaração mas não capturam. **Lacuna aberta para o artigo**: proposta + avaliação de um pipeline captura→declaração alinhado inciso-a-inciso a uma norma (Portaria CNPq 2.664/2026), com métricas de cobertura, completude e custo de adoção — com o diferencial de contexto brasileiro/pt-BR.

---

## 8. Hipóteses testáveis para o artigo [INFERENCE — desenhos propostos, nada executado]

Métricas candidatas: **cobertura de captura** (% das interações IAG reais registradas pela via, ground truth = transcript completo da sessão); **completude da declaração** ( checklist item a item do inciso "c": ferramenta, versão, finalidade, fase + domínios de Cwik como rubrica estendida; avaliador cego); **custo de adoção** (minutos de setup + minutos/sessão de manutenção); validade do conteúdo declarado vs. log.

| # | Hipótese | Desenho de avaliação sugerido |
|---|---|---|
| H1 | Um pipeline híbrido (gateway + hook/skill de anotação) captura ≥95% das interações IAG de uma sessão de escrita; skill por disciplina de agente sozinha captura menos (limiar a medir) | N sessões de escrita simuladas (mesmo protocolo, N≥3 autores/agente); instrumentar as 3 vias **simultaneamente**; comparar cada log contra o transcript completo (ground truth) por interação |
| H2 | Declarações geradas a partir da trilha capturada têm completude maior (vs. inciso "c" + rubrica Cwik) do que declarações escritas de memória 2 semanas depois | Mesmo conjunto de sessões; 3 braços de geração — da trilha anotada (PA/PC), da trilha classificada por IAG (PD), de memória (PE); escore de completude cego, por elemento do inciso |
| H3 | Custo de adoção cresce: skill < hooks < gateway self-hosted; e o custo marginal por sessão é dominado pela anotação de finalidade | Cronometrar setup de cada via e minutos/sessão de manutenção; medir quantas anotações de finalidade por sessão |
| H4 | A recuperação manual degrada com o tempo: % reconstruído cai após a janela de retenção (30 d no Claude Code) e após limpezas (`claude purge`) | Reformatar a mesma sessão após 0/30/60 dias com e sem política de retenção; medir % de interações recuperáveis |
| H5 | Aderência do agente à atualização do `aidecl.yaml` (via 1/4c) cai com o comprimento da sessão e sem hook de lembrete (Stop hook) | Sessões longas com e sem lembrete no `AGENTS.md`/Stop hook; medir % de mudanças assistidas por IA sem update do arquivo |
| H6 | Posicionamento afeta adoção: a mesma ferramenta, apresentada como "instrumento de defesa do autor" (declaração com um comando + prova de diligência), tem maior ativação e aderência do que apresentada como "controle institucional de uso de IA" | Piloto no laboratório, 2 grupos, mesmo pipeline, frame como única diferença (pré-registrado); medir ativação, retenção semanal de uso e % de sessões com declaração gerada |

---

## 9. Tentativas que falharam (buscas sem resultado, 404s, bloqueios)

1. **Guidelines do JBCS**: `https://link.springer.com/journal/43839/submission-guidelines` → HTTP 404; homepage `https://link.springer.com/journal/43839` → HTTP 404 (2026-11-02). Tornou-se irrelevante: o usuário **excluiu do escopo** a comparação de políticas de periódicos (decisão de 2026-11-02); nenhuma política de periódico foi portanto citada nesta nota.
2. **OpenRouter**: `https://openrouter.ai/docs/features/activity-logs` → 404; página correta localizada por busca: `https://openrouter.ai/docs/guides/features/logs` (lida).
3. **LiteLLM**: `https://docs.litellm.ai/docs/proxy/spend_logs` → 404; conteúdo equivalente (metadados de gasto) coberto pela página de logging lida (`https://docs.litellm.ai/docs/proxy/logging`).
4. **Transcripts do Claude Code neste ambiente**: `~/.claude/projects/` não existe (só `~/.claude/skills/`) — formato documentado pelas docs oficiais, sem observação direta (marcado onde pertinente).
5. **W3C PROV**: `https://www.w3.org/TR/prov-overview/` resolveu via API do W3C para a versão NOTEE de 2013 (`https://www.w3.org/TR/2013/NOTE-prov-overview-20130430/`) — página resumida; os detalhes das outras partes da família PROV não foram lidos (desnecessário para o mapeamento).

## 10. Limitações desta nota

- Fotografia de 2026-11-02: SKILL.md, schemas e docs mudam rápido; re-verificar repositórios antes de implementar (mesma advertência da nota prévia, §6).
- Fase de descoberta: **nenhum pipeline foi montado ou testado ponta a ponta**; as vias foram caracterizadas por leitura de fontes primárias e observação de artefatos, não por experimento (os experimentos são as hipóteses H1–H5).
- "Finalidade" e "fase" nunca são campos nativos de log em nenhum sistema lido; toda afirmação de que uma via os produz depende de anotação externa ou inferência — marcadas [INFERENCE].
- Observação direta do omp cobriu schemas e amostras (não auditei todos os ~90 projetos/sessões); o transcript JSONL observado inclui texto completo de turnos e trocas de modelo, mas não validei robustez (corrupção, sweeps de retenção do omp — não documentados em página pública consultada nesta sessão).
- Ferramentas da via 2 lidas: LiteLLM, Helicone, Langfuse, OpenRouter; não foram avaliadas alternativas (ex.: OpenTelemetry puro, MLflow, Bucket GCS/S3 callbacks do LiteLLM — listados na mesma doc).
- A análise do `disclosure_builder.py` limitou-se ao docstring + SKILL.md (comportamento declarado pelo próprio código); não li as 1.349 linhas restantes nem as rules tables.
- Burla: a análise cobre burla **passiva** (uso de IAG fora do perímetro de captura — indetectável e incomprovável, ver "O piso da responsabilidade"), não adversário ativo (o próprio autor adulterando logs/trilha) — o survey do §7 aponta pouca tracagem tamper-evident; modelar tampering é trabalho futuro.
- A Portaria é norma em vigor (vigência 7 dias úteis após 11/03/2026 — nota prévia §1); a Instrução Normativa do Art. 21 segue não localizada (nota prévia §6) e não afeta os incisos "c"–"f" mapeados aqui.
