# 🎬 Radar de vídeos — IA para entregar software

Vídeos do YouTube escolhidos e explicados em português todos os dias, com o mesmo foco do [radar de repositórios](../CATALOGO.md): agentes de código, skills, MCP, RAG e IA aplicada a arquitetura, backend, frontend, banco de dados, segurança, testes e DevOps.

**100 vídeos** no catálogo · atualizado em 06/12/2026 · 28 canais seguidos

Este catálogo também serve de pesquisa para os roteiros da [série de vídeos](../videos/README.md).

## Por área

- [Arquitetura de software](areas/arquitetura-de-software.md) — 13 vídeo(s)
- [Engenharia e produtividade](areas/engenharia-e-produtividade.md) — 38 vídeo(s)
- [Design e UI/UX](areas/design-e-ui-ux.md) — 4 vídeo(s)
- [Frontend](areas/frontend.md) — 3 vídeo(s)
- [Backend e APIs](areas/backend-e-apis.md) — 12 vídeo(s)
- [Banco de dados e dados](areas/banco-de-dados-e-dados.md) — 8 vídeo(s)
- [Segurança e cibersegurança](areas/seguranca-e-ciberseguranca.md) — 5 vídeo(s)
- [Testes e QA](areas/testes-e-qa.md) — 10 vídeo(s)
- [DevOps e infraestrutura](areas/devops-e-infraestrutura.md) — 7 vídeo(s)

## Últimos que entraram

### [Multiagente ou agente único: qual escolher](https://youtu.be/VL5UchzbXyA)
**Sandeco** · 21 min · 🇧🇷 português · intermediário · 9 mil views

Discute a arquitetura de agentes e compara sistemas com vários agentes e com um único agente para times de engenharia e desenvolvimento.

**Por que assistir:** Ajuda a decidir, em português, quando vale a complexidade de vários agentes.

Área: [Arquitetura de software](areas/arquitetura-de-software.md)

---

### [Criando um servidor MCP em Python com FastMCP](https://youtu.be/armUKCS14DY)
**Balaji Chippada** · 49 min · 🇺🇸 inglês · intermediário · 2 mil views

Tutorial que cria um servidor MCP do zero em Python com FastMCP: configuração com uv, a primeira ferramenta, JSON-RPC bruto sobre STDIO e testes com o MCP Inspector.

**Por que assistir:** Passo a passo prático para entender o protocolo por baixo e publicar suas próprias ferramentas para agentes.

