# Radar de IA — semana de 23 a 30/11/2026

Resumo da semana em IA, com os insights para levar aos clientes; os insights são leitura editorial do programa, não a posição oficial de nenhuma empresa. Fontes públicas; ressalvas indicadas em cada item.

## Bloco 1 — Visão geral da IA no mundo

- **Sierra levanta US$ 1,75 bilhão (Sierra)**, 23/11: avaliação de US$ 30 bilhões, liderada por Greenoaks e Lightspeed; mais de US$ 400 milhões de receita recorrente e cobrança por resultado são dados da própria empresa — [Sierra](https://sierra.ai/blog/series-f-30b)
- **re:Invent abre com Altman na lista de palestrantes (AWS)**, 30/11: prévia; a AWS não disse o que ele falará e nada confirma lançamentos antes do evento — [TechTimes](https://www.techtimes.com/articles/331811/20261130/aws-reinvent-2026-starts-monday-sam-altman-joins-ceo-keynote-openai-holds-2-gw-aws-chip-deal.htm)
- **Agentes controlam parte da computação de experimentos do Gemini (Google DeepMind)**, 25/11: declaração de Koray Kavukcuoglu em podcast da empresa, sem números; visto via agregador — [AI Weekly](https://aiweekly.co/alerts/deepmind-agents-now-run-part-of-gemini-experiment-compute) · [The Decoder](https://the-decoder.com/ai-agents-now-control-part-of-deepminds-compute-for-gemini-experiments-but-recursive-self-improvement-remains-distant/)
- **Fim da carência de marcação de conteúdo na lei europeia de IA (União Europeia)**, 30/11: carência termina em 02/12 para sistemas já no mercado antes de 02/08; leitura de agregador, que cita o FAQ da Comissão — [AI Tools Recap](https://aitoolsrecap.com/Blog/ai-news-november-30-2026)

## Bloco 2 — Engenharia de software

- **Hurdle, teste de código aberto para Claude Code e Codex (Together AI)**, 25/11 (eWeek, 27/11): avisos de que execuções locais rodam sem as travas e com acesso a arquivos e credenciais reais; sem avaliação independente — [eWeek](https://eweek.com/news/together-ai-hurdle-claude-code-codex-agent-evaluation)
- **Cota 4 vezes maior para agente personalizado no Antigravity CLI (Google)**, 27 e 29/11: Google diz que é intencional; o fator de 4 vezes é de quem reportou; visto via agregador — [AI Weekly](https://aiweekly.co/alerts/google-antigravity-clis-4x-custom-agent-quota-is-intentional) · [Chamado no GitHub](https://github.com/google-antigravity/antigravity-cli/issues/1890)
- **OS-Omni, benchmark de agentes em várias plataformas**, 27/11: 300 tarefas; números relatados por agregador, artigo não verificado — [AI Weekly](https://aiweekly.co/alerts/os-omni-benchmark-top-agents-succeed-on-linux-but-collapse-to-188-on-ios-tasks) · [Hugging Face](https://huggingface.co/papers/2611.34232)
- **Falhas de gravidade baixa a média em servidores de referência do MCP**, 11 a 23/11: relato de blog de consultoria; avisos oficiais não verificados — [BeevR](https://beevr.ai/blog/ai-agent-news-november-2026)

## Bloco 2 — Arquitetura empresarial e governança

- **Controles de agentes no Workspace e no Google Cloud (Google)**, 25/11: servidores MCP e CLI do Workspace disponíveis; agentes via MCP ou CLI com aplicação técnica a partir de 01/02/2027; aprovações com prazo e restrições de acesso ainda "em breve" — [Google Cloud](https://cloud.google.com/blog/products/identity-security/deploying-agents-safely-in-your-enterprise) · [Help Net Security](https://www.helpnetsecurity.com/2026/11/26/google-ai-agent-security-requirements/)
- **Previsões de identidade para 2027 (SailPoint)**, 27/11: 79% com agentes em produção e 2% com controles específicos, segundo pesquisa da própria empresa, sem metodologia; o restante são previsões — [Help Net Security](https://www.helpnetsecurity.com/2026/11/27/sailpoint-2027-ai-identity-security-predictions-report/)
- **Aposentadorias e redirecionamentos de modelos**, 30/11 a 11/12: Claude Sonnet 4.5 sai em 30/11; Gemini 2.5 Pro e Flash são redirecionados em 01/12; família GPT-5 e o3 encerram em 11/12; guia de terceiro, substitutos a conferir nas páginas oficiais — [DeepSweep](https://deepsweep.ai/blog/ai-model-retirements-november-december-2026) · [Anthropic](https://platform.claude.com/docs/en/about-claude/model-deprecations) · [Google](https://aistudio.google.com/docs/deprecations) · [OpenAI](https://developers.openai.com/api/docs/deprecations)

## Insights para levar aos clientes

- **Entenda como o fornecedor cobra:** por token, por cota ou por resultado, a conta se comporta de jeitos diferentes (Sierra e Antigravity). Pergunta: o que acontece com o custo se o uso dobrar?
- **Avise o público quando publicar conteúdo de IA:** segundo o resumo da regra europeia, a marca d'água da ferramenta não basta. Pergunta: quem publica conteúdo gerado por IA e como o público é avisado?
- **Inventarie modelos e datas de desligamento:** troca de modelo é mudança de sistema. Pergunta: quais modelos em produção saem nos próximos 90 dias e existe teste automático para a troca?
- **Trate teste de agente como segurança:** execuções locais usam credenciais reais. Pergunta: onde os testes rodam e as credenciais são descartáveis?
- **Faça piloto por plataforma antes de automatizar telas:** o desempenho varia muito entre sistemas. Pergunta: em quais sistemas o processo roda e qual taxa de erro é tolerável?
- **Prepare a migração para MCP e identidade própria de agentes:** o Google exige MCP ou CLI para agentes a partir de 01/02/2027. Pergunta: quais integrações acessam o Workspace por API direta e quem migra?
- **Saiba quantos agentes existem antes de ser cobrado:** pesquisa de fornecedor, tratar como abertura de conversa. Pergunta: há inventário com dono, permissões e revisão de cada agente?

## Conceitos explicados no episódio

- **Rodada e avaliação:** rodada é a venda de uma fatia nova a investidores; avaliação é o preço atribuído à empresa inteira.
- **ARR:** receita anual recorrente, o faturamento anual se o ritmo atual se mantiver.
- **Cobrança por resultado:** o cliente paga quando o problema é resolvido, não pelo volume processado.
- **Keynote:** palestra de abertura de uma conferência, onde saem os grandes anúncios.
- **Gigawatt:** medida de potência elétrica, usada para dimensionar o consumo de data centers.
- **Marca d'água digital (marcação legível por máquina):** sinal escondido no conteúdo que indica que foi gerado por IA.
- **Redirecionamento de modelo:** o identificador antigo passa a responder com outro modelo.
- **LLM juiz:** uma IA que avalia o resultado de outra segundo critérios.
- **Cota:** limite de uso do plano, por semana ou por janela de horas.
- **FinOps:** prática de acompanhar e controlar o gasto com nuvem e IA.
- **Benchmark:** prova padronizada para comparar modelos.
- **SSRF:** fazer um servidor acessar endereços internos que não deveria.
- **MCP:** padrão para o agente usar ferramentas de forma organizada.
- **DLP:** prevenção contra vazamento de dados.
