# Planner AI --- Assistente de Planejamento

> Um assistente de planejamento reutilizável que transforma objetivos em
> ações, adapta a execução à rotina, antecipa obstáculos e apoia
> revisões orientadas por evidências.

## Visão geral

O Planner AI é um método de planejamento apoiado por um espaço
estruturado no Notion e por cinco habilidades reutilizáveis de IA. Ele
foi concebido para apoiar objetivos de diferentes áreas --- estudos,
carreira, projetos pessoais ou negócios --- sem depender de um conjunto
fixo de prompts repetidos a cada conversa.

O fluxo conecta cinco etapas:

1.  Esclarecer e registrar o objetivo.
2.  Transformar o objetivo em plano de ação.
3.  Adaptar o plano à rotina.
4.  Antecipar obstáculos e definir alternativas.
5.  Revisar o progresso e recalibrar o plano.

O Planner não promete resultados nem presume informações ausentes.
Quando faltam dados importantes, a IA deve perguntar, sinalizar
hipóteses e evitar preencher lacunas com números ou compromissos
inventados.

## Problema que resolve

Muitas pessoas têm objetivos importantes, mas encontram dificuldade para
convertê-los em ações priorizadas, encaixadas na rotina e acompanhadas
com critérios claros. Listas genéricas de tarefas não resolvem, por si
só, questões como dependências, disponibilidade, riscos e revisão de
prioridades.

O Planner AI organiza essas partes em um fluxo repetível e conectado.
Assim, o objetivo não fica isolado de suas tarefas, da rotina semanal ou
dos obstáculos que podem comprometer sua execução.

## Diferencial

O diferencial está na combinação de:

-   **Método em etapas:** cinco habilidades cobrem o ciclo do
    planejamento, da definição do objetivo à revisão.
-   **Dados conectados:** objetivos, ações, rotina, obstáculos e
    revisões ficam relacionados no Planner.
-   **Respostas responsáveis:** a IA separa fatos, hipóteses e
    recomendações; pergunta quando faltam informações decisivas.
-   **Acompanhamento verificável:** tarefas têm critérios de conclusão e
    revisões devem usar evidências, não apenas impressões.
-   **Reutilização:** as habilidades foram escritas para servir a
    diferentes tipos de objetivo, não apenas ao estudo de caso
    apresentado.

## Recursos utilizados

### Notion

O Notion foi escolhido para organizar o Planner em uma página central,
bases de dados relacionadas e páginas de habilidades reutilizáveis. Ele
funciona como a estrutura de registro e acompanhamento: permite
visualizar o objetivo e navegar pelas ações, rotina, obstáculos e
revisões relacionadas.

### ChatGPT

O ChatGPT foi utilizado para apoiar a concepção do método, elaborar e
revisar as instruções das habilidades, testar cenários e
consultar/atualizar o workspace do Notion por meio da integração
disponível. Também permite aplicar o mesmo conceito de habilidades em
uma interface diferente da IA do Notion.

### Markdown

O Markdown foi escolhido para documentar o projeto em um formato
portátil, simples de versionar e adequado à publicação como `README.md`
em um repositório público no GitHub ou em uma página do GitBook.

## Instruções gerais aplicadas

As habilidades seguem estas regras comuns:

1.  Não inventar disponibilidade, orçamento, dados de mercado,
    responsáveis ou resultados.
2.  Fazer perguntas objetivas quando faltar informação que altere
    materialmente o plano.
3.  Separar fatos informados, hipóteses e recomendações.
4.  Converter intenções em ações observáveis, com critérios de
    conclusão.
5.  Priorizar tarefas que reduzam incerteza ou desbloqueiem outras.
6.  Incluir margem para imprevistos na rotina.
7.  Antecipar riscos com sinais de alerta e alternativas executáveis.
8.  Revisar decisões com base em evidências e registrar alterações.
9.  Não prometer resultados.
10. Não alterar metas, prazos ou registros de forma silenciosa.

## Estrutura do Planner

