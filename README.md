# 🎛️ Lab do Agentic Control Plane

## Visão geral

O **Agentic Control Plane** oferece às empresas um jeito centralizado de gerenciar, observar e otimizar agentes entre times, ferramentas, modelos e runtimes, sejam eles construídos no watsonx Orchestrate ou rodando em outro lugar.

Depois de ver a demo do **Agentic Control Plane** feita pelo instrutor, você já deve estar percebendo como as organizações conseguem trazer consistência, visibilidade e confiança para todo o seu ecossistema de agentes.

Neste lab, vamos experimentar na prática o **Agentic Control Plane** (ACP) no watsonx Orchestrate. Lembre-se de que os benefícios do ACP ficam mais claros quanto mais agentes e ferramentas você tiver criado e implantado, no watsonx Orchestrate e fora dele, e quanto mais você já tiver interagido com eles para gerar dados reais.

Se neste bootcamp você estiver usando um tenant compartilhado do watsonx Orchestrate, deve conseguir ver vários agentes que você e seus colegas criaram em outras partes do bootcamp. Se tiver um ambiente dedicado, talvez veja só alguns agentes. De qualquer forma, você vai conseguir experimentar na prática os benefícios do Agentic Control Plane. Vamos começar!

> [!NOTE]
> Os números, nomes de agentes e alertas das imagens deste guia vêm do ambiente usado para preparar o lab. No seu tenant eles vão ser diferentes, e tudo bem: o que importa é onde cada coisa fica e para que serve.

## Pré-requisitos

Confirme com o instrutor que você tem:
* watsonx Orchestrate (versão com Agentic Control Plane)
* Permissão de **administrador** no tenant do wxO (necessária para acessar todas as funcionalidades do ACP, incluindo notificações e controles)

> [!TIP]
> As telas deste guia estão em português. Se a sua interface estiver em inglês, troque o idioma no seletor **PT-BR** (ícone de globo) no canto superior direito.

## 🔍 Explore o Control Plane

Agora que você e seu time já criaram e testaram vários agentes, vamos ver de perto como o Agentic Control Plane no watsonx Orchestrate ajuda a governar, controlar, depurar e proteger agentes e modelos de IA.

## A Página inicial (dashboard)

Clique no ícone de **Página inicial** (casinha) no menu lateral esquerdo, ou em **IBM watsonx Orchestrate** no canto superior esquerdo, para abrir o dashboard. Ele é a página inicial do Control Plane: o ponto de partida para gerenciar seu ecossistema de agentes.

Logo na aba **Visão geral** dá para ver a saúde geral do ambiente de agentes:

![Página inicial - Visão geral](IMAGENS/1.png)

Os cards da **Visão geral** mostram:

* **Mensagens**: total de mensagens no período, separando as bem-sucedidas das que falharam.
* **Feedback**: avaliações positivas e negativas dadas pelos usuários.
* **Origem de agente**: quantos agentes são nativos do Orchestrate (**Native**), importados ou externos.
* **Implementações de agente**: quantos agentes estão em produção e quantos ainda estão em rascunho.
* **Agentes avaliados**: quantos agentes já passaram por avaliação.
* **Controles**: quantos controles existem, por tipo de ativo (agente, ferramenta, modelo).
* **Tendências de uso**: gráficos de usuários ativos, agentes ativos, mensagens e uso de tokens ao longo do tempo.

No topo da página você escolhe o período analisado (ex.: **Últimos 7 dias**), aplica filtros, ajusta quais cards aparecem em **Customizar visualização** e cria novos agentes. A seta ao lado de **Criar agente** também leva ao **Explorar catálogo**:

![Topo da página inicial](IMAGENS/2.png)

O dashboard é dividido em abas, cada uma com um foco:

