# Radar de IA para entregar software — repositórios com 20 mil+ estrelas

Atualizado em 01/01/2027 · **397** repositórios no foco (de 2356 com 20 mil+ estrelas) · com explicação completa: 397/397

**Foco:** IA para construir e entregar software melhor: agentes, skills, agentes de código, MCP, LLMs, RAG e ferramentas de IA para arquitetura, engenharia, design, frontend, backend, banco de dados, segurança, testes e DevOps.

**Por área:** [Arquitetura de software](areas/arquitetura-de-software.md) · [Engenharia e produtividade](areas/engenharia-e-produtividade.md) · [Design e UI/UX](areas/design-e-ui-ux.md) · [Frontend](areas/frontend.md) · [Backend e APIs](areas/backend-e-apis.md) · [Banco de dados e dados](areas/banco-de-dados-e-dados.md) · [Segurança e cibersegurança](areas/seguranca-e-ciberseguranca.md) · [Testes e QA](areas/testes-e-qa.md) · [DevOps e infraestrutura](areas/devops-e-infraestrutura.md)

## Categorias

- [Agentes de código](#agentes-de-código) (26)
- [Skills e configurações para agentes](#skills-e-configurações-para-agentes) (47)
- [Frameworks de agentes e orquestração](#frameworks-de-agentes-e-orquestração) (38)
- [Plataformas de IA e automação](#plataformas-de-ia-e-automação) (27)
- [MCP, ferramentas e integrações](#mcp-ferramentas-e-integrações) (26)
- [Memória, contexto e economia de tokens](#memória-contexto-e-economia-de-tokens) (16)
- [Conhecimento do código e diagramas](#conhecimento-do-código-e-diagramas) (11)
- [RAG e processamento de documentos](#rag-e-processamento-de-documentos) (43)
- [Modelos, inferência e gateways](#modelos-inferência-e-gateways) (37)
- [Treino e frameworks de ML](#treino-e-frameworks-de-ml) (29)
- [Design e interfaces com IA](#design-e-interfaces-com-ia) (21)
- [Segurança com IA](#segurança-com-ia) (15)
- [Gestão de agentes e produtividade](#gestão-de-agentes-e-produtividade) (21)
- [Aprendizado de IA](#aprendizado-de-ia) (38)
- [Outros](#outros) (2)

## Agentes de código

**[anomalyco/opencode](https://github.com/anomalyco/opencode)** · ⭐ 238,4 mil · Rust · MIT

- **O que é:** Agente de programação open source.
- **Por que importa:** Agente de código open source que funciona com vários provedores de modelo; evita ficar preso a um fornecedor.
- **Áreas:** **Engenharia e produtividade** (alta) — Usar o mesmo fluxo de agente de código trocando entre modelos pagos e locais

**[anthropics/claude-code](https://github.com/anthropics/claude-code)** · ⭐ 161,2 mil · TypeScript

- **O que é:** Claude Code: ferramenta de programação com agente que roda no terminal, entende seu código e executa tarefas, explica código e cuida do Git em linguagem natural.
- **Por que importa:** Agente de código no terminal que lê o projeto inteiro, edita arquivos, roda testes e cuida do Git; acelera features, refatorações e correções com supervisão humana.
- **Áreas:** **Engenharia e produtividade** (alta) — Implementar features e refatorações em vários arquivos de uma vez, com plano e revisão; **Backend e APIs** (alta) — Criar endpoints, migrations e testes a partir de uma descrição da regra de negócio; **Testes e QA** (média) — Gerar e rodar testes automatizados e corrigir os que falham

**[openai/codex](https://github.com/openai/codex)** · ⭐ 140,9 mil · Rust · Apache-2.0

- **O que é:** Agente de programação leve que roda no terminal (OpenAI Codex).
- **Por que importa:** Agente de código leve da OpenAI para o terminal; boa alternativa ou complemento ao Claude Code para tarefas de implementação e revisão.
- **Áreas:** **Engenharia e produtividade** (alta) — Delegar tarefas de código pelo terminal e revisar as mudanças propostas; **Backend e APIs** (média) — Gerar código de serviços e scripts com base no repositório existente

**[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)** · ⭐ 110,5 mil · TypeScript · Apache-2.0

- **O que é:** Agente de IA open source que leva o Gemini para o seu terminal.
- **Por que importa:** Agente open source do Gemini no terminal, com contexto grande; útil para analisar bases de código extensas e automatizar tarefas de desenvolvimento.
- **Áreas:** **Engenharia e produtividade** (alta) — Analisar um repositório grande e propor mudanças pelo terminal; **Arquitetura de software** (média) — Ler a base inteira para mapear módulos e dependências antes de uma refatoração

**[OpenHands/OpenHands](https://github.com/OpenHands/OpenHands)** · ⭐ 96,8 mil · TypeScript · MIT

- **O que é:** OpenHands: desenvolvimento de software com agentes de IA.
- **Por que importa:** Plataforma open source de desenvolvimento com agentes que executam tarefas completas em sandbox; referência para automatizar issues e PRs.
- **Áreas:** **Engenharia e produtividade** (alta) — Atribuir issues simples a um agente que abre o PR em ambiente isolado; **DevOps e infraestrutura** (média) — Rodar agentes de manutenção em sandbox dentro da sua infraestrutura

**[cline/cline](https://github.com/cline/cline)** · ⭐ 72,5 mil · TypeScript · Apache-2.0

- **O que é:** Agente de código autônomo, disponível como SDK, extensão de IDE ou CLI.
- **Por que importa:** Agente autônomo dentro do VS Code (também SDK e CLI) que planeja, edita e executa comandos com aprovação passo a passo.
- **Áreas:** **Engenharia e produtividade** (alta) — Programar com um agente dentro da IDE aprovando cada edição e comando; **Frontend** (média) — Criar e ajustar componentes de interface direto no editor

**[openinterpreter/openinterpreter](https://github.com/openinterpreter/openinterpreter)** · ⭐ 69,2 mil · Rust · Apache-2.0

- **O que é:** Agente de código para modelos abertos.
- **Por que importa:** Agente de código para modelos abertos que executa código localmente; útil para automações e análises sem depender de API paga.
- **Áreas:** **Engenharia e produtividade** (média) — Automatizar tarefas locais e scripts com modelos abertos; **Banco de dados e dados** (média) — Explorar e transformar arquivos de dados localmente conversando com o agente

**[warpdotdev/warp](https://github.com/warpdotdev/warp)** · ⭐ 66,5 mil · Rust · AGPL-3.0

- **O que é:** Warp: ambiente de desenvolvimento com agentes, nascido do terminal.
- **Por que importa:** Terminal moderno com agentes integrados; reúne comandos, IA e fluxos de trabalho do time num só lugar.
- **Áreas:** **Engenharia e produtividade** (média) — Executar e explicar comandos com ajuda de IA no dia a dia; **DevOps e infraestrutura** (média) — Padronizar fluxos de comandos de deploy e diagnóstico para o time

**[alibaba/open-code-review](https://github.com/alibaba/open-code-review)** · ⭐ 62,5 mil · Go · Apache-2.0

- **O que é:** Ferramenta de revisão de código do Alibaba que combina regras determinísticas e agente LLM, com comentários por linha.
- **Por que importa:** Revisão de código do Alibaba que combina regras determinísticas e agente LLM, com comentários por linha (NPE, XSS, SQL injection, concorrência).
- **Áreas:** **Engenharia e produtividade** (alta) — Automatizar revisão de PRs com comentários por linha; **Segurança e cibersegurança** (alta) — Detectar XSS, SQL injection e falhas comuns antes do merge; **Testes e QA** (média) — Reduzir bugs que chegam ao QA

**[Aider-AI/aider](https://github.com/Aider-AI/aider)** · ⭐ 50,7 mil · Python · Apache-2.0

- **O que é:** aider: programação em par com IA no terminal.
- **Por que importa:** Programação em par com IA no terminal, integrada ao Git (cada mudança vira commit); muito bom para mudanças incrementais e rastreáveis.
- **Áreas:** **Engenharia e produtividade** (alta) — Fazer mudanças pequenas e rastreáveis com commits automáticos por alteração

**[can1357/oh-my-pi](https://github.com/can1357/oh-my-pi)** · ⭐ 42,3 mil · TypeScript · MIT

- **O que é:** Agente de código de terminal com recursos de IDE integrados, vários provedores de modelos e MCP, da Stencil Labs.
- **Por que importa:** Opção aberta e multiprovedor para quem quer um agente de terminal com mais contexto da IDE ao editar código.
- **Áreas:** **Engenharia e produtividade** (alta) — Usar como agente de código no terminal com o provedor de modelos de preferência
- ⚠️ Projeto recente.

**[codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale)** · ⭐ 41,3 mil · Rust · MIT

- **O que é:** Agente de código open source em Rust para terminal, web e desktop, com qualquer modelo, frotas multiagente, MCP, plugins e sandbox do sistema.
- **Por que importa:** Alternativa aberta e independente de fornecedor aos agentes de código comerciais, com isolamento em sandbox e registro de cada sessão.
- **Áreas:** **Engenharia e produtividade** (alta) — Delegar tarefas de código no terminal usando o modelo que o time já contrata ou um modelo local
- ⚠️ Projeto recente.

**[continuedev/continue](https://github.com/continuedev/continue)** · ⭐ 36,8 mil · TypeScript · Apache-2.0

- **O que é:** Agente de código open source para IDE (VS Code e JetBrains) e linha de comando, compatível com qualquer modelo.
- **Por que importa:** Opção aberta e configurável para ter assistente e agente de código na IDE com modelos próprios ou locais.
- **Áreas:** **Engenharia e produtividade** (alta) — Usar um agente de código na IDE com o modelo que a empresa já aprovou

**[openai/codex-plugin-cc](https://github.com/openai/codex-plugin-cc)** · ⭐ 36,3 mil · JavaScript · Apache-2.0

- **O que é:** Plugin oficial da OpenAI que permite usar o Codex de dentro do Claude Code para revisar código ou delegar tarefas.
- **Por que importa:** Facilita ter a segunda opinião de outro modelo sobre o código, sem trocar de ferramenta.
- **Áreas:** **Engenharia e produtividade** (alta) — Pedir ao Codex uma revisão das mudanças feitas no Claude Code antes do commit; **Testes e QA** (média) — Usar a revisão cruzada entre modelos para pegar bugs antes do PR

**[TabbyML/tabby](https://github.com/TabbyML/tabby)** · ⭐ 33,9 mil · Rust · outra

- **O que é:** Assistente de código com IA self-hosted, alternativa ao GitHub Copilot que roda na infraestrutura da empresa.
- **Por que importa:** Permite ter autocompletar e chat de código sem enviar o código para fora, usando modelos próprios.
- **Áreas:** **Engenharia e produtividade** (média) — Oferecer autocompletar de código com IA mantendo o código na infraestrutura interna; **DevOps e infraestrutura** (média) — Hospedar o servidor do assistente em GPU própria
- ⚠️ Sem commits desde junho de 2026 e licença mista; confira a manutenção e os termos.

**[Pythagora-io/gpt-pilot](https://github.com/Pythagora-io/gpt-pilot)** · ⭐ 33,6 mil · Python · outra

- **O que é:** Agente de desenvolvimento que tenta construir aplicações completas passo a passo, com vários papéis de IA (arquiteto, desenvolvedor, revisor) e um humano supervisionando.
- **Por que importa:** Mostra como orquestrar vários papéis de IA para escrever um app inteiro; hoje serve mais como referência de arquitetura de agentes do que como ferramenta do dia a dia.
- **Áreas:** **Engenharia e produtividade** (média) — Gerar protótipos de apps pequenos com supervisão humana a cada etapa; **Arquitetura de software** (média) — Estudar a divisão em agentes especializados para desenhar seu próprio fluxo de geração de código
- ⚠️ Atividade reduzida desde meados de 2026; licença não padrão — verifique os termos antes de uso comercial.

**[cursor/cursor](https://github.com/cursor/cursor)** · ⭐ 33,4 mil

- **O que é:** Repositório público do Cursor, editor de código com IA, usado para relatar bugs e pedir recursos.
- **Por que importa:** Útil para acompanhar problemas conhecidos e pedidos da comunidade do Cursor; o editor em si é proprietário.
- **Áreas:** **Engenharia e produtividade** (média) — Consultar as issues antes de reportar um problema ou para ver se um bug já tem solução
- ⚠️ Não contém o código-fonte: o Cursor é software proprietário e este repositório serve só para issues.

**[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)** · ⭐ 31,7 mil · TypeScript · Apache-2.0

- **O que é:** Agente de programação open source que roda no terminal, da equipe Qwen (Alibaba), derivado do Gemini CLI e otimizado para os modelos Qwen-Coder.
- **Por que importa:** Alternativa open source de agente de terminal que funciona bem com os modelos Qwen abertos e também com outras APIs compatíveis.
- **Áreas:** **Engenharia e produtividade** (alta) — Delegar refatorações, correções e explicações de código pelo terminal; **Testes e QA** (média) — Pedir ao agente para escrever e rodar testes do projeto

**[charmbracelet/crush](https://github.com/charmbracelet/crush)** · ⭐ 29,9 mil · Go · outra

- **O que é:** Agente de programação para o terminal, da Charm, com interface caprichada, suporte a vários modelos e integração com LSP e MCP.
- **Por que importa:** Alternativa de agente de terminal que funciona com vários provedores (inclusive modelos locais) e usa LSP para entender melhor o código.
- **Áreas:** **Engenharia e produtividade** (alta) — Usar como agente de código no terminal com o modelo que preferir
- ⚠️ Licença FSL (código-fonte disponível, que vira MIT depois de dois anos); verifique antes de uso comercial concorrente.

**[voideditor/void](https://github.com/voideditor/void)** · ⭐ 28,7 mil · JavaScript · MIT

- **O que é:** Void é um editor de código open source, fork do VS Code, pensado como alternativa ao Cursor: traz agente de código, chat, autocompletar e edição com IA direto no editor.
- **Por que importa:** Permite usar IA no editor com qualquer provedor (OpenAI, Claude, Gemini) ou com modelos locais via Ollama, mandando as requisições direto ao modelo sem passar por um servidor intermediário. Vale para quem quer a experiência de um IDE com IA sem prender o código a um serviço fechado.
- **Áreas:** **Engenharia e produtividade** (alta) — Usar o modo agente para editar vários arquivos, refatorar e gerar código a partir de instruções, revisando as mudanças antes de aceitar; **Frontend** (média) — Pedir componentes e ajustes de interface no próprio editor, aproveitando as extensões do VS Code que o time já usa; **Segurança e cibersegurança** (média) — Rodar o assistente com modelos locais quando o código não pode sair da máquina ou da rede da empresa
- ⚠️ A equipe chegou a anunciar pausa no desenvolvimento do IDE em 2025; confira a atividade recente e as releases antes de adotar como editor principal.

**[xai-org/grok-build](https://github.com/xai-org/grok-build)** · ⭐ 28,5 mil · Rust · Apache-2.0

- **O que é:** Harness e interface de terminal (TUI) do agente de código da xAI: tela cheia, com suporte a mouse e extensível.
- **Por que importa:** Mais uma opção de agente de código no terminal, interessante para quem usa os modelos Grok.
- **Áreas:** **Engenharia e produtividade** (média) — Usar como agente de código no terminal com os modelos Grok
- ⚠️ Lançado em julho de 2026, com crescimento de estrelas muito rápido e sem commits desde setembro; avalie a maturidade.

**[Kilo-Org/kilocode](https://github.com/Kilo-Org/kilocode)** · ⭐ 28,5 mil · TypeScript · MIT

- **O que é:** Plataforma de engenharia com agentes: agente de código open source para VS Code, JetBrains e CLI, com acesso a centenas de modelos.
- **Por que importa:** Alternativa open source ao Cursor e ao Copilot dentro da IDE, com modos (arquiteto, código, depuração) e liberdade para escolher o modelo.
- **Áreas:** **Engenharia e produtividade** (alta) — Usar na IDE para gerar, refatorar e depurar código com o modelo preferido; **Arquitetura de software** (média) — Usar o modo arquiteto para planejar mudanças antes de implementar

**[1jehuang/jcode](https://github.com/1jehuang/jcode)** · ⭐ 24,3 mil · Rust · MIT

- **O que é:** Jcode: harness de agente de código de alto desempenho escrito em Rust, feito para fluxos pesados com vários agentes.
- **Por que importa:** Alternativa leve e rápida para rodar vários agentes de código em paralelo, com suporte a MCP.
- **Áreas:** **Engenharia e produtividade** (média) — Rodar vários agentes de código em paralelo no terminal para tarefas independentes
- ⚠️ Projeto recente (jan/2026); confira a maturidade antes de adotar no time.

**[PrimeIntellect-ai/prime-agent](https://github.com/PrimeIntellect-ai/prime-agent)** · ⭐ 23,4 mil · Rust · outra

- **O que é:** Prime Agent: agente da Prime Intellect que se aprimora sozinho, para fluxos de programação e tarefas autônomas longas.
- **Por que importa:** Aposta em agentes que melhoram com o próprio uso em tarefas longas de código; vale acompanhar como alternativa aos agentes comerciais.
- **Áreas:** **Engenharia e produtividade** (média) — Testar em tarefas longas de programação e comparar com o agente de código atual do time
- ⚠️ Projeto recente (mai/2026) com licença não padrão; confira os termos.

**[dyad-sh/dyad](https://github.com/dyad-sh/dyad)** · ⭐ 22,8 mil · TypeScript · outra

- **O que é:** Dyad: construtor de apps com IA, local e open source, alternativa a v0, Lovable, Replit e Bolt, que funciona com o modelo de sua escolha.
- **Por que importa:** Permite gerar e iterar apps completos por chat sem depender de uma plataforma na nuvem, com o código na sua máquina.
- **Áreas:** **Frontend** (alta) — Prototipar apps web completos por chat e exportar o código para o repositório; **Engenharia e produtividade** (média) — Validar ideias de produto rapidamente com o modelo e a chave de API que você já usa
- ⚠️ Parte do código (recursos Pro) usa licença que não é open source.

**[SWE-agent/SWE-agent](https://github.com/SWE-agent/SWE-agent)** · ⭐ 21,1 mil · Python · MIT

- **O que é:** SWE-agent: recebe uma issue do GitHub e tenta corrigi-la automaticamente com o modelo de sua escolha.
- **Por que importa:** Referência acadêmica de agente de código, útil para entender e testar a correção automática de issues em repositórios reais.
- **Áreas:** **Engenharia e produtividade** (média) — Experimentar a correção automática de issues simples em um repositório de teste; **Testes e QA** (média) — Usar o agente para reproduzir bugs relatados e propor correções validadas por testes
- ⚠️ Projeto acadêmico; a mesma equipe mantém o mini-swe-agent, versão mais enxuta.


## Skills e configurações para agentes

**[mattpocock/skills](https://github.com/mattpocock/skills)** · ⭐ 363,9 mil · Shell · MIT

- **O que é:** Coleção de skills para agentes de IA voltadas a engenheiros, tiradas do diretório .agents do autor.
- **Por que importa:** Skills práticas de um engenheiro experiente para agentes de código; bons exemplos de como ensinar o agente a seguir boas práticas.
- **Áreas:** **Engenharia e produtividade** (alta) — Adotar skills prontas de engenharia e adaptá-las ao padrão do projeto; **Frontend** (média) — Melhorar o código TypeScript gerado pelo agente

**[obra/superpowers](https://github.com/obra/superpowers)** · ⭐ 346,7 mil · Shell · MIT

- **O que é:** Framework de skills para agentes de IA e metodologia de desenvolvimento de software.
- **Por que importa:** Conjunto de skills e metodologia que faz o agente trabalhar com brainstorming, plano, TDD e revisão; melhora a qualidade das entregas com IA.
- **Áreas:** **Engenharia e produtividade** (alta) — Dar ao agente um processo disciplinado: planejar, testar primeiro e revisar; **Testes e QA** (alta) — Forçar o agente a escrever testes antes do código (TDD)

**[affaan-m/ECC](https://github.com/affaan-m/ECC)** · ⭐ 332,8 mil · JavaScript · MIT

- **O que é:** Sistema para otimizar o desempenho de agentes de código (Claude Code, Codex, Cursor etc.) com skills, memória, segurança e desenvolvimento guiado por pesquisa.
- **Por que importa:** Sistema completo de skills, memória, segurança e regras para agentes de código; acelera a configuração de um ambiente de agente robusto.
- **Áreas:** **Engenharia e produtividade** (alta) — Montar rapidamente uma configuração madura de agente para o time; **Segurança e cibersegurança** (média) — Reaproveitar regras de segurança para limitar o que o agente pode fazer
- ⚠️ Projeto recente e grande; adote por partes.

**[multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)** · ⭐ 244,4 mil

- **O que é:** Arquivo CLAUDE.md único para melhorar o comportamento do Claude Code, baseado nas observações de Andrej Karpathy sobre erros comuns de LLMs ao programar.
- **Por que importa:** Um único CLAUDE.md com regras contra os erros mais comuns de LLMs ao programar; ganho rápido de qualidade com custo zero.
- **Áreas:** **Engenharia e produtividade** (alta) — Copiar e adaptar o CLAUDE.md para reduzir erros do agente no projeto

**[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)** · ⭐ 223,4 mil · JavaScript · MIT

- **O que é:** Faz o agente de IA pensar como o dev sênior mais preguiçoso da sala: o melhor código é o que você não escreveu.
- **Por que importa:** Skill que empurra o agente a escrever menos código e preferir soluções simples; combate excesso de complexidade gerada por IA.
- **Áreas:** **Engenharia e produtividade** (alta) — Evitar que o agente crie abstrações e código desnecessários; **Arquitetura de software** (média) — Manter a arquitetura enxuta em projetos feitos com IA

**[anthropics/skills](https://github.com/anthropics/skills)** · ⭐ 214,1 mil · Python

- **O que é:** Repositório público de Agent Skills da Anthropic.
- **Por que importa:** Repositório oficial de Agent Skills da Anthropic: exemplos e padrão de como empacotar instruções e scripts para agentes; base para criar as suas.
- **Áreas:** **Engenharia e produtividade** (alta) — Usar como modelo para criar skills próprias do time (padrões de código, revisão, deploy); **Arquitetura de software** (média) — Documentar decisões e padrões de arquitetura como skills reutilizáveis pelo agente

**[f/prompts.chat](https://github.com/f/prompts.chat)** · ⭐ 181,9 mil · MDX · outra

- **O que é:** Antigo Awesome ChatGPT Prompts: compartilhe, descubra e organize prompts da comunidade; pode ser auto-hospedado.
- **Por que importa:** Coleção comunitária de prompts (antigo Awesome ChatGPT Prompts), auto-hospedável para o time.
- **Áreas:** **Engenharia e produtividade** (média) — Montar uma biblioteca interna de prompts reutilizáveis

**[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** · ⭐ 179,4 mil · Shell · MIT

- **O que é:** Agência de IA completa: agentes especializados (frontend, comunidade, revisão etc.) com personalidade, processos e entregas definidos.
- **Por que importa:** Coleção de agentes especializados (frontend, backend, QA, produto etc.) com personalidade e processos definidos; pronto para montar um 'time' de IA.
- **Áreas:** **Engenharia e produtividade** (média) — Usar papéis prontos (revisor, QA, arquiteto) como subagentes; **Testes e QA** (média) — Ter um agente revisor/testador dedicado para cada entrega

**[github/spec-kit](https://github.com/github/spec-kit)** · ⭐ 157,8 mil · Python · MIT

- **O que é:** Kit para começar com desenvolvimento guiado por especificação (SDD) ou outro processo.
- **Por que importa:** Kit do GitHub para desenvolvimento guiado por especificação: você escreve a spec, o agente planeja e implementa; reduz ambiguidade nas entregas com IA.
- **Áreas:** **Arquitetura de software** (alta) — Transformar requisitos em especificação e plano técnico antes do código; **Engenharia e produtividade** (alta) — Padronizar como o time pede features aos agentes

**[garrytan/gstack](https://github.com/garrytan/gstack)** · ⭐ 146,7 mil · TypeScript · MIT

- **O que é:** Configuração do Claude Code usada por Garry Tan: 23 ferramentas que atuam como CEO, designer, gerente de engenharia, release, documentação e QA.
- **Por que importa:** Configuração opinativa do Claude Code com ferramentas que fazem papel de designer, gerente de engenharia, QA e release; mostra como cobrir o ciclo todo com agentes.
- **Áreas:** **Engenharia e produtividade** (média) — Inspirar um fluxo completo de entrega com papéis definidos para o agente; **Testes e QA** (média) — Adicionar uma etapa automática de QA antes do release

**[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)** · ⭐ 127,8 mil · JavaScript · MIT

- **O que é:** Skills de engenharia de nível produção para agentes de programação com IA.
- **Por que importa:** Skills de engenharia em nível de produção para agentes de código (performance, acessibilidade, qualidade).
- **Áreas:** **Engenharia e produtividade** (alta) — Aplicar boas práticas de produção no código gerado por agentes; **Frontend** (média) — Revisar performance e acessibilidade de páginas com ajuda do agente

**[Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec)** · ⭐ 78,2 mil · TypeScript · MIT

- **O que é:** Desenvolvimento guiado por especificação (SDD) para assistentes de código com IA.
- **Por que importa:** Desenvolvimento guiado por especificação para assistentes de código; mantém specs e mudanças versionadas junto do código.
- **Áreas:** **Arquitetura de software** (alta) — Registrar e evoluir especificações do sistema junto com o código; **Engenharia e produtividade** (média) — Revisar mudanças de comportamento antes de o agente implementar

**[shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)** · ⭐ 77,4 mil · HTML · MIT

- **O que é:** Boas práticas para usar o Claude Code, do "vibe coding" à engenharia com agentes.
- **Por que importa:** Boas práticas para sair do 'vibe coding' e usar o Claude Code de forma profissional e previsível.
- **Áreas:** **Engenharia e produtividade** (alta) — Treinar o time em um uso disciplinado de agentes de código

**[code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent)** · ⭐ 71,7 mil · TypeScript · outra

- **O que é:** Extensão para agentes de código que ativa fluxos avançados com uma palavra-chave no prompt.
- **Por que importa:** Extensão para agentes de código com fluxos avançados acionados por palavra-chave; útil para quem quer orquestrar subagentes sem montar tudo do zero.
- **Áreas:** **Engenharia e produtividade** (média) — Ativar fluxos de orquestração prontos no agente de código
- ⚠️ Projeto recente; teste antes de padronizar no time.

**[emilkowalski/skills](https://github.com/emilkowalski/skills)** · ⭐ 69,8 mil · Markdown · MIT

- **O que é:** Skills para designers e engenheiros.
- **Por que importa:** Skills para designers e engenheiros, de um autor conhecido por componentes de UI bem acabados; melhora a qualidade visual do que o agente gera.
- **Áreas:** **Design e UI/UX** (alta) — Ensinar o agente a seguir detalhes de interação e acabamento visual; **Frontend** (alta) — Gerar componentes com animações e microinterações de qualidade

**[ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd)** · ⭐ 68,4 mil · Python · MIT

- **O que é:** Skill que impede o agente de código de esconder a resposta: saídas diretas e fáceis de ler.
- **Por que importa:** Skill que obriga o agente a responder de forma direta, com a resposta primeiro; reduz tempo de leitura e retrabalho.
- **Áreas:** **Engenharia e produtividade** (média) — Deixar as respostas do agente mais objetivas no dia a dia

**[bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD)** · ⭐ 57,6 mil · Python · outra

- **O que é:** Método BMAD: desenvolvimento ágil guiado por agentes de IA.
- **Por que importa:** Método ágil guiado por agentes de IA, com papéis (analista, PM, arquiteto, dev, QA) e artefatos definidos; estrutura projetos inteiros feitos com IA.
- **Áreas:** **Arquitetura de software** (alta) — Gerar PRD e documento de arquitetura antes de o agente codar; **Engenharia e produtividade** (alta) — Organizar o desenvolvimento com IA em fases e papéis claros; **Testes e QA** (média) — Incluir o papel de QA no fluxo dos agentes

**[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** · ⭐ 56,2 mil · Python · MIT

- **O que é:** Mais de 3.000 skills reutilizáveis para agentes de IA, com catálogo local, CLI, MCP e plugins.
- **Por que importa:** Milhares de skills reutilizáveis com catálogo local, CLI e MCP; útil para encontrar e instalar skills por tarefa.
- **Áreas:** **Engenharia e produtividade** (média) — Buscar e instalar skills prontas por tipo de tarefa
- ⚠️ Qualidade varia entre as skills; revise antes de usar.

**[anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official)** · ⭐ 51,1 mil · Python · Apache-2.0

- **O que é:** Diretório oficial, mantido pela Anthropic, de plugins de alta qualidade para o Claude Code.
- **Por que importa:** Fonte confiável de plugins (skills, comandos, agentes e MCP) para estender o Claude Code sem depender de repositórios de terceiros sem curadoria.
- **Áreas:** **Engenharia e produtividade** (alta) — Instalar plugins oficiais para revisão, testes e integrações no Claude Code

**[vercel-labs/skills](https://github.com/vercel-labs/skills)** · ⭐ 46 mil · TypeScript · MIT

- **O que é:** Ferramenta de linha de comando da Vercel (npx skills) para instalar e gerenciar skills abertas de agentes.
- **Por que importa:** Simplifica adicionar e atualizar skills em vários agentes de código com um comando, em vez de copiar pastas manualmente.
- **Áreas:** **Engenharia e produtividade** (alta) — Instalar e atualizar as skills do time nos agentes de código com um único comando
- ⚠️ Projeto recente.

**[danielmiessler/Fabric](https://github.com/danielmiessler/Fabric)** · ⭐ 45,1 mil · Go · MIT

- **O que é:** Framework open source com uma coleção colaborativa de prompts prontos (os padrões) para resolver tarefas específicas com IA pela linha de comando.
- **Por que importa:** Reaproveita prompts testados pela comunidade para resumir, extrair e analisar conteúdo, e se encaixa bem em scripts e pipes do terminal.
- **Áreas:** **Engenharia e produtividade** (média) — Encadear padrões prontos em scripts de terminal para resumir documentos, logs ou discussões técnicas

**[linshenkx/prompt-optimizer](https://github.com/linshenkx/prompt-optimizer)** · ⭐ 44,4 mil · TypeScript · outra

- **O que é:** Ferramenta para escrever e otimizar prompts de IA, comparando o resultado antes e depois da otimização.
- **Por que importa:** Ajuda a melhorar prompts de sistema e de produto de forma iterativa, testando versões lado a lado antes de colocá-las em produção.
- **Áreas:** **Engenharia e produtividade** (média) — Refinar prompts de sistema de agentes e de funcionalidades com IA antes de publicar
- ⚠️ Licença não padrão; confira os termos antes de uso comercial.

**[wshobson/agents](https://github.com/wshobson/agents)** · ⭐ 44,3 mil · Python · MIT

- **O que é:** Coleção de plugins, agentes, skills e comandos para Claude Code, Codex CLI, Cursor, OpenCode, Copilot e outros, escritos uma vez em Markdown e adaptados a cada ferramenta.
- **Por que importa:** Dá ao time agentes especialistas prontos (backend, segurança, testes, infraestrutura) e mantém a mesma configuração funcionando em vários agentes de código.
- **Áreas:** **Engenharia e produtividade** (alta) — Instalar agentes especialistas prontos e padronizá-los entre Claude Code, Codex e Cursor; **Arquitetura de software** (média) — Usar os agentes de arquitetura para revisar desenhos e decisões técnicas; **Testes e QA** (média) — Acionar os agentes de testes para gerar e revisar testes automatizados

**[github/awesome-copilot](https://github.com/github/awesome-copilot)** · ⭐ 42,6 mil · JavaScript · MIT

- **O que é:** Coleção comunitária de instruções, agentes, skills e configurações para tirar mais proveito do GitHub Copilot.
- **Por que importa:** Atalho para configurar o Copilot com instruções e agentes por linguagem e framework, mantido sob a organização do GitHub.
- **Áreas:** **Engenharia e produtividade** (alta) — Copiar instruções e agentes personalizados para o repositório e padronizar o Copilot no time
- ⚠️ Conteúdo da comunidade; a qualidade varia entre os itens.

**[Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode)** · ⭐ 41,5 mil · JavaScript · outra

- **O que é:** Camada de orquestração multiagente para o Claude Code, pensada para times, com agentes especializados trabalhando em paralelo.
- **Por que importa:** Divide tarefas grandes entre vários agentes do Claude Code ao mesmo tempo, acelerando entregas que hoje ficam presas numa única sessão.
- **Áreas:** **Engenharia e produtividade** (alta) — Paralelizar implementação, revisão e testes entre agentes especializados no Claude Code
- ⚠️ Projeto recente; teste antes de padronizar no time.

**[virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill)** · ⭐ 41,5 mil · Python · MIT

- **O que é:** Transforma o PDF de um livro técnico em uma skill do Claude Code para estudar, consultar e aplicar o conteúdo durante o trabalho.
- **Por que importa:** Leva o conhecimento dos livros de referência da equipe para dentro do agente, que passa a consultar e aplicar as práticas na hora de programar.
- **Áreas:** **Engenharia e produtividade** (média) — Converter um livro de referência que o time já usa em skill para o agente consultar; **Arquitetura de software** (média) — Transformar livros de arquitetura em skills que o agente usa ao revisar decisões
- ⚠️ Projeto muito recente com crescimento rápido; respeite os direitos autorais dos livros convertidos.

**[PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules)** · ⭐ 41,3 mil · JavaScript · CC0-1.0

- **O que é:** Coleção de arquivos de regras (.cursorrules) para personalizar o comportamento da IA do editor Cursor por linguagem e framework.
- **Por que importa:** Ponto de partida para escrever regras de projeto que guiam a IA nas convenções da sua stack.
- **Áreas:** **Engenharia e produtividade** (média) — Adaptar uma regra pronta da sua stack como base das instruções do projeto
- ⚠️ Coleção da comunidade com qualidade variável; o formato .cursorrules foi substituído pelas regras em .cursor/rules.

**[vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)** · ⭐ 36,6 mil · JavaScript

- **O que é:** Coleção oficial de skills para agentes da Vercel.
- **Por que importa:** Traz boas práticas da Vercel, como as de React e Next.js, empacotadas para o agente seguir ao escrever código.
- **Áreas:** **Frontend** (alta) — Instalar as skills para o agente seguir boas práticas de React e Next.js
- ⚠️ Sem licença declarada no GitHub.

**[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)** · ⭐ 35,4 mil · Python · MIT

- **O que é:** Registro e CLI open source de componentes para o Claude Code: agentes, comandos, skills, hooks, MCPs e configurações.
- **Por que importa:** Instala com um comando componentes prontos para o Claude Code, economizando tempo de configuração.
- **Áreas:** **Engenharia e produtividade** (alta) — Instalar agentes, comandos e hooks prontos no projeto com um comando
- ⚠️ Componentes da comunidade; revise antes de instalar.

**[cursor/plugins](https://github.com/cursor/plugins)** · ⭐ 34,1 mil · TypeScript

- **O que é:** Especificação do formato de plugins do Cursor e a coleção de plugins oficiais do editor.
- **Por que importa:** Mostra como empacotar e distribuir extensões de IA para o Cursor; útil para padronizar as configurações do time ou publicar um plugin próprio.
- **Áreas:** **Engenharia e produtividade** (média) — Usar os plugins oficiais como modelo para empacotar as configurações de IA do time no Cursor
- ⚠️ Sem licença declarada no GitHub; confira os termos antes de reutilizar o código.

**[Yeachan-Heo/oh-my-codex](https://github.com/Yeachan-Heo/oh-my-codex)** · ⭐ 34 mil · TypeScript · MIT

- **O que é:** Complemento para o Codex CLI que adiciona hooks, times de agentes, HUDs e outros recursos.
- **Por que importa:** Estende o Codex com orquestração e automações que ele não traz nativamente.
- **Áreas:** **Engenharia e produtividade** (média) — Adicionar hooks e times de agentes ao fluxo de trabalho com o Codex
- ⚠️ Projeto recente; teste antes de padronizar no time.

**[GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance)** · ⭐ 32,2 mil · Apache-2.0

- **O que é:** Orientações do time do Chrome para manter os agentes de código atualizados com as boas práticas mais recentes da web.
- **Por que importa:** Evita que o agente gere código web com padrões ultrapassados, trazendo recomendações atuais de APIs da plataforma, desempenho e acessibilidade.
- **Áreas:** **Frontend** (alta) — Adicionar ao contexto do agente para gerar HTML, CSS e JavaScript com APIs modernas da web

**[alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills)** · ⭐ 31,8 mil · Python · MIT

- **O que é:** Coleção com mais de 400 skills, 120 agentes, comandos e plugins para Claude Code, Codex, Gemini CLI, Cursor e outros agentes, cobrindo engenharia, marketing, produto e mais.
- **Por que importa:** Atalho para encontrar skills prontas e adaptá-las ao seu fluxo, em vez de escrever tudo do zero.
- **Áreas:** **Engenharia e produtividade** (alta) — Instalar skills de engenharia (revisão, testes, documentação) no agente de código; **Arquitetura de software** (média) — Usar as skills de arquitetura e revisão como ponto de partida para os padrões do time
- ⚠️ Coleção muito ampla mantida por um único autor; revise cada skill antes de instalar.

**[openai/skills](https://github.com/openai/skills)** · ⭐ 30,9 mil · Python

- **O que é:** Catálogo oficial de skills para o Codex, da OpenAI.
- **Por que importa:** Skills prontas e mantidas pela OpenAI para ensinar ao Codex fluxos específicos, que também servem de exemplo para escrever as suas.
- **Áreas:** **Engenharia e produtividade** (alta) — Instalar skills no Codex para padronizar tarefas recorrentes do time
- ⚠️ Sem licença declarada no repositório; verifique antes de redistribuir.

**[OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files)** · ⭐ 28,9 mil · Python · MIT

- **O que é:** Skill de planejamento persistente em arquivos para agentes de código e tarefas longas: planos em Markdown à prova de falhas, recuperação após /clear e compactação e reinjeção do plano a cada turno.
- **Por que importa:** Mantém o agente no rumo em tarefas longas, mesmo depois da compactação do contexto, reduzindo retrabalho e desvios.
- **Áreas:** **Engenharia e produtividade** (alta) — Instalar no Claude Code ou no Codex para tarefas de várias etapas que precisam de um plano persistente
- ⚠️ Projeto de 2026 com crescimento de estrelas muito rápido.

**[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** · ⭐ 28,8 mil · Python · Apache-2.0

- **O que é:** Plugin open source do Google para projetar e revisar software com agentes de código, como Claude Code, Codex e Antigravity.
- **Por que importa:** Leva ao agente um fluxo estruturado de desenho e revisão de software, para que ele planeje antes de codar.
- **Áreas:** **Arquitetura de software** (alta) — Usar o plugin para o agente propor e revisar o desenho de uma mudança antes da implementação; **Engenharia e produtividade** (média) — Padronizar revisões de código feitas por agentes no time
- ⚠️ Projeto muito novo (set/2026); avalie a maturidade antes de adotar.

**[agentskills/agentskills](https://github.com/agentskills/agentskills)** · ⭐ 28,6 mil · Python · Apache-2.0

- **O que é:** Especificação e documentação do padrão aberto Agent Skills (pastas com SKILL.md, scripts e recursos que os agentes carregam sob demanda).
- **Por que importa:** Referência oficial do formato de skills adotado pelo Claude, pelo Codex e por outros agentes, útil para escrever skills portáveis.
- **Áreas:** **Engenharia e produtividade** (alta) — Seguir a especificação para criar skills do time que funcionem em vários agentes

**[google/skills](https://github.com/google/skills)** · ⭐ 28 mil · Python · Apache-2.0

- **O que é:** Skills oficiais do Google para agentes de IA, cobrindo produtos e tecnologias como o Google Cloud.
- **Por que importa:** Dá aos agentes de código instruções mantidas pelo próprio Google para usar seus serviços corretamente, reduzindo erros de configuração.
- **Áreas:** **DevOps e infraestrutura** (alta) — Instalar as skills no agente para criar e operar recursos do Google Cloud com as práticas recomendadas; **Backend e APIs** (média) — Orientar o agente ao integrar APIs e SDKs do Google no código

**[VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents)** · ⭐ 27,6 mil · Shell · MIT

- **O que é:** Coleção de mais de 100 subagentes especializados para Claude Code, cobrindo vários casos de uso de desenvolvimento.
- **Por que importa:** Atalho para adotar subagentes prontos (revisor, testador, especialistas por linguagem) e adaptá-los ao seu fluxo.
- **Áreas:** **Engenharia e produtividade** (alta) — Copiar subagentes de revisão, depuração e documentação para o projeto; **Testes e QA** (média) — Usar subagentes especializados em testes e QA
- ⚠️ Conteúdo da comunidade; revise cada subagente antes de usar.

**[EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin)** · ⭐ 26,6 mil · TypeScript · MIT

- **O que é:** Plugin oficial de Compound Engineering, da Every, para Claude Code, Codex, Cursor e outros, com o ciclo planejar, executar, revisar e registrar aprendizados.
- **Por que importa:** Faz cada tarefa deixar a próxima mais fácil, transformando revisões e erros em regras e conhecimento que o agente reaproveita.
- **Áreas:** **Engenharia e produtividade** (alta) — Adotar o ciclo planejar → executar → revisar → aprender com comandos prontos; **Testes e QA** (média) — Usar os agentes de revisão para checar qualidade antes do merge

**[agentsmd/agents.md](https://github.com/agentsmd/agents.md)** · ⭐ 26,3 mil · TypeScript · MIT

- **O que é:** AGENTS.md: formato aberto e simples, um arquivo na raiz do repositório, para passar instruções do projeto aos agentes de código.
- **Por que importa:** Um só arquivo com comandos de build, testes e convenções serve a vários agentes (Codex, Cursor, Copilot e outros), sem duplicar configuração.
- **Áreas:** **Engenharia e produtividade** (alta) — Criar um AGENTS.md com comandos, convenções e regras do repositório para todos os agentes do time; **Arquitetura de software** (média) — Registrar ali as decisões de arquitetura que os agentes devem respeitar

**[SuperClaude-Org/SuperClaude_Framework](https://github.com/SuperClaude-Org/SuperClaude_Framework)** · ⭐ 24 mil · Python · MIT

- **O que é:** SuperClaude: framework de configuração que amplia o Claude Code com comandos especializados, personas e metodologias de desenvolvimento.
- **Por que importa:** Dá ao Claude Code um conjunto pronto de comandos e modos de trabalho (planejar, revisar, testar), poupando a montagem de configurações do zero.
- **Áreas:** **Engenharia e produtividade** (alta) — Instalar os comandos e personas para padronizar o uso do Claude Code no time

**[janestreet/agent_skills](https://github.com/janestreet/agent_skills)** · ⭐ 23,5 mil · MIT

- **O que é:** Coleção de skills para agentes de IA publicada pela Jane Street; a descrição oficial diz apenas "Agent skills" e não detalha quais habilidades estão incluídas.
- **Por que importa:** Serve de referência sobre como uma empresa de engenharia madura empacota instruções e skills para seus agentes, útil para quem está montando o próprio conjunto de skills.
- **Áreas:** **Engenharia e produtividade** (média) — Usar as skills como modelo para escrever, organizar e versionar as skills de agentes do próprio time
- ⚠️ Projeto muito novo (criado em nov/2026) com crescimento de estrelas muito rápido e descrição mínima; revise o conteúdo antes de adotar.

**[wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep)** · ⭐ 21,6 mil · Python · MIT

- **O que é:** Conjunto de skills em Markdown para pesquisa autônoma em ML: geração de ideias, automação de experimentos e ciclos de revisão entre modelos diferentes.
- **Por que importa:** Mostra como orquestrar Claude Code, Codex e outros agentes só com Markdown, sem framework; o padrão de revisão cruzada entre modelos pode ser reaproveitado em fluxos de engenharia.
- **Áreas:** **Engenharia e produtividade** (média) — Adaptar o ciclo de revisão entre modelos para que um agente revise o trabalho do outro antes do merge
- ⚠️ Projeto recente e voltado a pesquisa em ML; adapte antes de usar em entregas de software.

**[greensock/gsap-skills](https://github.com/greensock/gsap-skills)** · ⭐ 20,9 mil · MIT

- **O que é:** Skills oficiais do GSAP (GreenSock) que ensinam agentes de código a usar a biblioteca de animação corretamente, com boas práticas, padrões comuns e uso dos plugins.
- **Por que importa:** Reduz animações quebradas ou com API desatualizada quando o agente escreve código com GSAP, porque a orientação vem do próprio time da biblioteca. Útil para quem já usa GSAP em sites e interfaces e delega parte do frontend a agentes.
- **Áreas:** **Frontend** (alta) — Instalar as skills no Claude Code, Codex ou Cursor para que o agente gere timelines, ScrollTrigger e outros plugins do GSAP seguindo as práticas recomendadas; **Design e UI/UX** (média) — Transformar especificações de microinterações e animações de página em código GSAP com menos idas e vindas entre design e implementação

**[microsoft/SkillOpt](https://github.com/microsoft/SkillOpt)** · ⭐ 20,4 mil · Python · MIT

- **O que é:** Otimizador da Microsoft que treina skills em linguagem natural para agentes com LLM sem alterar o modelo: edita a skill a partir das trajetórias de execução, só aceita mudanças que passam na validação e gera um best_skill.md pronto para uso.
- **Por que importa:** Troca o ajuste manual de SKILL.md e prompts por um ciclo medido de tentativa e validação, útil quando o time já tem tarefas de exemplo para avaliar o agente.
- **Áreas:** **Engenharia e produtividade** (média) — Melhorar as skills internas do agente de código rodando o otimizador contra um conjunto de tarefas reais do time e adotar o best_skill.md gerado
- ⚠️ Projeto de pesquisa de 2026; a otimização consome muitas chamadas ao modelo e depende de um bom conjunto de validação.

**[tanweai/pua](https://github.com/tanweai/pua)** · ⭐ 20 mil · Python

- **O que é:** Skill para agentes de código (Claude Code, Codex, Cursor e outros) que usa a retórica de pressão corporativa das big techs chinesas ("seu agente está em plano de melhoria de desempenho") para que o agente não desista cedo e esgote as alternativas antes de devolver o problema.
- **Por que importa:** Ataca um problema comum dos agentes de código — desistir, culpar o ambiente ou pedir para o humano fazer na mão — com um roteiro de persistência e verificação.
- **Áreas:** **Engenharia e produtividade** (média) — Ativar a skill quando o agente travar num bug depois de algumas tentativas, para forçá-lo a ler os erros, buscar e testar hipóteses antes de parar
- ⚠️ Sem licença declarada; abordagem humorística cuja eficácia não foi comprovada, e o tom de pressão pode inflar o consumo de tokens.


## Frameworks de agentes e orquestração

**[openclaw/openclaw](https://github.com/openclaw/openclaw)** · ⭐ 397,2 mil · TypeScript · MIT

- **O que é:** Assistente pessoal de IA que roda na sua própria máquina e executa tarefas de verdade (mensagens, arquivos, automações), conversando por apps como WhatsApp e Telegram.
- **Por que importa:** Plataforma de agente pessoal auto-hospedado que executa tarefas reais e conversa por WhatsApp/Telegram; referência para automações com agentes.
- **Áreas:** **Backend e APIs** (média) — Base para um assistente que integra mensagens e sistemas internos; **Segurança e cibersegurança** (média) — Exige revisão de permissões: o agente tem acesso amplo à máquina
- ⚠️ Projeto recente e de evolução rápida; revise a segurança antes de usar com dados de clientes.

**[deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)** · ⭐ 303,5 mil · TypeScript · MIT

- **O que é:** DeepSeek Harness: ambiente para agentes de IA em que tudo é plugin.
- **Por que importa:** Ambiente de agente da DeepSeek baseado em plugins; alternativa aberta para rodar agentes com modelos DeepSeek.
- **Áreas:** **Engenharia e produtividade** (média) — Rodar agentes de código com modelos DeepSeek e plugins próprios
- ⚠️ Projeto muito recente.

**[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** · ⭐ 278,6 mil · Python · outra

- **O que é:** Agente de IA que aprende e evolui com o uso.
- **Por que importa:** Agente open source que aprende e acumula habilidades com o uso; interessante para assistentes de longo prazo.
- **Áreas:** **Engenharia e produtividade** (média) — Experimentar agentes que evoluem com o uso em tarefas recorrentes
- ⚠️ Projeto recente.

**[Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT)** · ⭐ 188,9 mil · Python · outra

- **O que é:** AutoGPT: plataforma para criar e usar agentes de IA de forma acessível.
- **Por que importa:** Plataforma pioneira de agentes autônomos, hoje com construtor visual de agentes e fluxos.
- **Áreas:** **Backend e APIs** (média) — Prototipar agentes que executam fluxos de negócio de ponta a ponta

**[langchain-ai/langchain](https://github.com/langchain-ai/langchain)** · ⭐ 151,4 mil · Python · MIT

- **O que é:** Plataforma de engenharia de agentes de IA.
- **Por que importa:** Plataforma de engenharia de agentes: integrações com modelos, ferramentas, memória e RAG; base de muitos produtos de IA.
- **Áreas:** **Backend e APIs** (alta) — Construir funcionalidades com LLM (chat, RAG, agentes) no backend; **Arquitetura de software** (média) — Padronizar integrações com vários provedores de modelo

**[earendil-works/pi](https://github.com/earendil-works/pi)** · ⭐ 131 mil · TypeScript · MIT

- **O que é:** Kit para agentes de IA: API unificada de LLMs, loop de agente, interface de terminal e agente de código.
- **Por que importa:** Kit para construir agentes: API unificada de LLMs, loop de agente e CLI de código; base enxuta para criar seu próprio agente.
- **Áreas:** **Backend e APIs** (média) — Criar um agente próprio com loop e ferramentas sob controle; **Engenharia e produtividade** (média) — Montar um agente de código customizado para o time

**[bytedance/deer-flow](https://github.com/bytedance/deer-flow)** · ⭐ 88,5 mil · Python · MIT

- **O que é:** Ambiente open source de superagente para tarefas longas de pesquisa, código e criação, com sandboxes, memória, ferramentas e subagentes.
- **Por que importa:** Superagente para tarefas longas de pesquisa e código com sandbox, memória e subagentes; referência de arquitetura de agentes complexos.
- **Áreas:** **Arquitetura de software** (média) — Estudar arquitetura de agentes com sandbox, memória e subagentes; **Backend e APIs** (média) — Montar fluxos de pesquisa e geração de relatórios automatizados

**[ruvnet/ruflo](https://github.com/ruvnet/ruflo)** · ⭐ 85,9 mil · TypeScript · MIT

- **O que é:** Ambiente para agentes: enxames multiagente, fluxos autônomos e IA conversacional, com memória adaptativa e RAG.
- **Por que importa:** Ambiente para enxames de agentes e fluxos autônomos com memória e RAG, integrado a Claude Code e Codex.
- **Áreas:** **Engenharia e produtividade** (média) — Coordenar vários agentes de código em tarefas paralelas
- ⚠️ Projeto com muitas promessas; valide em casos pequenos antes.

**[FoundationAgents/MetaGPT](https://github.com/FoundationAgents/MetaGPT)** · ⭐ 71,9 mil · Python · MIT

- **O que é:** MetaGPT: framework multiagente que simula uma empresa de software feita de IAs.
- **Por que importa:** Framework multiagente que simula uma empresa de software (PM, arquiteto, dev, QA); mostra como dividir uma entrega entre agentes.
- **Áreas:** **Arquitetura de software** (média) — Gerar requisitos e desenho técnico com agentes em papéis definidos; **Engenharia e produtividade** (média) — Estudar orquestração de vários agentes em um fluxo de desenvolvimento

**[crewAIInc/crewAI](https://github.com/crewAIInc/crewAI)** · ⭐ 62,5 mil · Python · MIT

- **O que é:** CrewAI: framework para orquestrar agentes de IA autônomos que colaboram em tarefas complexas.
- **Por que importa:** Framework Python para orquestrar agentes com papéis e tarefas; um dos mais usados para fluxos multiagente em produção.
- **Áreas:** **Backend e APIs** (alta) — Implementar fluxos multiagente (pesquisa, análise, redação) dentro de um backend; **Arquitetura de software** (média) — Desenhar a divisão de responsabilidades entre agentes

**[FoundationAgents/OpenManus](https://github.com/FoundationAgents/OpenManus)** · ⭐ 59,1 mil · Python · MIT

- **O que é:** OpenManus: alternativa aberta ao agente Manus.
- **Por que importa:** Alternativa aberta ao agente Manus para tarefas gerais com ferramentas; bom para estudar e montar agentes próprios.
- **Áreas:** **Backend e APIs** (média) — Criar um agente próprio que usa ferramentas e APIs do sistema

**[aaif-goose/goose](https://github.com/aaif-goose/goose)** · ⭐ 58,4 mil · Rust · Apache-2.0

- **O que é:** Agente de IA open source e extensível que instala, executa, edita e testa com qualquer LLM.
- **Por que importa:** Agente open source extensível que vai além de sugerir código: instala, executa, edita e testa com qualquer LLM.
- **Áreas:** **Engenharia e produtividade** (alta) — Automatizar tarefas de desenvolvimento ponta a ponta com qualquer modelo; **DevOps e infraestrutura** (média) — Automatizar rotinas de ambiente e configuração

**[HKUDS/nanobot](https://github.com/HKUDS/nanobot)** · ⭐ 51,2 mil · Python · MIT

- **O que é:** Agente pessoal open source e leve.
- **Por que importa:** Agente pessoal leve e open source; bom ponto de partida para entender e montar agentes simples.
- **Áreas:** **Backend e APIs** (média) — Prototipar um agente leve com ferramentas próprias

**[AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot)** · ⭐ 49,1 mil · Python · AGPL-3.0

- **O que é:** Framework de assistente e agente de IA que integra várias plataformas de mensagem (QQ, Telegram, Discord), LLMs, plugins e MCP.
- **Por que importa:** Atalho para criar bots com LLM, ferramentas e plugins em vários canais de chat sem escrever a integração de cada plataforma.
- **Áreas:** **Backend e APIs** (média) — Publicar um agente com ferramentas MCP em canais como Telegram e Discord
- ⚠️ Licença AGPL: verifique antes de uso comercial fechado.

**[zhayujie/CowAgent](https://github.com/zhayujie/CowAgent)** · ⭐ 48,7 mil · Python · MIT

- **O que é:** Assistente pessoal de IA e harness de agentes que planeja tarefas, usa ferramentas e skills e evolui com memória, com vários modelos e canais de mensagem.
- **Por que importa:** Base leve para colocar um agente com ferramentas, memória e vários modelos em canais de mensagem, sem montar a infraestrutura do zero.
- **Áreas:** **Backend e APIs** (média) — Integrar um agente com skills e MCP aos canais de mensagem usados pela equipe ou por clientes
- ⚠️ Muito voltado a canais chineses, como WeChat e Feishu.

**[langchain-ai/langgraph](https://github.com/langchain-ai/langgraph)** · ⭐ 47,1 mil · Python · MIT

- **O que é:** Framework da LangChain para construir agentes resilientes como grafos de estado, com persistência, retomada e intervenção humana.
- **Por que importa:** Indicado quando o agente precisa de fluxos controlados, checkpoints e aprovação humana, em vez de um loop livre difícil de depurar.
- **Áreas:** **Arquitetura de software** (alta) — Modelar fluxos de agentes como grafos com estado e pontos de aprovação; **Backend e APIs** (alta) — Rodar agentes de longa duração com persistência dentro de serviços Python

**[agno-agi/agno](https://github.com/agno-agi/agno)** · ⭐ 43,7 mil · Python · Apache-2.0

- **O que é:** Plataforma e framework Python para construir, rodar e gerenciar agentes de IA com memória, conhecimento e ferramentas.
- **Por que importa:** Framework enxuto e rápido para colocar agentes e times de agentes em produção, com runtime e interface de gestão inclusos.
- **Áreas:** **Backend e APIs** (alta) — Criar serviços de agentes em Python com ferramentas, memória e base de conhecimento; **Arquitetura de software** (média) — Estruturar times de agentes com papéis definidos

**[tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman)** · ⭐ 43,4 mil · Rust · GPL-3.0

- **O que é:** Harness de agentes open source em Rust, local-first, que promete rodar centenas de agentes em um servidor barato, com MCP e app desktop.
- **Por que importa:** Alternativa leve para rodar muitos agentes com pouco recurso e privacidade local, se as promessas de eficiência se confirmarem no seu caso.
- **Áreas:** **DevOps e infraestrutura** (média) — Rodar vários agentes de automação em um VPS pequeno
- ⚠️ Projeto recente; valide as promessas de desempenho. Licença GPL-3.0.

**[stanfordnlp/dspy](https://github.com/stanfordnlp/dspy)** · ⭐ 39,9 mil · Python · MIT

- **O que é:** Framework de Stanford para programar, e não apenas escrever prompts, para modelos de linguagem, com módulos declarativos e otimizadores que ajustam prompts e exemplos automaticamente.
- **Por que importa:** Troca prompts frágeis escritos à mão por programas avaliados com métricas, o que torna pipelines de LLM e agentes mais fáceis de melhorar, testar e trocar de modelo.
- **Áreas:** **Backend e APIs** (alta) — Estruturar pipelines de LLM como módulos Python com assinaturas de entrada e saída; **Testes e QA** (média) — Definir métricas e conjuntos de avaliação para otimizar e comparar versões do pipeline

**[agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope)** · ⭐ 38,2 mil · Python · Apache-2.0

- **O que é:** Framework do Alibaba para construir e rodar agentes e sistemas multiagente observáveis e confiáveis, com MCP, voz e tempo real.
- **Por que importa:** Foca em transparência e controle: dá para acompanhar e depurar o que cada agente faz, o que ajuda a levar sistemas multiagente para produção.
- **Áreas:** **Backend e APIs** (média) — Construir serviços multiagente em Python com ferramentas MCP; **Arquitetura de software** (média) — Desenhar fluxos multiagente com papéis e comunicação explícitos

**[trycua/cua](https://github.com/trycua/cua)** · ⭐ 37,6 mil · Rust · MIT

- **O que é:** Infraestrutura open source para agentes de uso de computador (computer use): drivers, sandboxes em vários sistemas operacionais e benchmarks para treinar e avaliar agentes.
- **Por que importa:** Permite rodar agentes que operam desktops em máquinas virtuais ou containers isolados, sem arriscar a máquina real, e medir a qualidade deles com benchmarks.
- **Áreas:** **Testes e QA** (média) — Automatizar testes ponta a ponta de apps desktop com agentes rodando em sandbox; **DevOps e infraestrutura** (média) — Provisionar sandboxes macOS, Linux ou Windows descartáveis para agentes executarem tarefas com segurança

**[OpenBMB/ChatDev](https://github.com/OpenBMB/ChatDev)** · ⭐ 35 mil · Python · Apache-2.0

- **O que é:** Plataforma em que vários agentes com LLM colaboram para desenvolver software (ChatDev 2.0).
- **Por que importa:** Mostra como dividir o ciclo de desenvolvimento entre agentes com papéis (produto, código, testes), útil para estudar e prototipar fluxos multiagente.
- **Áreas:** **Arquitetura de software** (média) — Estudar como distribuir papéis de desenvolvimento entre agentes
- ⚠️ Mais indicado para pesquisa e experimentação do que para produção.

**[conductor-oss/conductor](https://github.com/conductor-oss/conductor)** · ⭐ 32,6 mil · Java · Apache-2.0

- **O que é:** Motor de orquestração de workflows orientado a eventos (criado na Netflix), com execução durável e resiliente para microsserviços e agentes de IA.
- **Por que importa:** Garante que fluxos longos com agentes e serviços sobrevivam a falhas, com retentativas, estado persistido e visibilidade, algo difícil de fazer à mão.
- **Áreas:** **Arquitetura de software** (alta) — Coordenar microsserviços e etapas de agentes com execução durável em vez de filas e cron improvisados; **Backend e APIs** (alta) — Definir workflows com os SDKs em Java, Python, JavaScript ou Go e dispará-los via API; **DevOps e infraestrutura** (média) — Monitorar e reprocessar execuções que falharam pela interface web

**[langchain-ai/deepagents](https://github.com/langchain-ai/deepagents)** · ⭐ 32,3 mil · Python · MIT

- **O que é:** Harness de agentes da LangChain com tudo incluído: planejamento, subagentes, sistema de arquivos e prompts prontos para tarefas longas, sobre o LangGraph.
- **Por que importa:** Dá a estrutura de agentes "profundos" no estilo do Claude Code (planejar, delegar, usar arquivos) sem reinventar o loop do agente.
- **Áreas:** **Backend e APIs** (alta) — Construir agentes de tarefas longas em Python ou TypeScript com subagentes e ferramentas próprias; **Arquitetura de software** (média) — Usar o padrão de planejamento e subagentes como referência ao desenhar os agentes do produto

**[openai/openai-agents-python](https://github.com/openai/openai-agents-python)** · ⭐ 31,7 mil · Python · MIT

- **O que é:** Framework leve da OpenAI para fluxos com vários agentes, com handoffs, guardrails, sessões e rastreamento.
- **Por que importa:** Dá primitivas simples para colocar agentes em produção com rastreamento embutido, e funciona também com modelos de outros provedores.
- **Áreas:** **Backend e APIs** (alta) — Criar agentes com ferramentas e handoffs dentro de serviços em Python; **Arquitetura de software** (média) — Modelar fluxos multiagente com guardrails e rastreamento

**[huggingface/smolagents](https://github.com/huggingface/smolagents)** · ⭐ 31,1 mil · Python · Apache-2.0

- **O que é:** Biblioteca minimalista da Hugging Face para agentes que "pensam em código": o agente escreve suas ações em Python em vez de JSON.
- **Por que importa:** Código enxuto, funciona com qualquer modelo (inclusive locais) e executa ações em sandboxes; bom para entender e prototipar agentes.
- **Áreas:** **Backend e APIs** (média) — Prototipar agentes com ferramentas em Python e modelos abertos; **Arquitetura de software** (média) — Estudar o padrão de agente que executa código como alternativa às chamadas de ferramenta em JSON
- ⚠️ Executar código gerado por LLM exige sandbox (E2B, Docker etc.) em produção.

**[mastra-ai/mastra](https://github.com/mastra-ai/mastra)** · ⭐ 30,4 mil · TypeScript · outra

- **O que é:** Framework moderno em TypeScript para aplicações e agentes com IA: agentes, workflows, memória, RAG e avaliações.
- **Por que importa:** Para times TypeScript/Node, reúne num só framework o que normalmente exige várias bibliotecas: agentes, workflows, memória, evals e observabilidade.
- **Áreas:** **Backend e APIs** (alta) — Construir agentes e workflows em Node/TypeScript integrados ao backend; **Frontend** (média) — Integrar agentes a apps Next.js e React; **Testes e QA** (média) — Avaliar a qualidade das respostas dos agentes com as evals embutidas
- ⚠️ Licença mista: verifique os termos das partes enterprise.

**[microsoft/semantic-kernel](https://github.com/microsoft/semantic-kernel)** · ⭐ 28,9 mil · C# · MIT

- **O que é:** SDK da Microsoft para integrar LLMs e agentes a aplicações em C#, Python e Java.
- **Por que importa:** Boa escolha para times .NET e ambientes Azure, com plugins, conectores para vários modelos e padrões corporativos.
- **Áreas:** **Backend e APIs** (alta) — Adicionar recursos de LLM e agentes a serviços .NET ou Java; **Arquitetura de software** (média) — Organizar as capacidades de IA como plugins reaproveitáveis
- ⚠️ A Microsoft está unificando o projeto com o AutoGen no Microsoft Agent Framework; avalie o caminho de migração em projetos novos.

**[vercel/ai](https://github.com/vercel/ai)** · ⭐ 28,8 mil · TypeScript · outra

- **O que é:** AI SDK da Vercel: biblioteca TypeScript para construir aplicações e agentes com IA, com interface unificada para vários provedores e UI generativa.
- **Por que importa:** Padrão de fato no ecossistema JavaScript para streaming de respostas, chamadas de ferramenta e troca de provedor sem reescrever o código.
- **Áreas:** **Frontend** (alta) — Criar interfaces de chat com streaming em React, Next.js, Svelte ou Vue; **Backend e APIs** (alta) — Chamar qualquer LLM com saída estruturada e ferramentas em Node

**[open-jarvis/OpenJarvis](https://github.com/open-jarvis/OpenJarvis)** · ⭐ 25,2 mil · Python · Apache-2.0

- **O que é:** Framework de Stanford para agentes de IA pessoais que rodam localmente no próprio dispositivo e só recorrem a APIs na nuvem quando necessário, com agentes prontos, catálogo de skills, CLI e interface desktop.
- **Por que importa:** Ajuda a decidir quando um modelo local basta e quando vale pagar pela nuvem, porque mede energia, latência, FLOPs e custo junto com a precisão; útil para quem precisa de agentes com dados sensíveis fora de APIs externas ou quer reduzir custo de inferência.
- **Áreas:** **Arquitetura de software** (média) — Avaliar uma arquitetura híbrida local + nuvem para um agente, usando os benchmarks de custo e latência do framework antes de escolher onde cada tarefa roda; **DevOps e infraestrutura** (média) — Rodar agentes em máquinas da equipe com Ollama para tarefas internas que não podem mandar dados para fora
- ⚠️ Projeto de pesquisa acadêmica (Stanford, artigo aceito na NeurIPS 2026) com menos de um ano; a API ainda pode mudar entre versões.

**[coleam00/Archon](https://github.com/coleam00/Archon)** · ⭐ 24,3 mil · TypeScript · MIT

- **O que é:** Archon: construtor de harness para programação com IA, que define fluxos repetíveis para agentes de código.
- **Por que importa:** Torna o trabalho dos agentes de código mais previsível, com etapas definidas em vez de prompts soltos.
- **Áreas:** **Engenharia e produtividade** (alta) — Definir fluxos fixos (planejar, implementar, validar) para os agentes de código do time

**[google/adk-python](https://github.com/google/adk-python)** · ⭐ 22,9 mil · Python · Apache-2.0

- **O que é:** ADK (Agent Development Kit): kit open source do Google, em Python, para construir, avaliar e publicar agentes de IA.
- **Por que importa:** Oferece estrutura completa de agentes com ferramentas, multiagentes, avaliação e deploy, bem integrada ao Gemini e ao Google Cloud mas aberta a outros modelos.
- **Áreas:** **Backend e APIs** (alta) — Construir agentes em Python com ferramentas próprias e publicá-los como serviço; **Arquitetura de software** (média) — Modelar sistemas com vários agentes especializados e orquestração explícita

**[snarktank/ralph](https://github.com/snarktank/ralph)** · ⭐ 22,5 mil · TypeScript · MIT

- **O que é:** Ralph: loop de agente autônomo que roda o agente de código repetidas vezes até concluir todos os itens de um PRD.
- **Por que importa:** Mostra um padrão simples para deixar o agente trabalhar sozinho por horas, com progresso guardado em arquivos e no git.
- **Áreas:** **Engenharia e produtividade** (alta) — Quebrar uma funcionalidade em itens de PRD e deixar o agente implementá-los em loop com verificação
- ⚠️ Sem commits desde fev/2026; é mais um padrão de uso do que uma ferramenta completa.

**[pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai)** · ⭐ 22 mil · Python · MIT

- **O que é:** Pydantic AI: framework Python tipado de ponta a ponta para agentes e apps com IA, compatível com vários modelos.
- **Por que importa:** Traz validação de tipos, saídas estruturadas e testes para agentes em Python, com a ergonomia do Pydantic e do FastAPI.
- **Áreas:** **Backend e APIs** (alta) — Construir agentes com saídas validadas e ferramentas tipadas dentro de serviços Python; **Testes e QA** (média) — Testar agentes com modelos simulados e avaliações automatizadas

**[RasaHQ/rasa](https://github.com/RasaHQ/rasa)** · ⭐ 21,4 mil · Python · Apache-2.0

- **O que é:** Rasa: framework open source de machine learning para criar assistentes de texto e voz, com entendimento de linguagem e gestão de diálogo.
- **Por que importa:** Opção madura para assistentes conversacionais com fluxos controlados, auto-hospedados e integrados a canais como Slack.
- **Áreas:** **Backend e APIs** (média) — Construir assistentes de atendimento com fluxos de diálogo previsíveis integrados aos sistemas internos
- ⚠️ Último commit em jul/2026; o desenvolvimento principal da empresa está na edição comercial.

**[agent0ai/agent-zero](https://github.com/agent0ai/agent-zero)** · ⭐ 20,3 mil · Python · outra

- **O que é:** Agent Zero: framework de agente de IA pessoal e generalista, que usa o sistema operacional como ferramenta e cria as próprias ferramentas.
- **Por que importa:** Agente flexível e transparente, fácil de personalizar por prompts, para automatizar tarefas variadas no terminal.
- **Áreas:** **Engenharia e produtividade** (média) — Automatizar tarefas de terminal e scripts com um agente personalizável rodando em Docker
- ⚠️ Executa código com acesso amplo ao sistema; rode sempre em contêiner isolado.

**[camel-ai/owl](https://github.com/camel-ai/owl)** · ⭐ 20,2 mil · Python

- **O que é:** OWL (CAMEL-AI): framework de agentes colaborativos para automatizar tarefas do mundo real, com navegação web e uso de ferramentas.
- **Por que importa:** Referência de pesquisa em sistemas multiagentes, útil para estudar como dividir tarefas complexas entre agentes.
- **Áreas:** **Arquitetura de software** (média) — Estudar o padrão de agentes colaborativos ao desenhar automações com vários agentes
- ⚠️ Projeto de pesquisa; a licença não aparece nos metadados do GitHub, confira antes de reutilizar.

**[elizaOS/eliza](https://github.com/elizaOS/eliza)** · ⭐ 20 mil · TypeScript · MIT

- **O que é:** Framework open source em TypeScript para criar e rodar agentes autônomos e sistemas multiagente, com personagens configuráveis, memória, RAG e um sistema de plugins para modelos, ferramentas e canais como Discord, Telegram, Slack e X.
- **Por que importa:** Entrega pronto o runtime de agentes (memória, ações, provedores de modelo e conectores de chat), o que poupa semanas para quem quer colocar agentes conversacionais e bots multicanal em produção usando o ecossistema Node/TypeScript. Vale a escolha quando o agente precisa viver em canais de comunidade ou mensagens; para fluxos internos de engenharia, frameworks mais enxutos costumam bastar.
- **Áreas:** **Backend e APIs** (média) — Subir um serviço Node com agentes que atendem usuários no Discord, Slack ou Telegram, ligando ações a APIs internas por meio de plugins; **Arquitetura de software** (média) — Usar o modelo de runtime com plugins, provedores e memória como referência para desenhar sistemas multiagente extensíveis
- ⚠️ Ecossistema muito ligado a cripto e a um token próprio, com muitos plugins de carteira e trading; revise permissões e chaves antes de usar e evite plugins financeiros. API mudou bastante entre versões.


## Plataformas de IA e automação

**[n8n-io/n8n](https://github.com/n8n-io/n8n)** · ⭐ 216,2 mil · TypeScript · outra

- **O que é:** Plataforma de automação de fluxos de trabalho com IA nativa: combina construção visual e código, roda na nuvem ou auto-hospedada, com mais de 400 integrações.
- **Por que importa:** Automação de fluxos com IA nativa, mais de 400 integrações e opção auto-hospedada; resolve integrações e automações sem escrever um backend inteiro.
- **Áreas:** **Backend e APIs** (alta) — Orquestrar integrações entre sistemas (CRM, WhatsApp, e-mail, ERP) com etapas de IA; **DevOps e infraestrutura** (média) — Automatizar rotinas operacionais e alertas; **Banco de dados e dados** (média) — Sincronizar e transformar dados entre bancos e planilhas

**[langgenius/dify](https://github.com/langgenius/dify)** · ⭐ 164,1 mil · Python · Apache-2.0

- **O que é:** Plataforma para criar fluxos com agentes, pipelines de RAG e ferramentas de IA, na nuvem ou auto-hospedada.
- **Por que importa:** Plataforma para criar apps de IA, agentes e pipelines de RAG com interface visual e deploy auto-hospedado.
- **Áreas:** **Backend e APIs** (alta) — Publicar rapidamente um chatbot ou agente com RAG sobre documentos da empresa; **Arquitetura de software** (média) — Separar a camada de IA do sistema principal via APIs da plataforma

**[open-webui/open-webui](https://github.com/open-webui/open-webui)** · ⭐ 162,6 mil · Svelte · outra

- **O que é:** Interface amigável para IA, compatível com Ollama, API da OpenAI e outros.
- **Por que importa:** Interface web auto-hospedada para usar modelos locais ou via API, com RAG e controle de usuários; 'ChatGPT interno' da empresa.
- **Áreas:** **Backend e APIs** (média) — Oferecer chat com IA interno, com modelos locais e documentos da empresa; **Segurança e cibersegurança** (média) — Manter dados sensíveis dentro da infraestrutura própria

**[langflow-ai/langflow](https://github.com/langflow-ai/langflow)** · ⭐ 157,6 mil · Python · MIT

- **O que é:** Langflow: ferramenta para criar e publicar agentes e fluxos com IA.
- **Por que importa:** Construtor visual de agentes e fluxos de IA, com exportação para API; acelera protótipos de funcionalidades com LLM.
- **Áreas:** **Backend e APIs** (alta) — Prototipar e expor fluxos de IA como API para o sistema

**[supabase/supabase](https://github.com/supabase/supabase)** · ⭐ 116,7 mil · TypeScript · Apache-2.0

- **O que é:** Supabase: plataforma de desenvolvimento sobre Postgres para apps web, mobile e de IA.
- **Por que importa:** Plataforma sobre Postgres com autenticação, storage, APIs automáticas e vetores (pgvector); backend completo pronto para apps com IA.
- **Áreas:** **Banco de dados e dados** (alta) — Usar Postgres gerenciado com pgvector para busca semântica; **Backend e APIs** (alta) — Ganhar autenticação, storage e APIs sem escrever um backend do zero; **Segurança e cibersegurança** (média) — Controlar acesso aos dados com políticas por linha (RLS)

**[Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm)** · ⭐ 69,9 mil · JavaScript · MIT

- **O que é:** AnythingLLM: plataforma local para agentes e chat com seus documentos.
- **Por que importa:** App local para conversar com documentos e rodar agentes, com controle total dos dados.
- **Áreas:** **Backend e APIs** (média) — Montar uma base de conhecimento interna consultável por IA; **Banco de dados e dados** (média) — Indexar documentos e manuais para busca em linguagem natural

**[appwrite/appwrite](https://github.com/appwrite/appwrite)** · ⭐ 59,6 mil · TypeScript · BSD-3-Clause

- **O que é:** Appwrite: nuvem open source com autenticação, bancos de dados, storage, funções, mensagens e hospedagem.
- **Por que importa:** Nuvem open source com autenticação, bancos, storage, funções e mensagens, voltada também a agentes.
- **Áreas:** **Backend e APIs** (alta) — Ter backend pronto (auth, banco, storage, funções) auto-hospedado; **Banco de dados e dados** (média) — Gerenciar coleções de dados com permissões prontas

**[jeecgboot/JeecgBoot](https://github.com/jeecgboot/JeecgBoot)** · ⭐ 48,9 mil · Java · Apache-2.0

- **O que é:** Plataforma low-code com IA em Java (Spring Boot e Vue) para sistemas corporativos, com permissões, multi-tenant, fluxos BPM, relatórios e geração de código por IA.
- **Por que importa:** Entrega pronta a base comum de sistemas de gestão e usa IA para gerar tabelas, telas, menus e fluxos, deixando o time focado só na regra de negócio.
- **Áreas:** **Backend e APIs** (alta) — Gerar CRUDs, APIs e telas de um sistema interno a partir de uma descrição; **Frontend** (média) — Aproveitar os formulários, relatórios e painéis gerados como base do frontend
- ⚠️ Documentação e comunidade principalmente em chinês.

**[LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat)** · ⭐ 48,8 mil · TypeScript · MIT

- **O que é:** Interface de chat self-hosted no estilo ChatGPT com agentes, MCP, skills, artefatos, interpretador de código e suporte a muitos provedores de modelos.
- **Por que importa:** Dá à empresa um chat interno com vários modelos, autenticação multiusuário e controle dos dados, sem depender de uma assinatura por pessoa.
- **Áreas:** **DevOps e infraestrutura** (média) — Hospedar um portal de IA interno com login corporativo e vários provedores; **Engenharia e produtividade** (média) — Oferecer ao time agentes com MCP e interpretador de código num só lugar

**[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** · ⭐ 48,4 mil · Python · MIT

- **O que é:** Agente de voz e tela para o macOS: você fala o que quer e ele enxerga a tela e clica por você, com qualquer modelo (Claude, Gemini, OpenAI) e integração com MCP.
- **Por que importa:** Alternativa open source a assistentes proprietários de uso de computador: automatiza tarefas repetitivas no desktop sem ficar preso a um provedor de modelo.
- **Áreas:** **Engenharia e produtividade** (média) — Delegar por voz tarefas repetitivas de desktop (abrir ferramentas, navegar em apps, preencher formulários) usando o modelo que o time já contrata
- ⚠️ Criado há 2 dias e já com mais de 22 mil estrelas — crescimento anormal; controla tela, mouse e teclado, então revise permissões antes de usar em máquina de trabalho.

**[PostHog/posthog](https://github.com/PostHog/posthog)** · ⭐ 41,9 mil · Python · outra

- **O que é:** Plataforma de produto com analytics, replay de sessões, feature flags, experimentos, rastreio de erros, logs e observabilidade de IA, controlável por MCP.
- **Por que importa:** Reúne num lugar o contexto que times e agentes precisam para diagnosticar problemas e validar entregas, incluindo custo e qualidade das chamadas a LLMs.
- **Áreas:** **DevOps e infraestrutura** (média) — Monitorar erros, logs e chamadas a LLMs em produção; **Testes e QA** (média) — Liberar funcionalidades com feature flags e medir o efeito com experimentos A/B
- ⚠️ Licença mista (parte do código é enterprise); confira os termos.

**[ToolJet/ToolJet](https://github.com/ToolJet/ToolJet)** · ⭐ 41,4 mil · HTML · AGPL-3.0

- **O que é:** Plataforma low-code open source para criar ferramentas internas, dashboards, apps de negócio, fluxos e agentes de IA, visualmente, por prompt ou via MCP a partir do Claude Code, Codex e Cursor.
- **Por que importa:** Acelera a entrega de apps internos conectados a bancos e APIs, sem montar frontend e backend do zero.
- **Áreas:** **Frontend** (média) — Gerar telas de ferramentas internas a partir de um prompt ou montá-las visualmente; **Banco de dados e dados** (média) — Conectar painéis e formulários direto a bancos e APIs existentes
- ⚠️ Licença AGPL; parte dos recursos de IA fica na versão comercial (ToolJet AI).

**[langfuse/langfuse](https://github.com/langfuse/langfuse)** · ⭐ 39,3 mil · TypeScript · outra

- **O que é:** Plataforma open source de engenharia de IA com gateway, observabilidade de agentes, avaliações e gestão de prompts e skills, baseada em OpenTelemetry.
- **Por que importa:** Mostra o que cada chamada e cada agente fez, quanto custou e como se saiu nas avaliações, essencial para depurar e melhorar apps com LLM.
- **Áreas:** **DevOps e infraestrutura** (alta) — Rastrear chamadas a LLMs e agentes em produção com custo e latência; **Testes e QA** (alta) — Rodar avaliações e comparar versões de prompts antes de publicar
- ⚠️ Licença mista (parte do código é enterprise); confira os termos.

**[simstudioai/sim](https://github.com/simstudioai/sim)** · ⭐ 30,4 mil · TypeScript · Apache-2.0

- **O que é:** Workspace colaborativo para construir, publicar e monitorar agentes e workflows de IA num editor visual.
- **Por que importa:** Permite montar agentes ligados a ferramentas e APIs de forma visual e publicá-los como API, acelerando protótipos e automações internas.
- **Áreas:** **Backend e APIs** (média) — Publicar workflows de agentes como endpoints de API; **Engenharia e produtividade** (média) — Automatizar tarefas internas com agentes montados visualmente

**[labring/FastGPT](https://github.com/labring/FastGPT)** · ⭐ 30,3 mil · TypeScript · outra

- **O que é:** Plataforma de base de conhecimento sobre LLMs, com processamento de dados, recuperação RAG e orquestração visual de workflows de IA.
- **Por que importa:** Entrega RAG com interface visual e workflows prontos, rápido para montar assistentes sobre documentos sem codificar todo o pipeline.
- **Áreas:** **Banco de dados e dados** (média) — Montar bases de conhecimento a partir de documentos internos; **Backend e APIs** (média) — Expor assistentes e workflows por uma API compatível com a OpenAI
- ⚠️ Licença própria com restrições para oferecer como SaaS; documentação principalmente em chinês.

**[Budibase/budibase](https://github.com/Budibase/budibase)** · ⭐ 28,5 mil · TypeScript · outra

- **O que é:** Plataforma low-code para criar apps internos, automações e agentes de IA que rodam operações, independente do modelo.
- **Por que importa:** Acelera ferramentas internas sobre bancos existentes (CRUD, formulários, aprovações) e adiciona agentes de IA a esses fluxos.
- **Áreas:** **Banco de dados e dados** (média) — Criar telas CRUD e formulários sobre Postgres, MySQL ou APIs; **Engenharia e produtividade** (média) — Automatizar processos internos com fluxos e agentes
- ⚠️ Licença mista e recursos avançados nos planos pagos; verifique os termos.

**[langbot-app/LangBot](https://github.com/langbot-app/LangBot)** · ⭐ 28,3 mil · Python · Apache-2.0

- **O que é:** LangBot: plataforma open source para criar bots com LLM e agentes em canais de mensagem como Discord, Slack, Telegram, LINE, WeChat, Feishu, DingTalk e QQ, com painel web, base de conhecimento (RAG) e sistema de plugins.
- **Por que importa:** Evita escrever a integração de cada plataforma de chat: conecta modelos (OpenAI, Claude, Gemini, DeepSeek, Ollama) ou agentes já prontos em Dify, n8n, Langflow e Coze aos canais onde o time ou os clientes já conversam.
- **Áreas:** **Backend e APIs** (média) — Publicar um agente feito em Dify, n8n ou direto com um LLM em Slack, Discord ou Telegram sem implementar a API de cada canal; **Engenharia e produtividade** (média) — Montar um bot interno no Slack ou no Feishu que responde dúvidas do time com base na documentação cadastrada na base de conhecimento

**[activepieces/activepieces](https://github.com/activepieces/activepieces)** · ⭐ 26,4 mil · TypeScript · outra

- **O que é:** Activepieces: plataforma open source de automação de fluxos com IA e agentes, com cerca de 400 servidores MCP prontos.
- **Por que importa:** Alternativa auto-hospedável ao Zapier e ao n8n que também expõe suas integrações como ferramentas MCP para agentes.
- **Áreas:** **Backend e APIs** (média) — Integrar sistemas internos e APIs em fluxos automatizados sem escrever código de cola; **Engenharia e produtividade** (média) — Dar aos agentes acesso a ferramentas do dia a dia pelos servidores MCP da plataforma
- ⚠️ Núcleo com licença aberta, mas parte dos recursos fica na edição comercial.

**[nocobase/nocobase](https://github.com/nocobase/nocobase)** · ⭐ 25,5 mil · TypeScript · outra

- **O que é:** NocoBase: plataforma open source de baixo código para criar e evoluir sistemas de negócio, em que agentes de IA escrevem código e executam tarefas sob governança.
- **Por que importa:** Acelera a entrega de sistemas internos (CRM, painéis, cadastros) combinando modelagem de dados, plugins e agentes de IA.
- **Áreas:** **Backend e APIs** (média) — Montar sistemas internos com modelo de dados, permissões e APIs geradas pela plataforma; **Banco de dados e dados** (média) — Modelar tabelas e relacionamentos visualmente sobre bancos existentes
- ⚠️ Licença não padrão; confira as condições antes de uso comercial.

**[1Panel-dev/MaxKB](https://github.com/1Panel-dev/MaxKB)** · ⭐ 23,8 mil · Python · GPL-3.0

- **O que é:** MaxKB: plataforma open source para construir agentes e bases de conhecimento empresariais, com RAG e fluxos visuais.
- **Por que importa:** Entrega pronta a infraestrutura de um assistente corporativo sobre documentos internos, com fluxos e integração a vários modelos.
- **Áreas:** **Backend e APIs** (média) — Publicar assistentes sobre a base de conhecimento interna e integrá-los por API
- ⚠️ Licença GPL-3.0; parte dos recursos fica na edição comercial.

**[Skyvern-AI/skyvern](https://github.com/Skyvern-AI/skyvern)** · ⭐ 23,8 mil · Python · AGPL-3.0

- **O que é:** Skyvern: automatiza fluxos no navegador com LLMs e visão computacional, sem depender de seletores fixos.
- **Por que importa:** Automatiza tarefas em sites sem API (formulários, portais, downloads) e resiste melhor a mudanças de layout que scripts tradicionais.
- **Áreas:** **Testes e QA** (média) — Executar fluxos de navegação descritos em linguagem natural para validar jornadas; **Backend e APIs** (média) — Integrar sistemas de terceiros que só têm interface web
- ⚠️ Licença AGPL-3.0; alguns recursos ficam só na versão em nuvem.

**[comet-ml/opik](https://github.com/comet-ml/opik)** · ⭐ 23,7 mil · Java · Apache-2.0

- **O que é:** Opik: plataforma open source para depurar, avaliar e monitorar apps com LLM, RAG e agentes, com rastreamento e avaliações automáticas.
- **Por que importa:** Mostra o que cada chamada de LLM fez e mede a qualidade das respostas, o que é essencial para levar apps de IA a produção com segurança.
- **Áreas:** **Testes e QA** (alta) — Criar avaliações automáticas de respostas e rodá-las a cada mudança de prompt ou modelo; **DevOps e infraestrutura** (média) — Monitorar traces, custo e latência de apps com LLM em produção

**[livekit/livekit](https://github.com/livekit/livekit)** · ⭐ 23 mil · Go · Apache-2.0

- **O que é:** LiveKit: servidor de mídia em tempo real (WebRTC) para áudio e vídeo, base de agentes de voz e vídeo com IA.
- **Por que importa:** Resolve a parte difícil de transporte de áudio e vídeo com baixa latência quando o produto precisa de agentes de voz ou chamadas com IA.
- **Áreas:** **Backend e APIs** (alta) — Hospedar a infraestrutura de tempo real para agentes de voz e chamadas dentro do produto; **DevOps e infraestrutura** (média) — Operar o servidor de mídia próprio em vez de depender de serviço gerenciado

**[coze-dev/coze-studio](https://github.com/coze-dev/coze-studio)** · ⭐ 21,9 mil · TypeScript · Apache-2.0

- **O que é:** Coze Studio: plataforma open source da ByteDance para criar, depurar e publicar agentes de IA com ferramentas visuais.
- **Por que importa:** Oferece em uma só ferramenta fluxos visuais, plugins, bases de conhecimento e publicação de agentes, auto-hospedável.
- **Áreas:** **Backend e APIs** (média) — Montar agentes com fluxos visuais e expô-los por API para o produto
- ⚠️ Último commit em jul/2026; acompanhe o ritmo de manutenção.

**[cube-js/cube](https://github.com/cube-js/cube)** · ⭐ 21,8 mil · Rust · outra

- **O que é:** Cube: camada semântica open source para IA, BI e analytics embarcado, que define métricas uma vez e as expõe por API.
- **Por que importa:** Dá aos agentes de dados métricas já definidas e governadas, o que reduz respostas erradas em consultas feitas por IA.
- **Áreas:** **Banco de dados e dados** (alta) — Definir métricas e dimensões numa camada única consultada por agentes e painéis; **Backend e APIs** (média) — Expor métricas por APIs SQL, REST ou GraphQL para o produto

**[confident-ai/deepeval](https://github.com/confident-ai/deepeval)** · ⭐ 20,6 mil · Python · Apache-2.0

- **O que é:** DeepEval: framework open source em Python para avaliar aplicações com LLM no estilo do pytest, com métricas prontas para RAG, agentes e chatbots (fidelidade, relevância da resposta, alucinação) baseadas em LLM como juiz.
- **Por que importa:** Transforma a qualidade das respostas de um app com LLM em testes automatizados, o que permite detectar regressões ao trocar prompt, modelo ou pipeline de RAG antes de chegar ao usuário; boa escolha para quem já testa em Python com pytest.
- **Áreas:** **Testes e QA** (alta) — Escrever casos de teste com métricas como fidelidade e relevância e rodá-los com o pytest a cada mudança de prompt ou modelo; **DevOps e infraestrutura** (média) — Incluir a suíte de avaliações no pipeline de CI/CD e barrar o deploy quando a nota das métricas cair abaixo do limite

**[eosphoros-ai/DB-GPT](https://github.com/eosphoros-ai/DB-GPT)** · ⭐ 20,5 mil · Python · MIT

- **O que é:** DB-GPT: plataforma open source de agentes de dados para consultar e analisar bancos com linguagem natural, de forma controlada.
- **Por que importa:** Junta texto para SQL, RAG e fluxos de agentes sobre os bancos da empresa, para análises sem escrever consultas.
- **Áreas:** **Banco de dados e dados** (alta) — Gerar consultas SQL e relatórios a partir de perguntas em linguagem natural


## MCP, ferramentas e integrações

**[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)** · ⭐ 227,7 mil · TypeScript · AGPL-3.0

- **O que é:** Infraestrutura de dados para agentes de IA: busca, raspagem e acesso a mais de 550 fontes de dados por uma única API.
- **Por que importa:** Transforma sites em dados limpos (Markdown/JSON) para agentes e RAG, com busca e raspagem por uma API.
- **Áreas:** **Backend e APIs** (alta) — Alimentar um sistema de IA com conteúdo de sites de forma estruturada; **Banco de dados e dados** (média) — Coletar e normalizar dados da web para análises

**[browser-use/browser-use](https://github.com/browser-use/browser-use)** · ⭐ 124,8 mil · Python · MIT

- **O que é:** Biblioteca Python open source para agentes de IA que navegam na web, com serviço de nuvem opcional.
- **Por que importa:** Biblioteca Python para agentes que navegam e interagem com sites; base para automações e testes guiados por IA.
- **Áreas:** **Testes e QA** (alta) — Criar testes exploratórios em que o agente percorre a aplicação; **Backend e APIs** (média) — Automatizar tarefas em sistemas web sem API

**[modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)** · ⭐ 93,3 mil · TypeScript · outra

- **O que é:** Servidores de referência do Model Context Protocol (MCP).
- **Por que importa:** Servidores de referência do MCP (Git, sistema de arquivos, busca, bancos etc.); ponto de partida para conectar agentes às suas ferramentas.
- **Áreas:** **Backend e APIs** (alta) — Usar como modelo para criar um servidor MCP que expõe a API do seu sistema ao agente; **Banco de dados e dados** (média) — Dar ao agente acesso controlado a um banco de dados via MCP; **DevOps e infraestrutura** (média) — Integrar agentes a ferramentas internas de forma padronizada

**[unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)** · ⭐ 89,7 mil · Python · Apache-2.0

- **O que é:** Crawler open source para coletar, extrair e buscar dados na web para agentes de IA, com versão em nuvem opcional.
- **Por que importa:** Crawler open source pensado para LLMs; extrai conteúdo pronto para RAG e pode ser auto-hospedado sem custo.
- **Áreas:** **Backend e APIs** (alta) — Montar coleta de conteúdo para bases de conhecimento de IA; **Banco de dados e dados** (média) — Extrair dados estruturados de páginas para alimentar o banco

**[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)** · ⭐ 76,6 mil · Python · Apache-2.0

- **O que é:** Torna qualquer software "nativo para agentes" por meio de interfaces de linha de comando.
- **Por que importa:** Cria interfaces de linha de comando para softwares existentes, para que agentes consigam operá-los.
- **Áreas:** **Backend e APIs** (média) — Expor operações de um sistema interno como CLI utilizável por agentes
- ⚠️ Projeto recente.

**[upstash/context7](https://github.com/upstash/context7)** · ⭐ 67,2 mil · TypeScript · MIT

- **O que é:** Context7: documentação sempre atualizada para agentes de IA.
- **Por que importa:** Entrega ao agente a documentação atualizada das bibliotecas; evita código baseado em APIs antigas.
- **Áreas:** **Engenharia e produtividade** (alta) — Reduzir erros do agente com versões novas de frameworks; **Frontend** (média) — Gerar código com a API atual de bibliotecas de frontend; **Backend e APIs** (média) — Usar a documentação correta de frameworks de backend

**[ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)** · ⭐ 65,1 mil · TypeScript · BSD-3-Clause

- **O que é:** Chrome DevTools para agentes de código (servidor MCP).
- **Por que importa:** Dá ao agente de código acesso ao Chrome DevTools (console, rede, performance); o agente passa a enxergar e depurar a página de verdade.
- **Áreas:** **Frontend** (alta) — Deixar o agente depurar erros de console e rede da aplicação web; **Testes e QA** (alta) — Verificar no navegador se a tela funciona depois da mudança

**[vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser)** · ⭐ 57,2 mil · Rust · Apache-2.0

- **O que é:** CLI de automação de navegador para agentes de IA.
- **Por que importa:** CLI de automação de navegador feita para agentes de IA; leve e fácil de integrar a fluxos de teste e verificação.
- **Áreas:** **Testes e QA** (alta) — Deixar o agente navegar e validar fluxos da aplicação; **Frontend** (média) — Conferir telas no navegador durante o desenvolvimento

**[h4ckf0r0day/obscura](https://github.com/h4ckf0r0day/obscura)** · ⭐ 47,4 mil · Rust · Apache-2.0

- **O que é:** Navegador headless em Rust para agentes de IA e raspagem web, compatível com Playwright e Puppeteer, com recursos anti-detecção.
- **Por que importa:** Opção leve para agentes que precisam navegar e coletar dados em muitas páginas.
- ⚠️ Projeto muito recente com crescimento de estrelas fora do comum e foco em anti-detecção; avalie os riscos legais antes de usar.

**[lightpanda-io/browser](https://github.com/lightpanda-io/browser)** · ⭐ 44,1 mil · Zig · AGPL-3.0

- **O que é:** Navegador headless escrito em Zig e feito para IA e automação, compatível com Playwright e Puppeteer via CDP.
- **Por que importa:** Consome bem menos memória e inicia mais rápido que um Chrome headless, o que barateia agentes que navegam na web e raspagem em escala.
- **Áreas:** **Testes e QA** (média) — Rodar automações de navegador com Playwright ou Puppeteer usando menos recursos; **DevOps e infraestrutura** (média) — Reduzir o custo de infraestrutura de agentes que navegam em muitas páginas
- ⚠️ Ainda não suporta todas as APIs da web; licença AGPL.

**[microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)** · ⭐ 41,7 mil · TypeScript · Apache-2.0

- **O que é:** Servidor MCP oficial da Microsoft que deixa agentes de IA controlarem um navegador via Playwright, usando a árvore de acessibilidade da página.
- **Por que importa:** Dá ao agente de código olhos e mãos no navegador para testar fluxos, reproduzir bugs e conferir o frontend que ele mesmo alterou.
- **Áreas:** **Testes e QA** (alta) — Pedir ao agente que execute e verifique fluxos de ponta a ponta no navegador; **Frontend** (média) — Deixar o agente conferir a página no navegador depois de mudar o código

**[github/github-mcp-server](https://github.com/github/github-mcp-server)** · ⭐ 35,7 mil · Go · MIT

- **O que é:** Servidor MCP oficial do GitHub para agentes lerem e operarem repositórios, issues, pull requests e Actions.
- **Por que importa:** Liga o agente ao fluxo real de entrega: abrir e revisar PRs, triar issues e investigar falhas de CI sem sair da conversa.
- **Áreas:** **Engenharia e produtividade** (alta) — Deixar o agente abrir PRs, comentar revisões e triar issues; **DevOps e infraestrutura** (média) — Investigar falhas do GitHub Actions pelo agente

**[jackwener/OpenCLI](https://github.com/jackwener/OpenCLI)** · ⭐ 34 mil · JavaScript · Apache-2.0

- **O que é:** Transforma qualquer site em uma CLI e permite que agentes de IA usem o navegador em que você já está logado.
- **Por que importa:** Dá aos agentes acesso a sites sem API usando a sua sessão do navegador, por comandos de terminal em vez de automação visual cara.
- **Áreas:** **Engenharia e produtividade** (média) — Expor ações de sites e sistemas internos como comandos para agentes de código
- ⚠️ Projeto de 2026; usa sessões já autenticadas do navegador — avalie com cuidado o risco de expor suas contas a agentes.

**[oraios/serena](https://github.com/oraios/serena)** · ⭐ 32,7 mil · Python · outra

- **O que é:** Kit de ferramentas MCP para programação que dá aos agentes busca e edição semântica de código usando servidores de linguagem (LSP) — "a IDE do seu agente".
- **Por que importa:** Faz o agente navegar por símbolos e referências em vez de ler arquivos inteiros, o que economiza tokens e melhora edições em bases grandes.
- **Áreas:** **Engenharia e produtividade** (alta) — Conectar ao Claude Code, Codex ou Cursor para buscar e editar código por símbolo; **Arquitetura de software** (média) — Explorar referências e dependências entre módulos em bases de código grandes

**[ComposioHQ/composio](https://github.com/ComposioHQ/composio)** · ⭐ 31,8 mil · TypeScript · MIT

- **O que é:** Plataforma com mais de 1.000 toolkits, busca de ferramentas, gestão de contexto, autenticação e ambiente isolado para agentes executarem ações em apps externos.
- **Por que importa:** Resolve o trabalho chato de integrar agentes a serviços SaaS (OAuth, tokens, esquemas de ferramentas), deixando o agente agir no GitHub, Slack, Gmail etc.
- **Áreas:** **Backend e APIs** (alta) — Conectar agentes a APIs de terceiros com autenticação gerenciada; **Engenharia e produtividade** (média) — Dar ao agente de código acesso a GitHub, Jira e Slack via MCP
- ⚠️ Parte da plataforma depende do serviço hospedado da Composio; verifique custos e onde ficam as credenciais.

**[vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop)** · ⭐ 29,8 mil · Rust · Apache-2.0

- **O que é:** CLI de uso de computador (computer use) para agentes de IA, que controla apps de desktop pelas APIs de acessibilidade do sistema.
- **Por que importa:** Permite que agentes operem aplicativos desktop de forma mais precisa e barata do que por capturas de tela, lendo a árvore de acessibilidade.
- **Áreas:** **Testes e QA** (média) — Automatizar testes de apps desktop conduzidos por agentes; **Engenharia e produtividade** (média) — Dar ao agente de código a capacidade de operar ferramentas de desktop
- ⚠️ Projeto experimental do Vercel Labs; agentes com controle do desktop exigem cuidado com permissões.

**[PrefectHQ/fastmcp](https://github.com/PrefectHQ/fastmcp)** · ⭐ 29,2 mil · Python · Apache-2.0

- **O que é:** Forma rápida e pythônica de construir servidores e clientes MCP.
- **Por que importa:** Com poucos decoradores, expõe funções Python como ferramentas MCP, com autenticação, testes e implantação, poupando o trabalho com o protocolo.
- **Áreas:** **Backend e APIs** (alta) — Expor APIs internas como ferramentas MCP para agentes; **Testes e QA** (média) — Testar servidores MCP com o cliente em memória

**[OtterMind/Chat2DB](https://github.com/OtterMind/Chat2DB)** · ⭐ 28,4 mil · Java · outra

- **O que é:** Cliente de banco de dados e workspace SQL multiplataforma e local, para mais de 40 bancos, com geração de SQL por IA usando o seu próprio modelo.
- **Por que importa:** Ajuda a escrever e otimizar consultas a partir de linguagem natural sem sair do cliente de banco, com o modelo que você escolher.
- **Áreas:** **Banco de dados e dados** (alta) — Gerar e explicar SQL a partir de linguagem natural em dezenas de bancos
- ⚠️ Licença não padrão e versão comercial separada; verifique os termos.

**[xerj-org/xerj](https://github.com/xerj-org/xerj)** · ⭐ 27,9 mil · Rust · Apache-2.0

- **O que é:** Xerj: motor de busca e servidor MCP para agentes, num único binário em Rust, que indexa código, documentação, logs e PDFs com busca textual, vetorial e híbrida.
- **Por que importa:** Dá ao agente busca rápida em código e documentos, além de memória, sem montar uma pilha de Elasticsearch e banco vetorial.
- **Áreas:** **Engenharia e produtividade** (média) — Indexar o repositório e a documentação para o agente buscar contexto via MCP; **Banco de dados e dados** (média) — Usar como índice híbrido de logs e documentos com API compatível com Elasticsearch
- ⚠️ Projeto recente (jun/2026) com crescimento rápido de estrelas; avalie antes de adotar.

**[a2aproject/A2A](https://github.com/a2aproject/A2A)** · ⭐ 27,1 mil · Shell · Apache-2.0

- **O que é:** Protocolo aberto Agent2Agent (A2A), sob a Linux Foundation, para comunicação e interoperabilidade entre aplicações de agentes de fornecedores diferentes.
- **Por que importa:** Padroniza como agentes descobrem uns aos outros e trocam tarefas, complementando o MCP (que liga agentes a ferramentas).
- **Áreas:** **Arquitetura de software** (alta) — Definir contratos entre agentes de equipes ou fornecedores diferentes; **Backend e APIs** (média) — Expor um agente como serviço A2A, com agent card e tarefas

**[browserbase/stagehand](https://github.com/browserbase/stagehand)** · ⭐ 26,5 mil · TypeScript · MIT

- **O que é:** SDK para extrair dados e interagir com qualquer site usando IA, combinando código e instruções em linguagem natural sobre o navegador.
- **Por que importa:** Automação de navegador mais resistente a mudanças de layout do que seletores fixos, mantendo o controle no código quando precisar.
- **Áreas:** **Testes e QA** (alta) — Escrever testes ponta a ponta com passos em linguagem natural que resistem a mudanças de layout; **Backend e APIs** (média) — Extrair dados estruturados de sites sem API

**[microsoft/OmniParser](https://github.com/microsoft/OmniParser)** · ⭐ 25,7 mil · Jupyter Notebook · CC-BY-4.0

- **O que é:** OmniParser (Microsoft): modelo que analisa capturas de tela e identifica elementos clicáveis, para agentes que operam interfaces só pela visão.
- **Por que importa:** Transforma uma imagem da tela em elementos estruturados, base para agentes que usam o computador ou testam interfaces sem acesso ao DOM.
- **Áreas:** **Testes e QA** (média) — Apoiar testes de interface guiados por visão em apps desktop ou telas sem acesso ao código
- ⚠️ Os pesos do detector de ícones têm licença AGPL; confira antes de uso comercial.

**[modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk)** · ⭐ 25,4 mil · Python · MIT

- **O que é:** SDK oficial em Python do Model Context Protocol (MCP), para criar servidores e clientes MCP.
- **Por que importa:** É o caminho padrão para expor dados e ferramentas do seu sistema a qualquer agente compatível com MCP usando Python.
- **Áreas:** **Backend e APIs** (alta) — Criar um servidor MCP em Python que expõe APIs e consultas internas como ferramentas para agentes

**[ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)** · ⭐ 24,2 mil · TypeScript · MIT

- **O que é:** AG-UI: protocolo aberto de interação entre agentes e usuários, para levar agentes ao frontend das aplicações.
- **Por que importa:** Padroniza como o agente envia eventos, estado e chamadas de ferramenta para a interface, evitando integrações sob medida para cada framework.
- **Áreas:** **Frontend** (alta) — Conectar a interface do app a agentes de qualquer framework por um protocolo de eventos comum; **Arquitetura de software** (média) — Definir o contrato entre backend de agentes e frontend com um padrão aberto

**[czlonkowski/n8n-mcp](https://github.com/czlonkowski/n8n-mcp)** · ⭐ 23,5 mil · TypeScript · MIT

- **O que é:** Servidor MCP que permite a Claude, ChatGPT, Cursor e outros assistentes operar o n8n: depurar, editar, validar, testar e criar fluxos.
- **Por que importa:** Deixa o agente montar e corrigir fluxos do n8n com conhecimento dos nós disponíveis, em vez de você configurar tudo à mão.
- **Áreas:** **Backend e APIs** (média) — Pedir ao agente para criar e validar integrações no n8n a partir de uma descrição; **Engenharia e produtividade** (média) — Depurar fluxos do n8n com falha diretamente pelo assistente

**[apify/apify-mcp-server](https://github.com/apify/apify-mcp-server)** · ⭐ 23,4 mil · TypeScript · MIT

- **O que é:** Servidor MCP oficial da Apify que dá a agentes de IA acesso a milhares de raspadores, crawlers e automações prontas (os Actors da Apify Store) para extrair dados de sites, buscadores, mapas, redes sociais e e-commerce.
- **Por que importa:** Evita escrever e manter raspadores próprios: o agente chama um Actor pronto e recebe dados estruturados da web. Vale quando o produto ou o fluxo do agente precisa de dados externos atualizados e você aceita depender de um serviço pago por uso.
- **Áreas:** **Banco de dados e dados** (alta) — Alimentar pipelines, bases de RAG ou análises com dados coletados da web por um agente, sem construir crawlers do zero; **Engenharia e produtividade** (média) — Conectar o servidor ao Claude, Cursor ou outro cliente MCP para pesquisar concorrentes, documentação ou preços direto do editor
- ⚠️ Depende da plataforma Apify (exige token de API e cobra por uso dos Actors); confira os termos de uso dos sites raspados antes de usar em produção.


## Memória, contexto e economia de tokens

**[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)** · ⭐ 129,8 mil · Go · Apache-2.0

- **O que é:** Skill e proxy local para agentes de código que encurtam respostas e saídas de ferramentas, economizando tokens.
- **Por que importa:** Skill e proxy que encurtam respostas e saídas de ferramentas dos agentes, economizando tokens sem perder informação.
- **Áreas:** **Engenharia e produtividade** (média) — Deixar o agente mais econômico e direto

**[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)** · ⭐ 124,8 mil · TypeScript · Apache-2.0

- **O que é:** Memória persistente entre sessões para agentes de IA: registra, comprime e reaproveita o contexto em sessões futuras.
- **Por que importa:** Memória persistente entre sessões para agentes de código: o agente lembra do que já fez no projeto.
- **Áreas:** **Engenharia e produtividade** (alta) — Evitar que o agente esqueça decisões e contexto entre sessões

**[rtk-ai/rtk](https://github.com/rtk-ai/rtk)** · ⭐ 92 mil · Rust · Apache-2.0

- **O que é:** Proxy de linha de comando que reduz em 60–90% o consumo de tokens de LLMs em comandos comuns de desenvolvimento.
- **Por que importa:** Proxy de linha de comando que reduz de 60% a 90% os tokens em comandos comuns de desenvolvimento.
- **Áreas:** **Engenharia e produtividade** (alta) — Economizar tokens e limite de uso dos agentes de código

**[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)** · ⭐ 82,9 mil · Python · Apache-2.0

- **O que é:** Comprime saídas de ferramentas, logs e trechos de RAG antes de enviar ao LLM, reduzindo tokens sem mudar as respostas.
- **Por que importa:** Comprime saídas de ferramentas, logs e trechos de RAG antes do LLM; reduz custo e mantém as respostas.
- **Áreas:** **Engenharia e produtividade** (alta) — Reduzir tokens gastos por agentes de código; **Backend e APIs** (média) — Baixar o custo de chamadas de IA no produto

**[hindsightai/hindsight](https://github.com/hindsightai/hindsight)** · ⭐ 78,5 mil · Python · MIT

- **O que é:** Memória para agentes de IA que aprende com o uso.
- **Por que importa:** Memória para agentes que aprende com as interações; alternativa a soluções de memória mais simples.
- **Áreas:** **Backend e APIs** (média) — Adicionar memória que evolui a agentes do produto
- ⚠️ Projeto recente.

**[mem0ai/mem0](https://github.com/mem0ai/mem0)** · ⭐ 71,2 mil · Python · Apache-2.0

- **O que é:** Camada de memória para agentes e apps de IA: contexto persistente, pronto para produção.
- **Por que importa:** Camada de memória para agentes e apps de IA: guarda preferências e contexto entre conversas, pronta para produção.
- **Áreas:** **Backend e APIs** (alta) — Dar memória de longo prazo a um assistente do produto; **Banco de dados e dados** (média) — Persistir contexto de usuários de forma organizada

**[MemPalace/mempalace](https://github.com/MemPalace/mempalace)** · ⭐ 61,2 mil · Python · MIT

- **O que é:** Sistema de memória para IA open source e gratuito, com bons resultados em benchmarks.
- **Por que importa:** Sistema de memória para IA open source e gratuito, com bons resultados em benchmarks.
- **Áreas:** **Backend e APIs** (média) — Testar memória de longo prazo para agentes sem custo de licença
- ⚠️ Projeto recente.

**[mksglu/context-mode](https://github.com/mksglu/context-mode)** · ⭐ 45,5 mil · JavaScript · outra

- **O que é:** Plugin local e gratuito que tira a saída das ferramentas da janela de contexto do agente de código, guardando-a em sandbox com busca SQLite FTS5.
- **Por que importa:** Reduz muito os tokens gastos com saídas longas de comandos, deixando as sessões mais longas e baratas no Claude Code, Codex e outros.
- **Áreas:** **Engenharia e produtividade** (alta) — Instalar no agente de código para cortar o consumo de contexto com saídas de testes e logs
- ⚠️ Licença não padrão; confira os termos.

**[volcengine/OpenViking](https://github.com/volcengine/OpenViking)** · ⭐ 44,3 mil · Python · AGPL-3.0

- **O que é:** Banco de contexto para agentes de IA, da Volcengine (ByteDance), que unifica memória, base de conhecimento para RAG e skills e evolui com o uso.
- **Por que importa:** Organiza num só lugar o que o agente precisa lembrar e consultar, evitando montar banco vetorial, memória e skills separadamente.
- **Áreas:** **Arquitetura de software** (média) — Centralizar memória e conhecimento dos agentes em uma camada única de contexto; **Banco de dados e dados** (média) — Substituir a combinação de banco vetorial e armazenamento de memória por um serviço só
- ⚠️ Projeto recente; licença AGPL.

**[topoteretes/cognee](https://github.com/topoteretes/cognee)** · ⭐ 34,4 mil · Python · Apache-2.0

- **O que é:** Plataforma open source de memória para agentes de IA, que transforma dados em grafo de conhecimento e vetores para dar memória persistente de longo prazo.
- **Por que importa:** Dá aos agentes memória que sobrevive entre sessões, combinando grafo e busca vetorial, sem precisar montar esse pipeline do zero.
- **Áreas:** **Banco de dados e dados** (média) — Ingerir documentos e dados da empresa num grafo de conhecimento consultável por agentes; **Backend e APIs** (média) — Adicionar memória de longo prazo a um assistente ou agente exposto via API

**[getzep/graphiti](https://github.com/getzep/graphiti)** · ⭐ 34,1 mil · Python · Apache-2.0

- **O que é:** Framework da Zep para construir grafos de conhecimento temporais, atualizados em tempo real, para agentes de IA.
- **Por que importa:** Resolve a memória de agentes que muda com o tempo: registra fatos com validade temporal e permite consultas híbridas (semântica, palavra-chave e grafo) sem reprocessar tudo.
- **Áreas:** **Banco de dados e dados** (alta) — Modelar o histórico de usuários e entidades como grafo temporal em Neo4j ou FalkorDB para consulta por agentes; **Backend e APIs** (média) — Servir a memória dos agentes pelo servidor MCP ou pela API REST incluídos

**[supermemoryai/supermemory](https://github.com/supermemoryai/supermemory)** · ⭐ 32,4 mil · TypeScript · MIT

- **O que é:** Motor de memória e contexto rápido e escalável, com app próprio e uma API de memória, que pode rodar totalmente local.
- **Por que importa:** Oferece uma API pronta para guardar e recuperar memórias e documentos de usuários, evitando montar do zero a camada de memória de um app com IA.
- **Áreas:** **Backend e APIs** (alta) — Chamar a API de memória para personalizar as respostas de assistentes por usuário; **Banco de dados e dados** (média) — Centralizar documentos e notas indexados para recuperação semântica

**[TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory)** · ⭐ 31,8 mil · TypeScript · outra

- **O que é:** Hub de memória para times de agentes que transforma conversas, documentos e código em quatro tipos de memória reutilizável (chat, skills, wiki e grafo de código), com governança e compartilhamento.
- **Por que importa:** Permite que vários agentes e pessoas de um time compartilhem a mesma memória e o mesmo conhecimento, em vez de cada agente começar do zero.
- **Áreas:** **Engenharia e produtividade** (média) — Compartilhar o conhecimento do projeto entre os agentes de código do time; **Banco de dados e dados** (média) — Organizar documentos e código como memória governada e consultável por agentes
- ⚠️ Projeto de abril de 2026 com crescimento de estrelas muito rápido e licença não padrão; verifique os termos e a dependência de serviços da Tencent Cloud.

**[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** · ⭐ 31,2 mil · TypeScript · Apache-2.0

- **O que é:** Memória persistente para agentes de código (Claude Code, Codex, Cursor, Copilot) que guarda e recupera o contexto entre sessões.
- **Por que importa:** Evita reexplicar o projeto a cada sessão, reaproveitando decisões e contexto anteriores do agente.
- **Áreas:** **Engenharia e produtividade** (alta) — Instalar no agente de código para lembrar convenções e decisões do projeto entre sessões
- ⚠️ Projeto de 2026 com crescimento de estrelas muito rápido; os benchmarks citados são do próprio autor.

**[letta-ai/letta](https://github.com/letta-ai/letta)** · ⭐ 25,9 mil · Apache-2.0

- **O que é:** Letta (antigo MemGPT): plataforma para agentes com estado, que guardam memória de longo prazo e aprendem com o uso.
- **Por que importa:** Resolve a memória persistente de agentes (o que lembrar, o que resumir, o que buscar) sem você precisar montar isso do zero.
- **Áreas:** **Backend e APIs** (alta) — Hospedar agentes com memória persistente e acessá-los por API a partir do produto; **Arquitetura de software** (média) — Usar o modelo de memória em camadas como referência ao desenhar agentes de longa duração

**[toon-format/toon](https://github.com/toon-format/toon)** · ⭐ 25,8 mil · TypeScript · MIT

- **O que é:** TOON: formato compacto e legível para enviar dados JSON a LLMs gastando menos tokens, com SDK em TypeScript, CLI e benchmarks.
- **Por que importa:** Reduz o custo e o tamanho do contexto quando o prompt carrega listas de objetos uniformes, como tabelas e resultados de consultas.
- **Áreas:** **Backend e APIs** (média) — Converter resultados tabulares para TOON antes de enviá-los no prompt
- ⚠️ Formato recente (out/2025); a economia é maior em dados tabulares e pequena em estruturas muito aninhadas.


## Conhecimento do código e diagramas

**[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** · ⭐ 167,7 mil · Python · Apache-2.0

- **O que é:** Transforma qualquer base de código (com docs, esquemas SQL, configs e PDFs) em um grafo de conhecimento consultável; skill para Claude Code, Cursor, Codex e Gemini CLI.
- **Por que importa:** Transforma o código, docs, esquemas SQL e configs em um grafo de conhecimento consultável pelo agente; melhora respostas sobre sistemas grandes.
- **Áreas:** **Arquitetura de software** (alta) — Mapear dependências e responsabilidades de um sistema legado; **Banco de dados e dados** (média) — Relacionar esquemas SQL com o código que os usa; **Engenharia e produtividade** (média) — Reduzir o tempo do agente procurando contexto em bases grandes

**[tt-a1i/archify](https://github.com/tt-a1i/archify)** · ⭐ 116,4 mil · JavaScript · Apache-2.0

- **O que é:** Transforma ideias, planos ou código em diagramas interativos ou respostas de uma página; skill para Claude Code, Codex, Cursor e outros.
- **Por que importa:** Skill que transforma ideias, planos ou código em diagramas interativos e diagnóstico de arquitetura; ajuda a explicar e revisar sistemas.
- **Áreas:** **Arquitetura de software** (alta) — Gerar diagnóstico e diagramas da arquitetura atual de um sistema; **Engenharia e produtividade** (média) — Explicar PRs e mudanças com diagramas para revisão

**[KnowifyLab/Understand-Anything](https://github.com/KnowifyLab/Understand-Anything)** · ⭐ 98,6 mil · TypeScript · MIT

- **O que é:** Transforma qualquer código em um grafo de conhecimento interativo para explorar, buscar e fazer perguntas.
- **Por que importa:** Grafo de conhecimento interativo do código para explorar, buscar e perguntar; ótimo para onboarding em projetos desconhecidos.
- **Áreas:** **Arquitetura de software** (alta) — Entender a estrutura de um projeto novo antes de mexer nele; **Engenharia e produtividade** (média) — Acelerar o onboarding de devs em sistemas grandes

**[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** · ⭐ 85 mil · HTML · MIT

- **O que é:** Skill de design de diagramas editoriais para agentes de código: 52 tipos, em HTML + SVG autocontido.
- **Por que importa:** Skill que ensina o agente a gerar diagramas editoriais limpos (52 tipos) em HTML + SVG; melhor que diagramas genéricos em Mermaid.
- **Áreas:** **Arquitetura de software** (alta) — Gerar diagramas de arquitetura e fluxos com visual profissional; **Design e UI/UX** (média) — Produzir diagramas para documentação e apresentações

**[colbymchenry/codegraph](https://github.com/colbymchenry/codegraph)** · ⭐ 81,6 mil · TypeScript · MIT

- **O que é:** Grafo de conhecimento do código pré-indexado e sincronizado, para agentes gastarem menos tokens; roda 100% local.
- **Por que importa:** Grafo do código pré-indexado e sincronizado para agentes; menos tokens e menos chamadas de ferramenta, tudo local.
- **Áreas:** **Engenharia e produtividade** (alta) — Deixar o agente mais rápido e barato em repositórios grandes; **Arquitetura de software** (média) — Consultar dependências entre módulos durante refatorações

**[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** · ⭐ 50,5 mil · C · MIT

- **O que é:** Servidor MCP local que monta um grafo persistente do código, da documentação e da infraestrutura para desenvolvedores e agentes de IA consultarem.
- **Por que importa:** Dá ao agente um mapa estruturado do repositório em vez de ler arquivo por arquivo, o que economiza tokens e ajuda a escolher só os testes afetados por uma mudança.
- **Áreas:** **Arquitetura de software** (alta) — Consultar dependências e o impacto de uma mudança pelo grafo antes de refatorar; **Engenharia e produtividade** (alta) — Conectar o grafo ao Claude Code, Codex ou Cursor para respostas mais precisas sobre o código; **Testes e QA** (média) — Selecionar só os testes afetados por uma alteração
- ⚠️ Projeto recente.

**[abhigyanpatwari/GitNexus](https://github.com/abhigyanpatwari/GitNexus)** · ⭐ 49,4 mil · TypeScript · outra

- **O que é:** Motor de inteligência de código sem servidor que monta um grafo de conhecimento do repositório no navegador ou na linha de comando, com agente de perguntas e servidor MCP.
- **Por que importa:** Dá a agentes de código e ao time um mapa de dependências e chamadas do projeto, ajudando a entender bases grandes e medir o impacto de mudanças sem montar infraestrutura.
- **Áreas:** **Arquitetura de software** (alta) — Explorar dependências e fluxos de chamadas antes de refatorar ou desenhar uma mudança; **Engenharia e produtividade** (alta) — Conectar o grafo via MCP para o agente de código responder com contexto do repositório inteiro
- ⚠️ Licença não padrão; confira os termos antes de uso comercial.

**[DayuanJiang/next-ai-draw-io](https://github.com/DayuanJiang/next-ai-draw-io)** · ⭐ 37,8 mil · TypeScript · Apache-2.0

- **O que é:** Cria e edita diagramas do draw.io conversando com uma IA, como app web, app desktop e servidor MCP para Claude Code, Cursor, Codex e VS Code.
- **Por que importa:** Gera diagramas editáveis de arquitetura e de fluxos a partir de texto, e o agente de código pode desenhá-los direto pelo MCP.
- **Áreas:** **Arquitetura de software** (alta) — Gerar e ajustar diagramas de arquitetura no draw.io a partir de uma descrição; **Engenharia e produtividade** (média) — Pedir ao agente de código que documente um fluxo em diagrama pelo MCP

**[tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph)** · ⭐ 33,4 mil · Python · MIT

- **O que é:** Grafo local de inteligência de código para MCP e CLI: mapeia o repositório de forma persistente para que as ferramentas de IA leiam só o que importa.
- **Por que importa:** Promete reduzir o contexto enviado ao agente em revisões e em repositórios grandes, economizando tokens e melhorando o foco.
- **Áreas:** **Engenharia e produtividade** (alta) — Conectar ao Claude Code via MCP para que revisões de PR consumam menos contexto; **Arquitetura de software** (média) — Consultar dependências e o impacto de mudanças no grafo do código
- ⚠️ Projeto de 2026 com crescimento de estrelas muito rápido; valide no seu repositório os ganhos de contexto anunciados.

**[yamadashy/repomix](https://github.com/yamadashy/repomix)** · ⭐ 30,3 mil · TypeScript · MIT

- **O que é:** Ferramenta que empacota um repositório inteiro num único arquivo otimizado para IA, para enviar a LLMs como Claude, ChatGPT e Gemini.
- **Por que importa:** Resolve rápido o problema de dar o contexto do código a um LLM, com contagem de tokens, filtros, compressão e checagem de segredos.
- **Áreas:** **Engenharia e produtividade** (alta) — Gerar um arquivo do repositório para revisão ou documentação num chat com LLM; **Arquitetura de software** (média) — Enviar o código completo para análise de arquitetura por um modelo de contexto longo

**[ahmedkhaleel2004/gitdiagram](https://github.com/ahmedkhaleel2004/gitdiagram)** · ⭐ 20,9 mil · TypeScript · MIT

- **O que é:** GitDiagram: transforma qualquer repositório do GitHub em um diagrama de arquitetura interativo gerado por LLM (em Mermaid), além de vídeos curtos explicando o código; basta trocar 'hub' por 'diagram' na URL.
- **Por que importa:** Dá em segundos uma visão da estrutura de um repositório desconhecido, o que acelera o onboarding, a avaliação de dependências e a revisão de arquitetura sem desenhar nada à mão.
- **Áreas:** **Arquitetura de software** (alta) — Gerar o diagrama de componentes de um repositório antes de uma revisão de arquitetura ou de adotar uma biblioteca; **Engenharia e produtividade** (média) — Incluir o diagrama gerado no material de onboarding de quem chega a um projeto novo
- ⚠️ Os diagramas são gerados por LLM e podem omitir ou simplificar partes do código; para rodar localmente ou em repositórios privados é preciso fornecer sua própria chave de API.


## RAG e processamento de documentos

**[microsoft/markitdown](https://github.com/microsoft/markitdown)** · ⭐ 205,9 mil · Python · MIT

- **O que é:** Ferramenta em Python para converter arquivos e documentos do Office em Markdown.
- **Por que importa:** Converte PDF, Word, Excel, PowerPoint e outros em Markdown, o formato que LLMs entendem melhor; peça simples e muito útil em pipelines de IA.
- **Áreas:** **Backend e APIs** (alta) — Converter documentos enviados por usuários antes de mandar para a IA; **Banco de dados e dados** (média) — Padronizar documentos para indexação em RAG

**[infiniflow/ragflow](https://github.com/infiniflow/ragflow)** · ⭐ 97,5 mil · Go · Apache-2.0

- **O que é:** Motor de RAG (geração aumentada por recuperação) que virou infraestrutura de contexto para agentes.
- **Por que importa:** Motor de RAG focado em entendimento profundo de documentos (tabelas, layouts); bom para bases de conhecimento complexas.
- **Áreas:** **Backend e APIs** (alta) — Responder perguntas sobre contratos, manuais e PDFs com citações; **Banco de dados e dados** (média) — Estruturar documentos complexos para consulta

**[PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)** · ⭐ 95,3 mil · Python · Apache-2.0

- **O que é:** Kit de OCR que transforma PDFs e imagens em dados estruturados para IA, com suporte a mais de 100 idiomas.
- **Por que importa:** Kit de OCR leve e preciso que transforma imagens e PDFs escaneados em dados estruturados, com mais de 100 idiomas.
- **Áreas:** **Backend e APIs** (alta) — Ler documentos escaneados (notas, formulários) e extrair campos; **Banco de dados e dados** (média) — Digitalizar documentos em papel para o banco de dados

**[opendatalab/MinerU](https://github.com/opendatalab/MinerU)** · ⭐ 90,8 mil · Python · outra

- **O que é:** Converte documentos complexos (PDF, Office) em Markdown/JSON prontos para LLMs.
- **Por que importa:** Converte PDFs e documentos complexos em Markdown/JSON prontos para LLMs, preservando fórmulas e tabelas.
- **Áreas:** **Backend e APIs** (alta) — Processar PDFs de fornecedores ou contratos antes da análise por IA; **Banco de dados e dados** (média) — Extrair tabelas de documentos para o banco

**[redis/redis](https://github.com/redis/redis)** · ⭐ 78,2 mil · C · outra

- **O que é:** Redis: cache e banco em memória para aplicações em tempo real, com estruturas de dados, documentos e busca vetorial.
- **Por que importa:** Cache e banco em memória com estruturas de dados e busca vetorial; peça comum em sistemas com IA para cache, filas e memória semântica.
- **Áreas:** **Banco de dados e dados** (alta) — Usar busca vetorial e cache de respostas de LLM; **Backend e APIs** (alta) — Cache, filas e sessões para APIs de alto desempenho; **Arquitetura de software** (média) — Reduzir latência com uma camada de cache bem desenhada

**[tesseract-ocr/tesseract](https://github.com/tesseract-ocr/tesseract)** · ⭐ 78,2 mil · C++ · Apache-2.0

- **O que é:** Tesseract: motor de OCR open source.
- **Por que importa:** Motor de OCR open source clássico e estável; base de muitas soluções de leitura de documentos.
- **Áreas:** **Backend e APIs** (média) — Adicionar OCR simples a um fluxo de documentos

**[docling-project/docling](https://github.com/docling-project/docling)** · ⭐ 72,7 mil · Python · MIT

- **O que é:** Prepara seus documentos para IA generativa (conversão e extração estruturada).
- **Por que importa:** Extrai a estrutura de documentos (tabelas, títulos, layout) e prepara para IA generativa.
- **Áreas:** **Backend e APIs** (alta) — Extrair tabelas e textos de PDFs com precisão para processamento por IA; **Banco de dados e dados** (média) — Transformar documentos em dados estruturados

**[pathwaycom/pathway](https://github.com/pathwaycom/pathway)** · ⭐ 61,8 mil · Python · outra

- **O que é:** Framework Python de ETL para processamento em streaming, analytics em tempo real, pipelines de LLM e RAG.
- **Por que importa:** Framework Python de ETL em streaming com pipelines de LLM e RAG que se atualizam em tempo real.
- **Áreas:** **Banco de dados e dados** (alta) — Manter índices de RAG sincronizados com dados que mudam o tempo todo; **Backend e APIs** (média) — Processar eventos em tempo real com etapas de IA

**[meilisearch/meilisearch](https://github.com/meilisearch/meilisearch)** · ⭐ 60,4 mil · Rust · outra

- **O que é:** Meilisearch: API de busca muito rápida, com busca híbrida por IA, para sites e aplicações.
- **Por que importa:** Motor de busca muito rápido com busca híbrida (texto + vetores); simples de operar comparado a soluções maiores.
- **Áreas:** **Backend e APIs** (alta) — Adicionar busca instantânea e semântica ao produto; **Banco de dados e dados** (média) — Indexar catálogos e documentos para busca com relevância

**[pathwaycom/serviette](https://github.com/pathwaycom/serviette)** · ⭐ 58,5 mil · Python · MIT

- **O que é:** Servidor de RAG sem código que mantém as respostas sincronizadas com seus documentos.
- **Por que importa:** Servidor de RAG sem código que mantém as respostas sincronizadas com seus documentos e funciona com vários bancos vetoriais.
- **Áreas:** **Backend e APIs** (média) — Subir um serviço de perguntas e respostas sobre documentos rapidamente; **Banco de dados e dados** (média) — Testar diferentes bancos vetoriais sem reescrever código
- ⚠️ Projeto recente.

**[zylon-ai/private-gpt](https://github.com/zylon-ai/private-gpt)** · ⭐ 57,7 mil · Python · Apache-2.0

- **O que é:** Camada de API completa para aplicações de IA privadas com modelos locais: RAG, ferramentas, MCP e texto para SQL.
- **Por que importa:** Camada de API completa para IA privada com modelos locais: RAG, ferramentas, MCP e texto para SQL.
- **Áreas:** **Backend e APIs** (alta) — Expor IA privada para o sistema sem enviar dados a terceiros; **Banco de dados e dados** (média) — Consultar o banco em linguagem natural (texto para SQL); **Segurança e cibersegurança** (média) — Atender requisitos de privacidade mantendo modelos e dados locais

**[run-llama/llama_index](https://github.com/run-llama/llama_index)** · ⭐ 53,4 mil · Python · MIT

- **O que é:** LlamaIndex: plataforma de processamento de documentos para IA.
- **Por que importa:** Framework para conectar dados próprios a LLMs: ingestão, indexação e consulta de documentos.
- **Áreas:** **Backend e APIs** (alta) — Implementar RAG sobre documentos e bancos da empresa; **Banco de dados e dados** (média) — Indexar fontes de dados variadas para consulta por IA

**[milvus-io/milvus](https://github.com/milvus-io/milvus)** · ⭐ 47 mil · Go · Apache-2.0

- **O que é:** Banco de dados vetorial nativo da nuvem e de alto desempenho para busca por similaridade em larga escala.
- **Por que importa:** Opção madura para guardar embeddings e fazer busca semântica em bilhões de vetores, base de sistemas de RAG e recomendação.
- **Áreas:** **Banco de dados e dados** (alta) — Armazenar embeddings e servir busca vetorial para RAG em produção; **DevOps e infraestrutura** (média) — Implantar no Kubernetes quando o volume de vetores crescer

**[facebookresearch/faiss](https://github.com/facebookresearch/faiss)** · ⭐ 42,2 mil · C++ · MIT

- **O que é:** Biblioteca da Meta para busca eficiente por similaridade e agrupamento de vetores densos, com suporte a GPU.
- **Por que importa:** É o motor de busca vetorial por trás de muitos bancos e sistemas de RAG; indicado quando se quer busca semântica embutida no próprio serviço, sem um banco vetorial separado.
- **Áreas:** **Banco de dados e dados** (alta) — Indexar embeddings em memória e fazer busca por vizinhos mais próximos dentro do serviço; **Backend e APIs** (média) — Embutir busca semântica em uma API Python ou C++ sem depender de serviço externo

**[VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex)** · ⭐ 41,4 mil · Python · MIT

- **O que é:** Índice de documentos para RAG sem vetores, baseado em raciocínio: o LLM navega por uma árvore de seções como uma pessoa faria.
- **Por que importa:** Boa opção para documentos longos e estruturados (relatórios, contratos, manuais), em que a busca vetorial por pedaços perde o contexto.
- **Áreas:** **Banco de dados e dados** (média) — Indexar documentos longos pela estrutura de seções em vez de embeddings; **Arquitetura de software** (média) — Avaliar RAG sem banco vetorial quando os documentos têm estrutura clara

**[HKUDS/LightRAG](https://github.com/HKUDS/LightRAG)** · ⭐ 41,4 mil · Python · MIT

- **O que é:** Framework de RAG simples e rápido que combina grafo de conhecimento e busca vetorial (artigo no EMNLP 2025).
- **Por que importa:** Melhora respostas sobre relações entre entidades com custo de indexação menor que outras abordagens de GraphRAG.
- **Áreas:** **Banco de dados e dados** (média) — Montar um índice com grafo de conhecimento sobre a documentação interna; **Backend e APIs** (média) — Expor perguntas sobre a base de conhecimento por API com o servidor do LightRAG

**[datalab-to/marker](https://github.com/datalab-to/marker)** · ⭐ 41,4 mil · Python · Apache-2.0

- **O que é:** Converte PDF (e também DOCX, PPTX e EPUB) para Markdown e JSON com rapidez e alta precisão, incluindo tabelas e equações.
- **Por que importa:** Etapa de ingestão confiável para RAG e agentes: transforma documentos complexos em texto estruturado que o LLM entende bem.
- **Áreas:** **Banco de dados e dados** (média) — Converter acervos de PDFs em Markdown estruturado antes de indexar para RAG
- ⚠️ Verifique a licença dos modelos usados antes de uso comercial.

**[pingcap/tidb](https://github.com/pingcap/tidb)** · ⭐ 40,9 mil · Go · Apache-2.0

- **O que é:** Banco de dados SQL distribuído compatível com MySQL, com transações ACID, análises e busca vetorial nativa, voltado também a cargas de agentes.
- **Por que importa:** Junta dados transacionais, analíticos e vetores no mesmo banco, evitando manter um banco vetorial separado para RAG e memória de agentes.
- **Áreas:** **Banco de dados e dados** (alta) — Guardar dados da aplicação e embeddings no mesmo banco compatível com MySQL; **Arquitetura de software** (média) — Simplificar a arquitetura eliminando bancos separados para análise e vetores

**[Tencent/WeKnora](https://github.com/Tencent/WeKnora)** · ⭐ 40,6 mil · Go · outra

- **O que é:** Plataforma de conhecimento com LLM da Tencent que transforma documentos em RAG consultável, agente de raciocínio e wiki que se mantém sozinha.
- **Por que importa:** Entrega pronta a parte trabalhosa de um RAG corporativo (ingestão, busca, avaliação e multi-tenant), com suporte a modelos locais via Ollama.
- **Áreas:** **Banco de dados e dados** (média) — Transformar a documentação interna em base consultável por RAG; **Backend e APIs** (média) — Integrar perguntas à base de conhecimento ao produto por API
- ⚠️ Licença não padrão; confira os termos.

**[google/langextract](https://github.com/google/langextract)** · ⭐ 40,2 mil · Python · Apache-2.0

- **O que é:** Biblioteca Python do Google para extrair informações estruturadas de textos livres com LLMs, ligando cada dado ao trecho de origem, com visualização interativa.
- **Por que importa:** Facilita extrair campos de documentos sabendo de onde cada informação veio, o que ajuda a auditar e corrigir erros do modelo.
- **Áreas:** **Banco de dados e dados** (alta) — Extrair campos estruturados de textos e documentos para alimentar tabelas; **Backend e APIs** (média) — Criar um serviço de extração de dados de documentos com referência à fonte

**[The-Vibe-Company/quivr](https://github.com/The-Vibe-Company/quivr)** · ⭐ 39,7 mil · Go · MIT

- **O que é:** Motor open source que transforma fluxos contínuos de conteúdo em busca e monitoramento, com ingestão durável, busca híbrida, alertas e plugins.
- **Por que importa:** Útil para indexar fontes que mudam o tempo todo e disparar alertas, combinando busca por palavras e busca semântica.
- **Áreas:** **Banco de dados e dados** (média) — Ingerir e indexar fontes de conteúdo contínuas com busca híbrida; **Backend e APIs** (média) — Configurar alertas e regras de negócio sobre o conteúdo indexado
- ⚠️ O projeto mudou de proposta (antes era um assistente de segundo cérebro com RAG); confira a documentação atual.

**[naptha/tesseract.js](https://github.com/naptha/tesseract.js)** · ⭐ 38,9 mil · JavaScript · Apache-2.0

- **O que é:** OCR em JavaScript puro, via WebAssembly, para mais de 100 idiomas, no navegador ou no Node.
- **Por que importa:** Permite extrair texto de imagens direto no navegador ou no Node, sem um servidor de OCR dedicado.
- **Áreas:** **Frontend** (média) — Ler o texto de imagens enviadas pelo usuário direto no navegador

**[microsoft/graphrag](https://github.com/microsoft/graphrag)** · ⭐ 37,6 mil · Python · MIT

- **O que é:** Sistema modular de RAG baseado em grafos de conhecimento, da Microsoft.
- **Por que importa:** Responde bem a perguntas amplas sobre um acervo inteiro (temas, relações, resumos), onde o RAG vetorial comum falha.
- **Áreas:** **Banco de dados e dados** (média) — Construir um grafo de conhecimento a partir de documentos para consultas globais; **Arquitetura de software** (média) — Comparar GraphRAG com RAG vetorial ao desenhar a busca de um produto
- ⚠️ A indexação consome muitas chamadas de LLM; teste o custo com um acervo pequeno.

**[qdrant/qdrant](https://github.com/qdrant/qdrant)** · ⭐ 36,3 mil · Rust · Apache-2.0

- **O que é:** Banco de dados vetorial e motor de busca vetorial em Rust, de alto desempenho e grande escala, também disponível na nuvem.
- **Por que importa:** Opção rápida e simples de operar para busca semântica e híbrida com filtros, muito usada como base de RAG.
- **Áreas:** **Banco de dados e dados** (alta) — Guardar embeddings com filtros por metadados e servir a busca de um RAG; **DevOps e infraestrutura** (média) — Rodar em contêiner ou cluster próprio com baixo consumo de recursos

**[ocrmypdf/OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF)** · ⭐ 35,7 mil · Python · MPL-2.0

- **O que é:** Adiciona uma camada de texto OCR a PDFs escaneados para que possam ser pesquisados e copiados.
- **Por que importa:** Prepara PDFs escaneados para indexação e RAG, usando o Tesseract por baixo, em lote e pela linha de comando.
- **Áreas:** **Banco de dados e dados** (média) — Tornar PDFs escaneados pesquisáveis antes de indexá-los

**[onyx-dot-app/onyx](https://github.com/onyx-dot-app/onyx)** · ⭐ 34 mil · Python · outra

- **O que é:** Plataforma open source de IA para empresas: chat com qualquer LLM, busca e RAG sobre fontes internas (Slack, Drive, Confluence etc.) e agentes.
- **Por que importa:** Entrega uma busca interna com IA pronta, com dezenas de conectores e controle de permissões, evitando construir um RAG corporativo do zero.
- **Áreas:** **Engenharia e produtividade** (alta) — Montar um assistente que responde com base na documentação, tickets e wikis do time; **Backend e APIs** (média) — Usar a API para embutir busca e respostas com IA em sistemas internos; **DevOps e infraestrutura** (média) — Hospedar no próprio ambiente com Docker ou Kubernetes para manter os dados internos sob controle
- ⚠️ Núcleo open source, mas recursos enterprise têm licença comercial separada.

**[baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR)** · ⭐ 34 mil · Python · MIT

- **O que é:** Projeto de OCR da Baidu focado em analisar documentos longos de uma só vez, sem dividir página por página.
- **Por que importa:** Pode simplificar a ingestão de documentos extensos para RAG; teste com seus próprios documentos antes de adotar.
- **Áreas:** **Banco de dados e dados** (média) — Converter PDFs longos e digitalizados em texto estruturado para indexar em pipelines de RAG
- ⚠️ Lançado em junho de 2026, com pouca informação pública e crescimento de estrelas muito rápido; verifique requisitos de hardware e qualidade.

**[ScrapeGraphAI/Scrapegraph-ai](https://github.com/ScrapeGraphAI/Scrapegraph-ai)** · ⭐ 33,3 mil · Python · MIT

- **O que é:** Biblioteca Python de web scraping com LLMs: você descreve o que quer extrair e ela monta o pipeline e devolve dados estruturados.
- **Por que importa:** Reduz o código frágil de scraping baseado em seletores, útil para coletar dados para RAG ou integrações quando o site muda com frequência.
- **Áreas:** **Banco de dados e dados** (média) — Extrair dados estruturados de sites para alimentar bases ou pipelines de RAG; **Backend e APIs** (média) — Criar integrações com sites que não oferecem API pública
- ⚠️ Cada extração consome chamadas de LLM; avalie o custo e respeite os termos de uso dos sites.

**[opendataloader-project/opendataloader-pdf](https://github.com/opendataloader-project/opendataloader-pdf)** · ⭐ 30,8 mil · Java · Apache-2.0

- **O que é:** Parser de PDF que gera dados prontos para IA (Markdown, JSON com coordenadas, HTML) e ajuda a automatizar a acessibilidade de PDFs.
- **Por que importa:** Extrai texto, tabelas e layout de PDFs localmente, com caixas delimitadoras para citar a fonte no RAG, e ajuda em conformidade de acessibilidade.
- **Áreas:** **Banco de dados e dados** (alta) — Converter PDFs em Markdown ou JSON estruturado para indexação em RAG; **Backend e APIs** (média) — Embutir o parser em serviços Java ou Python de ingestão de documentos

**[JaidedAI/EasyOCR](https://github.com/JaidedAI/EasyOCR)** · ⭐ 30,3 mil · Python · Apache-2.0

- **O que é:** OCR pronto para usar, com mais de 80 idiomas e os principais sistemas de escrita (latino, chinês, árabe, devanágari, cirílico etc.).
- **Por que importa:** Extrai texto de imagens com poucas linhas de Python, útil para digitalizar documentos ou alimentar pipelines de busca.
- **Áreas:** **Banco de dados e dados** (média) — Extrair texto de imagens e documentos digitalizados para indexar; **Backend e APIs** (média) — Adicionar leitura de texto em imagens a um serviço em Python

**[chroma-core/chroma](https://github.com/chroma-core/chroma)** · ⭐ 30 mil · Rust · Apache-2.0

- **O que é:** Banco de dados open source de embeddings e infraestrutura de busca para IA.
- **Por que importa:** Um dos jeitos mais simples de começar com busca vetorial: roda embutido em Python ou JavaScript ou como servidor, bom para protótipos e RAG de pequeno a médio porte.
- **Áreas:** **Banco de dados e dados** (alta) — Armazenar embeddings e fazer busca semântica para RAG; **Backend e APIs** (média) — Embutir busca vetorial em serviços Python ou JavaScript

**[deepset-ai/haystack](https://github.com/deepset-ai/haystack)** · ⭐ 27,4 mil · Python · Apache-2.0

- **O que é:** Framework open source de orquestração de IA, da deepset, para aplicações com LLM prontas para produção: pipelines modulares e agentes com controle explícito de recuperação, roteamento, memória e geração.
- **Por que importa:** Pipelines explícitos e testáveis para RAG e agentes, com muitas integrações de bancos vetoriais e modelos; bom quando se quer controle e transparência.
- **Áreas:** **Backend e APIs** (alta) — Montar pipelines de RAG e agentes em Python e servi-los como API; **Arquitetura de software** (média) — Desenhar fluxos de recuperação e roteamento como componentes reutilizáveis

**[typesense/typesense](https://github.com/typesense/typesense)** · ⭐ 27,3 mil · C++ · GPL-3.0

- **O que é:** Motor de busca open source rápido, em memória e tolerante a erros de digitação, alternativa ao Algolia e ao Pinecone, com busca vetorial e semântica.
- **Por que importa:** Combina busca textual e vetorial num só serviço simples de operar, útil tanto para busca em produtos quanto para RAG.
- **Áreas:** **Backend e APIs** (alta) — Adicionar busca instantânea com filtros e facetas via API; **Banco de dados e dados** (média) — Indexar embeddings para busca híbrida em RAG
- ⚠️ Licença GPL-3.0: verifique as obrigações se for distribuir versões modificadas.

**[Cinnamon/kotaemon](https://github.com/Cinnamon/kotaemon)** · ⭐ 26 mil · Python · Apache-2.0

- **O que é:** Kotaemon: interface open source baseada em RAG para conversar com documentos, com suporte a modelos locais e de API.
- **Por que importa:** Entrega pronto um app de perguntas e respostas sobre documentos, com citações, útil como ferramenta interna ou referência de RAG.
- **Áreas:** **Banco de dados e dados** (média) — Montar uma base de consulta sobre documentação interna com respostas que citam a fonte
- ⚠️ Último commit em jul/2026; acompanhe o ritmo de manutenção.

**[HKUDS/RAG-Anything](https://github.com/HKUDS/RAG-Anything)** · ⭐ 25,9 mil · Python · MIT

- **O que é:** RAG-Anything (HKUDS): framework de RAG completo para documentos multimodais, com texto, imagens, tabelas e fórmulas.
- **Por que importa:** Indexa documentos complexos sem perder tabelas e figuras, o que melhora as respostas quando o conhecimento não está só em texto corrido.
- **Áreas:** **Banco de dados e dados** (média) — Indexar manuais e relatórios com tabelas e imagens para consulta por agentes; **Backend e APIs** (média) — Usar como motor de recuperação de um assistente sobre documentos técnicos

**[deepseek-ai/DeepSeek-OCR](https://github.com/deepseek-ai/DeepSeek-OCR)** · ⭐ 24,3 mil · Python · MIT

- **O que é:** DeepSeek-OCR: modelo de OCR da DeepSeek que comprime o texto de documentos em poucos tokens visuais.
- **Por que importa:** Extrai texto e layout de documentos com bom custo e mostra uma forma de reduzir o contexto enviado a LLMs.
- **Áreas:** **Banco de dados e dados** (média) — Converter PDFs e imagens de documentos em texto estruturado para pipelines de RAG
- ⚠️ Modelo de pesquisa; sem atualizações desde jan/2026.

**[pgvector/pgvector](https://github.com/pgvector/pgvector)** · ⭐ 24,2 mil · C · outra

- **O que é:** pgvector: extensão de busca vetorial por similaridade dentro do Postgres.
- **Por que importa:** Permite fazer RAG e busca semântica no banco que você já usa, sem adotar outro banco vetorial.
- **Áreas:** **Banco de dados e dados** (alta) — Guardar embeddings ao lado dos dados relacionais e consultar por similaridade com SQL; **Backend e APIs** (média) — Implementar busca semântica e recomendação direto nas consultas da API

**[sinaptik-ai/pandas-ai](https://github.com/sinaptik-ai/pandas-ai)** · ⭐ 24 mil · Python · outra

- **O que é:** PandasAI: biblioteca Python para analisar dados conversando em linguagem natural com bancos SQL, CSV e parquet, usando LLMs.
- **Por que importa:** Permite que pessoas sem SQL façam perguntas sobre os dados, com o LLM gerando e executando a análise.
- **Áreas:** **Banco de dados e dados** (alta) — Responder perguntas sobre tabelas e arquivos de dados em linguagem natural
- ⚠️ Sem commits desde out/2025; parte do código fica sob licença comercial.

**[BuilderIO/gpt-crawler](https://github.com/BuilderIO/gpt-crawler)** · ⭐ 22,4 mil · TypeScript · ISC

- **O que é:** GPT Crawler (Builder.io): rastreia um site e gera arquivos de conhecimento para criar um GPT personalizado ou alimentar um RAG.
- **Por que importa:** Transforma rapidamente a documentação de um site em base de conhecimento para assistentes.
- **Áreas:** **Banco de dados e dados** (média) — Extrair o conteúdo da documentação do produto para indexar num assistente
- ⚠️ Sem atualizações desde jul/2025.

**[PromtEngineer/localGPT](https://github.com/PromtEngineer/localGPT)** · ⭐ 22,2 mil · Python · MIT

- **O que é:** LocalGPT: converse com seus documentos localmente usando modelos abertos, sem que os dados saiam do dispositivo.
- **Por que importa:** Opção de RAG totalmente local para documentos sensíveis que não podem ir para APIs externas.
- **Áreas:** **Segurança e cibersegurança** (média) — Consultar documentos confidenciais com IA sem enviar dados para fora da empresa

**[datalab-to/surya](https://github.com/datalab-to/surya)** · ⭐ 21,7 mil · Python · Apache-2.0

- **O que é:** Surya: OCR, análise de layout, ordem de leitura e reconhecimento de tabelas em mais de 90 idiomas.
- **Por que importa:** Extrai texto e estrutura de documentos com qualidade, inclusive tabelas, etapa crítica em pipelines de RAG sobre PDFs.
- **Áreas:** **Banco de dados e dados** (média) — Converter documentos escaneados em texto estruturado antes de indexar
- ⚠️ Confira a licença dos pesos do modelo antes de uso comercial.

**[NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology)** · ⭐ 21,2 mil · Python · Apache-2.0

- **O que é:** Framework Python da NVIDIA para construir camadas semânticas de raciocínio em grafo (ontologias) sobre os dados, com geração determinística de consultas e recuperação de contexto para LLMs e agentes.
- **Por que importa:** Dá ao agente um mapa explícito do significado dos dados, o que torna as consultas geradas mais previsíveis e as respostas mais fáceis de explicar do que em um RAG só com busca vetorial; vale considerar quando o agente precisa consultar bases estruturadas com precisão.
- **Áreas:** **Banco de dados e dados** (alta) — Modelar entidades e relações dos dados numa ontologia para que o agente gere consultas corretas e rastreáveis; **Backend e APIs** (média) — Expor a camada semântica como fonte de contexto para os agentes e assistentes do produto
- ⚠️ Projeto recente (abril de 2026) e ainda pouco documentado em uso real; avalie a estabilidade da API antes de levar para produção.

**[firecrawl/pdf-inspector](https://github.com/firecrawl/pdf-inspector)** · ⭐ 20,5 mil · Rust · MIT

- **O que é:** Biblioteca Rust (com bindings para Python e Node.js) que inspeciona PDFs, detecta se são escaneados ou de texto e extrai o conteúdo.
- **Por que importa:** Decide quais PDFs precisam de OCR e quais podem ter o texto extraído direto, economizando tempo e custo em pipelines de documentos.
- **Áreas:** **Banco de dados e dados** (média) — Classificar PDFs na entrada do pipeline e mandar só os escaneados para OCR; **Backend e APIs** (média) — Extrair texto de PDFs enviados por usuários com baixa latência
- ⚠️ Projeto recente (fev/2026); avalie a maturidade antes de adotar.


## Modelos, inferência e gateways

**[ollama/ollama](https://github.com/ollama/ollama)** · ⭐ 192,1 mil · Go · MIT

- **O que é:** Roda modelos de IA localmente (Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma e outros).
- **Por que importa:** Forma mais simples de rodar LLMs abertos localmente com uma API; ideal para desenvolvimento, privacidade e reduzir custo.
- **Áreas:** **Backend e APIs** (alta) — Integrar o sistema a um LLM local via API compatível; **Segurança e cibersegurança** (média) — Processar dados sensíveis sem enviá-los a provedores externos; **DevOps e infraestrutura** (média) — Servir modelos internos em servidores próprios

**[Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)** · ⭐ 154,2 mil · Python · GPL-3.0

- **O que é:** Interface, API e backend modulares para modelos de difusão (imagens com IA) em formato de grafo de nós.
- **Por que importa:** Interface e backend em nós para modelos de difusão (imagem e vídeo); permite montar pipelines de geração reproduzíveis e expor como API.
- **Áreas:** **Design e UI/UX** (média) — Gerar imagens e variações de assets com pipelines controlados; **Backend e APIs** (média) — Expor geração de imagens como serviço para o produto

**[ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)** · ⭐ 141,5 mil · C++ · MIT

- **O que é:** Inferência de LLMs em C/C++.
- **Por que importa:** Motor de inferência de LLMs em C/C++ que roda até em CPU; base do Ollama e de muitas ferramentas locais.
- **Áreas:** **Backend e APIs** (média) — Embutir inferência local eficiente em aplicações; **DevOps e infraestrutura** (média) — Rodar modelos em hardware modesto ou na borda

**[openai/whisper](https://github.com/openai/whisper)** · ⭐ 117,2 mil · Python · MIT

- **O que é:** Whisper: reconhecimento de fala robusto da OpenAI.
- **Por que importa:** Modelo de reconhecimento de fala robusto e multilíngue (inclui português); base para transcrição em produtos.
- **Áreas:** **Backend e APIs** (alta) — Transcrever áudios e reuniões dentro do sistema

**[deepseek-ai/DeepSeek-V3](https://github.com/deepseek-ai/DeepSeek-V3)** · ⭐ 105,1 mil · Python · MIT

- **O que é:** Modelo de linguagem DeepSeek-V3.
- **Por que importa:** Modelo de linguagem aberto de alto desempenho; opção para rodar ou contratar IA com custo menor.
- **Áreas:** **Backend e APIs** (média) — Usar um modelo aberto forte em funcionalidades de texto e código

**[vllm-project/vllm](https://github.com/vllm-project/vllm)** · ⭐ 100 mil · Python · Apache-2.0

- **O que é:** Motor de inferência e serving de LLMs com alta vazão e uso eficiente de memória.
- **Por que importa:** Servidor de inferência de LLMs com alta vazão e uso eficiente de GPU; padrão para servir modelos abertos em produção.
- **Áreas:** **DevOps e infraestrutura** (alta) — Servir modelos abertos em produção com bom desempenho por GPU; **Backend e APIs** (média) — Oferecer API compatível com OpenAI para os serviços internos

**[deepseek-ai/DeepSeek-R1](https://github.com/deepseek-ai/DeepSeek-R1)** · ⭐ 92,1 mil · MIT

- **O que é:** Modelo de raciocínio DeepSeek-R1.
- **Por que importa:** Modelo aberto de raciocínio; útil para tarefas que exigem passo a passo, como análise e planejamento.
- **Áreas:** **Backend e APIs** (média) — Aplicar raciocínio em tarefas complexas com modelo aberto

**[nomic-ai/gpt4all](https://github.com/nomic-ai/gpt4all)** · ⭐ 77,3 mil · C++ · MIT

- **O que é:** GPT4All: roda LLMs localmente em qualquer dispositivo; open source e liberado para uso comercial.
- **Por que importa:** Roda LLMs localmente em qualquer computador, com app desktop e SDK; liberado para uso comercial.
- **Áreas:** **Backend e APIs** (média) — Adicionar IA local a aplicações desktop ou internas

**[BerriAI/litellm](https://github.com/BerriAI/litellm)** · ⭐ 66,5 mil · Python · outra

- **O que é:** Gateway de IA: chame mais de 100 APIs de LLM no formato da OpenAI, com controle de custo, guardrails, balanceamento e logs.
- **Por que importa:** Gateway que chama mais de 100 APIs de LLM no mesmo formato, com controle de custos, limites, fallback e logs.
- **Áreas:** **Backend e APIs** (alta) — Centralizar chamadas de IA do sistema com troca fácil de provedor; **Arquitetura de software** (alta) — Desacoplar o produto de um fornecedor de modelo específico; **DevOps e infraestrutura** (média) — Monitorar custo e uso de IA por time ou cliente

**[ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp)** · ⭐ 56,6 mil · C++ · MIT

- **O que é:** Versão em C/C++ do modelo Whisper da OpenAI (transcrição de fala).
- **Por que importa:** Versão eficiente do Whisper em C/C++ que roda localmente até em CPU e dispositivos menores.
- **Áreas:** **Backend e APIs** (média) — Transcrição local e rápida sem depender de API

**[QuantumNous/new-api](https://github.com/QuantumNous/new-api)** · ⭐ 54,5 mil · Go · AGPL-3.0

- **O que é:** Gateway de IA auto-hospedado com APIs compatíveis com OpenAI, Claude e Gemini, controle de acesso e contabilidade de custos.
- **Por que importa:** Gateway de IA auto-hospedado com APIs compatíveis com OpenAI, Claude e Gemini, controle de acesso e contabilidade de custos.
- **Áreas:** **Backend e APIs** (média) — Distribuir acesso a modelos para vários sistemas com cotas e chaves próprias; **DevOps e infraestrutura** (média) — Controlar gastos com IA por projeto

**[mudler/LocalAI](https://github.com/mudler/LocalAI)** · ⭐ 51,3 mil · Go · MIT

- **O que é:** LocalAI: motor de IA open source para rodar LLMs, visão, voz, imagem e vídeo em qualquer hardware, sem GPU.
- **Por que importa:** Motor de IA open source compatível com a API da OpenAI para texto, imagem, voz e vídeo, sem exigir GPU.
- **Áreas:** **Backend e APIs** (alta) — Trocar a API da OpenAI por uma local sem mudar o código; **DevOps e infraestrutura** (média) — Rodar IA em servidores próprios sem GPU

**[exo-explore/exo](https://github.com/exo-explore/exo)** · ⭐ 49 mil · Python · Apache-2.0

- **O que é:** Roda modelos de IA de ponta localmente, distribuindo a inferência entre vários dispositivos da rede, como Macs e PCs.
- **Por que importa:** Permite somar a memória de várias máquinas para rodar modelos grandes sem nuvem, útil para manter dados privados ou testar modelos abertos.
- **Áreas:** **DevOps e infraestrutura** (média) — Montar um cluster local de inferência com máquinas que o time já tem

**[oobabooga/textgen](https://github.com/oobabooga/textgen)** · ⭐ 47,8 mil · Python · AGPL-3.0

- **O que é:** App desktop open source para rodar LLMs locais, com texto, visão, chamada de ferramentas e API compatível com OpenAI e Anthropic.
- **Por que importa:** Jeito simples de testar modelos abertos na própria máquina e expô-los por uma API compatível, mantendo os dados privados.
- **Áreas:** **Backend e APIs** (média) — Servir um modelo local por API compatível com OpenAI para desenvolvimento e testes
- ⚠️ Licença AGPL: verifique antes de uso comercial fechado.

**[lyogavin/airllm](https://github.com/lyogavin/airllm)** · ⭐ 44,8 mil · Jupyter Notebook · Apache-2.0

- **O que é:** Biblioteca que roda LLMs muito grandes em GPUs com pouca memória, como 4 GB, carregando o modelo camada por camada.
- **Por que importa:** Permite experimentar modelos grandes em hardware modesto, útil para testes e estudos quando não há GPU potente disponível.
- ⚠️ Economiza memória à custa de velocidade: a inferência fica bem mais lenta e pouco indicada para produção.

**[Kong/kong](https://github.com/Kong/kong)** · ⭐ 44,6 mil · Lua · Apache-2.0

- **O que é:** Gateway de APIs e de IA nativo da nuvem, com plugins para autenticação, limite de requisições e roteamento entre provedores de LLM.
- **Por que importa:** Centraliza o tráfego de APIs e de chamadas a LLMs com controle de custo, segurança e observabilidade, sem mudar o código dos serviços.
- **Áreas:** **Backend e APIs** (alta) — Expor e proteger APIs e chamadas a LLMs com autenticação e limite de requisições; **DevOps e infraestrutura** (alta) — Rodar como ingress no Kubernetes com políticas centralizadas; **Segurança e cibersegurança** (média) — Aplicar políticas de acesso e filtragem de prompts nas chamadas a modelos

**[microsoft/BitNet](https://github.com/microsoft/BitNet)** · ⭐ 43,2 mil · C++ · MIT

- **O que é:** Framework oficial da Microsoft para inferência de LLMs de 1 bit (como o BitNet b1.58), otimizado para CPU.
- **Por que importa:** Mostra como rodar modelos quantizados ao extremo em CPU comum, com bem menos memória e energia, útil para IA local ou embarcada.
- ⚠️ Funciona só com modelos treinados no formato de 1 bit, que ainda são poucos.

**[AlexsJones/llmfit](https://github.com/AlexsJones/llmfit)** · ⭐ 42,3 mil · Rust · MIT

- **O que é:** Ferramenta de linha de comando que descobre, com um comando, quais modelos e provedores rodam bem no seu hardware.
- **Por que importa:** Evita tentativa e erro ao escolher um modelo local, indicando o que cabe na memória e no processador disponíveis.
- **Áreas:** **DevOps e infraestrutura** (média) — Verificar quais modelos locais cabem nas máquinas do time ou do servidor antes de instalar
- ⚠️ Projeto recente.

**[sgl-project/sglang](https://github.com/sgl-project/sglang)** · ⭐ 40,4 mil · Python · Apache-2.0

- **O que é:** Framework de alto desempenho para servir LLMs e modelos multimodais.
- **Por que importa:** Uma das opções mais rápidas para servir modelos abertos em produção, com cache de prefixo e boa vazão; alternativa ao vLLM.
- **Áreas:** **DevOps e infraestrutura** (alta) — Servir modelos abertos em GPUs com API compatível com OpenAI; **Backend e APIs** (média) — Reduzir a latência de apps com prompts repetidos usando o cache de prefixo

**[lm-sys/FastChat](https://github.com/lm-sys/FastChat)** · ⭐ 39,5 mil · Python · Apache-2.0

- **O que é:** Plataforma aberta para treinar, servir e avaliar modelos de linguagem grandes; repositório de origem do Vicuna e do Chatbot Arena.
- **Por que importa:** Reúne servidor com API compatível com OpenAI, interface web e ferramentas de avaliação de modelos abertos, útil para estudar e comparar LLMs.
- **Áreas:** **Backend e APIs** (média) — Servir modelos abertos com API compatível com OpenAI em ambiente de testes
- ⚠️ Atividade menor nos últimos meses; para servir em produção, vLLM e SGLang são mais usados hoje.

**[musistudio/claude-code-router](https://github.com/musistudio/claude-code-router)** · ⭐ 38,8 mil · TypeScript · MIT

- **O que é:** Plano de controle local que roteia o Claude Code e outros agentes de IA entre diferentes modelos e provedores.
- **Por que importa:** Permite usar o Claude Code com modelos mais baratos ou locais em tarefas simples e escolher o modelo por tipo de tarefa, reduzindo custo.
- **Áreas:** **Engenharia e produtividade** (média) — Rotear tarefas do agente de código para modelos diferentes conforme custo e complexidade

**[songquanpeng/one-api](https://github.com/songquanpeng/one-api)** · ⭐ 37,6 mil · JavaScript · MIT

- **O que é:** Sistema de gestão e distribuição de APIs de LLM que unifica OpenAI, Azure, Claude, Gemini, DeepSeek e modelos chineses sob uma API única, com controle de chaves.
- **Por que importa:** Centraliza chaves, cotas e provedores atrás de uma API compatível com OpenAI, facilitando trocar de modelo sem mudar a aplicação.
- **Áreas:** **Backend e APIs** (média) — Colocar um gateway único na frente de vários provedores de LLM; **DevOps e infraestrutura** (média) — Controlar chaves e cotas de uso por equipe ou projeto
- ⚠️ Pouca atividade desde janeiro de 2026; o fork new-api é mais ativo.

**[huggingface/diffusers](https://github.com/huggingface/diffusers)** · ⭐ 35,2 mil · Python · Apache-2.0

- **O que é:** Biblioteca do Hugging Face com modelos de difusão de ponta para gerar imagens, vídeo e áudio em PyTorch.
- **Por que importa:** Base padrão para integrar geração de imagens em produtos e pipelines próprios, com dezenas de modelos abertos prontos.
- **Áreas:** **Backend e APIs** (média) — Integrar geração de imagens com modelos abertos em um serviço próprio

**[openai/openai-python](https://github.com/openai/openai-python)** · ⭐ 32,5 mil · Python · Apache-2.0

- **O que é:** Biblioteca oficial em Python para a API da OpenAI.
- **Por que importa:** É o caminho padrão e tipado para chamar modelos da OpenAI (e APIs compatíveis) em Python, com streaming, retentativas e suporte assíncrono.
- **Áreas:** **Backend e APIs** (alta) — Integrar chat, embeddings e chamadas de ferramentas de LLM a serviços em Python

**[modular/modular](https://github.com/modular/modular)** · ⭐ 30,3 mil · Mojo · outra

- **O que é:** Plataforma Modular, com o MAX (inferência de modelos de IA de alto desempenho) e a linguagem Mojo.
- **Por que importa:** Promete servir modelos com alto desempenho em GPUs de vários fabricantes e escrever kernels em Mojo, uma linguagem com sintaxe próxima do Python.
- **Áreas:** **DevOps e infraestrutura** (média) — Servir LLMs com endpoint compatível com a OpenAI usando o MAX
- ⚠️ Parte dos componentes usa licença própria da Modular; verifique as condições de uso comercial.

**[deepseek-ai/DeepInfer](https://github.com/deepseek-ai/DeepInfer)** · ⭐ 28,3 mil · Python · Apache-2.0

- **O que é:** Framework de inferência de alto desempenho e larga escala para os modelos da DeepSeek.
- **Por que importa:** Para quem hospeda modelos DeepSeek em clusters de GPU, pode trazer otimizações feitas pelo próprio criador dos modelos.
- **Áreas:** **DevOps e infraestrutura** (média) — Servir modelos DeepSeek em escala em clusters de GPU próprios
- ⚠️ Lançado em outubro de 2026, com crescimento de estrelas muito rápido; ainda há pouca experiência da comunidade em produção.

**[SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper)** · ⭐ 28 mil · Python · MIT

- **O que é:** Reimplementação do Whisper com CTranslate2, bem mais rápida e com menos uso de memória.
- **Por que importa:** Torna viável transcrever áudio localmente e em escala, com quantização para CPU e GPU.
- **Áreas:** **Backend e APIs** (alta) — Criar um serviço próprio de transcrição de áudio

**[QwenLM/Qwen3](https://github.com/QwenLM/Qwen3)** · ⭐ 27,9 mil · Python

- **O que é:** Repositório da série de modelos de linguagem Qwen3, da equipe Qwen (Alibaba Cloud), com instruções de uso e implantação.
- **Por que importa:** Modelos abertos fortes em código e raciocínio, que podem rodar localmente ou no seu servidor para reduzir custo e manter os dados internos.
- **Áreas:** **Backend e APIs** (média) — Servir os modelos com vLLM, SGLang ou Ollama atrás de uma API compatível com a OpenAI; **DevOps e infraestrutura** (média) — Hospedar um LLM próprio para cargas sensíveis a privacidade ou custo
- ⚠️ O repositório traz documentação e exemplos (os pesos ficam no Hugging Face) e está sem commits desde janeiro de 2026; confira versões mais novas da família Qwen.

**[m-bain/whisperX](https://github.com/m-bain/whisperX)** · ⭐ 27,3 mil · Python · BSD-2-Clause

- **O que é:** Reconhecimento automático de fala sobre o Whisper, com marcação de tempo por palavra e identificação de quem fala (diarização).
- **Por que importa:** Entrega transcrições com tempos precisos e separação de falantes, úteis para legendas, atas e busca em gravações.
- **Áreas:** **Backend e APIs** (média) — Processar gravações de reuniões em lote, com transcrição e falantes identificados
- ⚠️ A diarização depende de modelos do pyannote no Hugging Face, com termos de uso próprios.

**[experientiallabs/experiential](https://github.com/experientiallabs/experiential)** · ⭐ 27,3 mil · Python · Apache-2.0

- **O que é:** Gateway open source para modelos de IA, sem taxa sobre o preço, que atende chaves próprias (BYOK), modelos auto-hospedados e mais de mil modelos de marketplace; aprende com o tráfego para reduzir custos e recomendar modelos.
- **Por que importa:** Centraliza o acesso a vários provedores de LLM num só ponto e promete cortar custo escolhendo o modelo certo para cada chamada, inclusive treinando um modelo próprio a partir do uso.
- **Áreas:** **Backend e APIs** (média) — Colocar o gateway entre a aplicação e os provedores de LLM para trocar de modelo sem mexer no código; **DevOps e infraestrutura** (média) — Acompanhar custo e uso de modelos por rota e testar modelos mais baratos com o tráfego real
- ⚠️ Projeto recente (jun/2026) com crescimento rápido de estrelas; avalie a maturidade antes de colocar em produção.

**[mozilla-ai/llamafile](https://github.com/mozilla-ai/llamafile)** · ⭐ 27 mil · C++ · outra

- **O que é:** Distribui e roda LLMs a partir de um único arquivo executável, que funciona na maioria dos sistemas operacionais.
- **Por que importa:** Facilita levar um modelo local para qualquer máquina sem instalação, com servidor compatível com a API da OpenAI.
- **Áreas:** **DevOps e infraestrutura** (média) — Distribuir um modelo local como binário único para ambientes isolados; **Backend e APIs** (média) — Subir um endpoint compatível com a OpenAI para testes locais

**[magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)** · ⭐ 26,4 mil · Rust · Apache-2.0

- **O que é:** Motor de inferência open source, escrito em Rust, que distribui o modelo entre GPU, RAM e SSD para rodar LLMs em Macs e PCs comuns. Funciona com Apple Silicon, NVIDIA, AMD, Intel ou só CPU.
- **Por que importa:** Permite testar e usar modelos maiores localmente sem comprar GPU com muita memória, o que reduz custo e mantém dados sensíveis na máquina. Vale comparar com llama.cpp e Ollama quando o modelo não cabe inteiro na VRAM.
- **Áreas:** **Engenharia e produtividade** (média) — Rodar um modelo local maior do que a VRAM disponível para apoiar agentes de código e testes de prompts sem depender de API paga; **DevOps e infraestrutura** (média) — Avaliar a execução de modelos em máquinas de desenvolvimento ou servidores sem GPU dedicada, medindo a perda de velocidade ao usar RAM e SSD
- ⚠️ Projeto criado em junho de 2026 com crescimento muito rápido de estrelas; valide desempenho e estabilidade com seus próprios testes antes de adotar.

**[antirez/ds4](https://github.com/antirez/ds4)** · ⭐ 25,4 mil · C · MIT

- **O que é:** Motor de inferência local dos modelos DeepSeek 4 (Flash e PRO), criado por antirez, para Metal, CUDA e ROCm.
- **Por que importa:** Permite rodar os modelos DeepSeek 4 em hardware próprio, útil quando dados não podem sair da empresa.
- **Áreas:** **DevOps e infraestrutura** (média) — Testar a hospedagem local do DeepSeek 4 em GPUs próprias ou em Macs
- ⚠️ Projeto recente (mai/2026) e voltado a uma única família de modelos.

**[mlc-ai/mlc-llm](https://github.com/mlc-ai/mlc-llm)** · ⭐ 23,8 mil · Python · Apache-2.0

- **O que é:** MLC LLM: motor de deploy de LLMs que usa compilação de ML para rodar modelos em GPUs, celulares e navegadores.
- **Por que importa:** Permite levar o mesmo modelo para plataformas muito diferentes (iOS, Android, WebGPU, servidores) com bom desempenho.
- **Áreas:** **DevOps e infraestrutura** (média) — Compilar e servir modelos abertos em hardware variado, inclusive dispositivos móveis

**[guidance-ai/guidance](https://github.com/guidance-ai/guidance)** · ⭐ 21,8 mil · Jupyter Notebook · MIT

- **O que é:** Guidance: linguagem para controlar LLMs, restringindo a saída com gramáticas, regex e JSON e intercalando geração e lógica.
- **Por que importa:** Garante saídas no formato exato esperado, reduzindo validações e novas tentativas em integrações com LLM.
- **Áreas:** **Backend e APIs** (média) — Forçar respostas de modelos locais em JSON ou formatos estruturados válidos

**[openai/gpt-oss](https://github.com/openai/gpt-oss)** · ⭐ 20,7 mil · Python · Apache-2.0

- **O que é:** gpt-oss: modelos de pesos abertos da OpenAI (120b e 20b), com código de referência para inferência e uso de ferramentas.
- **Por que importa:** Modelos de raciocínio com licença Apache-2.0 que podem rodar em infraestrutura própria, inclusive o de 20b em hardware modesto.
- **Áreas:** **DevOps e infraestrutura** (média) — Hospedar um modelo aberto para cargas que não podem sair da empresa; **Backend e APIs** (média) — Usar o modelo de 20b como alternativa barata para tarefas de raciocínio no backend

**[QwenLM/Qwen3-VL](https://github.com/QwenLM/Qwen3-VL)** · ⭐ 20,4 mil · Jupyter Notebook · Apache-2.0

- **O que é:** Qwen3-VL: série de modelos multimodais (texto, imagem e vídeo) da equipe Qwen, da Alibaba Cloud.
- **Por que importa:** Modelos abertos fortes em entender imagens, documentos e telas, úteis para extração de dados e agentes que operam interfaces.
- **Áreas:** **Backend e APIs** (média) — Extrair dados de imagens e documentos com um modelo aberto hospedado internamente
- ⚠️ Sem atualizações no repositório desde jan/2026.


## Treino e frameworks de ML

**[tensorflow/tensorflow](https://github.com/tensorflow/tensorflow)** · ⭐ 200,5 mil · C++ · Apache-2.0

- **O que é:** Framework open source de Machine Learning.
- **Por que importa:** Framework de machine learning do Google, forte em produção e em dispositivos (TensorFlow Lite).
- **Áreas:** **Backend e APIs** (média) — Servir modelos de ML em produção ou em dispositivos móveis

**[huggingface/transformers](https://github.com/huggingface/transformers)** · ⭐ 170,6 mil · Python · Apache-2.0

- **O que é:** Transformers: framework de definição de modelos de ML de ponta para texto, visão, áudio e multimodal, em inferência e treino.
- **Por que importa:** Biblioteca padrão para usar e ajustar modelos de texto, visão e áudio do Hugging Face.
- **Áreas:** **Backend e APIs** (alta) — Usar modelos prontos de classificação, extração e embeddings no backend; **Banco de dados e dados** (média) — Gerar embeddings para busca semântica

**[pytorch/pytorch](https://github.com/pytorch/pytorch)** · ⭐ 106,6 mil · Python · outra

- **O que é:** PyTorch: tensores e redes neurais dinâmicas em Python com aceleração por GPU.
- **Por que importa:** Framework de deep learning mais usado em pesquisa e produção; base de boa parte dos modelos atuais.
- **Áreas:** **Backend e APIs** (média) — Treinar ou servir modelos próprios quando APIs prontas não atendem

**[opencv/opencv](https://github.com/opencv/opencv)** · ⭐ 92,4 mil · C++ · Apache-2.0

- **O que é:** OpenCV: biblioteca open source de visão computacional.
- **Por que importa:** Biblioteca de visão computacional mais usada; base para processamento de imagens e vídeo.
- **Áreas:** **Backend e APIs** (média) — Processar imagens (recorte, detecção, leitura) no backend

**[unslothai/unsloth](https://github.com/unslothai/unsloth)** · ⭐ 86,3 mil · Python · Apache-2.0

- **O que é:** Interface local para rodar e treinar LLMs e modelos de difusão, com suporte a vários formatos e modelos.
- **Por que importa:** Ajuste fino (fine-tuning) de LLMs mais rápido e com menos memória, com interface local.
- **Áreas:** **Backend e APIs** (média) — Especializar um modelo aberto no vocabulário e nas tarefas do cliente

**[hiyouga/LlamaFactory](https://github.com/hiyouga/LlamaFactory)** · ⭐ 76,8 mil · Python · Apache-2.0

- **O que é:** Fine-tuning eficiente e unificado de mais de 100 LLMs e modelos de visão e linguagem.
- **Por que importa:** Ajuste fino unificado de mais de 100 LLMs e modelos de visão, com interface web.
- **Áreas:** **Backend e APIs** (média) — Fazer fine-tuning de modelos abertos sem montar o pipeline do zero

**[scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn)** · ⭐ 68,9 mil · Python · BSD-3-Clause

- **O que é:** scikit-learn: Machine Learning em Python.
- **Por que importa:** Biblioteca clássica de ML em Python (classificação, regressão, clustering); resolve muitos problemas sem LLM.
- **Áreas:** **Banco de dados e dados** (alta) — Criar modelos de previsão e segmentação com os dados do negócio; **Backend e APIs** (média) — Embutir modelos simples e baratos em APIs

**[ultralytics/ultralytics](https://github.com/ultralytics/ultralytics)** · ⭐ 64,7 mil · Python · AGPL-3.0

- **O que é:** Ultralytics YOLO: detecção de objetos, segmentação, classificação, pose e rastreamento.
- **Por que importa:** YOLO moderno para detecção, segmentação e rastreamento de objetos, fácil de treinar e exportar.
- **Áreas:** **Backend e APIs** (média) — Detectar objetos em imagens ou câmeras dentro do produto
- ⚠️ Licença AGPL: verifique antes de uso comercial fechado.

**[keras-team/keras](https://github.com/keras-team/keras)** · ⭐ 64,5 mil · Python · Apache-2.0

- **O que é:** Keras: deep learning para humanos.
- **Por que importa:** API de alto nível para deep learning, simples de aprender; boa porta de entrada para treinar modelos.
- **Áreas:** **Backend e APIs** (média) — Prototipar modelos de ML com pouco código

**[ray-project/ray](https://github.com/ray-project/ray)** · ⭐ 44,7 mil · Python · Apache-2.0

- **O que é:** Motor de computação distribuída para IA, com runtime de cluster e bibliotecas para dados, treino, ajuste e serving de modelos.
- **Por que importa:** Escala código Python de uma máquina para um cluster sem reescrever, e é base comum para servir LLMs e processar dados em lote.
- **Áreas:** **DevOps e infraestrutura** (média) — Distribuir inferência e jobs de dados em um cluster com Ray Serve e Ray Data; **Banco de dados e dados** (média) — Processar grandes volumes de dados em paralelo antes de treinar ou indexar

**[deepspeedai/DeepSpeed](https://github.com/deepspeedai/DeepSpeed)** · ⭐ 43,5 mil · Python · Apache-2.0

- **O que é:** Biblioteca de otimização de deep learning (criada na Microsoft) que torna treino e inferência distribuídos mais fáceis, eficientes e baratos.
- **Por que importa:** Reduz memória e custo para treinar ou ajustar modelos grandes em várias GPUs, com técnicas como ZeRO e paralelismo de modelo.
- **Áreas:** **DevOps e infraestrutura** (média) — Configurar treinos e ajustes finos distribuídos em várias GPUs

**[hpcaitech/ColossalAI](https://github.com/hpcaitech/ColossalAI)** · ⭐ 41,4 mil · Python · Apache-2.0

- **O que é:** Sistema para treinar e rodar modelos de IA grandes de forma mais barata e rápida, com várias estratégias de paralelismo.
- **Por que importa:** Útil para times que treinam ou ajustam modelos grandes em várias GPUs e precisam reduzir memória e custo.
- **Áreas:** **DevOps e infraestrutura** (média) — Distribuir o treino de modelos grandes em clusters de GPU

**[google-ai-edge/mediapipe](https://github.com/google-ai-edge/mediapipe)** · ⭐ 38,5 mil · C++ · Apache-2.0

- **O que é:** Soluções de ML multiplataforma do Google para mídia ao vivo e em streaming, como detecção de rosto, mãos, pose e objetos.
- **Por que importa:** Entrega modelos prontos e otimizados para rodar no próprio dispositivo (web, Android, iOS), sem precisar treinar nada.
- **Áreas:** **Frontend** (média) — Adicionar detecção de mãos, rosto ou objetos em apps web e mobile direto no dispositivo

**[huggingface/pytorch-image-models](https://github.com/huggingface/pytorch-image-models)** · ⭐ 37,4 mil · Python · Apache-2.0

- **O que é:** A maior coleção de encoders e backbones de imagem em PyTorch, com pesos pré-treinados e scripts de treino, avaliação, inferência e exportação.
- **Por que importa:** Atalho para usar ou ajustar modelos de visão consolidados (ViT, ConvNeXt, EfficientNet) sem implementar do zero.

**[jax-ml/jax](https://github.com/jax-ml/jax)** · ⭐ 36,9 mil · Python · Apache-2.0

- **O que é:** Biblioteca do Google para transformar programas Python e NumPy: diferenciação automática, vetorização e compilação JIT para GPU e TPU.
- **Por que importa:** Base de pesquisa e treino de modelos de alto desempenho (inclusive no Google), indicada para quem precisa de controle fino e escala em TPU.
- **Áreas:** **DevOps e infraestrutura** (média) — Treinar e escalar modelos em GPUs e TPUs com compilação JIT

**[explosion/spaCy](https://github.com/explosion/spaCy)** · ⭐ 34,2 mil · Python · MIT

- **O que é:** Biblioteca Python de processamento de linguagem natural para uso industrial, com reconhecimento de entidades, análise sintática e mais.
- **Por que importa:** Opção rápida e barata para tarefas de texto previsíveis (entidades, classificação), sem pagar uma chamada de LLM por documento.
- **Áreas:** **Backend e APIs** (média) — Extrair entidades e classificar textos em serviços Python; **Banco de dados e dados** (média) — Pré-processar textos antes de indexar ou analisar

**[lutzroeder/netron](https://github.com/lutzroeder/netron)** · ⭐ 33,8 mil · JavaScript · MIT

- **O que é:** Visualizador de redes neurais e modelos de machine learning (ONNX, PyTorch, TensorFlow, safetensors e outros).
- **Por que importa:** Permite inspecionar a estrutura, as entradas e as saídas de um modelo antes de integrá-lo à aplicação.
- **Áreas:** **Engenharia e produtividade** (média) — Inspecionar entradas, saídas e camadas de um modelo antes de integrá-lo

**[Lightning-AI/pytorch-lightning](https://github.com/Lightning-AI/pytorch-lightning)** · ⭐ 31,6 mil · Python · Apache-2.0

- **O que é:** Framework sobre o PyTorch para pré-treinar e ajustar modelos de qualquer tamanho em uma ou milhares de GPUs sem mudar o código.
- **Por que importa:** Remove o código repetitivo de treino (loops, distribuição, precisão mista, checkpoints) e permite escalar sem reescrever.
- **Áreas:** **DevOps e infraestrutura** (média) — Escalar treinos de uma GPU para clusters distribuídos sem reescrever o código

**[mlflow/mlflow](https://github.com/mlflow/mlflow)** · ⭐ 30,9 mil · Python · Apache-2.0

- **O que é:** Plataforma open source de engenharia de IA para agentes, LLMs e modelos de ML: rastreamento de experimentos, avaliação, monitoramento, registro de modelos e governança.
- **Por que importa:** Centraliza experimentos, versões de modelos, traces de agentes e avaliações, dando base para levar IA a produção com controle de qualidade e custo.
- **Áreas:** **DevOps e infraestrutura** (alta) — Registrar e versionar modelos e acompanhar implantações (MLOps/LLMOps); **Testes e QA** (média) — Avaliar respostas de LLMs e agentes com métricas e juízes automatizados

**[dmlc/xgboost](https://github.com/dmlc/xgboost)** · ⭐ 29,3 mil · C++ · Apache-2.0

- **O que é:** Biblioteca de gradient boosting (GBDT/GBM) escalável e portátil, para Python, R, Java, Scala, C e outras, rodando de uma máquina a Spark, Dask e Flink.
- **Por que importa:** Referência para modelos sobre dados tabulares (classificação, regressão, ranking), muitas vezes mais barata e precisa que redes neurais nesse tipo de dado.
- **Áreas:** **Banco de dados e dados** (alta) — Treinar modelos de previsão e classificação sobre dados tabulares; **Backend e APIs** (média) — Servir previsões de modelos leves dentro de serviços

**[HumanSignal/label-studio](https://github.com/HumanSignal/label-studio)** · ⭐ 29 mil · TypeScript · Apache-2.0

- **O que é:** Ferramenta de rotulagem e anotação de dados de vários tipos (texto, imagem, áudio, vídeo), com formato de saída padronizado.
- **Por que importa:** Essencial para criar conjuntos de dados de treino e avaliação, inclusive para avaliar respostas de LLMs com revisão humana.
- **Áreas:** **Banco de dados e dados** (alta) — Montar e revisar datasets rotulados para treino ou avaliação; **Testes e QA** (média) — Criar conjuntos de referência rotulados por humanos para avaliar modelos

**[fastai/fastai](https://github.com/fastai/fastai)** · ⭐ 28,3 mil · Jupyter Notebook · Apache-2.0

- **O que é:** Biblioteca de deep learning de alto nível sobre o PyTorch, ligada ao curso prático da fast.ai.
- **Por que importa:** Permite treinar modelos de visão, texto e dados tabulares com poucas linhas e boas práticas embutidas; ótima para aprender e prototipar.
- **Áreas:** **Banco de dados e dados** (média) — Treinar rapidamente modelos sobre dados tabulares ou imagens

**[shap/shap](https://github.com/shap/shap)** · ⭐ 26 mil · Jupyter Notebook · MIT

- **O que é:** SHAP: biblioteca que explica as previsões de qualquer modelo de machine learning usando valores de Shapley.
- **Por que importa:** Mostra quais variáveis pesaram em cada previsão, o que ajuda a depurar modelos e a justificar decisões automatizadas.
- **Áreas:** **Banco de dados e dados** (média) — Explicar a importância de cada variável em modelos de classificação e regressão sobre dados tabulares

**[huggingface/datasets](https://github.com/huggingface/datasets)** · ⭐ 22,3 mil · Python · Apache-2.0

- **O que é:** Datasets (Hugging Face): acesso ao maior hub de datasets prontos para IA, com ferramentas rápidas de carga e manipulação.
- **Por que importa:** Simplifica carregar, filtrar e transformar dados para treino e avaliação de modelos, inclusive conjuntos maiores que a memória.
- **Áreas:** **Banco de dados e dados** (alta) — Preparar conjuntos de treino e avaliação com processamento em lote e streaming

**[huggingface/peft](https://github.com/huggingface/peft)** · ⭐ 22,1 mil · Python · Apache-2.0

- **O que é:** PEFT (Hugging Face): ajuste fino eficiente em parâmetros, com LoRA e outras técnicas, para adaptar modelos grandes com pouco hardware.
- **Por que importa:** Permite especializar um modelo aberto no seu domínio treinando só uma pequena parte dos parâmetros, com custo muito menor.

**[recommenders-team/recommenders](https://github.com/recommenders-team/recommenders)** · ⭐ 22,1 mil · Python · MIT

- **O que é:** Recommenders: boas práticas, exemplos e utilitários para construir sistemas de recomendação.
- **Por que importa:** Reúne algoritmos clássicos e de deep learning com notebooks de avaliação, útil para comparar abordagens antes de construir a recomendação do produto.
- **Áreas:** **Banco de dados e dados** (média) — Comparar algoritmos de recomendação sobre os dados de interação do produto

**[onnx/onnx](https://github.com/onnx/onnx)** · ⭐ 21,9 mil · Python · Apache-2.0

- **O que é:** ONNX: padrão aberto para representar modelos de machine learning e movê-los entre frameworks e motores de execução.
- **Por que importa:** Permite treinar num framework e executar em outro (como o ONNX Runtime), facilitando o deploy em servidores, navegadores e dispositivos.
- **Áreas:** **DevOps e infraestrutura** (média) — Exportar modelos para ONNX e servi-los com um runtime otimizado

**[huggingface/trl](https://github.com/huggingface/trl)** · ⭐ 20,1 mil · Python · Apache-2.0

- **O que é:** TRL (Hugging Face): biblioteca para pós-treino de modelos de linguagem com ajuste fino supervisionado (SFT) e aprendizado por reforço, como DPO, GRPO e PPO.
- **Por que importa:** É o caminho padrão no ecossistema Hugging Face para alinhar um modelo aberto ao comportamento e ao formato de resposta que o produto precisa, integrado a PEFT/LoRA para caber em pouco hardware.
- **Áreas:** **Backend e APIs** (média) — Ajustar um modelo aberto com SFT ou DPO para que ele responda no formato e no tom esperados pelo serviço antes de colocá-lo em produção

**[openai/evals](https://github.com/openai/evals)** · ⭐ 20 mil · Python · outra

- **O que é:** Framework da OpenAI para avaliar LLMs e sistemas baseados em LLM, acompanhado de um registro aberto de benchmarks prontos.
- **Por que importa:** Permite medir de forma repetível se um modelo, prompt ou fluxo com LLM continua acertando o que importa, evitando trocar de modelo ou de prompt às cegas.
- **Áreas:** **Testes e QA** (alta) — Escrever evals com casos do próprio produto e rodá-los antes de trocar de modelo ou de prompt para detectar regressões; **Engenharia e produtividade** (média) — Comparar modelos e configurações com os benchmarks do registro para escolher a opção com melhor custo-benefício
- ⚠️ Licença não identificada pelo GitHub (os dados de cada eval podem ter termos próprios); pensado sobretudo para modelos da OpenAI.


## Design e interfaces com IA

**[nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)** · ⭐ 177,6 mil · Python · MIT

- **O que é:** Skill de IA com conhecimento de design para criar UI/UX profissional em várias plataformas.
- **Por que importa:** Skill com conhecimento de design (estilos, paletas, tipografia, padrões de UX) para o agente criar interfaces profissionais.
- **Áreas:** **Design e UI/UX** (alta) — Dar ao agente referências de estilo e UX ao criar telas; **Frontend** (alta) — Gerar páginas e componentes com visual consistente

**[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)** · ⭐ 150,1 mil · MIT

- **O que é:** Coleção de arquivos DESIGN.md com análises de design systems de marcas famosas, para agentes de código gerarem interfaces no mesmo estilo.
- **Por que importa:** Arquivos DESIGN.md baseados em design systems de marcas conhecidas; você coloca um no projeto e o agente gera UI coerente com aquele estilo.
- **Áreas:** **Design e UI/UX** (alta) — Dar ao agente um design system de referência em um único arquivo; **Frontend** (alta) — Gerar interfaces consistentes com o estilo escolhido

**[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)** · ⭐ 136 mil · JavaScript · MIT

- **O que é:** Skills que dão "bom gosto" visual a agentes de código: direção de arte, imagens de referência e checagem no navegador.
- **Por que importa:** Skills que dão direção de arte ao agente e conferem o resultado no navegador; evita páginas com cara de 'gerado por IA'.
- **Áreas:** **Design e UI/UX** (alta) — Definir direção de arte e referências antes de o agente criar a interface; **Frontend** (média) — Checar visualmente no navegador o que foi gerado

**[pbakaus/impeccable](https://github.com/pbakaus/impeccable)** · ⭐ 134,8 mil · Rust · Apache-2.0

- **O que é:** Vocabulário de design para agentes de código: refinar, revisar, auditar e barrar interfaces genéricas de IA.
- **Por que importa:** Vocabulário de design para agentes de código: comandos para refinar, revisar e auditar interfaces.
- **Áreas:** **Design e UI/UX** (alta) — Revisar e polir interfaces geradas com comandos de crítica e auditoria; **Frontend** (média) — Ajustar hierarquia visual e espaçamentos com o agente

**[nexu-io/open-design](https://github.com/nexu-io/open-design)** · ⭐ 114,3 mil · TypeScript · Apache-2.0

- **O que é:** Workspace colaborativo de design com agentes de IA, local e open source: protótipos, sites, apps, dashboards, apresentações, imagens e vídeos.
- **Por que importa:** Workspace colaborativo de design com agentes de IA para protótipos, sites, apps e dashboards; local e open source.
- **Áreas:** **Design e UI/UX** (alta) — Prototipar telas e fluxos com IA junto com o time; **Frontend** (média) — Transformar protótipos em páginas e componentes
- ⚠️ Projeto recente; avalie estabilidade.

**[abi/screenshot-to-code](https://github.com/abi/screenshot-to-code)** · ⭐ 82 mil · Python · MIT

- **O que é:** Converte uma captura de tela em código limpo (HTML/Tailwind/React/Vue).
- **Por que importa:** Transforma uma captura de tela ou mockup em código HTML/Tailwind/React/Vue; acelera a passagem do design para o front.
- **Áreas:** **Frontend** (alta) — Gerar a primeira versão de uma tela a partir de um print ou layout; **Design e UI/UX** (média) — Validar rapidamente um layout transformando-o em protótipo navegável

**[Nutlope/hallmark](https://github.com/Nutlope/hallmark)** · ⭐ 74,1 mil · CSS · MIT

- **O que é:** Skill de design contra interfaces genéricas geradas por IA, para Claude Code, Cursor e Codex.
- **Por que importa:** Skill de design contra interfaces genéricas de IA para Claude Code, Cursor e Codex.
- **Áreas:** **Design e UI/UX** (alta) — Evitar layouts genéricos em landing pages e telas geradas por IA; **Frontend** (média) — Melhorar o acabamento de páginas feitas com agentes

**[streamlit/streamlit](https://github.com/streamlit/streamlit)** · ⭐ 47,1 mil · Python · Apache-2.0

- **O que é:** Framework Python para criar apps de dados e dashboards rapidamente, agora com foco em apps feitos com e para agentes.
- **Por que importa:** Transforma um script Python em interface web em minutos, ótimo para protótipos de apps com LLM e ferramentas internas de dados.
- **Áreas:** **Frontend** (média) — Montar a interface de um protótipo de app com LLM sem escrever frontend; **Banco de dados e dados** (média) — Criar painéis internos de análise sobre bancos e planilhas

**[gradio-app/gradio](https://github.com/gradio-app/gradio)** · ⭐ 44,5 mil · Python · Apache-2.0

- **O que é:** Biblioteca Python para criar e compartilhar interfaces web de apps de machine learning com poucas linhas de código.
- **Por que importa:** Jeito mais rápido de colocar uma demo de modelo ou agente na frente de usuários, com API automática e hospedagem fácil no Hugging Face Spaces.
- **Áreas:** **Frontend** (média) — Criar a interface de uma demo de modelo ou agente sem escrever frontend

**[CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit)** · ⭐ 39,5 mil · TypeScript · MIT

- **O que é:** Stack de frontend para agentes e interfaces generativas, com React, Angular, mobile e Slack; dos criadores do protocolo AG-UI.
- **Por que importa:** Economiza o trabalho de construir chat, estado compartilhado e componentes gerados por agentes dentro do app, ligando o frontend a qualquer backend de agentes.
- **Áreas:** **Frontend** (alta) — Embutir um copiloto ou agente no app React com componentes e estado compartilhado; **Design e UI/UX** (média) — Criar interfaces generativas em que o agente monta componentes na tela

**[meta/astryx](https://github.com/meta/astryx)** · ⭐ 38,4 mil · TypeScript · MIT

- **O que é:** Sistema de design open source da Meta, totalmente personalizável e preparado para ser usado por agentes de IA.
- **Por que importa:** Dá aos agentes de código componentes e tokens bem definidos para gerar interfaces consistentes, reduzindo retrabalho visual.
- **Áreas:** **Design e UI/UX** (alta) — Adotar como base de componentes e tokens e deixar o agente montar telas dentro do padrão; **Frontend** (alta) — Usar os componentes em TypeScript para gerar interfaces com agentes sem fugir do design system
- ⚠️ Projeto lançado em 2026; confira a estabilidade da API dos componentes antes de adotar em produção.

**[heydamir/unslop](https://github.com/heydamir/unslop)** · ⭐ 36,1 mil · JavaScript · CC-BY-4.0

- **O que é:** Unslop: skill do Claude que transforma interfaces com cara de "feitas por IA" em interfaces com design mais cuidadoso.
- **Por que importa:** Ataca o visual genérico das telas geradas por agentes, orientando ajustes de tipografia, espaçamento e hierarquia.
- **Áreas:** **Design e UI/UX** (alta) — Pedir ao agente uma revisão visual das telas geradas antes de entregar; **Frontend** (média) — Refinar componentes criados por IA para seguir um padrão visual mais consistente
- ⚠️ Projeto muito novo (out/2026) com crescimento anormal de estrelas; licença CC-BY-4.0.

**[alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design)** · ⭐ 33,1 mil · HTML · MIT

- **O que é:** Skill de design para agentes (Claude Code, Codex, Cursor): a partir de uma frase, gera protótipos de sites e apps, imagens de divulgação, PPTX editáveis, animações e infográficos em HTML, com biblioteca de 92 estilos.
- **Por que importa:** Faz o agente entregar design pronto para apresentar, com várias direções visuais, útil para protótipos rápidos sem designer dedicado.
- **Áreas:** **Design e UI/UX** (alta) — Gerar protótipos de telas e comparar três direções visuais a partir de uma descrição; **Frontend** (média) — Partir do HTML gerado como base para páginas e protótipos
- ⚠️ Documentação principalmente em chinês e parte voltada a conteúdo para redes sociais; projeto de 2026 com crescimento de estrelas muito rápido.

**[google-labs-code/design.md](https://github.com/google-labs-code/design.md)** · ⭐ 30,4 mil · TypeScript · Apache-2.0

- **O que é:** Especificação de formato (DESIGN.md) para descrever uma identidade visual a agentes de código, dando a eles uma visão persistente e estruturada do design system.
- **Por que importa:** Com um arquivo padrão no repositório, os agentes passam a respeitar cores, tipografia e componentes do produto, reduzindo interfaces fora do padrão.
- **Áreas:** **Design e UI/UX** (alta) — Documentar tokens e regras visuais num DESIGN.md versionado junto com o código; **Frontend** (alta) — Fazer o agente gerar componentes consistentes com o design system
- ⚠️ Especificação recente do Google Labs; o suporte varia entre agentes.

**[alibaba/page-agent](https://github.com/alibaba/page-agent)** · ⭐ 29,9 mil · TypeScript · MIT

- **O que é:** Agente de interface em JavaScript que roda dentro da própria página e controla interfaces web com linguagem natural.
- **Por que importa:** Permite adicionar ao produto um copiloto que opera a própria interface, sem reescrever o backend nem depender de extensões de navegador.
- **Áreas:** **Frontend** (alta) — Embutir no app web um assistente que navega e preenche formulários a partir de comandos em texto; **Testes e QA** (média) — Experimentar fluxos de interface descritos em linguagem natural

**[thesysdev/openui](https://github.com/thesysdev/openui)** · ⭐ 29,3 mil · TypeScript · MIT

- **O que é:** Padrão aberto de UI generativa da Thesys: define como agentes e LLMs devolvem componentes de interface (em React) em vez de só texto, com integração a frameworks como LangChain, Mastra e o protocolo AG-UI.
- **Por que importa:** Evita que cada equipe invente seu próprio formato para o modelo gerar telas, formulários e gráficos; vale considerar quando o produto tem um agente que precisa responder com interface interativa e não apenas markdown.
- **Áreas:** **Frontend** (alta) — Renderizar as respostas do agente como componentes React interativos (cards, tabelas, formulários) a partir de uma especificação padronizada; **Design e UI/UX** (média) — Definir o conjunto de componentes que o modelo pode usar, mantendo a interface gerada coerente com o design system do produto; **Backend e APIs** (média) — Fazer o backend do agente (LangChain, Mastra ou AG-UI) emitir UI estruturada em streaming para o cliente
- ⚠️ Padrão recente e conduzido por uma empresa (Thesys); especificação e ecossistema ainda em consolidação — confira a estabilidade da API antes de adotar.

**[onlook-dev/onlook](https://github.com/onlook-dev/onlook)** · ⭐ 28,8 mil · TypeScript · Apache-2.0

- **O que é:** Ferramenta de design open source com IA para editar visualmente apps React/Next.js com Tailwind, refletindo as mudanças direto no código.
- **Por que importa:** Aproxima design e código: designers ajustam a interface visualmente e o resultado já sai no código do projeto, sem handoff.
- **Áreas:** **Design e UI/UX** (alta) — Ajustar layout e estilos visualmente num app real em vez de em mockups; **Frontend** (alta) — Gerar e editar componentes React com Tailwind por prompt ou edição visual

**[wandb/openui](https://github.com/wandb/openui)** · ⭐ 23,1 mil · TypeScript · Apache-2.0

- **O que é:** OpenUI (Weights & Biases): descreva uma interface em texto e veja ela renderizada ao vivo, com código em HTML, React e outros.
- **Por que importa:** Agiliza protótipos de tela a partir de descrições, útil para explorar ideias antes do design final.
- **Áreas:** **Design e UI/UX** (média) — Gerar rapidamente variações de tela para discutir com o time; **Frontend** (média) — Obter um primeiro esboço de componente em HTML ou React a partir de texto
- ⚠️ Projeto de demonstração; serve para protótipos, não para produção.

**[vercel/chatbot](https://github.com/vercel/chatbot)** · ⭐ 21,1 mil · TypeScript · outra

- **O que é:** Chatbot de IA completo e customizável em Next.js, da Vercel, construído com o AI SDK.
- **Por que importa:** Modelo pronto de chat com streaming, histórico, autenticação e anexos, que poupa semanas ao criar a interface de um assistente.
- **Áreas:** **Frontend** (alta) — Partir do template para a interface de chat do produto em Next.js; **Backend e APIs** (média) — Reaproveitar a integração com vários provedores de modelo pelo AI SDK

**[a2ui-project/a2ui](https://github.com/a2ui-project/a2ui)** · ⭐ 20,6 mil · TypeScript · Apache-2.0

- **O que é:** Framework e protocolo aberto de interface generativa: o agente transmite dados de layout em formato declarativo e o app os renderiza com componentes nativos em React, Angular, Lit, Flutter, SwiftUI ou Jetpack Compose.
- **Por que importa:** Permite que agentes respondam com telas interativas (formulários, cartões, listas) em vez de só texto, sem executar código gerado pelo modelo no cliente, porque o app só monta componentes de um catálogo que ele mesmo aprovou; vale quando o mesmo agente precisa aparecer na web e no mobile com a identidade visual de cada plataforma.
- **Áreas:** **Frontend** (alta) — Registrar um catálogo de componentes próprios e deixar o agente compor com eles as telas de resposta do chat ou do app; **Design e UI/UX** (média) — Definir quais componentes do design system o agente pode usar, garantindo que as interfaces geradas sigam o padrão visual do produto; **Arquitetura de software** (média) — Separar a lógica do agente da camada de apresentação, usando um mesmo protocolo para alimentar clientes web, iOS e Android
- ⚠️ Especificação ainda em evolução, anterior à versão 1.0: formato e APIs podem mudar entre versões.

**[vercel-labs/json-render](https://github.com/vercel-labs/json-render)** · ⭐ 20,3 mil · TypeScript · Apache-2.0

- **O que é:** json-render: framework de UI generativa do Vercel Labs em que o LLM devolve JSON restrito a um catálogo de componentes definido por você, e a biblioteca renderiza essa interface em React à medida que a resposta chega em streaming.
- **Por que importa:** Deixa o agente responder com cards, formulários e painéis do seu próprio design system em vez de texto ou código livre, mantendo controle sobre o que pode aparecer na tela; vale considerar quando o produto precisa de interface gerada pelo modelo com segurança e consistência visual.
- **Áreas:** **Frontend** (alta) — Renderizar em React as respostas do modelo como componentes do catálogo, atualizando a tela progressivamente durante o streaming; **Design e UI/UX** (média) — Limitar a interface gerada pela IA aos componentes aprovados do design system, garantindo consistência visual; **Backend e APIs** (média) — Fazer a rota de IA devolver JSON validado pelo catálogo em vez de HTML ou markdown, reduzindo o risco de conteúdo inesperado na tela
- ⚠️ Projeto experimental do Vercel Labs, criado em janeiro de 2026 e com crescimento muito rápido de estrelas; a API ainda pode mudar.


## Segurança com IA

**[morluto/rea](https://github.com/morluto/rea)** · ⭐ 518,7 mil · TypeScript · MIT

- **O que é:** Ferramenta com agentes de IA para engenharia reversa, do comportamento de aplicativos até binários nativos, com integração a assistentes de código como o Claude Code.
- **Por que importa:** Agentes de IA para engenharia reversa de apps e binários; pode acelerar auditorias de segurança e análise de integrações sem documentação.
- **Áreas:** **Segurança e cibersegurança** (média) — Analisar binários e comportamento de apps em auditorias
- ⚠️ Projeto muito recente com crescimento de estrelas fora do comum; avalie maturidade e implicações legais.

**[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** · ⭐ 91,6 mil · JavaScript · MIT

- **O que é:** Skill para agentes de código fazerem auditorias de segurança em várias fases, com achados verificados.
- **Por que importa:** Skill da Cloudflare para auditorias de segurança em várias fases com achados verificados; leva revisão de segurança para dentro do agente de código.
- **Áreas:** **Segurança e cibersegurança** (alta) — Fazer auditoria de segurança do código com o próprio agente; **Testes e QA** (média) — Gerar relatório de achados verificados para correção

**[usestrix/strix](https://github.com/usestrix/strix)** · ⭐ 83,7 mil · Python · Apache-2.0

- **O que é:** Ferramenta open source de pentest com IA para encontrar e corrigir vulnerabilidades da sua aplicação.
- **Por que importa:** Pentest com IA open source: agentes que encontram e ajudam a corrigir vulnerabilidades da aplicação.
- **Áreas:** **Segurança e cibersegurança** (alta) — Rodar testes de invasão automatizados antes de publicar; **Testes e QA** (média) — Incluir verificação de segurança no ciclo de testes

**[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** · ⭐ 61,3 mil · Go · AGPL-3.0

- **O que é:** ARTEX: sistema autônomo de teste de invasão (pentest) com IA, auto-hospedado e independente de modelo, que registra evidências de cada achado.
- **Por que importa:** Automatiza parte do reconhecimento e da exploração em testes de segurança, gerando achados com evidências para o time validar.
- **Áreas:** **Segurança e cibersegurança** (alta) — Rodar testes de invasão automatizados contra ambientes de homologação próprios e revisar os achados
- ⚠️ Projeto muito novo (out/2026), com crescimento anormal de estrelas e continuação comunitária de outro repositório; ferramenta ofensiva, use só em ambientes autorizados. Licença AGPL-3.0.

**[KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon)** · ⭐ 56,1 mil · TypeScript · AGPL-3.0

- **O que é:** Pentester com IA para aplicações web e APIs: analisa o código e executa ataques reais para provar vulnerabilidades.
- **Por que importa:** Pentester com IA para aplicações web e APIs: lê o código, identifica vetores de ataque e executa explorações reais para provar falhas.
- **Áreas:** **Segurança e cibersegurança** (alta) — Validar vulnerabilidades reais em APIs antes da produção; **Backend e APIs** (média) — Auditar endpoints e autenticação do backend
- ⚠️ Use só em sistemas próprios ou com autorização.

**[ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi)** · ⭐ 47,3 mil · Python · Apache-2.0

- **O que é:** Ferramenta de linha de comando para auditar agentes de IA de forma independente e verificar se fazem o que deveriam, com resultado em cerca de dois minutos.
- **Por que importa:** Ajuda a checar comportamento, alucinações e aderência a normas como EU AI Act e ISO 42001 antes de colocar um agente em produção.
- **Áreas:** **Testes e QA** (média) — Rodar a auditoria como etapa de verificação antes de liberar uma nova versão de um agente; **Segurança e cibersegurança** (média) — Levantar riscos de governança e segurança dos agentes em uso
- ⚠️ Projeto muito recente com crescimento de estrelas fora do comum; valide os resultados antes de confiar neles.

**[zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill)** · ⭐ 47,1 mil · PowerShell · MIT

- **O que é:** Pacote de skills para engenharia reversa, pentest autorizado e pesquisa de segurança, com roteamento por IA e instalação de ferramentas sob demanda para Claude Code, Cursor e outros.
- **Por que importa:** Reúne o conhecimento de ferramentas de segurança para o agente escolher a certa em cada tarefa, acelerando análises de binários e testes de invasão autorizados.
- **Áreas:** **Segurança e cibersegurança** (média) — Apoiar análises de engenharia reversa e pentest autorizado com um agente de código
- ⚠️ Projeto muito recente com crescimento de estrelas fora do comum; use só com autorização e revise as ferramentas que ele baixa e executa.

**[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** · ⭐ 41,4 mil · Python · MIT

- **O que é:** Pacote de skills para Claude Code voltado a caça de bugs (bug bounty) e red team externo: 85 skills, 16 comandos e padrões de 681 relatórios públicos em 24 classes de vulnerabilidade.
- **Por que importa:** Pode acelerar testes de segurança autorizados, guiando o agente por técnicas conhecidas para cada classe de vulnerabilidade.
- **Áreas:** **Segurança e cibersegurança** (alta) — Apoiar pentests e programas de bug bounty autorizados com checklists por classe de falha; **Testes e QA** (média) — Revisar a própria aplicação contra classes de vulnerabilidade comuns antes do lançamento
- ⚠️ Projeto de maio de 2026 com crescimento de estrelas muito rápido; use só em alvos autorizados e revise as skills antes de executá-las.

**[mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills)** · ⭐ 38,5 mil · Python · Apache-2.0

- **O que é:** Coleção de 817 skills de cibersegurança para agentes de IA, mapeadas para MITRE ATT&CK, NIST CSF 2.0 e outros frameworks, no padrão agentskills.io.
- **Por que importa:** Dá ao agente procedimentos estruturados de resposta a incidentes, análise de malware, segurança em nuvem e DevSecOps alinhados a frameworks reconhecidos.
- **Áreas:** **Segurança e cibersegurança** (alta) — Instalar skills de resposta a incidentes e análise de ameaças no agente do time de segurança; **DevOps e infraestrutura** (média) — Apoiar revisões de segurança em nuvem e DevSecOps com skills mapeadas ao NIST
- ⚠️ Não é um projeto oficial da Anthropic, apesar do nome; revise as skills antes de usar.

**[vxcontrol/pentagi](https://github.com/vxcontrol/pentagi)** · ⭐ 37,4 mil · Go · MIT

- **O que é:** Sistema de agentes de IA totalmente autônomos para executar tarefas complexas de teste de invasão.
- **Por que importa:** Automatiza etapas de pentest com vários agentes e ferramentas de segurança em ambiente isolado, ajudando a achar falhas antes dos atacantes.
- **Áreas:** **Segurança e cibersegurança** (alta) — Rodar testes de invasão automatizados em ambientes próprios; **Testes e QA** (média) — Incluir varreduras ofensivas automatizadas nos ambientes de homologação
- ⚠️ Use só em sistemas próprios ou com autorização.

**[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)** · ⭐ 33,4 mil · Python · Apache-2.0

- **O que é:** Agente autônomo de hacking para red team, construído com LangChain e LangGraph, que usa LLMs para planejar e executar as etapas de um teste de invasão.
- **Por que importa:** Automatiza exercícios de red team e testes de invasão autorizados, ajudando a achar falhas exploráveis antes de atacantes reais; vale para equipes que querem simular ataques com frequência sem depender só de pentest manual.
- **Áreas:** **Segurança e cibersegurança** (alta) — Simular ataques de red team contra a própria infraestrutura e aplicações, com autorização, para priorizar correções; **Testes e QA** (média) — Incluir uma rodada de teste de invasão automatizado na validação de segurança antes de grandes lançamentos
- ⚠️ Ferramenta ofensiva: use só em sistemas próprios ou com autorização expressa e rode em ambiente isolado.

**[NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector)** · ⭐ 31,4 mil · Python · Apache-2.0

- **O que é:** Scanner de segurança da NVIDIA para skills de agentes: detecta vulnerabilidades, padrões maliciosos, prompt injection, exfiltração de dados e riscos de cadeia de suprimentos em skills de Claude Code, Codex e MCP antes da instalação.
- **Por que importa:** Skills e servidores MCP de terceiros rodam com as permissões do seu agente; checá-los antes de instalar reduz o risco de ataques pela cadeia de suprimentos.
- **Áreas:** **Segurança e cibersegurança** (alta) — Auditar skills e servidores MCP de terceiros antes de liberar para o time; **DevOps e infraestrutura** (média) — Rodar o scanner no CI sempre que uma skill for adicionada ao repositório
- ⚠️ Projeto de 2026; trate o resultado como triagem, não como garantia de segurança.

**[promptfoo/promptfoo](https://github.com/promptfoo/promptfoo)** · ⭐ 29,1 mil · TypeScript · MIT

- **O que é:** Ferramenta para testar prompts, agentes e RAGs, com red teaming e varredura de vulnerabilidades para IA, comparando GPT, Claude, Gemini e outros com configurações declarativas e integração ao CI/CD.
- **Por que importa:** Traz testes automatizados para aplicações com LLM: detecta regressões ao trocar prompt ou modelo e encontra falhas como prompt injection antes de ir para produção.
- **Áreas:** **Testes e QA** (alta) — Criar suítes de avaliação de prompts e rodá-las a cada PR; **Segurança e cibersegurança** (alta) — Fazer red teaming automatizado contra jailbreak, injeção de prompt e vazamento de dados; **DevOps e infraestrutura** (média) — Integrar as avaliações ao pipeline de CI/CD

**[NVIDIA/NemoClaw](https://github.com/NVIDIA/NemoClaw)** · ⭐ 23,4 mil · Rust · Apache-2.0

- **O que é:** NemoClaw (NVIDIA): roda agentes como OpenClaw, Hermes e LangChain Deep Agents com mais segurança dentro do runtime isolado OpenShell, com inferência gerenciada.
- **Por que importa:** Reduz o risco de dar autonomia a agentes, isolando o que eles podem acessar e executar.
- **Áreas:** **Segurança e cibersegurança** (alta) — Executar agentes autônomos em ambiente isolado com políticas de acesso controladas; **DevOps e infraestrutura** (média) — Padronizar a forma como os agentes rodam e acessam modelos na infraestrutura
- ⚠️ Projeto recente (mar/2026); acompanhe a evolução antes de usar em produção.

**[ai-openshell/openshell](https://github.com/ai-openshell/openshell)** · ⭐ 22,9 mil · Rust · Apache-2.0

- **O que é:** OpenShell: runtime seguro e privado para executar agentes de IA autônomos em ambiente isolado.
- **Por que importa:** Limita o que um agente autônomo pode acessar e executar, reduzindo o estrago de ações erradas ou maliciosas.
- **Áreas:** **Segurança e cibersegurança** (alta) — Isolar agentes autônomos com políticas de acesso a arquivos, rede e credenciais; **DevOps e infraestrutura** (média) — Padronizar o ambiente de execução de agentes em servidores e estações
- ⚠️ Projeto recente (fev/2026); acompanhe a evolução antes de usar em produção.


## Gestão de agentes e produtividade

**[stablyai/orca](https://github.com/stablyai/orca)** · ⭐ 228,9 mil · TypeScript · MIT

- **O que é:** Roda uma frota de bots usando sua própria assinatura (Claude Code, Grok, Codex etc.), no desktop, no celular ou remoto.
- **Por que importa:** Roda uma frota de agentes de código usando suas assinaturas, no desktop, celular ou remoto.
- **Áreas:** **Engenharia e produtividade** (média) — Paralelizar tarefas entre vários agentes de código
- ⚠️ Projeto recente.

**[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** · ⭐ 165,6 mil · Rust · MIT

- **O que é:** Assistente de desktop multiplataforma para gerenciar Claude Code, Codex, OpenCode, DeepSeek Harness e outros.
- **Por que importa:** Assistente desktop para alternar e configurar Claude Code, Codex, OpenCode e outros num só lugar.
- **Áreas:** **Engenharia e produtividade** (média) — Gerenciar configurações e provedores de vários agentes de código

**[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** · ⭐ 126 mil · TypeScript · MIT

- **O que é:** App open source para gerenciar agentes de IA no trabalho.
- **Por que importa:** App open source para gerenciar agentes de IA no trabalho: tarefas, papéis e acompanhamento.
- **Áreas:** **Engenharia e produtividade** (média) — Organizar o trabalho de vários agentes como se fossem membros do time
- ⚠️ Projeto recente.

**[pingdotgg/t3code](https://github.com/pingdotgg/t3code)** · ⭐ 119,8 mil · TypeScript · MIT

- **O que é:** Controle o Claude Code, o Codex e outros a partir de qualquer computador ou celular.
- **Por que importa:** Controla Claude Code, Codex e outros a partir de qualquer computador ou celular.
- **Áreas:** **Engenharia e produtividade** (média) — Acompanhar e comandar agentes de código remotamente

**[multica-ai/multica](https://github.com/multica-ai/multica)** · ⭐ 62,6 mil · Go · outra

- **O que é:** Quadro de tarefas compartilhado em que pessoas e agentes de código trabalham como colegas de time; auto-hospedável.
- **Por que importa:** Quadro de tarefas compartilhado em que pessoas e agentes de código trabalham juntos; auto-hospedável.
- **Áreas:** **Engenharia e produtividade** (média) — Distribuir tarefas entre devs e agentes no mesmo quadro
- ⚠️ Licença source-available; confira os termos.

**[herdrdev/herdr](https://github.com/herdrdev/herdr)** · ⭐ 57,1 mil · Rust · Apache-2.0

- **O que é:** Runtime onde seus agentes de código rodam.
- **Por que importa:** Runtime para hospedar e gerenciar agentes de código em execução.
- **Áreas:** **Engenharia e produtividade** (média) — Manter agentes de código rodando e organizados em sessões; **DevOps e infraestrutura** (média) — Padronizar onde e como os agentes rodam
- ⚠️ Projeto recente.

**[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)** · ⭐ 35,1 mil · TypeScript · Apache-2.0

- **O que é:** App open source de cowork para usar Claude Code, Codex, OpenCode, Gemini CLI e mais de 20 agentes de linha de comando numa interface gráfica, com times de assistentes.
- **Por que importa:** Dá uma interface única para gerenciar vários agentes de terminal, útil para quem alterna entre eles ou quer agentes trabalhando em paralelo.
- **Áreas:** **Engenharia e produtividade** (média) — Gerenciar sessões de vários agentes de código numa interface só

**[atuinsh/atuin](https://github.com/atuinsh/atuin)** · ⭐ 33,2 mil · Rust · MIT

- **O que é:** Atuin: histórico do shell e das sessões de agentes de IA (como Claude Code e Codex), pesquisável, retomável e sincronizado entre máquinas.
- **Por que importa:** Evita perder comandos e conversas com agentes: dá para buscar e retomar uma sessão antiga em qualquer máquina, com sincronização criptografada.
- **Áreas:** **Engenharia e produtividade** (média) — Buscar e retomar sessões anteriores de agentes de código e comandos do terminal entre computadores

**[gastownhall/beads](https://github.com/gastownhall/beads)** · ⭐ 30 mil · Go · MIT

- **O que é:** Rastreador de tarefas baseado em git, feito para dar memória e planejamento de longo prazo a agentes de código.
- **Por que importa:** Substitui planos soltos em Markdown por um grafo de tarefas versionado no git, que o agente consulta para saber o que fazer a seguir entre sessões.
- **Áreas:** **Engenharia e produtividade** (alta) — Deixar o agente registrar e retomar tarefas e dependências do projeto entre sessões

**[getpaseo/paseo](https://github.com/getpaseo/paseo)** · ⭐ 29,5 mil · TypeScript · outra

- **O que é:** Orquestrador de vários agentes de código (Claude Code, Codex, Copilot e outros) pelo desktop e pelo celular.
- **Por que importa:** Permite acompanhar e comandar agentes em execução de qualquer lugar, útil para tarefas longas em paralelo.
- **Áreas:** **Engenharia e produtividade** (média) — Disparar e acompanhar sessões de agentes de código pelo celular
- ⚠️ Licença não reconhecida automaticamente; verifique os termos.

**[jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud)** · ⭐ 29,5 mil · JavaScript · MIT

- **O que é:** Plugin para Claude Code que mostra o que está acontecendo: uso de contexto, ferramentas ativas, agentes rodando e progresso das tarefas.
- **Por que importa:** Dá visibilidade do consumo de contexto e da atividade do agente na barra de status, ajudando a evitar estouro de contexto e a acompanhar subagentes.
- **Áreas:** **Engenharia e produtividade** (média) — Acompanhar o uso de contexto e as tarefas do Claude Code em sessões longas

**[manaflow-ai/cmux](https://github.com/manaflow-ai/cmux)** · ⭐ 29,4 mil · Swift · outra

- **O que é:** Terminal para macOS baseado no Ghostty, com abas verticais e notificações, pensado para trabalhar com vários agentes de código ao mesmo tempo.
- **Por que importa:** Facilita acompanhar várias sessões de Claude Code, Codex ou Gemini em paralelo, avisando quando um agente precisa de atenção.
- **Áreas:** **Engenharia e produtividade** (média) — Rodar e monitorar vários agentes de código em paralelo no Mac
- ⚠️ Só para macOS; licença não reconhecida automaticamente — verifique os termos.

**[BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban)** · ⭐ 29,1 mil · Rust · Apache-2.0

- **O que é:** Quadro kanban para orquestrar agentes de código (Claude Code, Codex e outros), com cada tarefa rodando no próprio worktree do git.
- **Por que importa:** Permite distribuir tarefas entre vários agentes em paralelo e revisar os resultados num só lugar, sem conflitos entre branches.
- **Áreas:** **Engenharia e produtividade** (alta) — Distribuir tarefas entre agentes em worktrees isolados e revisar os diffs antes de mesclar

**[openai/symphony](https://github.com/openai/symphony)** · ⭐ 28,8 mil · Elixir · Apache-2.0

- **O que é:** Transforma o trabalho do projeto em execuções de implementação isoladas e autônomas, para que o time gerencie o trabalho em vez de supervisionar agentes de código.
- **Por que importa:** Propõe um modelo em que tarefas viram execuções independentes de agentes, com o time revisando resultados em vez de acompanhar cada passo.
- **Áreas:** **Engenharia e produtividade** (média) — Despachar tarefas do backlog para execuções autônomas de agentes e revisar os resultados
- ⚠️ Implementação de referência em Elixir, sem commits desde setembro de 2026; avalie a maturidade antes de usar em produção.

**[eyaltoledano/claude-task-master](https://github.com/eyaltoledano/claude-task-master)** · ⭐ 28,7 mil · JavaScript · outra

- **O que é:** Sistema de gestão de tarefas com IA para usar no Cursor, Windsurf, Roo, Lovable e outros: transforma um PRD em tarefas que o agente executa.
- **Por que importa:** Quebra requisitos em tarefas com dependências, ajudando o agente a trabalhar de forma ordenada em projetos maiores.
- **Áreas:** **Engenharia e produtividade** (alta) — Gerar tarefas a partir do PRD e guiar o agente por elas
- ⚠️ Atividade reduzida desde abril de 2026; licença MIT com Commons Clause, que restringe a venda do software.

**[slopus/happy](https://github.com/slopus/happy)** · ⭐ 25,3 mil · Swift · MIT

- **O que é:** Happy: app open source para orquestrar Claude Code, Codex e Grok, inclusive pelo celular, reaproveitando as assinaturas que você já paga.
- **Por que importa:** Permite acompanhar e responder sessões de agentes de código longe do computador, sem pagar outra assinatura.
- **Áreas:** **Engenharia e produtividade** (alta) — Acompanhar e aprovar ações de agentes de código pelo celular enquanto eles rodam na sua máquina

**[andrewyng/openworker](https://github.com/andrewyng/openworker)** · ⭐ 24,3 mil · Rust · MIT

- **O que é:** Colega de trabalho de IA de código aberto, ligado ao Andrew Ng, que roda no desktop e entrega trabalho pronto (revisão de documento, triagem de caixa de entrada, relatório de varredura) usando mais de 25 conectores, como GitHub, Slack, Jira e Linear, além de qualquer servidor MCP.
- **Por que importa:** Mostra um modelo concreto de agente local com aprovação humana para escrita e comandos, sandbox para o terminal e registro de auditoria de cada chamada de ferramenta; os 'coworkers' de segurança já fazem revisão de vulnerabilidades no código, auditoria de nuvem e triagem de incidentes. Também serve de referência para quem quer montar seu próprio harness de agente sobre o aisuite.
- **Áreas:** **Segurança e cibersegurança** (alta) — Usar o coworker de segurança para revisar vulnerabilidades de um repositório ou auditar a postura de nuvem, mantendo a aprovação manual para qualquer ação de escrita; **Engenharia e produtividade** (média) — Agendar relatórios recorrentes que cruzam GitHub, Jira ou Linear e Slack, como o resumo semanal de PRs abertos e tickets travados; **Arquitetura de software** (média) — Estudar o desenho de permissões em camadas, sandbox e trilha de auditoria como referência ao projetar um agente interno
- ⚠️ Criado em julho de 2026 e ainda em beta aberto, com crescimento de estrelas muito rápido; o build de Windows não é assinado e a autoaprovação por modelo revisor é um julgamento, não uma garantia.

**[wavetermdev/waveterm](https://github.com/wavetermdev/waveterm)** · ⭐ 22,9 mil · Go · Apache-2.0

- **O que é:** Wave Terminal: terminal open source e multiplataforma com IA integrada, blocos de arquivos, prévias e conexões remotas.
- **Por que importa:** Junta terminal, assistente de IA, editor e visualização de arquivos numa só janela, reduzindo a troca de ferramentas.
- **Áreas:** **Engenharia e produtividade** (média) — Pedir ajuda à IA com comandos e erros sem sair do terminal; **DevOps e infraestrutura** (média) — Gerenciar conexões SSH e arquivos remotos com apoio do assistente

**[winfunc/opcode](https://github.com/winfunc/opcode)** · ⭐ 22,5 mil · TypeScript · AGPL-3.0

- **O que é:** Opcode: app gráfico e toolkit para o Claude Code, para criar agentes personalizados, gerenciar sessões e rodar agentes em segundo plano.
- **Por que importa:** Facilita acompanhar várias sessões do Claude Code, ver histórico e custo, sem depender só do terminal.
- **Áreas:** **Engenharia e produtividade** (alta) — Gerenciar sessões, agentes personalizados e checkpoints do Claude Code numa interface gráfica
- ⚠️ Licença AGPL-3.0.

**[openbot-hub/openbot](https://github.com/openbot-hub/openbot)** · ⭐ 20,9 mil · TypeScript · outra

- **O que é:** Aplicativo de desktop local-first para rodar uma equipe de agentes de IA no próprio computador, reunindo Codex, Claude Code, Gemini e Grok num só espaço de trabalho.
- **Por que importa:** Centraliza vários agentes de código numa única interface, o que facilita comparar respostas e dividir tarefas entre eles sem alternar entre terminais e ferramentas diferentes.
- **Áreas:** **Engenharia e produtividade** (alta) — Abrir no mesmo workspace os agentes que o time já assina e distribuir entre eles tarefas de código em paralelo
- ⚠️ Projeto recente (criado em agosto de 2026), com crescimento rápido de estrelas e licença fora do padrão; confira os termos e as permissões que os agentes recebem na máquina antes de adotar.

**[ccusage/ccusage](https://github.com/ccusage/ccusage)** · ⭐ 20,1 mil · Rust · MIT

- **O que é:** Ferramenta de linha de comando (npx ccusage) que lê os registros locais do Claude Code e de outros agentes de código e mostra o consumo de tokens e o custo estimado por dia, mês, sessão ou janela de cobrança.
- **Por que importa:** Mostra quanto cada sessão de agente de código realmente consome, ajudando a decidir entre plano por assinatura e cobrança por uso de API e a identificar sessões que desperdiçam contexto; roda localmente, sem enviar dados para fora.
- **Áreas:** **Engenharia e produtividade** (alta) — Rodar relatórios diários ou por sessão para acompanhar o custo dos agentes de código e ajustar hábitos e modelos usados pelo time
- ⚠️ Os custos são estimativas calculadas a partir dos registros locais e da tabela de preços; podem divergir da fatura oficial.


## Aprendizado de IA

**[Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)** · ⭐ 150,2 mil · Python · Apache-2.0

- **O que é:** Mais de 100 agentes de IA, skills e apps de RAG gratuitos e open source.
- **Por que importa:** Mais de 100 exemplos de agentes, skills e apps de RAG com código; ótimo catálogo de ideias e referências de implementação.
- **Áreas:** **Backend e APIs** (média) — Copiar padrões de implementação de agentes e RAG; **Arquitetura de software** (média) — Comparar arquiteturas de apps com LLM antes de escolher a sua

**[microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners)** · ⭐ 126,3 mil · Jupyter Notebook · MIT

- **O que é:** 21 aulas para começar a construir com IA generativa (Microsoft).
- **Por que importa:** Curso gratuito da Microsoft em 21 aulas para construir aplicações com IA generativa.
- **Áreas:** **Backend e APIs** (média) — Aprender a integrar LLMs em aplicações reais

**[rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)** · ⭐ 110,9 mil · Jupyter Notebook · outra

- **O que é:** Implemente um LLM no estilo ChatGPT em PyTorch do zero, passo a passo.
- **Por que importa:** Livro e código para implementar um LLM do zero em PyTorch; entendimento profundo de como os modelos funcionam.
- **Áreas:** **Backend e APIs** (média) — Entender o funcionamento interno de LLMs para usá-los melhor

**[punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)** · ⭐ 99,8 mil · MIT

- **O que é:** Coleção de servidores MCP.
- **Por que importa:** Coleção de servidores MCP prontos; atalho para conectar agentes a bancos, APIs e serviços sem programar a integração.
- **Áreas:** **Backend e APIs** (média) — Encontrar servidores MCP prontos para os serviços que o projeto usa; **Banco de dados e dados** (média) — Achar MCPs de bancos de dados para consultas assistidas
- ⚠️ Lista de links; verifique segurança de cada servidor.

**[microsoft/ML-For-Beginners](https://github.com/microsoft/ML-For-Beginners)** · ⭐ 93,2 mil · Jupyter Notebook · MIT

- **O que é:** Curso de Machine Learning clássico em 12 semanas e 26 aulas (Microsoft).
- **Por que importa:** Curso de 12 semanas da Microsoft sobre machine learning clássico.
- **Áreas:** **Banco de dados e dados** (média) — Aprender a criar modelos simples com dados do negócio

**[mlabonne/llm-course](https://github.com/mlabonne/llm-course)** · ⭐ 86,1 mil · Apache-2.0

- **O que é:** Curso para aprender LLMs, com roteiros e notebooks no Colab.
- **Por que importa:** Curso com roteiros e notebooks sobre LLMs: fundamentos, ajuste fino e engenharia de aplicações.
- **Áreas:** **Backend e APIs** (média) — Estudar desde fundamentos até deploy de aplicações com LLM

**[rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch)** · ⭐ 84,8 mil · Python · MIT

- **O que é:** Aprenda engenharia de IA do zero: estude, construa e publique.
- **Por que importa:** Trilha prática de engenharia de IA: aprender, construir e publicar aplicações.
- **Áreas:** **Backend e APIs** (média) — Aprender a levar funcionalidades de IA até produção
- ⚠️ Projeto recente.

**[microsoft/ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners)** · ⭐ 84,6 mil · Jupyter Notebook · MIT

- **O que é:** 18 aulas para começar a construir agentes de IA (Microsoft).
- **Por que importa:** Curso gratuito da Microsoft em 18 aulas sobre como construir agentes de IA.
- **Áreas:** **Backend e APIs** (média) — Aprender padrões de agentes (ferramentas, planejamento, memória); **Arquitetura de software** (média) — Conhecer padrões de design de sistemas com agentes

**[ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills)** · ⭐ 82,6 mil · Python

- **O que é:** Lista curada de Skills do Claude, recursos e ferramentas para personalizar fluxos de trabalho.
- **Por que importa:** Lista curada de Skills do Claude e ferramentas; atalho para encontrar skills prontas antes de criar as suas.
- **Áreas:** **Engenharia e produtividade** (média) — Procurar skills prontas para tarefas recorrentes do time
- ⚠️ É uma lista de links, não um software.

**[shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)** · ⭐ 82,2 mil · Python · MIT

- **O que é:** Constrói do zero um "agente de código" mínimo parecido com o Claude Code, usando basicamente Bash.
- **Por que importa:** Constrói do zero um agente de código mínimo para entender como ferramentas como o Claude Code funcionam por dentro.
- **Áreas:** **Engenharia e produtividade** (média) — Entender o funcionamento de agentes para usá-los e customizá-los melhor; **Arquitetura de software** (média) — Estudar a arquitetura de um agente de código

**[dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)** · ⭐ 81,1 mil · MDX · MIT

- **O que é:** Guias, artigos, aulas e notebooks sobre engenharia de prompt, engenharia de contexto, RAG e agentes de IA.
- **Por que importa:** Guia completo de engenharia de prompt, contexto, RAG e agentes; referência para escrever prompts e skills melhores.
- **Áreas:** **Engenharia e produtividade** (alta) — Melhorar prompts, skills e instruções para agentes; **Backend e APIs** (média) — Projetar prompts robustos para funcionalidades de IA

**[openai/openai-cookbook](https://github.com/openai/openai-cookbook)** · ⭐ 78,9 mil · Python · MIT

- **O que é:** Exemplos e guias de uso da API da OpenAI.
- **Por que importa:** Exemplos e guias oficiais de uso da API da OpenAI (RAG, embeddings, ferramentas, avaliação).
- **Áreas:** **Backend e APIs** (alta) — Copiar padrões testados de integração com LLMs

**[josephmisiti/awesome-machine-learning](https://github.com/josephmisiti/awesome-machine-learning)** · ⭐ 75,1 mil · Python · outra

- **O que é:** Lista curada de frameworks, bibliotecas e softwares de Machine Learning.
- **Por que importa:** Lista curada de frameworks e bibliotecas de ML por linguagem; ajuda a achar a ferramenta certa.
- **Áreas:** **Backend e APIs** (média) — Encontrar bibliotecas de ML para a linguagem do projeto
- ⚠️ É uma lista de links, não um software.

**[microsoft/AI-For-Beginners](https://github.com/microsoft/AI-For-Beginners)** · ⭐ 72,4 mil · Jupyter Notebook · MIT

- **O que é:** Curso de IA em 12 semanas e 24 aulas (Microsoft).
- **Por que importa:** Curso de 12 semanas da Microsoft com os fundamentos de IA.
- **Áreas:** **Engenharia e produtividade** (média) — Formar base em IA para o time

**[karpathy/nanochat](https://github.com/karpathy/nanochat)** · ⭐ 61,7 mil · Python · MIT

- **O que é:** O melhor ChatGPT que 100 dólares conseguem treinar: LLM completo de ponta a ponta.
- **Por que importa:** Implementação completa e enxuta de um ChatGPT (treino, ajuste e interface) para estudo.
- **Áreas:** **Backend e APIs** (média) — Entender o ciclo completo de um LLM de ponta a ponta

**[hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code)** · ⭐ 61,2 mil · Python · outra

- **O que é:** Coleção selecionada de recursos para o Claude Code: skills, agentes, status lines, ferramentas e plugins.
- **Por que importa:** Coleção selecionada de skills, agentes, hooks e plugins para o Claude Code; boa vitrine do que a comunidade usa.
- **Áreas:** **Engenharia e produtividade** (média) — Descobrir hooks, comandos e plugins para melhorar o fluxo com o Claude Code
- ⚠️ É uma lista de links, não um software.

**[anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks)** · ⭐ 57,1 mil · Jupyter Notebook · MIT

- **O que é:** Coleção de notebooks e receitas com formas eficazes de usar o Claude.
- **Por que importa:** Notebooks oficiais com receitas de uso do Claude: ferramentas, RAG, agentes e boas práticas.
- **Áreas:** **Backend e APIs** (alta) — Implementar integrações com o Claude seguindo exemplos oficiais; **Engenharia e produtividade** (média) — Aprender técnicas de uso de ferramentas e contexto

**[VoltAgent/awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills)** · ⭐ 54,6 mil · MIT

- **O que é:** Coleção de mais de 5.400 skills do OpenClaw filtradas e organizadas por categoria.
- **Por que importa:** Coleção organizada de skills do OpenClaw; referência de ideias de automação com agentes.
- **Áreas:** **Engenharia e produtividade** (média) — Encontrar exemplos de skills para automações com agentes
- ⚠️ Lista de links; qualidade varia.

**[GokuMohandas/Made-With-ML](https://github.com/GokuMohandas/Made-With-ML)** · ⭐ 50,5 mil · Jupyter Notebook · MIT

- **O que é:** Aprenda a desenvolver, publicar e iterar aplicações de ML em produção.
- **Por que importa:** Ensina a desenvolver, publicar e iterar aplicações de ML em produção (MLOps).
- **Áreas:** **DevOps e infraestrutura** (média) — Aprender práticas de MLOps: versionamento, deploy e monitoramento de modelos; **Testes e QA** (média) — Testar dados e modelos de ML

**[luongnv89/claude-howto](https://github.com/luongnv89/claude-howto)** · ⭐ 48,2 mil · Python · MIT

- **O que é:** Guia visual e com exemplos do Claude Code, dos conceitos básicos aos agentes avançados, com templates prontos para copiar.
- **Por que importa:** Encurta a curva de aprendizado do Claude Code com exemplos práticos e templates que o time pode adotar no mesmo dia.
- **Áreas:** **Engenharia e produtividade** (alta) — Usar os templates prontos para padronizar a configuração do Claude Code no time

**[patchy631/ai-engineering-hub](https://github.com/patchy631/ai-engineering-hub)** · ⭐ 42,6 mil · Jupyter Notebook · MIT

- **O que é:** Tutoriais aprofundados sobre LLMs, RAG e aplicações reais de agentes de IA, com projetos completos em notebooks.
- **Por que importa:** Bom acervo de exemplos práticos de RAG, agentes e MCP para copiar padrões ao começar um projeto.
- **Áreas:** **Engenharia e produtividade** (média) — Partir de um projeto de exemplo de RAG ou agente ao prototipar uma funcionalidade
- ⚠️ São exemplos didáticos; adapte antes de usar em produção.

**[ashishpatel26/500-AI-Agents-Projects](https://github.com/ashishpatel26/500-AI-Agents-Projects)** · ⭐ 41,6 mil · JavaScript · MIT

- **O que é:** Lista curada de casos de uso de agentes de IA por setor, com links para projetos open source de implementação.
- **Por que importa:** Serve de inspiração para mapear onde agentes podem ajudar no produto, com ponteiros para código de referência.
- ⚠️ É uma lista de links, não um software.

**[anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)** · ⭐ 41,1 mil · Jupyter Notebook

- **O que é:** Tutorial interativo da Anthropic de engenharia de prompts, em notebooks com exercícios.
- **Por que importa:** Base sólida para o time escrever prompts melhores para o Claude, com técnicas testadas e exercícios práticos.
- **Áreas:** **Engenharia e produtividade** (média) — Treinar o time em técnicas de prompt antes de construir funcionalidades com LLM
- ⚠️ Sem licença declarada no GitHub.

**[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)** · ⭐ 38,8 mil · MIT

- **O que é:** Lista curada de mais de mil skills de agentes, de times oficiais e da comunidade, compatíveis com Claude Code, Codex, Gemini CLI, Cursor e outros.
- **Por que importa:** Ponto de partida para achar skills prontas antes de escrever as suas.
- **Áreas:** **Engenharia e produtividade** (média) — Procurar skills prontas para a stack do time antes de criar uma do zero
- ⚠️ É uma lista de links; revise cada skill antes de instalar.

**[huggingface/agents-course](https://github.com/huggingface/agents-course)** · ⭐ 37,5 mil · MDX · Apache-2.0

- **O que é:** Curso gratuito do Hugging Face sobre agentes de IA, com smolagents, LangGraph e LlamaIndex.
- **Por que importa:** Caminho estruturado para o time aprender conceitos e frameworks de agentes com exercícios práticos.
- **Áreas:** **Engenharia e produtividade** (média) — Formar o time em agentes antes de escolher um framework

**[e2b-dev/awesome-ai-agents](https://github.com/e2b-dev/awesome-ai-agents)** · ⭐ 31,6 mil · outra

- **O que é:** Lista de agentes autônomos de IA, open source e comerciais, mantida pela E2B.
- **Por que importa:** Ajuda a mapear o ecossistema de agentes e descobrir alternativas antes de escolher uma ferramenta.
- **Áreas:** **Engenharia e produtividade** (média) — Pesquisar agentes existentes antes de construir um do zero
- ⚠️ É só uma lista de links; vários itens podem estar desatualizados.

**[NirDiamant/RAG_Techniques](https://github.com/NirDiamant/RAG_Techniques)** · ⭐ 31 mil · Jupyter Notebook · outra

- **O que é:** Coleção de técnicas avançadas de RAG, cada uma com um tutorial detalhado em notebook.
- **Por que importa:** Mostra na prática técnicas como reranking, chunking semântico e busca híbrida para melhorar a qualidade das respostas em sistemas RAG.
- **Áreas:** **Banco de dados e dados** (média) — Testar estratégias de chunking e recuperação antes de escolher a do produto; **Arquitetura de software** (média) — Comparar arquiteturas de RAG para o caso de uso
- ⚠️ Material didático em notebooks, não uma biblioteca para produção; licença própria — verifique antes de reaproveitar o conteúdo comercialmente.

**[HandsOnLLM/Hands-On-Large-Language-Models](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models)** · ⭐ 30,8 mil · Jupyter Notebook · Apache-2.0

- **O que é:** Código oficial do livro "Hands-On Large Language Models" (O'Reilly), com notebooks de cada capítulo.
- **Por que importa:** Base prática para entender embeddings, busca semântica, RAG e fine-tuning antes de levar LLMs a produção.
- **Áreas:** **Engenharia e produtividade** (média) — Estudar os fundamentos de LLMs com exemplos executáveis
- ⚠️ Material de apoio ao livro; os notebooks podem não acompanhar as versões mais recentes das bibliotecas.

**[humanlayer/12-factor-agents](https://github.com/humanlayer/12-factor-agents)** · ⭐ 27,9 mil · TypeScript · outra

- **O que é:** Princípios para construir software com LLMs bom o bastante para clientes em produção, inspirados no 12-factor app.
- **Por que importa:** Ajuda a desenhar agentes confiáveis: controlar o próprio loop, o contexto e o estado, em vez de depender de frameworks opacos.
- **Áreas:** **Arquitetura de software** (alta) — Usar os 12 fatores como checklist ao desenhar agentes de produção; **Backend e APIs** (média) — Aplicar os padrões de controle de fluxo e de estado em serviços com LLM
- ⚠️ É um guia de princípios, não uma biblioteca; sem atualizações desde setembro de 2025.

**[walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering)** · ⭐ 27,7 mil · TypeScript · MIT

- **O que é:** Tutorial para iniciantes de engenharia de harness de agentes, do zero ao primeiro agente funcional.
- **Por que importa:** Ajuda a entender como funciona o harness (loop, ferramentas, contexto) por trás de agentes como Claude Code e Codex.
- **Áreas:** **Arquitetura de software** (média) — Estudar a estrutura de um harness antes de construir agentes próprios
- ⚠️ Material didático, não uma biblioteca; projeto de 2026 com crescimento de estrelas muito rápido.

**[Hannibal046/Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM)** · ⭐ 27,6 mil · CC0-1.0

- **O que é:** Lista curada de recursos sobre grandes modelos de linguagem: artigos, modelos, frameworks, cursos e ferramentas.
- **Por que importa:** Ponto de partida para estudar a área e encontrar artigos de referência sobre LLMs.
- ⚠️ É só uma lista de links e está sem atualizações desde julho de 2025.

**[karpathy/nn-zero-to-hero](https://github.com/karpathy/nn-zero-to-hero)** · ⭐ 26,9 mil · Jupyter Notebook · MIT

- **O que é:** Curso "Neural Networks: Zero to Hero", de Andrej Karpathy: vídeos e notebooks que constroem redes neurais e um GPT do zero.
- **Por que importa:** Uma das melhores formas de entender, com código, como os LLMs funcionam por dentro, o que ajuda a usar e avaliar modelos com mais critério.
- ⚠️ Sem atualizações desde 2024, mas o conteúdo continua válido.

**[NirDiamant/GenAI_Agents](https://github.com/NirDiamant/GenAI_Agents)** · ⭐ 25,5 mil · Jupyter Notebook · outra

- **O que é:** Mais de 50 tutoriais e implementações de técnicas de agentes de IA generativa, de bots simples a sistemas com vários agentes.
- **Por que importa:** Coleção prática para aprender padrões de agentes com código executável em notebooks, antes de escolher uma arquitetura.
- **Áreas:** **Arquitetura de software** (média) — Comparar padrões de agentes (roteamento, multiagente, reflexão) antes de desenhar a solução
- ⚠️ Material didático com licença própria; confira os termos antes de reutilizar o código.

**[lukasmasuch/best-of-ml-python](https://github.com/lukasmasuch/best-of-ml-python)** · ⭐ 23,9 mil · CC-BY-SA-4.0

- **O que é:** Lista ranqueada das melhores bibliotecas Python de machine learning, atualizada toda semana com métricas de uso.
- **Por que importa:** Ajuda a escolher bibliotecas de ML comparando popularidade e atividade de manutenção.
- **Áreas:** **Engenharia e produtividade** (média) — Consultar antes de adotar uma biblioteca de ML para ver se ela é ativa e popular
- ⚠️ Só lista de links, sem código próprio.

**[anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts)** · ⭐ 22,9 mil · Python · MIT

- **O que é:** Projetos prontos da Anthropic para começar rápido a construir aplicações com a API do Claude, como agentes e uso do computador.
- **Por que importa:** Exemplos oficiais e funcionais servem de ponto de partida e de referência de boas práticas com a API do Claude.
- **Áreas:** **Backend e APIs** (média) — Partir de um quickstart oficial para integrar o Claude a um serviço; **Frontend** (média) — Reaproveitar as interfaces de exemplo para protótipos com o Claude

**[dipakkr/awesome-ai-engineering](https://github.com/dipakkr/awesome-ai-engineering)** · ⭐ 22,8 mil · MIT

- **O que é:** Coleção de recursos de engenharia de IA: roteiros, ferramentas e projetos sobre LLMs, RAG, agentes, MCP, ajuste fino e avaliação.
- **Por que importa:** Ponto de partida organizado para quem quer montar um plano de estudo em engenharia de IA.
- ⚠️ Só lista de links, sem código próprio.

**[NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production)** · ⭐ 22,2 mil · Jupyter Notebook · outra

- **O que é:** Tutoriais com código para levar agentes de IA do protótipo à produção: deploy, memória, observabilidade, segurança e avaliação.
- **Por que importa:** Cobre a parte que costuma faltar nos exemplos de agentes: o que é preciso para rodar com qualidade em produção.
- **Áreas:** **DevOps e infraestrutura** (média) — Seguir os tutoriais de deploy e observabilidade ao publicar o primeiro agente; **Arquitetura de software** (média) — Consultar padrões de memória, ferramentas e segurança ao desenhar agentes
- ⚠️ Material didático com licença própria; confira os termos antes de reutilizar o código.

**[EthicalML/awesome-production-machine-learning](https://github.com/EthicalML/awesome-production-machine-learning)** · ⭐ 21,2 mil · MIT

- **O que é:** Lista de bibliotecas open source para publicar, monitorar, versionar e escalar machine learning em produção.
- **Por que importa:** Mapa amplo das ferramentas de MLOps, útil para encontrar opções em cada etapa do ciclo de vida de modelos.
- **Áreas:** **DevOps e infraestrutura** (média) — Pesquisar ferramentas de deploy e monitoramento de modelos por categoria
- ⚠️ Só lista de links, sem código próprio.


## Outros

**[anthropics/rattle](https://github.com/anthropics/rattle)** · ⭐ 34,8 mil · Rust · Apache-2.0

- **O que é:** Rattle: linguagem experimental da Anthropic, com sintaxe parecida com Rust, em que os contratos das funções (pré e pós-condições) são provados formalmente até o código de máquina x86 gerado; vem com o assistente de provas AnTT e duas Agent Skills para que modelos de código escrevam programas e provas.
- **Por que importa:** Aponta um caminho para confiar em código escrito por IA sem depender só de revisão e testes: o agente escreve o programa e a prova, e o compilador verifica. Hoje serve para estudar e experimentar verificação formal com agentes, não para produção.
- **Áreas:** **Testes e QA** (média) — Experimentar em módulos críticos e pequenos a troca de parte dos testes por contratos provados, deixando o agente escrever código e prova com as skills incluídas; **Engenharia e produtividade** (média) — Avaliar em laboratório como um agente de código lida com especificações formais antes de adotar verificação em projetos reais; **Segurança e cibersegurança** (média) — Estudar como provas de segurança de memória e de contratos podem reduzir classes inteiras de falhas em código de baixo nível gerado por IA
- ⚠️ Prévia de pesquisa criada em dez/2026, com crescimento de estrelas fora do comum; sem manutenção, não aceita contribuições, não passou por auditoria de segurança e não é indicada para produção nem para verificar código não confiável. Compilar do zero exige máquina robusta (Linux x86-64).

**[keploy/keploy](https://github.com/keploy/keploy)** · ⭐ 20,5 mil · Go · Apache-2.0

- **O que é:** Keploy: gera testes de API e integração a partir do tráfego real e cria ambientes isolados com mocks, com geração de testes por IA.
- **Por que importa:** Aumenta a cobertura de testes sem escrevê-los à mão, gravando chamadas reais e repetindo-as com dependências simuladas.
- **Áreas:** **Testes e QA** (alta) — Gravar o tráfego de uma API e transformá-lo em testes de regressão com mocks automáticos; **Backend e APIs** (média) — Validar mudanças no backend contra chamadas reais antes do deploy


## Demais repositórios com 20 mil+ estrelas

Os outros 1959 repositórios, fora do foco de IA, ficam em páginas por categoria técnica:

- [Frontend e UI](geral/frontend-e-ui.md) (244)
- [Backend e APIs](geral/backend-e-apis.md) (142)
- [Mobile e Desktop](geral/mobile-e-desktop.md) (180)
- [DevOps e Cloud](geral/devops-e-cloud.md) (93)
- [Dados e Bancos de dados](geral/dados-e-bancos-de-dados.md) (90)
- [Segurança](geral/seguranca.md) (90)
- [Ferramentas de desenvolvimento](geral/ferramentas-de-desenvolvimento.md) (212)
- [Linguagens e runtimes](geral/linguagens-e-runtimes.md) (57)
- [Sistemas operacionais e infraestrutura](geral/sistemas-operacionais-e-infraestrutura.md) (32)
- [Aprendizado e listas de recursos](geral/aprendizado-e-listas-de-recursos.md) (347)
- [Apps prontos e self-hosted](geral/apps-prontos-e-self-hosted.md) (167)
- [Outros](geral/outros.md) (305)