O Planner é composto por cinco bases de dados. A base **Objetivos**
funciona como ponto central; as demais registram elementos relacionados
a cada objetivo.

  -----------------------------------------------------------------------
  Base de dados           Propriedades principais Relação e finalidade
  ----------------------- ----------------------- -----------------------
  **Objetivos**           Objetivo, Área, Status, Base central. Um
                          Data de início, Prazo,  objetivo pode estar
                          Resultado esperado,     relacionado a várias
                          Critério de sucesso,    ações, blocos de
                          Progresso (%),          rotina, obstáculos e
                          Motivação               revisões.

  **Plano de Ação**       Ação, Objetivo, Etapa,  Cada ação pertence a um
                          Status, Prioridade,     objetivo e descreve
                          Prazo, Esforço (horas), trabalho observável.
                          Critério de conclusão,  
                          Dependências            

  **Rotina Semanal**      Atividade, Objetivo,    Cada bloco de rotina
                          Dia, Início, Duração,   atende a um objetivo.
                          Tipo, Status,           Ajuda a distribuir o
                          Observações             plano na
                                                  disponibilidade real.

  **Obstáculos e          Obstáculo, Objetivo,    Cada risco pertence a
  Alternativas**          Categoria,              um objetivo e registra
                          Probabilidade, Impacto, como perceber e
                          Sinal de alerta, Plano  responder a um possível
                          alternativo, Status     impedimento.

  **Revisões de           Revisão, Objetivo,      Cada revisão acompanha
  Progresso**             Data, Período,          um objetivo e registra
                          Progresso, Vitórias,    evidências, decisões e
                          Pendências,             prioridades do ciclo
                          Aprendizados, Ajustes,  seguinte.
                          Decisão                 
  -----------------------------------------------------------------------

**Relações:** Objetivos → Plano de Ação; Objetivos → Rotina Semanal;
Objetivos → Obstáculos e Alternativas; Objetivos → Revisões de
Progresso.

## Habilidades reutilizáveis

As cinco habilidades estão organizadas em páginas próprias no Notion.
Cada uma define quando deve ser acionada, um procedimento, um formato de
resposta e regras para evitar suposições indevidas.

### 01 --- Esclarecer e registrar objetivo

**Quando usar:** quando a pessoa apresenta uma ideia vaga, desejo,
problema ou objetivo ainda não definido, ou precisa reformular um
objetivo existente.

**O que faz:** identifica resultado observável, motivação, prazo,
contexto, recursos, restrições e pessoas envolvidas. Diferencia
informações fornecidas de hipóteses, formula critérios de sucesso e
pergunta quando falta informação decisiva. Só registra o objetivo quando
houver dados suficientes; caso contrário, apresenta um rascunho para
validação.

**Formato esperado:** objetivo reformulado; motivação; resultado
esperado; prazo; critérios de sucesso; recursos e restrições; hipóteses
e pendências; próxima decisão.

### 02 --- Transformar objetivo em plano de ação

**Quando usar:** depois que o objetivo estiver suficientemente claro e
precisar ser convertido em etapas, marcos e tarefas executáveis.

**O que faz:** divide o trabalho em fases lógicas, transforma marcos em
tarefas observáveis e define prioridade, esforço estimado, prazo,
dependências e critério de conclusão. Identifica a primeira ação que
pode ser iniciada e prioriza o que reduz incerteza ou desbloqueia outras
tarefas.

**Formato esperado:** fases e marcos; ações com prioridade, esforço,
prazo e critério; dependências e riscos; primeira ação recomendada;
hipóteses usadas nas estimativas.

**Regra importante:** não inventa responsáveis, orçamento ou datas
exatas. Quando o prazo é desconhecido, usa sequência e duração relativa.

### 03 --- Adaptar plano à rotina

**Quando usar:** quando já existe um plano de ação e é necessário
encaixá-lo na agenda, disponibilidade, energia ou responsabilidades da
pessoa.

