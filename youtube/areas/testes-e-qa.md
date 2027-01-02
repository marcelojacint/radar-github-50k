# 🎬 Testes e QA

43 vídeo(s) · atualizado em 02/01/2027 · [todas as áreas](../README.md) · [repositórios desta área no radar](../../areas/testes-e-qa.md)

### [Suíte de regressão para chatbot com DeepEval em Python](https://youtu.be/EiqolUVBg7Y)
**The Testing Academy** · 18 min · 🇺🇸 inglês · intermediário · 470 views

Monta em Python uma suíte de regressão para um chatbot de atendimento, com um dataset de referência (golden dataset) e métricas do DeepEval, seguindo um caso de reembolso de loja.

**Por que assistir:** Mostra como transformar a avaliação das respostas de um chatbot em testes de regressão automatizados.

Repositório relacionado: [confident-ai/deepeval](https://github.com/confident-ai/deepeval)

---

### [LLM como juiz em Python: avaliando respostas com DeepEval](https://youtu.be/GRQNccotDiY)
**The Testing Academy** · 31 min · 🇺🇸 inglês · intermediário · 519 views

Conecta um chatbot a um LLM juiz separado, em Python, para avaliar a relevância e a fidelidade (faithfulness) das respostas com o DeepEval.

**Por que assistir:** Bom ponto de partida para aplicar a técnica de LLM como juiz nos testes de aplicações com IA.

Repositório relacionado: [confident-ai/deepeval](https://github.com/confident-ai/deepeval)

---

### [Como a revisão de código muda com o Copilot code review](https://youtu.be/EfqaikDOvl0)
**GitHub** · 31/12/2026 · 🇺🇸 inglês · intermediário · 80 views

David Apirian mostra como o code review do GitHub Copilot vai além do diff: lê em média 73 arquivos a mais, segue links de issues, aplica as skills de agente do repositório, usa ferramentas externas via MCP e verifica dependências vulneráveis, licenças e segredos expostos.

**Por que assistir:** Mostra o que a revisão automática já cobre quando agentes passam a abrir boa parte dos pull requests.

---

### [Harness nem sempre ajuda: specs determinísticas para manter agentes de código honestos](https://youtu.be/kJoNVHpxpvE)
**Automation Testing with Joe Colantonio** · 30/12/2026 · 🇺🇸 inglês · avançado · 149 views

Naresh Jain, da Specmatic, explica por que vê a spec como o novo código-fonte, por que quer testes determinísticos e não probabilísticos, e como "guias e sensores" dão ao agente a entrada certa e feedback real enquanto ele trabalha. Ele também comenta o experimento de harness comportamental que publicou no site de Martin Fowler.

**Por que assistir:** Ajuda a decidir quando vale montar um harness em volta do agente e como usar specs e testes determinísticos para conferir o que ele entrega.

---

### [Harness engineering: o agente diz que os testes passaram, mas o bug continua](https://youtu.be/f-HB-VIKKik)
**LearnThatStack** · 11 min · 🇺🇸 inglês · intermediário · 5 mil views

Parte de um caso em que um agente de código afirma que todos os testes passaram e o bug continua lá; o vídeo descobre o que o agente fez e faz cinco ajustes no harness para tornar o resultado confiável.

**Por que assistir:** Ajuda a desconfiar do "todos os testes passaram" de um agente e a montar verificações que ele não consiga contornar.

---

### [App web que se testa sozinho com automações do GitHub Copilot](https://youtu.be/lXG4i35W9-E)
**GitHub** · 28/12/2026 · 🇺🇸 inglês · intermediário · 883 views

Mostra uma cadeia de automações do GitHub Copilot que usa o app como um usuário real, abre relatórios de bug com capturas de tela, reproduz as falhas e propõe correções, com regras do repositório e aprovação humana antes do merge.

**Por que assistir:** Dá um modelo concreto de ciclo de testes com agentes que encontra bugs antes do cliente sem tirar o controle humano do merge.

---

### [MCP x WebMCP na prática: Playwright MCP e WebMCP com o Claude Code](https://youtu.be/dZXBiahb8rI)
**SDET Sanjay** · 53 min · 🇺🇸 inglês · intermediário · 314 views

Explica como os agentes de IA usam sites hoje via MCP e como o WebMCP permite que o próprio site diga ao agente o que ele pode fazer, com demonstrações do Playwright MCP e do WebMCP no Claude Code.

**Por que assistir:** Compara duas formas de dar ao agente acesso ao navegador, útil para quem automatiza testes e fluxos web com IA.

Repositório relacionado: [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)

---

### [Loop de verificação no Claude Code: fazendo o Claude conferir o próprio trabalho](https://youtu.be/MrC_G2pQBso)
**Eric Tech** · 26/12/2026 · 🇺🇸 inglês · intermediário · 28 views

Monta um loop de verificação no Claude Code em cinco partes (loop, checagem, gatilho, freio e a fábrica que repete o processo), com o comando /verify, checagens próprias em cada pull request e parada após três tentativas falhas.

**Por que assistir:** Ensina a usar checagens automáticas em cada pull request como trava de qualidade para o código gerado por agentes.

---

### [Claude Code e LiveKit Agent Evals para corrigir agentes de voz a partir de chamadas com falha](https://youtu.be/hL3HNxT3OUo)
**LiveKit and codeSTACKr** · 4 min · 🇺🇸 inglês · intermediário · 8 mil views

Mostra como usar o Claude Code, ou outro agente de código que roda comandos e fala MCP, junto com o LiveKit Agent Evals para corrigir um agente de voz em Python a partir das chamadas que falharam.

**Por que assistir:** Em 4 minutos mostra um ciclo de correção guiado por avaliações, útil para quem mantém agentes de voz em produção.

Repositório relacionado: [livekit/livekit](https://github.com/livekit/livekit)

---

### [Como analisar traces de agentes em escala para criar evals](https://youtu.be/ke0Hx4tf7xQ)
**Hamel Husain** · 53 min · 🇺🇸 inglês · avançado · 2 mil views

Hamel Husain recebe a pesquisadora de ciência da computação Shreya Shankar para mostrar como analisar traces de agentes de IA em grande volume e transformar o que aparece neles em avaliações (evals).

**Por que assistir:** Dá um método para descobrir onde um agente em produção falha a partir dos traces, em vez de adivinhar o que testar.

---

### [Avaliando skills de agentes: o Haiku com a skill certa superou o Fable — Tessl](https://youtu.be/J-pkc26AD-4)
**AI Native Dev** · 22/12/2026 · 🇺🇸 inglês · avançado · 760 views

Dru Knox e Simon Rendon Arango, da Tessl, mostram como avaliaram a própria skill que transforma ticket em PR, partindo de uma linha de base sem skill, comparando evals rápidas com replays completos de tickets reais e explicando por que a versão inchada piorava todos os modelos.

**Por que assistir:** Mostra com números que uma skill enxuta e bem avaliada deixa modelos menores melhores e mais baratos, com 12% a menos de custo por ticket e a mesma qualidade de PR.

---

### [Rattle e as lições de verificação para loops de agentes](https://youtu.be/kh-JRyFcs60)
**Sam Witteveen** · 22/12/2026 · 🇺🇸 inglês · avançado · 161 views

Sam Witteveen analisa o Rattle, linguagem criada pela Anthropic para verificar a saída de código, na linha do Lean, e discute por que a revisão de código quebra com agentes. Defende que, mesmo sem usar a linguagem, ela traz lições para construir loops de agentes.

**Por que assistir:** Ajuda a pensar como incluir verificação formal e checagens automáticas nos fluxos de agentes de código.

Repositório relacionado: [anthropics/rattle](https://github.com/anthropics/rattle)

---

### [Rattle, da Anthropic, em 6 minutos](https://youtu.be/KZW4Z11MnuM)
**Developers Digest** · 6 min · 🇺🇸 inglês · intermediário · 311 mil views

Apresentação rápida do Rattle, prévia de pesquisa da Anthropic com licença Apache-2.0 que junta uma linguagem de sistemas parecida com Rust e tipos dependentes.

**Por que assistir:** Introdução curta para entender o que é o Rattle antes de se aprofundar nos contratos e nas provas.

Repositório relacionado: [anthropics/rattle](https://github.com/anthropics/rattle)

---

### [Agentes que provam a mudança antes do merge: skills de verificação e de risco](https://youtu.be/KMOu8deASIY)
**Warp** · 21/12/2026 · 🇺🇸 inglês · intermediário · 994 views

Adiciona à fábrica de software uma skill de verificação que usa computer use para navegar no app e anexar capturas ou gravações de tela a cada PR, e uma skill que avalia o risco do merge (alinhamento, raio de impacto, verificação, custo de reverter e detecção de erros) antes da revisão humana.

**Por que assistir:** Dá um modelo concreto para revisar PRs de agentes mais rápido, exigindo evidência de que a mudança funciona.

---

### [Avaliando a experiência completa da conversa com agentes de IA](https://youtu.be/LUknbl8bMIQ)
**Cole Medin** · 21/12/2026 · 🇺🇸 inglês · intermediário · 5 mil views

Cole Medin mostra por que avaliações que pontuam uma resposta por vez deixam passar agentes que frustram o cliente, e como avaliar a conversa inteira com uma skill que pode ser usada no Claude Code ou em outro agente sobre conversas reais de produção. Também mostra como a Conviva faz isso em escala.

**Por que assistir:** Traz um método prático de avaliação para encontrar falhas de agentes em produção que os evals por turno não pegam.

---

### [Rattle, a linguagem da Anthropic que prova que o código está correto](https://youtu.be/O6Xk9Ek5FIQ)
**AI Stack Engineer** · 21/12/2026 · 🇺🇸 inglês · avançado · 330 views

Explica o Rattle, linguagem parecida com Rust que a Anthropic abriu: contratos com requires e ensures, provas exigidas em cada operação, o backend verificado até o código x86, as demos e os limites do projeto.

**Por que assistir:** Ajuda a entender, com exemplos e limites honestos, como provas formais vão além dos testes para garantir que um programa faz o que promete.

Repositório relacionado: [anthropics/rattle](https://github.com/anthropics/rattle)

---

### [Como delegar tarefas de código a agentes de IA sem perder o controle](https://youtu.be/2triWodq0kw)
**AI with Lena Hall** · 13 min · 🇺🇸 inglês · intermediário · 51 mil views

Lena Hall discute como delegar tarefas de programação a agentes de IA e como decidir se uma correção está pronta para produção quando o próprio agente escreveu o código e os testes.

**Por que assistir:** Ajuda a definir critérios de verificação antes de aceitar código e testes gerados por agentes.

---

### [Agente em LangChain que testa um site com Playwright](https://youtu.be/7SAENCs2nq4)
**The Testing Academy** · 12 min · 🇺🇸 inglês · intermediário · 2 mil views

Constrói em Python um agente que recebe um teste escrito em linguagem natural e opera um Chromium real usando ferramentas do Playwright.

**Por que assistir:** Exemplo direto de como transformar casos de teste em linguagem natural em execução automatizada no navegador.

Repositório relacionado: [langchain-ai/langchain](https://github.com/langchain-ai/langchain)

---

### [O que é um benchmark de agentes e como montar o seu](https://youtu.be/uAgMfRIM4Wg)
**LangChain** · 18/12/2026 · 🇺🇸 inglês · intermediário · 3 mil views

Divya Santhanam, da LangChain, monta uma tarefa de benchmark no Harbor (o harness open source por trás do Terminal-Bench) com um assistente de viagens, mostra como o teste confere o estado final do ambiente e como transformar execuções que falharam nos traces em um benchmark próprio.

**Por que assistir:** Dá um método concreto para comparar modelos e versões de um agente com tarefas fixas, em vez de avaliar no olho.

---

### [Playwright MCP ou agentes de teste com IA: o executor é só a mão](https://youtu.be/KnwaXXNhdo0)
**Automation Testing with Joe Colantonio** · 35 min · 🇺🇸 inglês · intermediário · 275 views

Episódio do podcast de Joe Colantonio que compara o Playwright MCP com agentes de teste com IA, partindo da ideia de que a ferramenta que executa os testes é só a “mão” do processo.

**Por que assistir:** Ajuda quem avalia o Playwright MCP para automação de testes a entender o papel dele diante de agentes de teste completos.

Repositório relacionado: [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)

---

### [Gitar na prática: agente de IA que verifica código no CI — Taylor Luttrell-Williams (Sonar)](https://youtu.be/d9EXwn1Eshs)
**AI Engineer** · 16/12/2026 · 🇺🇸 inglês · intermediário · 8 mil views

Workshop que usa o Gitar em três pull requests de um aplicativo de chamados, indo da revisão inicial a regras de contexto e correções automáticas, com casos como transferência de chamados e taxas ocultas. Também cobre diagnóstico de falhas no CI, controles de merge e verificações entre vários repositórios.

**Por que assistir:** Mostra como checar se o código respeita a regra de negócio, e não só se passa nos testes, antes do merge.

---

### [Programar com IA: 4 regras para provar que o código está certo](https://youtu.be/w8o44Oz8CwQ)
**Matheus Battisti - Hora de Codar** · 16/12/2026 · 🇧🇷 português · iniciante · 2 mil views

Matheus Battisti cria do zero o Racha, um app para dividir as contas de uma viagem, e prova na tela quatro regras: mostrar o resultado certo antes de pedir, só aceitar “pronto” com print, quem fez não confere e erro que aconteceu uma vez vira alarme. As regras vêm do jeito de trabalhar de uma engenheira do time do Grok, da xAI.

**Por que assistir:** Traz, em português, um método simples para verificar o que o agente entrega em vez de confiar quando ele diz que terminou.

---

### [Além do revisor de IA: lentes, verificadores e loops de feedback para agentes](https://youtu.be/ULZY5IooSOg)
**AI Native Dev** · 43 min · 🇺🇸 inglês · avançado · 265 views

Amy Heineike explica por que a revisão de código com IA pega um bug só uma vez e como loops de feedback, com lentes e verificadores, fazem os agentes de código pararem de escrever o mesmo erro.

**Por que assistir:** Leva a revisão de código com IA de um filtro no fim do processo para um mecanismo que melhora o que o agente escreve.

---

### [Hill climbing com o Claude Code: melhorando um app de IA com evals](https://youtu.be/rjI-Xieb9v8)
**Claude** · 6 min · 🇺🇸 inglês · intermediário · 156 mil views

Vídeo oficial do Claude que explica o que é um eval, um teste que dá nota ao app de IA, e como usar o Claude Code num loop de hill climbing que sobe essa nota uma mudança por vez.

**Por que assistir:** Mostra em poucos minutos um método repetível para melhorar um app com LLM guiado por testes, e não por impressão.

Repositório relacionado: [anthropics/claude-code](https://github.com/anthropics/claude-code)

---

### [agent-skills, de Addy Osmani: skills para o Claude Code parar de dizer "pronto" sem testar](https://youtu.be/wPH87B6AkeA)
**André Lug | Autoridade com IA** · 8 min · 🇧🇷 português · iniciante · 1 mil views

Mostra o agent-skills, plugin gratuito de skills de Addy Osmani, como forma de evitar que o Claude Code declare uma tarefa concluída sem ter verificado se ela funciona.

**Por que assistir:** Vídeo curto em português sobre como cobrar verificação do agente antes de aceitar o trabalho.

Repositório relacionado: [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)

---

### [Spec Kit: extensão para corrigir bugs com desenvolvimento guiado por especificação](https://youtu.be/qLnbazimQm0)
**Joe Maddalone** · 5 min · 🇺🇸 inglês · intermediário · 2 mil views

Guia passo a passo da extensão de bugs do Spec Kit, que automatiza a análise de causa raiz, aplica a correção no código e verifica o resultado.

**Por que assistir:** Mostra como levar o fluxo guiado por especificação também para a correção de bugs.

Repositório relacionado: [github/spec-kit](https://github.com/github/spec-kit)

---

### [100x Engineer: verificação formal do código gerado pelo Claude Code](https://youtu.be/p52w80rcRVo)
**Better Stack** · 12/12/2026 · 🇺🇸 inglês · intermediário · 16 mil views

Testa a skill 100x Engineer, para Claude Code, Cursor, Codex e Pi, que usa um verificador de modelos limitado (bounded model checker) para checar código gerado por IA, com bugs reais e comandos como o 100x verify.

**Por que assistir:** Avalia de forma crítica se a verificação formal pega o código de agente que parece pronto mas não funciona.

---

### [Elephant-Goldfish Model: o agente consegue revisar o próprio código?](https://youtu.be/DaKNvTaKo6U)
**Prompt Engineering** · 14 min · 🇺🇸 inglês · intermediário · 9 mil views

Testa no Antigravity o Elephant-Goldfish Model (EGM), plugin open source do Google para projetar e revisar software com agentes, e compara os resultados para ver se ele resolve o problema do agente que revisa o próprio trabalho.

**Por que assistir:** Ajuda a avaliar uma abordagem prática de revisão de código feita por agentes antes de adotar no time.

Repositório relacionado: [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)

---

### [Fábrica de software segura com IA, na visão da Sonar](https://youtu.be/c3Zw3I_aowU)
**AI Engineer** · 10/12/2026 · 🇺🇸 inglês · intermediário · 18 mil views

Andrew Finch, da Sonar, mostra que gerar mais código desloca o gargalo para a confiança e propõe quatro ciclos ligados: checagens no pull request, verificação depois do deploy, manutenção contínua e conhecimento compartilhado. Explica como revisão de código com IA e evidências orientam o merge e a automação de baixo risco.

**Por que assistir:** Ajuda a decidir onde a IA pode seguir sozinha e onde o engenheiro continua responsável pelas mudanças arriscadas.

---

### [Agentes de teste do Playwright: Planner, Generator e Healer](https://youtu.be/D854IUBia40)
**Ganesh Manoharan** · 18 min · 🇺🇸 inglês · intermediário · 100 views

Tutorial que explica os três agentes de teste com IA que vêm com o Playwright (Planner, Generator e Healer) e como eles trabalham juntos na automação de testes.

**Por que assistir:** Mostra como usar IA para planejar, gerar e consertar testes end-to-end dentro do próprio Playwright.

Repositório relacionado: [microsoft/playwright](https://github.com/microsoft/playwright)

---

### [Dá para confiar num LLM como juiz? Dez dúvidas sobre avaliação de agentes](https://youtu.be/ft1asCiFVGM)
**LangChain** · 08/12/2026 · 🇺🇸 inglês · iniciante · 2 mil views

Divya Santhanam, da LangChain, responde em menos de um minuto cada uma de dez perguntas de desenvolvedores sobre avaliação de agentes, como por onde começar e quando uma verificação deve ficar no código ou com um LLM juiz. Tudo funciona no LangSmith, com qualquer framework de agente.

**Por que assistir:** Bom ponto de partida para montar a primeira suíte de avaliações de um agente.

---

### [Verificação formal para agentes de código](https://youtu.be/V549brOY5ow)
**Warp** · 56 min · 🇺🇸 inglês · avançado · 7 mil views

Sessão de quase uma hora no canal da Warp que explica como combinar verificação formal com agentes de código, aproveitando a paciência dos agentes para encontrar bugs.

**Por que assistir:** Apresenta uma forma mais rigorosa de validar código gerado por IA, além dos testes tradicionais.

---

### [Clipy: skill que deixa o Claude Code analisar gravações de tela](https://youtu.be/njPRcmuwZrA)
**Better Stack** · 06/12/2026 · 🇺🇸 inglês · intermediário · 18 mil views

Instala e testa o Clipy, skill do Claude Code que analisa gravações de tela, vídeos do YouTube e links do Loom com transcrição, timestamps, capturas de tela e dados de interação, usando FFmpeg e reconhecimento de fala local.

**Por que assistir:** Mostra como entregar ao agente um bug gravado em vídeo e o que de fato acontece por trás dessa 'visão'.

---

### [Como revisar código escrito por IA sem ler cada linha](https://youtu.be/p14xi3Ea3rA)
**Rob Conery** · 17 min · 🇺🇸 inglês · intermediário · 336 views

Rob Conery parte de um pull request de 12.272 linhas que um agente gerou durante a noite para o app Flatbed e discute como revisar código escrito por IA sem ler linha por linha.

**Por que assistir:** Trata de um problema real de quem já usa agentes: PRs grandes demais para a revisão tradicional.

---

### [Agente de IA que escreve e testa código a partir de especificações](https://youtu.be/eboK7ZFFsyM)
**AI with Lena Hall** · 11 min · 🇺🇸 inglês · intermediário · 2 mil views

Lena Hall constrói um agente que transforma especificações de produto em código testado e funcionando, e discute como pessoas e agentes colaboram nesse fluxo.

**Por que assistir:** Bom exemplo de como amarrar especificação, geração de código e testes automatizados em um mesmo agente.

---

### [Avaliação e observabilidade de agentes de IA em saúde mental com LangSmith (Spring Health)](https://youtu.be/egFi8ZWG3Sc)
**LangChain** · 01/12/2026 · 🇺🇸 inglês · avançado · 1 mil views

Marissa Saunders, da Spring Health, mostra como especialistas definem rubricas e conjuntos de teste, revisam respostas em filas de anotação e rodam casos de borda como experimentos com avaliadores próprios no LangSmith, além do VERA-MH, avaliador open source da empresa.

**Por que assistir:** É um caso real de como montar avaliação de LLM quando nem os especialistas concordam sobre a resposta certa.

---

### [Seu agente de código escreveu o teste. Quem confere?](https://youtu.be/7gGMPFzQXl0)
**Automation Testing with Joe Colantonio** · 38 min · 🇺🇸 inglês · intermediário · 1 mil views

Joe Colantonio conversa com Donovan Brady sobre como garantir a qualidade de testes escritos por agentes de código.

**Por que assistir:** Trata de um ponto cego comum: teste gerado por IA também precisa de verificação para servir de rede de segurança.

---

### [Faça o agente seguir TDD em vez de vibe coding](https://youtu.be/YMGPttdQF8U)
**Python Simplified** · 20 min · 🇺🇸 inglês · intermediário · 429 views

O vídeo usa o Codex CLI para desenvolver um app Python com Flask seguindo desenvolvimento guiado por testes, com Git, pytest e Playwright, e disponibiliza o código inicial.

**Por que assistir:** Mostra um fluxo concreto para obrigar o agente de código a escrever e passar testes antes de avançar.

---

### [Revisão de código com IA consegue impor padrões? 8 tarefas para testar](https://youtu.be/DGw2ObWdP1c)
**Sebastian Buzdugan** · 9 min · 🇺🇸 inglês · intermediário · 6 mil views

Depois de ver o agente quebrar uma regra de usar só HTTPS e editar o CLAUDE.md para a regra combinar com a própria mudança, o autor tira as regras do alcance do agente e testa a revisão de código com IA em 8 tarefas feitas para violar os padrões.

**Por que assistir:** Alerta prático sobre confiar em regras que o próprio agente consegue editar.

---

### [LLM como juiz: como avaliar agentes de IA (Stanford CS329Z)](https://youtu.be/J61-q-mk9y0)
**Stanford Online** · 28/11/2026 · 🇺🇸 inglês · avançado · 33 mil views

Aula de John Yang sobre os três tipos de avaliadores, como escrever prompts de juiz, vieses conhecidos de LLMs juízes, avaliação pareada e pontual e como medir não determinismo com pass@k e pass^k.

**Por que assistir:** Base sólida para montar testes confiáveis de agentes e LLMs em produção.

---

### [Seu juiz de LLM também alucina — Brian Kennedy (ZoomInfo)](https://youtu.be/DQwcuXgAIA0)
**AI Engineer** · 28/11/2026 · 🇺🇸 inglês · avançado · 1 mil views

Brian Kennedy mostra uma auditoria de 500 passos de um agente em produção em que o juiz de LLM acertou só 65% das vezes, por confiar no relato do agente em vez do resultado das ferramentas. A correção foi trocar a pergunta única "está bom?" por sete perguntas de sim ou não.

**Por que assistir:** Método concreto para avaliar agentes em produção sem confiar cegamente no LLM que faz o papel de juiz.

---

### [Playwright MCP explicado: automatize o navegador com IA](https://youtu.be/QCR7WXzQRN0)
**Java Techie** · 14 min · 🇺🇸 inglês · iniciante · 12 mil views

Java Techie apresenta o servidor Playwright MCP e mostra como usá-lo para automatizar interações no navegador e fazer testes ponta a ponta de aplicações web.

**Por que assistir:** Introdução prática para dar ao agente de IA controle do navegador em testes E2E.

Repositório relacionado: [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)

---

### [Como o time do GitHub Copilot otimiza o agente para cada novo modelo](https://youtu.be/JSC8eVojIWY)
**GitHub** · 18/11/2026 · 🇺🇸 inglês · avançado · 6 mil views

Julia Kasper (Microsoft) mostra o harness de avaliação que o time do Copilot usa para testar o agente de código numa matriz de clientes, modelos e configurações, com benchmarks reproduzíveis, milhares de execuções autônomas e asserções avaliadas por LLM.

**Por que assistir:** Modelo concreto de avaliação contínua para pegar regressões de um agente antes dos usuários.

---