Repositório relacionado: [PrefectHQ/fastmcp](https://github.com/PrefectHQ/fastmcp) · Área: [Backend e APIs](areas/backend-e-apis.md)

---

### [Chrome DevTools MCP: agentes de IA depurando aplicações web](https://youtu.be/pQsPvq-UEGk)
**Java Techie** · 13 min · 🇺🇸 inglês · intermediário · 11 mil views

Mostra o Chrome DevTools MCP, servidor MCP que dá ao agente de IA acesso às ferramentas de desenvolvedor do Chrome para depurar aplicações web.

**Por que assistir:** Ajuda a ligar o agente de código ao navegador para investigar erros reais de frontend.

Repositório relacionado: [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) · Área: [Frontend](areas/frontend.md)

---

### [BLA: protegendo apps contra engenharia reversa feita por agentes de IA](https://youtu.be/2dT6H0qyCk4)
**Better Stack** · 05/12/2026 · 🇺🇸 inglês · intermediário · 19 mil views

Um agente de IA quebra a chave de licença de um app Electron em menos de dois minutos; depois o mesmo app é protegido com o BLA, ferramenta open source que esconde a lógica com iscas, dados falsos e código embaralhado, e o ataque é repetido para medir o custo extra.

**Por que assistir:** Mostra um risco novo de segurança para software distribuído e uma defesa testada na prática.

Área: [Segurança e cibersegurança](areas/seguranca-e-ciberseguranca.md)

---

### [fast-anything: o Claude Code reescreve em Rust só as funções lentas](https://youtu.be/8vDXQzRgLkE)
**Matheus Battisti - Hora de Codar** · 05/12/2026 · 🇧🇷 português · intermediário · 248 views

Mostra uma ferramenta open source que encontra as funções que deixam o app lento e pede ao Claude Code para reescrevê-las em Rust, conferindo que o resultado continua igual ao original. O teste é feito num site que transforma foto em pintura, com medição de antes e depois.

**Por que assistir:** Exemplo em português de otimização de desempenho guiada por medição, com verificação de equivalência.

Área: [Engenharia e produtividade](areas/engenharia-e-produtividade.md)

---

### [O time de dados agora fornece contexto para a IA — George Fraser (Fivetran)](https://youtu.be/jluFLznjXSo)
**AI Engineer** · 05/12/2026 · 🇺🇸 inglês · intermediário · 10 mil views

George Fraser defende que o time de dados entregue contexto de negócio aos agentes pelo data warehouse e pelos modelos dbt que já mantém. Apresenta o esquema AGENTS para metadados do banco e demonstra um analista de F1 que combina consultas estruturadas com busca vetorial em transcrições.

**Por que assistir:** Mostra como preparar o banco de dados para agentes que escrevem SQL sem inventar o significado dos dados.

Área: [Banco de dados e dados](areas/banco-de-dados-e-dados.md)

---

### [Modern Web Guidance: skills do Chrome para agentes escreverem web moderna](https://youtu.be/XqJSPT6vBmE)
**AI Stack Engineer** · 04/12/2026 · 🇺🇸 inglês · intermediário · 721 views

Apresenta o Modern Web Guidance, conjunto open source de skills do time do Chrome, com apoio de Edge, Firefox e MDN, que orienta Claude Code, Codex, Cursor e Copilot sobre HTML, CSS e JavaScript modernos, com dados de compatibilidade do Baseline.

**Por que assistir:** Mostra como melhorar o código de frontend gerado por agentes com orientação dos próprios fabricantes de navegadores.

Repositório relacionado: [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) · Área: [Frontend](areas/frontend.md)

---

### [Caveman V5: sessões de agente de código mais baratas](https://youtu.be/HxVKYldvP9M)
**AI Stack Engineer** · 03/12/2026 · 🇺🇸 inglês · intermediário · 837 views

Apresenta o Caveman, skill e proxy local para Claude Code, Codex, Gemini CLI e OpenCode que encurta respostas e comprime logs, saídas de teste, JSON e páginas antes de o modelo ler. O que é removido fica salvo em disco para o agente recuperar.

**Por que assistir:** Mostra um jeito concreto de reduzir o gasto de tokens dos agentes sem perder informação.

Repositório relacionado: [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) · Área: [Engenharia e produtividade](areas/engenharia-e-produtividade.md)

---

### [BMad Method v7: novos agentes, árvore de tickets e guia de atualização](https://youtu.be/UOYDJbNErvY)
**AI Stack Engineer** · 30/11/2026 · 🇺🇸 inglês · intermediário · 2 mil views

Mostra as novidades da versão 7 do BMad Method, framework open source de desenvolvimento guiado por especificação com agentes especialistas de análise, produto, UX, arquitetura e desenvolvimento. Cobre o novo instalador, a árvore de tickets e como atualizar.

**Por que assistir:** Ajuda a registrar decisões antes de o agente de código começar a escrever, com um método aberto e em evolução.

Repositório relacionado: [bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) · Área: [Engenharia e produtividade](areas/engenharia-e-produtividade.md)

---

### [LLM como juiz: como avaliar agentes de IA (Stanford CS329Z)](https://youtu.be/J61-q-mk9y0)
**Stanford Online** · 28/11/2026 · 🇺🇸 inglês · avançado · 33 mil views

Aula de John Yang sobre os três tipos de avaliadores, como escrever prompts de juiz, vieses conhecidos de LLMs juízes, avaliação pareada e pontual e como medir não determinismo com pass@k e pass^k.

**Por que assistir:** Base sólida para montar testes confiáveis de agentes e LLMs em produção.

Área: [Testes e QA](areas/testes-e-qa.md)

---

### [Como criar e proteger servidores MCP em Java](https://youtu.be/1LnpBJ6TLLc)
**Java** · 48 min · 🇺🇸 inglês · intermediário · 5 mil views

Sessão do canal oficial do Java que apresenta os blocos básicos do MCP e mostra como construir, proteger e testar servidores MCP.

**Por que assistir:** Guia direto para quem trabalha com Java e precisa expor sistemas a agentes de IA com segurança.

Área: [Backend e APIs](areas/backend-e-apis.md)

---

### [Branches no Aurora: agentes testando mudanças de banco com dados reais](https://youtu.be/HxUZeO0eTnk)
**AWS Developers** · 9 min · 🇺🇸 inglês · intermediário · 6 mil views

O canal de desenvolvedores da AWS mostra os novos branches de banco do Aurora e deixa agentes de IA testarem mudanças de banco em dados reais, longe da produção.

**Por que assistir:** Mostra um padrão útil para deixar agentes mexerem no banco com segurança: trabalhar num branch do banco, não na produção.

Área: [Banco de dados e dados](areas/banco-de-dados-e-dados.md)

---

### [OpenSpec na prática: planejar, validar e arquivar mudanças feitas com IA](https://youtu.be/aIVP6vIKU3U)
**Alex Hitt** · 22 min · 🇺🇸 inglês · iniciante · 364 views

Tutorial do OpenSpec, da Fission-AI, que adiciona uma camada leve de especificações em Markdown para planejar, validar e arquivar as mudanças de código feitas com assistentes de IA.

**Por que assistir:** Bom ponto de partida para adotar desenvolvimento guiado por especificação com agentes de código usando só arquivos Markdown.

Repositório relacionado: [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) · Área: [Engenharia e produtividade](areas/engenharia-e-produtividade.md)

---

### [Oh My OpenAgent: harness aberto de agentes com vários modelos](https://youtu.be/cSM0yWfrSYk)
**AI Stack Engineer** · 13 min · 🇺🇸 inglês · intermediário · 6 mil views

Apresenta o OmO (Oh My OpenAgent), harness aberto de agentes de código que roda com um único comando omo e transforma uma tarefa descrita em linguagem simples em trabalho pronto, combinando vários modelos.

**Por que assistir:** Visão rápida de um projeto do radar para quem quer testar um harness aberto que trabalha com vários modelos.

Repositório relacionado: [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) · Área: [Engenharia e produtividade](areas/engenharia-e-produtividade.md)

---

### [Como funcionam os agentes de código: SWE-agent e Claude Code (Stanford CS329Z)](https://youtu.be/kx6314HoVPI)
**Stanford Online** · 1h23 · 🇺🇸 inglês · avançado · 33 mil views

Aula 15 do curso CS329Z de Stanford, com John Yang, um dos autores do SWE-agent, sobre como funcionam por dentro agentes de código como o SWE-agent e o Claude Code.

**Por que assistir:** Base conceitual sólida para entender o que acontece dentro dos agentes de código usados no dia a dia.

Repositório relacionado: [SWE-agent/SWE-agent](https://github.com/SWE-agent/SWE-agent) · Área: [Engenharia e produtividade](areas/engenharia-e-produtividade.md)

---

### [Como revisar código escrito por IA sem ler cada linha](https://youtu.be/p14xi3Ea3rA)
**Rob Conery** · 17 min · 🇺🇸 inglês · intermediário · 336 views

Rob Conery parte de um pull request de 12.272 linhas que um agente gerou durante a noite para o app Flatbed e discute como revisar código escrito por IA sem ler linha por linha.

**Por que assistir:** Trata de um problema real de quem já usa agentes: PRs grandes demais para a revisão tradicional.

Área: [Testes e QA](areas/testes-e-qa.md)

---

### [Modelos gratuitos no OpenCode: um sistema inteiro sem pagar nada](https://youtu.be/xwVZkI4fp6o)
**Matheus Battisti - Hora de Codar** · 04/12/2026 · 🇧🇷 português · iniciante · 364 views

Matheus instala o OpenCode, encontra os modelos gratuitos no seletor e usa o DeepSeek Flash para criar um sistema de reservas de restaurante; depois troca de modelo para incluir lista de espera e conecta o OpenRouter para começar a página do cliente com o Nemotron gratuito.

**Por que assistir:** Mostra em português como usar um agente de código open source do radar sem custo, lembrando que a lista de modelos gratuitos muda com o tempo.

Repositório relacionado: [anomalyco/opencode](https://github.com/anomalyco/opencode) · Área: [Engenharia e produtividade](areas/engenharia-e-produtividade.md)

---

### [Reescrever só a função mais lenta em Rust com Claude Code ou Codex (fast-anything)](https://youtu.be/CsTjmsACj7M)
**Better Stack** · 03/12/2026 · 🇺🇸 inglês · intermediário · 30 mil views

Apresenta o fast-anything, que faz o perfil da aplicação, pede ao Claude Code ou ao Codex para portar para Rust apenas a função mais lenta e confere se todas as respostas continuam iguais. Um script Python caiu de 4,91 s para 42 ms.

**Por que assistir:** Alternativa concreta a reescrever o app inteiro: otimizar só o gargalo, com verificação de que o comportamento não mudou.

Área: [Engenharia e produtividade](areas/engenharia-e-produtividade.md)

---

### [Um harness de agente de código a partir de um loop vazio — Tejas Kumar (IBM)](https://youtu.be/hUCn9ZnXujQ)
**AI Engineer** · 03/12/2026 · 🇺🇸 inglês · avançado · 30 mil views

Tejas Kumar parte de um loop vazio e monta, passo a passo, o harness de um agente de código: leitura de arquivos, ferramentas, permissões, orçamento de uso, gestão de contexto e fases de tarefa. Depois roda a mesma estrutura com um modelo IBM Granite local e ferramentas de navegador.

**Por que assistir:** Ajuda a separar o que é reutilizável numa plataforma de agentes do que pertence à sua própria aplicação.

Área: [Arquitetura de software](areas/arquitetura-de-software.md)

---

### [Design de sistemas: as ideias de Designing Data-Intensive Applications em 11 lições](https://youtu.be/v3yiCJl77U8)
**Eric Tech** · 03/12/2026 · 🇺🇸 inglês · intermediário · 15 mil views

Eric resume as grandes ideias do livro Designing Data-Intensive Applications, de Martin Kleppmann, em 11 lições curtas, a começar pelo diagrama que todo sistema compartilha.

**Por que assistir:** Revisão rápida dos fundamentos de design de sistemas, a parte das decisões que continua sendo sua mesmo com a IA escrevendo o código.

Área: [Arquitetura de software](areas/arquitetura-de-software.md)

---

### [OpenClaw com Hannes Rudolph no Open Source Friday](https://youtu.be/I6ceGEW5Gu0)
**GitHub** · 1h03 · 🇺🇸 inglês · intermediário · 4 mil views

No canal do GitHub, Hannes Rudolph fala sobre o OpenClaw, assistente de IA local e open source, e responde perguntas do público sobre assistentes de IA.

**Por que assistir:** Boa fonte para entender o OpenClaw contado por quem trabalha no projeto.

Repositório relacionado: [openclaw/openclaw](https://github.com/openclaw/openclaw) · Área: [Engenharia e produtividade](areas/engenharia-e-produtividade.md)

---

### [Arquitetura de backend: de um servidor a agentes de IA](https://youtu.be/_I07DBZNUNM)
**Anton Putra** · 1h20 · 🇺🇸 inglês · intermediário · 9 mil views

Explica a arquitetura de backend passo a passo: um único servidor cresce até virar um backend completo, e cada componente entra para resolver uma falha real, até chegar aos agentes de IA.

**Por que assistir:** Mostra por que cada peça de um backend existe, o que ajuda a desenhar sistemas que vão receber agentes.

Área: [Arquitetura de software](areas/arquitetura-de-software.md)

---

### [DeepSeek Harness com OpenRouter: tutorial completo](https://youtu.be/b6iiw7qo5dk)
**Tech2AI** · 18 min · 🇺🇸 inglês · iniciante · 826 views

Tutorial que instala o DeepSeek Harness, agente de código no estilo do Claude Code, e o conecta a modelos gratuitos pelo OpenRouter.

**Por que assistir:** Caminho rápido para testar um agente de código no terminal sem pagar assinatura.

Repositório relacionado: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) · Área: [Engenharia e produtividade](areas/engenharia-e-produtividade.md)

---

### [Strix: pentest autônomo com IA open source na prática](https://youtu.be/dYtydVLu3fw)
**Cybersegurançanapratica** · 21 min · 🇧🇷 português · intermediário · 10 mil views

Aula prática com o Strix, ferramenta open source em que agentes de IA procuram vulnerabilidades por conta própria, escrevem o exploit e comprovam que ele funciona.

**Por que assistir:** Mostra em português como um pentest automatizado com IA pode entrar na rotina de segurança de uma aplicação.

Repositório relacionado: [usestrix/strix](https://github.com/usestrix/strix) · Área: [Segurança e cibersegurança](areas/seguranca-e-ciberseguranca.md)

---

### [Servidores MCP para iniciantes, com um servidor feito do zero em Python](https://youtu.be/hAHdf8aN4Yw)
**Internet Made Coder** · 13 min · 🇺🇸 inglês · iniciante · 2 mil views

Explica o que é o Model Context Protocol (MCP) e, no final, constrói um servidor MCP do zero em Python.

**Por que assistir:** Introdução direta para quem quer expor as próprias ferramentas a agentes via MCP.

Área: [Backend e APIs](areas/backend-e-apis.md)

---

### [Aider, OpenCode, Goose e Cline: comparação de agentes de código open source](https://youtu.be/k4eC6zjBupw)
**Full Stack** · 15 min · 🇺🇸 inglês · intermediário · 917 views

Compara quatro agentes de código open source em sete rodadas, entre elas instalação, uso com modelos locais e gestão de contexto.

**Por que assistir:** Ajuda a escolher um agente open source por critérios práticos, não só pela popularidade.

Repositório relacionado: [anomalyco/opencode](https://github.com/anomalyco/opencode) · Área: [Engenharia e produtividade](areas/engenharia-e-produtividade.md)

---

### [Um LLM em 3 GPUs com vLLM e balanceador de carga em Python](https://youtu.be/sW6OhnnqKzA)
**AI INFRA ACADEMY** · 8 min · 🇺🇸 inglês · intermediário · 2 mil views

Sobe o mesmo modelo de linguagem em três GPUs como três servidores vLLM separados, coloca um balanceador de carga em Python na frente e testa o conjunto.

**Por que assistir:** Exemplo direto de como escalar a inferência de um LLM próprio em produção sem depender de API externa.

Repositório relacionado: [vllm-project/vllm](https://github.com/vllm-project/vllm) · Área: [DevOps e infraestrutura](areas/devops-e-infraestrutura.md)

---

### [Segurança de agentes de IA: prompt injection e guardrails (Stanford CS329Z)](https://youtu.be/svGRZtwuUs4)
**Stanford Online** · 1h17 · 🇺🇸 inglês · avançado · 9 mil views

Aula de Diyi Yang no curso CS329Z de Stanford sobre o que pode dar errado quando agentes de IA ganham acesso aos seus sistemas, com foco em prompt injection e guardrails.

**Por que assistir:** Base conceitual sólida para quem vai dar ferramentas e permissões a agentes em produção.

Área: [Segurança e cibersegurança](areas/seguranca-e-ciberseguranca.md)

---

### [RAG em 60 minutos: banco vetorial, Postgres e busca semântica](https://youtu.be/tJNroDId2Ks)
**RoadsideCoder** · 1h01 · 🇺🇸 inglês · iniciante · 19 mil views

Curso de RAG em uma hora que passa por banco de dados vetorial, Postgres e busca semântica.

**Por que assistir:** Bom ponto de partida para montar o primeiro RAG com um banco de dados de verdade.

Área: [Banco de dados e dados](areas/banco-de-dados-e-dados.md)

---

### [.NET e Aspire como cérebro de IA de um robô](https://youtu.be/zGwX09sGVK8)
**dotnet** · 51 min · 🇺🇸 inglês · intermediário · 4 mil views

Constrói o backend de IA de um robô StackChan em .NET, orquestrado pelo .NET Aspire, e conecta esse backend ao dispositivo.

**Por que assistir:** Exemplo prático de como organizar um backend .NET com IA usando o Aspire.

Área: [Backend e APIs](areas/backend-e-apis.md)

---


_Canais, buscas e limites ficam em [config-youtube.yml](../config-youtube.yml)._