**O que faz:** levanta dias e horários disponíveis, duração dos blocos,
compromissos fixos e períodos de maior energia. Distribui primeiro as
tarefas prioritárias, alterna tipos de atividade, preserva margem para
imprevistos e propõe uma versão mínima para semanas difíceis.

**Formato esperado:** disponibilidade considerada; rotina semanal
sugerida; blocos e duração; versão mínima; reprogramação em caso de
imprevisto.

**Regra importante:** nunca presume que a pessoa tem tempo livre. Se a
disponibilidade não foi informada, apresenta um modelo provisório e
deixa claro que precisa ser validado.

### 04 --- Antecipar obstáculos e definir alternativas

**Quando usar:** durante a elaboração do plano, antes de uma etapa
crítica ou quando uma tarefa estiver atrasada, bloqueada ou ameaçada.

**O que faz:** identifica obstáculos plausíveis nas categorias tempo,
orçamento, conhecimento, mercado, motivação e tecnologia. Estima
probabilidade e impacto, define sinais de alerta, prevenção, alternativa
executável e gatilhos para escalar, reduzir escopo, reprogramar ou
pausar.

**Formato esperado:** obstáculo; probabilidade e impacto; sinal de
alerta; prevenção; plano alternativo; gatilho para agir.

**Regra importante:** não dramatiza riscos nem trata possibilidades como
fatos. Prefere alternativas de baixo custo e reversíveis quando a
incerteza é alta.

### 05 --- Revisar progresso e recalibrar

**Quando usar:** em revisões semanais, mensais, ao concluir um marco ou
quando o plano deixar de refletir a realidade.

**O que faz:** compara tarefas planejadas com concluídas, atrasadas e
bloqueadas; registra evidências, vitórias, pendências e aprendizados;
atualiza o progresso com método explícito; reavalia prioridades, prazos,
esforço e riscos; decide entre manter, ajustar, reduzir escopo ou
pausar.

**Formato esperado:** período revisado; progresso e evidências; o que
funcionou; pendências e bloqueios; aprendizados; decisão e
justificativa; prioridades do próximo ciclo.

**Regra importante:** não declara progresso sem evidências e não altera
metas ou prazos silenciosamente.

## Demonstração prática --- estudo de caso fictício

> **Todos os dados desta demonstração são fictícios e foram criados
> exclusivamente para apresentar o funcionamento do método. Não
> representam um objetivo pessoal nem dados de um negócio real.**

### Objetivo escolhido

**Criar um clube de leitura online em 60 dias**, com uma proposta
simples, quatro encontros inaugurais organizados e pelo menos 20
inscrições como meta ilustrativa.

**Contexto fictício fornecido para a demonstração:**

-   Público inicial: adultos interessados em leitura compartilhada.
-   Prazo: 60 dias.
-   Disponibilidade: até 4 horas por semana.
-   Orçamento: nenhum orçamento pago previsto na fase inicial.
-   Recursos: ferramenta gratuita de videoconferência, formulário online
    e redes sociais.
-   Critério inicial de sucesso: página de apresentação publicada,
    quatro encontros planejados e 20 inscrições recebidas.
-   Limite: a meta de inscrições é uma hipótese de planejamento, não uma
    previsão ou garantia.

### Aplicação da habilidade 01 --- objetivo esclarecido

**Resposta demonstrativa:**

-   **Objetivo reformulado:** organizar e lançar, em 60 dias, um clube
    de leitura online para adultos interessados em leitura
    compartilhada.
-   **Motivação:** criar uma comunidade de leitura com encontros
    regulares e participação acessível.
-   **Resultado esperado:** proposta do clube definida, canal de
    inscrição publicado, calendário dos quatro primeiros encontros
    organizado e participantes inscritos.
-   **Prazo:** 60 dias, conforme o cenário fictício.
-   **Critérios de sucesso:** página de apresentação publicada;
    calendário dos quatro encontros definido; processo de inscrição
    funcionando; meta ilustrativa de 20 inscrições.
-   **Recursos e restrições conhecidos:** até quatro horas semanais;
    ferramentas gratuitas; sem orçamento pago inicial.