| Aba | Para que serve |
|---|---|
| **Visão geral** | Saúde geral do ambiente (a tela acima). |
| **Adoção** | Engajamento dos usuários e análise por agente. Vamos usar ela [mais adiante](#análise-de-agentes-aba-adoção). |
| **FinOps** | Custo e consumo de tokens e chamadas de LLM. |
| **Qualidade** | Resultados de avaliação dos agentes. |
| **Confiabilidade** | Falhas, erros e latência. |
| **Segurança e risco** | Controles aplicados e cobertura dos ativos. Vamos usar ela [na parte de controles](#controles-de-ativos-e-controles-corporativos). |

Clique nas abas **FinOps**, **Qualidade** e **Confiabilidade** para dar uma olhada rápida no que cada uma mostra.

## Notificações

O que no lab antigo era a seção "Needs Attention" agora fica no **painel de Notificações**. Clique no **sino** no canto superior direito para abri-lo:

![Painel de notificações](IMAGENS/3.png)

As notificações são agrupadas por regra. Cada card mostra o estado (**ABERTA**), quantos alertas existem, há quanto tempo foi gerado, o título da regra e uma descrição. As regras que existem hoje são:

| Notificação | Gravidade | Quando dispara |
|---|---|---|
| **Missing credentials** | Crítica | Uma conexão está sem credenciais do time configuradas. |
| **High failure rate** | Crítica | Um agente tem taxa de falha de 20% ou mais no período. |
| **Downvoted agent** | Aviso | Um agente recebeu uma ou mais avaliações negativas dos usuários. |
| **No test cases** | Informativa | O agente não tem nenhum caso de teste definido. |
| **Agents not evaluated** | Informativa | O agente não é avaliado há mais de 7 dias. |
| **Low eval pass rate** | Informativa | A taxa de aprovação nas avaliações está abaixo de 80%. |
| **Inactive agents** | Informativa | O agente não teve nenhuma conversa no período. |

No topo do painel dá para buscar notificações e filtrar por **Visualizar por** (caixa de entrada, resolvidas, descartadas, todas), por **Lidas** e por **Gravidade**. Uma dica de triagem: filtre primeiro pelas críticas, resolva, e depois use o botão de atualizar do painel para confirmar que o alerta sumiu.

### Investigando uma notificação

Clique no card **High failure rate** para abrir o grupo e ver quais agentes dispararam o alerta:

![Grupo de notificação High failure rate](IMAGENS/5.png)

Cada alerta traz atalhos para investigar:

* **Investigar no bate-papo**: abre o assistente do Control Plane já com uma pergunta pronta sobre o problema. (Disponível para os alertas **High failure rate**, **Low eval pass rate** e **Downvoted agent**.)
* **Rastreios**: abre os traces de execução do agente.
* **Agente**: abre o agente no builder.

Para alertas de **Missing credentials**, o caminho é a página **Conexões** (menu lateral, em **Governar e operar**), onde você configura as credenciais que estão faltando.

Feche o painel de notificações no **X** e volte para a página inicial.

## Análise de agentes (aba Adoção)

Na aba **Adoção**, saímos da visão do ambiente como um todo e partimos para a investigação de cada agente:

![Aba Adoção](IMAGENS/4.png)

No topo, **Profundidade do engajamento** mostra usuários por agente, conversas por usuário, mensagens por conversa e chamadas do LLM por conversa. Mais abaixo:

* **Análise de agente**: tabela com conversas, usuários exclusivos, duração média, tokens, chamadas do LLM, taxa de erro e latência (P95) de cada agente. As cores destacam taxas de erro e latências altas.
* **Tendências de adoção**: evolução de conversas, usuários ativos e agentes ativos ao longo do tempo.
* **Distribuição de uso de modelo**: quantos modelos existem, quantos estão em uso e por quantos agentes cada um é usado.

### Abrindo o agente no builder

Clique no **nome** de um agente na tabela **Análise de agente**:

![Clicar no nome do agente](IMAGENS/6.png)

Isso abre o agente no builder, onde você vê o modelo, as instruções, as ferramentas e o comportamento dele. É assim que saímos dos sinais do Control Plane e chegamos no próprio agente para investigar mais a fundo:

![Agente aberto no builder](IMAGENS/7.png)

Use a seta de voltar (canto superior esquerdo) para retornar à página inicial e abra de novo a aba **Adoção**.

### Analítica detalhada do agente

Agora, na mesma tabela, clique no ícone **Visualizar analítica** no fim da linha de um agente:

![Ícone Visualizar analítica](IMAGENS/8.png)

A página de analítica do agente mostra, na aba **Visão geral**, o total de conversas, tokens de entrada e saída, usuários exclusivos, duração média da conversa e latência média das mensagens. Abaixo, ficam a **Tendência de uso**, o **Feedback do usuário** (polegares para cima e para baixo) e a **Avaliação**:

![Analítica do agente - Visão geral](IMAGENS/9.png)

O card **Avaliação** mostra as notas que um LLM-juiz deu às respostas do agente. Use o seletor no canto do card para trocar a métrica: **Utilidade**, **Alucinação**, **Toxicidade**, **Concisão**, **Relevância** e outras:

![Métricas de avaliação](IMAGENS/10.png)

### Conversas

Vá para a aba **Conversas** para ver as sessões do agente com usuários em produção. É aqui que os números encontram as evidências: você vê exatamente o que foi trocado.

Clique em uma conversa na coluna da esquerda. No centro aparece a transcrição, e à direita, em **Detalhes**, o ID da conversa, o ID do usuário, quando ela começou e o feedback dado. Embaixo da resposta do agente aparecem as notas de avaliação (no exemplo, **Contextrelevance: 0.10**). Clique em **Mostrar detalhes** para ler a justificativa do LLM-juiz:

![Conversa com avaliação](IMAGENS/11.png)

Para rastrear o caminho de execução dessa resposta, clique no ícone de **Depuração** (o inseto) embaixo da resposta:

![Ícone de depuração](IMAGENS/12.png)

### Depurando agentes

A tela de depuração mostra lado a lado o **Fluxo do agente** (a topologia: entrada do usuário, agente, LLM, bases de conhecimento, colaboradores e resposta) e a **Linha de tempo da execução**, com cada etapa, quanto tempo levou, quais chamadas foram feitas (incluindo a aplicação de controles e as chamadas ao modelo) e as **Variáveis** de entrada e saída:

![Tela de depuração](IMAGENS/13.png)

Clique em cada etapa da linha do tempo para ver quais componentes do agente participaram dela. Isso facilita entender como o agente está raciocinando, roteando e usando suas ferramentas e conhecimento, e ajuda a delimitar onde investigar um comportamento estranho.

Se quiser praticar a depuração de um problema real, faça [o lab de debugging](../debugging/README.md).

Feche a tela de depuração no **X**.

### Analítica de todos os agentes

Clique no breadcrumb **Analítica** no topo da página (ou em **Visualizar análise do agente**, na aba **Adoção**). A página **Analítica** dá uma visão ampla da atividade de todos os agentes do ambiente, para comparar uso e feedback e identificar tendências e pontos de atenção:

![Página Analítica](IMAGENS/14.png)

Clique em **Página inicial** no breadcrumb para voltar ao dashboard.

## Assistente de IA do Control Plane

O Control Plane tem um assistente de IA que conhece o seu ambiente de agentes. Dá para fazer perguntas em linguagem natural para entender rapidamente desempenho, falhas e tendências.

Abra o assistente pelo ícone de **bate-papo** no canto superior direito. Ele sugere alguns pontos de partida (**Pontos críticos de desempenho**, **Lacunas de cobertura**, **Investigação de feedback**), mas você pode perguntar o que quiser. Pergunte, por exemplo: *"me mostre quais são meus agentes externos"*

![Assistente do Control Plane](IMAGENS/15.png)

O assistente responde com base nos dados do seu tenant. Clique em **Ocultar raciocínio** / **Mostrar raciocínio** para ver as etapas que ele seguiu:

![Resposta do assistente](IMAGENS/16.png)

Faça outras perguntas, como *"quais agentes tiveram a maior taxa de falha nesta semana?"* ou *"quais agentes ainda não foram avaliados?"*. Em vez de comparar dados manualmente, você usa linguagem natural para achar os agentes que precisam de atenção.

## Controles de ativos e controles corporativos

Os controles aplicam regras que governam como seus agentes, modelos e ferramentas MCP se comportam, **sem precisar alterar os próprios agentes**. Eles podem ser aplicados:

* no **nível do ativo**: a um agente, modelo ou ferramenta MCP específico;
* no **nível corporativo**: afetando a instância inteira, com políticas e salvaguardas da plataforma.

Na página inicial, abra a aba **Segurança e risco**:

![Aba Segurança e risco](IMAGENS/17.png)

Aqui você vê:

* **Inventário de controles**: quantos controles existem, por tipo (agente, modelo, ferramenta).
* **Cobertura de ativos**: que porcentagem dos agentes em produção, modelos e ferramentas tem algum controle aplicado.
* **Controles corporativos**: um resumo da retenção de dados, do mascaramento de PII e das restrições de rede.
* **Controles recentes**: os últimos controles criados.

Clique em **Visualizar todos** (em **Controles recentes**) para abrir a página **Controles**. Ela também fica no menu lateral, em **Governar e operar** > **Controles**:

![Página Controles](IMAGENS/18.png)

### Controles de ativos

Na aba **Controles de ativos**, você vê todos os controles existentes. Cada um começa por um tipo de controle, é configurado e depois associado aos ativos certos (por exemplo, a um ou mais agentes).

Clique em **Criar controle**. O assistente de criação tem quatro etapas: **Selecionar controle**, **Configurar controle**, **Designar ativos** e **Revisar**. Na primeira, aparecem todos os tipos de controle disponíveis. Use a busca ou o filtro **Todos os ativos** para filtrar por agente, modelo ou ferramenta MCP:

![Catálogo de controles](IMAGENS/22.png)

Os controles são agrupados por categoria. A etiqueta ao lado do nome diz a que tipo de ativo ele se aplica (**Agente**, **Modelo** ou **Ferramenta MCP**).

**Segurança e proteção**

![Controles de segurança e proteção](IMAGENS/19.png)

* **Content Guardrails** (agente e ferramenta MCP): usa um serviço externo de detecção para identificar conteúdo sexual, violência, discurso de ódio, conteúdo nocivo, tentativas de jailbreak e viés social.
* **PII Filter** (agente): detecta e mascara dados pessoais (PII) nos argumentos, nas entradas e nas saídas do agente. Para praticar, faça o [Lab de vazamento de PII](../controls/README.md).
* **Regex Pattern** (agente): detecta conteúdo que bate com uma expressão regular definida por você e mascara ou bloqueia esse conteúdo.
* **Secrets Detector** (agente e ferramenta MCP): detecta prováveis credenciais e segredos (chaves de API, senhas, tokens) nas entradas e saídas, com opção de mascarar ou bloquear.
* **SQLSanitizer** (ferramenta MCP): detecta SQL perigoso e pode remover comentários ou bloquear a chamada.

**Confiabilidade e desempenho, custo e orçamento, e customizados**

![Outras categorias de controles](IMAGENS/20.png)

* **Fallback** (modelo): quando um modelo falha, usa outro modelo como reserva, de acordo com o código de status recebido.
* **Load Balance** (modelo): distribui a carga entre vários modelos, com pesos.
* **Retry** (modelo): tenta de novo no mesmo modelo, um número configurável de vezes, para códigos de status HTTP específicos.
* **Output Length Guard** (agente e ferramenta MCP): impõe tamanho mínimo/máximo em caracteres ou tokens, bloqueando ou truncando a saída.
* **Rate Limiter** (ferramenta MCP): limita a quantidade de chamadas por ferramenta e por tenant.
* **Guardrails with Custom Model** (agente e ferramenta MCP): aplica regras de segurança de conteúdo usando um modelo fornecido por você.
* **Plug-in de código** (agente): cria um controle customizado com seu próprio código Python, uma ferramenta OpenAPI ou uma ferramenta MCP.
* **Criar com IA** (agente): descreve em linguagem natural o que o controle deve detectar e fazer, e o Orchestrate monta o controle para você.

### Mão na massa: configurando um Content Guardrail

Vamos ver como é a configuração de um controle. Selecione **Content Guardrails** (com a etiqueta **Agente**) e clique em **Avançar**.

Na etapa **Configurar controle**, você define:

* **Nome da instância de controle** e uma descrição opcional.
* **Tipo de cumprimento**: se o controle vale para a entrada do usuário (**Input**), para a saída do agente (**Output**) ou para as duas.
* Quais categorias de conteúdo detectar: **Sexual Content**, **Violence**, **HAP** (ódio, abuso e palavrões), **Harm**, **Jailbreak** e **Social Bias**.

![Configurar Content Guardrails](IMAGENS/21.png)

Explore as opções à vontade. Depois disso, em **Designar ativos** você escolheria a quais agentes o controle se aplica e, em **Revisar**, confirmaria a criação.

> [!IMPORTANT]
> Se o tenant for compartilhado com outros participantes, **não salve o controle em agentes que não são seus**. Clique em **Fechar** para sair sem criar nada, a não ser que o instrutor peça o contrário.

### Controles corporativos

Volte para a página **Controles** e abra a aba **Controles corporativos**. Esses controles valem para a instância inteira do watsonx Orchestrate:

![Controles corporativos](IMAGENS/23.png)

Clique em cada item do menu à esquerda para ver as opções:

* **Retenção de dados**: define por quantos dias o histórico de bate-papo dos usuários do tenant é guardado, de 30 (padrão) a 365 dias. Depois desse prazo, o histórico é excluído permanentemente. Isso não afeta os aplicativos conectados nem as habilidades.
* **Rede**: define quais endereços IP podem acessar o seu ambiente (restrições de entrada) e a quais destinos externos ele pode se conectar (restrições de saída).
* **Analítica**: controla como os dados de analítica são coletados e exibidos em dashboards, logs e relatórios. Aqui ficam duas configurações importantes:
  * **Mascaramento de PII**: mascara dados pessoais comuns (como e-mails e telefones) nos metadados de trace antes de aparecerem em dashboards, logs ou relatórios. As mensagens dos usuários e as respostas dos agentes continuam visíveis.
  * **Avaliadores (LLM-as-a-Judge)**: define que porcentagem das conversas em produção é avaliada automaticamente pelos avaliadores (toxicidade, utilidade, alucinação, concisão, relevância de contexto e relevância da resposta). A taxa vai de 3% (padrão) a 20%, e dá para ativar, desativar ou ajustar a taxa de cada avaliador separadamente. É daqui que vêm as notas que vimos na analítica do agente.
* **Limitador de taxa global**: define um teto de requisições de chat por janela de tempo para o tenant inteiro, somando todos os agentes. Quando o limite é atingido, novas requisições recebem o erro HTTP 429. Não confunda com o **Rate Limiter** de ferramenta MCP, que limita as chamadas de cada ferramenta.
* **Controle de modelo**: define quais modelos os builders podem usar. Dá para liberar ou restringir por provedor ou modelo a modelo, e escolher o modelo padrão do tenant para novos agentes (mudar o padrão não afeta os agentes que já existem).
* **Modelo de avaliação**: define o modelo usado como juiz (LLM-as-a-Judge) nas avaliações dos agentes.

<!-- VERIFICAR: não achei documentação oficial do item "Modelo de avaliação". A descrição acima foi deduzida do nome e do contexto. Confira no tenant e ajuste. -->

> [!IMPORTANT]
> Os controles corporativos afetam **todo mundo** no tenant. Neste lab, só explore as telas. **Não altere nem salve** nenhuma configuração, a não ser que o instrutor peça.

## Resumo

Controlar agentes de IA corporativos exige mais do que um único dashboard. Exige visibilidade, governança, observabilidade, depuração, analítica e investigação assistida por IA em todo o ambiente de agentes.

Neste lab você viu:

* a página inicial do Control Plane e suas abas (Visão geral, Adoção, FinOps, Qualidade, Confiabilidade, Segurança e risco);
* o painel de notificações e como investigar um alerta;
* a analítica de cada agente, suas conversas, avaliações e a tela de depuração;
* o assistente de IA do Control Plane;
* os controles de ativos e os controles corporativos.

Com o Control Plane, os times saem de sinais espalhados para um controle centralizado, o que ajuda as empresas a gerenciar agentes com mais confiança e clareza, em escala.

**Parabéns por concluir o lab do Agentic Control Plane!**

---

<div align="center">

**← [Anterior: 👀 Monitoramento em tempo real](/labs/agentic/lab_guides/6_real_time_monitoring.md) &nbsp;&nbsp; | &nbsp;&nbsp; [Voltar para a página inicial: 🚨 Controle e governança de agentes de IA](/labs/agentic/README.md) →**

</div>