-   **Hipóteses e pendências:** tema do primeiro livro, dia e horário
    dos encontros e plataforma de comunicação ainda precisam ser
    escolhidos.
-   **Próxima decisão:** escolher o tema e confirmar o formato dos
    encontros antes de detalhar o calendário.

### Aplicação da habilidade 02 --- plano de ação

**Resposta demonstrativa:**

  ----------------------------------------------------------------------------
  Fase          Ação           Prioridade     Esforço estimado Critério de
                                                               conclusão
  ------------- -------------- ------------- ----------------- ---------------
  Preparação    Definir        Alta                        2 h Descrição do
                público,                                       clube aprovada
                proposta e                                     
                formato do                                     
                clube                                          

  Preparação    Escolher o     Alta                        2 h Livro e quatro
                primeiro livro                                 datas definidos
                e o calendário                                 

  Estrutura     Criar          Alta                        3 h Inscrição
                formulário e                                   testada e
                página de                                      página
                apresentação                                   publicada

  Divulgação    Preparar e     Média                       3 h Convite
                publicar                                       publicado em
                conteúdo de                                    canais
                convite                                        escolhidos

  Lançamento    Confirmar      Alta                        2 h Participantes
                inscritos e                                    recebem
                enviar                                         instruções
                orientações                                    

  Operação      Realizar o     Alta                        2 h Encontro
                primeiro                                       realizado e
                encontro e                                     feedback
                coletar                                        registrado
                feedback                                       
  ----------------------------------------------------------------------------

**Dependências:** a página de inscrição depende da definição da proposta
e do calendário; a divulgação depende da página e do formulário
funcionais.

**Primeira ação recomendada:** escrever uma descrição curta do clube, do
público e da experiência oferecida.

**Hipótese de estimativa:** os esforços são estimativas fictícias para
demonstrar o formato e devem ser revistos conforme a execução real.

### Aplicação da habilidade 03 --- rotina

**Disponibilidade considerada:** até quatro horas por semana, sem
horários específicos informados.

**Rotina semanal provisória:**

  ------------------------------------------------------------------------
  Bloco                                      Duração Finalidade
  --------------------- ---------------------------- ---------------------
  Planejamento e                              60 min Definir livro, pauta
  curadoria                                          e próximos passos

  Preparação de                               60 min Página, formulário e
  materiais                                          orientações

  Divulgação e                                60 min Publicar convite e
  comunicação                                        responder
                                                     interessados

  Revisão e organização                       30 min Conferir inscrições e
                                                     pendências

  Margem livre                                30 min Absorver imprevistos
                                                     ou tarefas atrasadas
  ------------------------------------------------------------------------

**Versão mínima para uma semana difícil:** manter 30 minutos para a
tarefa prioritária e 15 minutos para registrar pendências e reorganizar
o próximo passo.

**Reprogramação:** se houver imprevisto, adiar primeiro tarefas de
divulgação secundária; preservar as atividades que desbloqueiam
inscrições e a preparação do encontro.

### Aplicação da habilidade 04 --- obstáculos e alternativas

  -----------------------------------------------------------------------------
  Obstáculo      Probabilidade   Impacto        Sinal de       Prevenção e
                                                alerta         alternativa
  -------------- --------------- -------------- -------------- ----------------
  Poucas         Média           Alto           Poucas         Conversar com
  inscrições                                    respostas ao   leitores
                                                convite        potenciais,
                                                inicial        revisar a
                                                               proposta e
                                                               testar outro
                                                               canal gratuito

  Falta de tempo Média           Médio          Materiais      Reduzir o escopo
  para preparar                                 atrasados por  do primeiro
  encontros                                     duas semanas   encontro e usar
                                                               um roteiro
                                                               simples

  Dificuldade de Média           Médio          Inscritos      Testar a
  participação                                  relatam        ferramenta antes
  online                                        problemas de   e disponibilizar
                                                acesso         instruções
                                                               simples

  Livro          Baixa           Médio          Feedback       Oferecer duas
  escolhido não                                 negativo antes opções e
  despertar                                     do primeiro    escolher com
  interesse                                     encontro       consulta aos
                                                               inscritos
  -----------------------------------------------------------------------------

**Gatilho para agir:** se a divulgação inicial não gerar interesse
suficiente, não aumentar gastos; primeiro revisar público, mensagem e
formato com base no feedback.

### Aplicação da habilidade 05 --- revisão de progresso

**Cenário fictício de revisão após duas semanas:**

-   **Planejado:** definir proposta, escolher o livro, preparar
    formulário e publicar a página.
-   **Concluído:** proposta definida e livro escolhido.
-   **Pendente:** formulário e página ainda não publicados.
-   **Evidências:** dois itens concluídos de quatro previstos; nenhuma
    inscrição pode ser contabilizada porque o formulário ainda não está
    ativo.
-   **Progresso do conjunto de tarefas:** 50%, calculado como 2 tarefas
    concluídas ÷ 4 tarefas planejadas. Esse percentual mede execução das
    tarefas listadas, não validação do interesse do público.
-   **O que funcionou:** a proposta e a escolha do livro foram
    concluídas dentro do período.
-   **Bloqueio:** a página e o formulário ainda precisam ser montados e
    testados.
-   **Decisão:** ajustar, mantendo o objetivo e priorizando a publicação
    do formulário antes de ampliar a divulgação.
-   **Prioridades do próximo ciclo:** concluir o formulário; publicar e
    testar a página; só então iniciar a divulgação.

Esta revisão é uma demonstração fictícia de como a habilidade deve
responder. Não representa atividade ou resultado real.

## Testes funcionais e evidências (30/12/2026)

As cinco habilidades foram submetidas a testes funcionais com um cenário demonstrativo fictício: a criação de um clube de leitura online gratuito para adultos, com prazo de 60 dias. As respostas foram avaliadas quanto à aderência às instruções, coerência, respeito aos dados fornecidos e ausência de informações inventadas.

**Transparência sobre a ferramenta de execução:** não foi possível executar esses testes diretamente no Notion AI porque o limite de uso disponibilizado no plano gratuito não permitiu realizar a bateria completa. Para não deixar as habilidades sem validação, os cinco testes foram executados nesta conversa do ChatGPT, seguindo as instruções documentadas de cada Skill. Portanto, as capturas abaixo são evidências das respostas geradas no ChatGPT; não são capturas nem resultados produzidos pelo Notion AI. O Notion foi utilizado para estruturar o Planner, suas bases e as páginas das habilidades.

| Teste | Cenário e verificação | Resultado | Evidências |
|---|---|---|---|
| 01 — Esclarecer e registrar objetivo | Reformulação do objetivo, identificação do público e sinalização de informações ainda pendentes. | **Aprovado** | [2 capturas](assets/testes/01-esclarecer-objetivo/) |
| 02 — Transformar objetivo em plano de ação | Organização em quatro fases e oito ações, com prioridade, esforço estimado, dependências e critérios de conclusão. | **Aprovado** | [4 capturas](assets/testes/02-plano-de-acao/) |
| 03 — Adaptar plano à rotina | Distribuição flexível de até 5 horas semanais, margem de 30 minutos e versão mínima da rotina. | **Aprovado** | [5 capturas](assets/testes/03-adaptar-rotina/) |
| 04 — Antecipar obstáculos e definir alternativas | Identificação de seis riscos, probabilidade, impacto, sinais de alerta, prevenção, alternativas e gatilhos. | **Aprovado** | [5 capturas](assets/testes/04-obstaculos-alternativas/) |
| 05 — Revisar progresso e recalibrar | Cálculo de 40% de execução (2 de 5 ações), análise de pendências e decisão justificada de manter o objetivo e ajustar o acompanhamento. | **Aprovado** | [5 capturas](assets/testes/05-revisar-progresso/) |

**Síntese:** 5 de 5 habilidades aprovadas nos testes funcionais realizados no ChatGPT. Os resultados demonstram o comportamento das instruções nos cenários apresentados; não comprovam integração automática, gravação automática nas bases do Notion nem execução dentro do Notion AI.

### Evidências da estrutura no Notion

As capturas abaixo documentam a página principal, as bases e as páginas das cinco habilidades.

- [Página principal do Planner](assets/estrutura/planner_ai_pagina_principal.png)
- [Base Plano de Ação](assets/estrutura/planner_ai_plano_de_acao.png)
- [Base Rotina Semanal](assets/estrutura/planner_ai_rotina_semanal.png)
- [Base Obstáculos e Alternativas](assets/estrutura/planner_ai_obstaculos_alternativas.png)
- [Base Revisões de Progresso](assets/estrutura/planner_ai_revisoes_progresso.png)
- [Skill 01](assets/estrutura/planner_ai_habilidade_01.png) · [Skill 02](assets/estrutura/planner_ai_habilidade_02.png) · [Skill 03](assets/estrutura/planner_ai_habilidade_03.png) · [Skill 04](assets/estrutura/planner_ai_habilidade_04.png) · [Skill 05](assets/estrutura/planner_ai_habilidade_05.png)

### Registro detalhado no Notion

O registro textual dos testes também está documentado na página [Registro de testes funcionais — Planner AI](https://www.notion.so/446bdad7e61b8118973fd111c9f818db). A documentação geral do projeto está na página [Documentação do Projeto — Planner AI](https://www.notion.so/445bdad7e61b813aacddd4f53bfe9a56).

---

## Validação e limites conhecidos

A estrutura do Planner foi organizada no Notion com cinco bases e cinco páginas de habilidades. As cinco habilidades também foram avaliadas em testes funcionais no ChatGPT, conforme descrito na seção anterior.

A limitação de uso do Notion AI no plano gratuito impediu a execução da bateria completa diretamente nessa ferramenta. Essa limitação foi registrada de forma explícita para distinguir a validação das instruções no ChatGPT da execução nativa no Notion AI. Não se afirma que as respostas dos testes foram gravadas automaticamente nas bases do Notion.

Os testes usam dados demonstrativos fictícios e verificam o comportamento das instruções nos cenários apresentados. Eles não comprovam resultados reais de um clube de leitura nem garantem resultados futuros.

## Como utilizar

1.  Abra o Planner no Notion e registre um objetivo com resultado, prazo
    e critérios de sucesso.
2.  Acione a habilidade 01 para esclarecer o objetivo e identificar
    informações pendentes.
3.  Com o objetivo validado, use a habilidade 02 para criar ações e
    dependências.
4.  Use a habilidade 03 para adaptar as ações à disponibilidade real.
5.  Use a habilidade 04 para antecipar riscos e preparar alternativas.
6.  Use a habilidade 05 nas revisões, registrando evidências e
    recalibrando o plano.
7.  Mantenha os registros relacionados ao objetivo correto e não
    atualize progresso sem evidências.

## Privacidade e uso de dados

A demonstração deste documento utiliza exclusivamente dados fictícios.
Não inclua objetivos pessoais, informações confidenciais, credenciais ou
dados reais de terceiros nas versões públicas do Planner ou deste
documento.

## Estrutura do projeto no Notion

O workspace do projeto contém:

-   Página principal: **Planner AI --- Assistente de Planejamento**.
-   Bases: **Objetivos**, **Plano de Ação**, **Rotina Semanal**,
    **Obstáculos e Alternativas** e **Revisões de Progresso**.
-   Habilidades: **01 --- Esclarecer e registrar objetivo**; **02 ---
    Transformar objetivo em plano de ação**; **03 --- Adaptar plano à
    rotina**; **04 --- Antecipar obstáculos e definir alternativas**;
    **05 --- Revisar progresso e recalibrar**.

------------------------------------------------------------------------

**Projeto:** Planner AI --- Assistente de Planejamento\
**Formato de documentação:** Markdown\
**Estudo de caso:** fictício
