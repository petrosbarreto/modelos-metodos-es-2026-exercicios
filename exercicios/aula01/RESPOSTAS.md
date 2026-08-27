A1:

a. Programação

b. Engenharia de software — Cliente 

c. Engenharia de software — Cliente

d. Programação

e. Engenharia de software — Cliente

f. Engenharia de software — Equipe técnica

g. Engenharia de software — Cliente

h. Engenharia de software — Cliente ou usuário

i. Engenharia de software — Cliente e equipe técnica

j. Programação

A2:
Um :Parece programa porque fala sobre validar formato do cpf e porque é um Engenheiro de Software,porque antes de programar a engenharia de software ela precisa especificar o que é um CPF.

f:Por que parece programacao? Envolve termos puramente técnicos da rotina de desenvolvimento e escolha de tecnologias PostgreSQL e MySQL entre outos. 
Por que é Engenharia de Software?Trata-se de escolher o banco de dados não é escrever código; envolve analisar atributos de qualidade não-funcionais (escalabilidade, consistência de dados, volume de acessos, modelo de dados ACID vs. NoSQL) para tomar uma decisão arquitetural que impactará toda a estrutura do projeto.

Parte B:

Sistema escolhido: <Instagram>
Breve descrição do que ele faz e quem usa.
Rede social focada em compartilhamento de fotos e vídeos curtos, utilizada por bilhões de usuários comuns, criadores de conteúdo e empresas para comunicação, entretenimento e marketing.

#### Complexidade
A complexidade do Instagram se manifesta na enorme quantidade de estados e interações possíveis em tempo real. O sistema precisa gerenciar feed de publicações, Stories temporários, Reels, mensagens diretas com criptografia e transmissões ao vivo simultaneamente para bilhões de pessoas.

#### Conformidade
A conformidade obriga o Instagram a se adaptar a regras e restrições externas impostas por terceiros que ele não controla. Por exemplo, o aplicativo precisa se adequar à LGPD/GDPR para tratamento de dados pessoais, às diretrizes estritas da Apple Store e Google Play Store para pagamentos e conteúdo, e às legislações de direitos autorais para remoção de músicas sem licença. Se essas regras externas mudam, o código do Instagram precisa ser modificado obrigatoriamente para manter a conformidade.

#### Mutabilidade
O Instagram sofre constante pressão para mudar e evoluir simplesmente porque está em uso por pessoas e inserido em um mercado competitivo. Ao longo dos anos, o sistema teve que mudar radicalmente seu escopo original (que era apenas um feed estático de fotos quadradas) para incorporar Stories (para concorrer com o Snapchat), Reels (para concorrer com o TikTok) e ferramentas de e-commerce. O software precisa ser reescrito e adaptado continuamente para acompanhar os novos comportamentos dos usuários.

#### Invisibilidade
A estrutura de software do Instagram é conceitualmente invisível e não possui uma representação espacial geométrica no mundo real. Um usuário enxerga apenas a interface gráfica na tela do celular, mas não consegue visualizar fisicamente o grafo de conexões de usuários.

B2:Mutabilidade,porque tem que ta inovando  e trazendo projetos diferente para sociedade ter facilidade e começarem a usar

Parte C:

C1:Dificuldade	Classificação	Justificativa / Contramedida
a. Decidir quais serviços entram na primeira versão - Essencial	- É necessario entender as necessidades do sistema e tomar uma decisão de escopo. Nenhuma ferramenta consegue determinar sozinha quais serviços são realmente prioritários para os usuários e para o negócio.

b. O ambiente de desenvolvimento leva dois dias para configurar - Acidental.

c. Entender por que uma pessoa de 68 anos abandona a tela de agendamento - Essencial - É necessário compreender o comportamento e as necessidades reais do usuario. Ferramentas podem coletar dados sobre o abandono, mas nao eliminam a necessidade de investigar e interpretar o motivo.

d. O teste manual leva três horas a cada versão - Acidental.

e. Conciliar a regra do decreto municipal com o que o secretário pediu - Essencial - Existe uma necessidade de interpretação e negociação entre requisitos externos e decisões humanas. Nenhuma ferramenta consegue eliminar a necessidade de determinar qual regra deve prevalecer em caso de conflito.

f. O erro só aparece em produção, nunca no ambiente local - Acidental.

g. Descobrir que o morador frequentemente agenda para outra pessoa - Essencial - É uma descoberta sobre como o sistema é realmente utilizado. Ferramentas podem ajudar a coletar dados, mas não eliminam a necessidade de observar o comportamento dos usuarios e adaptar os requisitos.

h. O código repete a mesma validação em quatorze lugares - Acidental.

C2:O GitHub Copilot (e assistentes de código baseados em IA generativa) ganhou enorme atenção recentemente por prometer revolucionar o desenvolvimento de software.

Na prática, o Copilot reduz de forma excelente dificuldades acidentais. Ele automatiza a escrita de código repetitivo (boilerplate), sugere sintaxes de linguagens e bibliotecas, gera estruturas de testes automatizados e acelera a digitação de rotinas comuns,Por outro lado, a ferramenta promete (ou aparenta) reduzir dificuldades essenciais sem conseguir. O marketing frequentemente sugere que a IA "cria programas a partir de intenções em linguagem natural", mas ela não resolve o núcleo essencial da engenharia de software: descobrir o que construir, modelar o domínio do problema, validar regras de negócio complexas e negociar requisitos com os clientes.

O Copilot apenas prevê padrões de texto com base no contexto fornecido; ele não compreende a lógica de negócio subjacente nem garante que a solução proposta atenda às restrições do mundo real. Portanto, ele elimina o trabalho braçal da codificação (acidental), mas deixa a carga conceitual e a tomada de decisão estratégica essencial inteiramente a cargo do engenheiro.

Parte D:

D1 — Caso Histórico de Fracasso: Therac-25

O Therac-25 era um sistema computadorizado de radioterapia médica desenvolvido para administrar doses controladas de radiação em pacientes com câncer. Entre 1985 e 1987, o sistema falhou gravemente ao aplicar overdoses maciças de radiação em pelo menos seis pacientes, causando mortes e lesões gravíssimas. A causa técnica principal foi uma condição de corrida (race condition) no código: o software reutilizava partes do código do modelo anterior sem os intertravamentos físicos de segurança. Se o operador digitasse comandos muito rápido, a interface aceitava a configuração, mas o sistema disparava o feixe em potência máxima sem posicionar o atenuador adequado. A causa organizacional foi a falha na gestão de qualidade, autoconfiança excessiva no software e a ausência de testes integrados rigorosos. As propriedades de Brooks mais fortes no caso são Complexidade (interações não previstas de múltiplos estados e tempo de resposta) e Invisibilidade (o erro ocorria na lógica interna sem que o operador enxergasse o estado real da máquina).
Fonte: https://en.wikipedia.org/wiki/Therac-25

D2 A LEI DE Brooks:
A Lei de Brooks baseia-se no fato de que o desenvolvimento de software não é uma tarefa perfeitamente divisível como colher algodão; exige comunicação contínua e aprendizado contextual.Dois mecanismos concretos pelos quais o resultado piora:Custo de Comunicação e Coordenação: O número de canais de comunicação cresce exponencialmente com o tamanho da equipe ($n(n-1)/2$). Aumentar o grupo gera ruído, desalinhamento de arquitetura e reuniões excessivas para tomar decisões simples.Tempo de Ramp-up (Treinamento): Os novos desenvolvedores não são produtivos no primeiro dia. Eles exigem tempo da equipe veterana para entender a regra de negócio e a base de código, o que desvia a atenção dos veteranos e reduz temporariamente a produtividade global da equipe.

PARTE E :

E1. Caracterização do problema da Emissão de Documentos de Identificação

Situação atual:

Atualmente, o atendimento presencial para renovação e emissão de documentos de identidade exige que os cidadãos compareçam à unidade física de atendimento antes do horário de abertura, por volta das 05h00. Estima-se que mais de 250 pessoas se aglomerem diariamente na calçada, aguardando a entrega manual de senhas prioritárias e comuns (limitadas a cerca de 100 atendimentos por dia). Isso gera uma taxa estimada de 60% de viagens perdidas, onde o cidadão aguarda por até 4 horas na fila sob sol ou chuva e retorna para casa sem conseguir o documento.

Quem sofre e como:

Trabalhadores informais e com jornada rígida: Perdem a diária de trabalho ou correm o risco de advertência no emprego apenas para tentar pegar uma senha.

Idosos e pessoas com deficiência: Sofrem desgastes físicos severos ao permanecer de pé em calçadas sem estrutura de assento ou abrigo contra intempéries.

Mães e pais solo: Enfrentam a dificuldade de levar crianças pequenas para filas de madrugada por não terem com quem deixá-las.

Atendentes da recepção e segurança: Lidam diariamente com o estresse, a sobrecarga e o clima de hostilidade gerado pela escassez de senhas.

O que já foi tentado

Foi tentada a antecipação do horário de distribuição das senhas físicas para as 06h00 e a tentativa de atendimento telefônico via central Call Center. A entrega antecipada de fichas apenas fez com que as pessoas passassem a madrugar ainda mais cedo (por volta das 03h00), enquanto o atendimento telefônico gerou um gargalo de linhas ocupadas e chamadas caídas, deixando a maior parte da população sem conseguir contato.

O que muda se resolvido

Tempo de espera na fila externa: Redução do tempo médio de espera de 240 minutos em fila externa para 0 minutos.

Taxa de perdas de viagem: Redução do índice de cidadãos desatendidos por falta de senha de 60% para 0%.

Eficiência do atendimento: Economia direta de pelo menos 3 horas na rotina de cada cidadão atendido.

E2 PERFIL DE USUÁRIO :

D. Lurdes Santana, 67 anos — Cidadã (Aposentada)
Contexto de uso: Em casa, durante a tarde, usando um smartphone Android antigo sob rede Wi-Fi doméstica. Dispõe de bastante tempo livre.

Familiaridade digital: Baixa. Utiliza o celular apenas para chamadas e mensagens de áudio no WhatsApp; sente insegurança com botões pequenos e termos técnicos.

O que quer: "Quero marcar o dia de renovar meu documento sem precisar ficar em pé na rua de madrugada."

O que teme: "Tenho medo de preencher algo errado, perder o agendamento e ter que pagar taxa duas vezes."

Frequência de uso: 1 vez a cada 5 ou 10 anos.

Thiago Nogueira, 31 anos — Motoboy / Entregador
Contexto de uso: Na rua, entre uma entrega e outra, utilizando um smartphone intermediário com dados móveis 4G. Dispõe de no máximo 3 minutos.

Familiaridade digital: Alta. Habituado a operar múltiplos aplicativos de navegação, entregas e pagamentos digitais diariamente.

O que quer: "Quero agendar meu horário em menos de dois minutos sem atrapalhar minhas corridas do dia."

O que teme: "Tenho medo de o sistema não salvar o horário e eu perder a viagem até o posto."

Frequência de uso: 1 vez a cada 5 anos.

Ricardo Alves, 44 anos — Agente de Atendimento do Posto
Contexto de uso: No guichê presencial, operando um computador desktop corporativo com monitor de 19 polegadas durante o expediente de 8 horas.

Familiaridade digital: Média. Conhece bem os sistemas operacionais do órgão, mas busca telas limpas que reduzam o tempo de digitação.

O que quer: "Quero chamar o próximo cidadão da lista e validar a documentação sem atrasos na fila interna."

O que teme: "Tenho medo de o sistema travar no meio da coleta biométrica e atrasar todos os horários do dia."

Frequência de uso: De 40 a 60 vezes por dia.

Dra. Mariana Costa, 48 anos — Diretora de Operações do Órgão (Usuário afetado indiretamente)
Contexto de uso: Em sua sala administrativa ou em reuniões estratégicas, consultando relatórios executivos no notebook corporativo.

Familiaridade digital: Alta. Utiliza dashboards de desempenho, planilhas de indicadores e e-mail institucional.

O que quer: "Quero dimensionar a quantidade de atendentes por turno com base na demanda real prevista."

O que teme: "Tenho medo de aglomerações na porta da unidade virarem notícia na imprensa e gerarem sanções dos órgãos de fiscalização."

Frequência de uso: 2 a 3 vezes por semana acesso a painéis de controle.

PARTE F :

A ferramenta 4GL (Fourth-Generation Languages) dos anos 1980 e 1990 foi comercializada com a promessa de eliminar a complexidade do desenvolvimento de software, permitindo que usuários de negócios gerassem aplicações completas diretamente a partir de especificações de alto nível sem a necessidade de programadores. Na prática, entregou a automatização da geração de telas simples de cadastro e relatórios estáticos baseados em banco de dados. A promessa falhou ao tentar construir regras de negócio complexas, fluxos de exceção e algoritmos não triviais, onde o código gerado tornava-se rígido, ineficiente e difícil de manter. A ferramenta atacava e reduzia com sucesso a dificuldade acidental (a sintaxe braçal de linguagens de baixo nível e a criação de boilerplate de banco de dados), mas falhou ao tentar eliminar a dificuldade essencial, pois a especificação conceitual do domínio, a lógica de negócio complexa e a resolução de ambiguidades continuam exigindo o raciocínio humano.

# Respostas — Partes A, B, C, D e F

## Parte A — Questões de Engenharia de Software vs. Programação

Os dois itens que parecem de programação, mas na verdade são de **Engenharia de Software**, são os itens **"um"** e **"f"** (com o item **"j"** também sendo um forte candidato arquitetural).

* **Item "um" ("Como validar o formato do CPF informado?"):** Parece de programação por remeter à escrita de funções ou expressões regulares (Regex). No entanto, trata-se de **Engenharia de Requisitos / Regras de Negócio**. É preciso definir conceitualmente o que o sistema considera um CPF válido (aceita formatação com pontos/hífen, valida apenas tamanho ou aplica a validação matemática dos dígitos verificadores) antes de qualquer implementação.
* **Item "f" ("Qual banco de dados usar?"):** Parece de programação por envolver a escolha de tecnologias operacionais (PostgreSQL, MySQL, etc.). Na verdade, é uma decisão de **Arquitetura de Software**. A escolha exige avaliar atributos de qualidade não-funcionais (escalabilidade, consistência, modelo de dados ACID vs. NoSQL e restrições de infraestrutura/licenciamento da instituição) que impactam todo o projeto.

---

## Parte B — As quatro propriedades de Brooks

### Sistema escolhido: Instagram
Rede social voltada para o compartilhamento de fotos, vídeos e mensagens instantâneas, utilizada por bilhões de usuários comuns, criadores de conteúdo e empresas para entretenimento, comunicação e marketing.

#### Complexidade
A complexidade do Instagram se manifesta na enorme quantidade de estados e interações possíveis executadas simultaneamente em tempo real. O sistema precisa gerenciar feeds dinâmicos, Stories temporários, vídeos no Reels, mensagens diretas criptografadas e transmissões ao vivo para bilhões de usuários concorrentes. Essa escala massiva gera uma proliferação de casos de borda, problemas de sincronização de dados distribuídos e algoritmos de recomendação altamente personalizados sem comprometer a estabilidade.

#### Conformidade
A conformidade obriga o Instagram a adaptar sua estrutura lógica a restrições e regras impostas por agentes externos que ele não controla. O aplicativo precisa atender rigorosamente às legislações de privacidade de dados (como LGPD no Brasil e GDPR na Europa), às diretrizes de publicação e cobrança das lojas de aplicativos (Apple App Store e Google Play Store) e às leis de direitos autorais de mídia. Alterações nessas regras externas exigem modificações compulsórias no código.

#### Mutabilidade
O Instagram sofre constante pressão para mudar simplesmente porque é um software em uso contínuo em um mercado altamente competitivo. Ao longo dos anos, o sistema foi forçado a evoluir drasticamente em relação ao seu propósito original (que era apenas um feed de fotos quadradas com filtros) para incorporar funções complexas como Stories, Reels e ferramentas de e-commerce integradas. O software precisa ser continuamente reescrito para acompanhar a evolução dos hábitos dos usuários.

#### Invisibilidade
A estrutura conceitual do software do Instagram é invisível e carece de uma representação espacial no mundo físico. O usuário final interage apenas com a interface gráfica na tela do celular, sem conseguir visualizar espacialmente o grafo de conexões da rede social, os pipelines de transcodificação de vídeo na nuvem ou o fluxo de dados dos modelos de inteligência artificial. A ausência de uma forma física dificulta a visualização global de sua arquitetura.

---

## Parte C — Essencial e Acidental

### C1. Classificação de Dificuldades

* **um. Decidir quais serviços entram na primeira versão**
  * **Classificação:** Essencial
  * **Justificativa:** Envolve a definição do escopo e do modelo conceitual do sistema. Nenhuma ferramenta pode tomar essa decisão humana, pois ela exige negociação de prioridades, análise de custo-benefício e alinhamento estratégico com os interessados.

* **b. O ambiente de desenvolvimento leva dois dias para configurar**
  * **Classificação:** Acidental
  * **Contramedida:** Padronizar e automatizar a criação do ambiente de desenvolvimento utilizando contêineres (**Docker / Docker Compose**) ou scripts de *Infrastructure as Code*.

* **c. Entender por que uma pessoa de 68 anos abandona a tela de agendamento**
  * **Classificação:** Essencial
  * **Justificativa:** Refere-se à compreensão do modelo mental e comportamento do usuário (usabilidade e empatia). Ferramentas de métricas indicam o abandono, mas nenhuma ferramenta automatizada explica a razão humana da frustração.

* **d. O teste manual leva três horas a cada versão**
  * **Classificação:** Acidental
  * **Contramedida:** Implementar uma suíte de **testes automatizados** (unitários, de integração e *end-to-end* com ferramentas como Cypress ou Playwright) em um pipeline de CI/CD.

* **e. Conciliar a regra do decreto municipal com o que o secretário pediu**
  * **Classificação:** Essencial
  * **Justificativa:** Trata-se da resolução de conflitos conceituais e alinhamento de requisitos entre normativas legais e desejos dos *stakeholders*. Nenhuma ferramenta substitui a mediação humana.

* **f. O erro só aparece em produção, nunca no ambiente local**
  * **Classificação:** Acidental
  * **Contramedida:** Garantir a paridade de ambientes através de conteinização e adotar ferramentas de **observabilidade e monitoramento de erros** (como Sentry ou Datadog).

* **g. Descobrir que o morador frequentemente agenda para outra pessoa**
  * **Classificação:** Essencial
  * **Justificativa:** É a descoberta de um comportamento real e não previsto do domínio do problema. Ferramentas não antecipam a dinamicidade das relações humanas antes do uso real.

* **h. O código repete a mesma validação em quatorze lugares**
  * **Classificação:** Acidental
  * **Contramedida:** Realizar **refatoração de código** aplicando o princípio DRY (*Don't Repeat Yourself*), isolando a validação em um módulo ou *middleware* reutilizável.

### C2. Avaliação de Ferramenta Recente: GitHub Copilot

O **GitHub Copilot** (e assistentes de código baseados em IA generativa) ganhou enorme atenção no mercado por prometer revolucionar o desenvolvimento de software.

Na prática, o Copilot reduz de forma excelente **dificuldades acidentais**. Ele automatiza a escrita de código repetitivo (*boilerplate*), sugere sintaxes de linguagens, gera estruturas de testes automatizados e acelera a digitação de rotinas conhecidas. Essas tarefas referem-se estritamente à mecânica de traduzir uma solução lógica para uma linguagem de programação.

Por outro lado, a ferramenta **promete (ou aparenta) reduzir dificuldades essenciais sem conseguir**. O marketing frequentemente sugere que a IA "cria programas a partir de intenções em linguagem natural", mas ela não resolve o núcleo essencial da engenharia de software: descobrir o que construir, modelar o domínio do problema, validar regras de negócio complexas e negociar requisitos. O Copilot apenas prevê padrões de texto baseando-se em probabilidade; ele não possui modelo mental do domínio nem garante a corretude conceitual das regras do negócio. Portanto, ele elimina o trabalho braçal (acidental), mas mantém a carga de concepção (essencial) sob responsabilidade humana.

---

## Parte D — A crise do software

### D1. Caso Histórico de Fracasso: Therac-25
O Therac-25 era um sistema computadorizado de radioterapia médica projetado para administrar doses controladas de radiação em pacientes com câncer. Entre 1985 e 1987, falhas no software causaram overdoses massivas de radiação em pelo menos seis pacientes, resultando em mortes e graves sequelas. A causa técnica foi uma condição de corrida (*race condition*) no código: o sistema reaproveitava software do modelo anterior eliminando os intertravamentos físicos de segurança. Se o operador digitasse os comandos na interface de forma muito rápida, o sistema aceitava os parâmetros mas disparava o feixe na potência máxima sem posicionar o atenuador correto. A causa organizacional foi o excesso de confiança no software, testes inadequados e a postura defensiva da empresa diante dos relatórios de incidentes. As propriedades de Brooks mais evidentes no caso são **Complexidade** (interações de estados de concorrência não previstos no tempo) e **Invisibilidade** (o erro ocorria na lógica interna sem indicação visual na tela do operador).  
*Fonte:* https://en.wikipedia.org/wiki/Therac-25

### D2. A Lei de Brooks
A Lei de Brooks afirma que *"adicionar pessoas a um projeto atrasado o torna mais atrasado"*. Isso ocorre porque a produção de software não é uma atividade perfeitamente divisível.

Dois mecanismos concretos para o piora do desempenho são:
1. **Custo de Comunicação e Coordenação:** O número de canais de comunicação cresce exponencialmente com o tamanho da equipe ($n(n-1)/2$). Aumentar o grupo gera ruído, necessidade constante de alinhamento e reuniões excessivas para tomar decisões simples.
2. **Tempo de Ramp-up (Treinamento):** Novos membros exigem tempo da equipe veterana para entender o contexto do projeto, as regras de negócio e a base de código existente, desviando temporariamente os especialistas da produção.

**Condição em que adicionar pessoas funciona:**  
Adicionar pessoas pode funcionar se o trabalho for **altamente divisível e desacoplado**, com tarefas bem isoladas que exigem pouca comunicação ou contexto histórico do projeto. Para isso dar certo, o projeto precisa ter uma **arquitetura fortemente modular** (ex: microserviços independentes ou criação de suítes de teste automatizadas desacopladas), onde os novos integrantes possam atuar em módulos isolados sem interferir ou depender da base principal mantida pelos veteranos.

---

## Parte F — Investigação

Investigação

A ferramenta 4GL (Fourth-Generation Languages) dos anos 1980 e 1990 foi comercializada com a promessa de eliminar a complexidade do desenvolvimento de software, permitindo que usuários de negócios gerassem aplicações completas diretamente a partir de especificações de alto nível sem a necessidade de programadores. Na prática, entregou a automatização da geração de telas simples de cadastro e relatórios estáticos baseados em banco de dados. A promessa falhou ao tentar construir regras de negócio complexas, fluxos de exceção e algoritmos não triviais, onde o código gerado tornava-se rígido, ineficiente e difícil de manter. A ferramenta atacava e reduzia com sucesso a dificuldade acidental (a sintaxe braçal de linguagens de baixo nível e a criação de boilerplate de banco de dados), mas falhou ao tentar eliminar a dificuldade essencial, pois a especificação conceitual do domínio, a lógica de negócio complexa e a resolução de ambiguidades continuam exigindo o raciocínio humano.

Fonte: BROOKS, Frederick P. No Silver Bullet — Essence and Accident in Software Engineering. IEEE Computer, vol. 20, no. 4, pp. 10-19, 1987.

# Respostas — Partes A, B, C, D e F

## Parte A — Questões de Engenharia de Software vs. Programação

Os dois itens que parecem de programação, mas na verdade são de **Engenharia de Software**, são os itens **"um"** e **"f"** (com o item **"j"** também sendo um forte candidato).

* **Item "um" ("Como validar o formato do CPF informado?"):** Parece programação por remeter à escrita de uma função ou expressão regular (Regex). No entanto, trata-se de **Engenharia de Requisitos / Regras de Negócio**. É preciso definir conceitualmente o que o sistema considera um CPF válido (aceita formatação com pontos/hífen, valida apenas tamanho ou aplica a validação matemática dos dígitos verificadores) antes de qualquer código ser escrito.
* **Item "f" ("Qual banco de dados usar?"):** Parece uma decisão puramente técnica de codificação, mas na verdade é uma decisão de **Arquitetura de Software**. Escolher o banco exige avaliar atributos de qualidade não-funcionais (escalabilidade, consistência de dados, modelo ACID vs. NoSQL) e restrições institucionais de infraestrutura — como quando a instituição possui licenças vigentes de um único fornecedor ou equipe com capacidade operacional restrita a um único servidor, mudando a natureza do problema de implementação para projeto de software.

---

## Parte B — As quatro propriedades de Brooks

### Sistema escolhido: Instagram
Rede social voltada para o compartilhamento de fotos, vídeos e mensagens instantâneas, utilizada por bilhões de usuários comuns, criadores de conteúdo e empresas para entretenimento, comunicação e marketing.

#### Complexidade
A complexidade do Instagram se manifesta na enorme quantidade de estados e interações possíveis executadas simultaneamente em tempo real. O sistema precisa gerenciar feeds dinâmicos, Stories temporários, vídeos no Reels, mensagens diretas criptografadas e transmissões ao vivo para bilhões de usuários concorrentes. Essa escala massiva gera uma proliferação de casos de borda, problemas de sincronização de dados distribuídos e algoritmos de recomendação altamente personalizados sem comprometer a estabilidade.

#### Conformidade
A conformidade obriga o Instagram a adaptar sua estrutura lógica a restrições e regras impostas por agentes externos que ele não controla. O aplicativo precisa atender rigorosamente às legislações de privacidade de dados (como LGPD no Brasil e GDPR na Europa), às diretrizes de publicação e cobrança das lojas de aplicativos (Apple App Store e Google Play Store) e às leis de direitos autorais de mídia. Alterações nessas regras externas exigem modificações compulsórias no código.

#### Mutabilidade
O Instagram sofre constante pressão para mudar simplesmente porque é um software em uso contínuo em um mercado altamente competitivo. Ao longo dos anos, o sistema foi forçado a evoluir drasticamente em relação ao seu propósito original (que era apenas um feed de fotos quadradas com filtros) para incorporar funções complexas como Stories, Reels e ferramentas de e-commerce integradas. O software precisa ser continuamente reescrito para acompanhar a evolução dos hábitos dos usuários.

#### Invisibilidade
A estrutura conceitual do software do Instagram é invisível e carece de uma representação espacial no mundo físico. O usuário final interage apenas com a interface gráfica na tela do celular, sem conseguir visualizar espacialmente o grafo de conexões da rede social, os pipelines de transcodificação de vídeo na nuvem ou o fluxo de dados dos modelos de inteligência artificial. A ausência de uma forma física dificulta a visualização global de sua arquitetura.

---

## Parte C — Essencial e Acidental

### C1. Classificação de Dificuldades

* **um. Decidir quais serviços entram na primeira versão**
  * **Classificação:** Essencial
  * **Justificativa:** Envolve a definição do escopo e do modelo conceitual do sistema. Nenhuma ferramenta pode tomar essa decisão humana, pois ela exige negociação de prioridades, análise de custo-benefício e alinhamento estratégico com os interessados.

* **b. O ambiente de desenvolvimento leva dois dias para configurar**
  * **Classificação:** Acidental
  * **Contramedida:** Padronizar e automatizar a criação do ambiente de desenvolvimento utilizando contêineres (**Docker / Docker Compose**) ou scripts de *Infrastructure as Code*.

* **c. Entender por que uma pessoa de 68 anos abandona a tela de agendamento**
  * **Classificação:** Essencial
  * **Justificativa:** Refere-se à compreensão do modelo mental e comportamento do usuário (usabilidade e empatia). Ferramentas de métricas indicam o abandono, mas nenhuma ferramenta automatizada explica a razão humana da frustração.

* **d. O teste manual leva três horas a cada versão**
  * **Classificação:** Acidental
  * **Contramedida:** Implementar uma suíte de **testes automatizados** (unitários, de integração e *end-to-end* com ferramentas como Cypress ou Playwright) em um pipeline de CI/CD.

* **e. Conciliar a regra do decreto municipal com o que o secretário pediu**
  * **Classificação:** Essencial
  * **Justificativa:** Trata-se da resolução de conflitos conceituais e alinhamento de requisitos entre normativas legais e desejos dos *stakeholders*. Nenhuma ferramenta substitui a mediação humana.

* **f. O erro só aparece em produção, nunca no ambiente local**
  * **Classificação:** Acidental
  * **Contramedida:** Garantir a paridade de ambientes através de conteinização e adotar ferramentas de **observabilidade e monitoramento de erros** (como Sentry ou Datadog).

* **g. Descobrir que o morador frequentemente agenda para outra pessoa**
  * **Classificação:** Essencial
  * **Justificativa:** É a descoberta de um comportamento real e não previsto do domínio do problema. Ferramentas não antecipam a dinamicidade das relações humanas antes do uso real.

* **h. O código repete a mesma validação em quatorze lugares**
  * **Classificação:** Acidental
  * **Contramedida:** Realizar **refatoração de código** aplicando o princípio DRY (*Don't Repeat Yourself*), isolando a validação em um módulo ou *middleware* reutilizável.

### C2. Avaliação de Ferramenta Recente: GitHub Copilot

O **GitHub Copilot** (e assistentes de código baseados em IA generativa) ganhou enorme atenção no mercado por prometer revolucionar o desenvolvimento de software.

Na prática, o Copilot reduz de forma excelente **dificuldades acidentais**. Ele automatiza a escrita de código repetitivo (*boilerplate*), sugere sintaxes de linguagens, gera estruturas de testes automatizados e acelera a digitação de rotinas conhecidas. Essas tarefas referem-se estritamente à mecânica de traduzir uma solução lógica para uma linguagem de programação.

Por outro lado, a ferramenta **promete (ou aparenta) reduzir dificuldades essenciais sem conseguir**. O marketing frequentemente sugere que a IA "cria programas a partir de intenções em linguagem natural", mas ela não resolve o núcleo essencial da engenharia de software: descobrir o que construir, modelar o domínio do problema, validar regras de negócio complexas e negociar requisitos. O Copilot apenas prevê padrões de texto baseando-se em probabilidade; ele não possui modelo mental do domínio nem garante a corretude conceitual das regras do negócio. Portanto, ele elimina o trabalho braçal (acidental), mas mantém a carga de concepção (essencial) sob responsabilidade humana.

---

## Parte D — A crise do software

### D1. Caso Histórico de Fracasso: Therac-25
O Therac-25 era um sistema computadorizado de radioterapia médica projetado para administrar doses controladas de radiação em pacientes com câncer. Entre 1985 e 1987, falhas no software causaram overdoses massivas de radiação em pelo menos seis pacientes, resultando em mortes e graves sequelas. A causa técnica foi uma condição de corrida (*race condition*) no código: o sistema reaproveitava software do modelo anterior eliminando os intertravamentos físicos de segurança. Se o operador digitasse os comandos na interface de forma muito rápida, o sistema aceitava os parâmetros mas disparava o feixe na potência máxima sem posicionar o atenuador correto. A causa organizacional foi o excesso de confiança no software, testes inadequados e a postura defensiva da empresa diante dos relatórios de incidentes. As propriedades de Brooks mais evidentes no caso são **Complexidade** (interações de estados de concorrência não previstos no tempo) e **Invisibilidade** (o erro ocorria na lógica interna sem indicação visual na tela do operador).  
*Fonte:* https://en.wikipedia.org/wiki/Therac-25

### D2. A Lei de Brooks
A Lei de Brooks afirma que *"adicionar pessoas a um projeto atrasado o torna mais atrasado"*. Isso ocorre porque a produção de software não é uma atividade perfeitamente divisível.

Dois mecanismos concretos para a piora do desempenho são:
1. **Custo de Comunicação e Coordenação:** O número de canais de comunicação cresce exponencialmente com o tamanho da equipe ($n(n-1)/2$). Aumentar o grupo gera ruído, necessidade constante de alinhamento e reuniões excessivas para tomar decisões simples.
2. **Tempo de Ramp-up (Treinamento):** Novos membros exigem tempo da equipe veterana para entender o contexto do projeto, as regras de negócio e a base de código existente, desviando temporariamente os especialistas da produção.

**Condição em que adicionar pessoas funciona:**  
Adicionar pessoas pode funcionar se o trabalho for **altamente divisível e desacoplado**, com tarefas bem isoladas que exigem pouca comunicação ou contexto histórico do projeto. Para isso dar certo, o projeto precisa ter uma **arquitetura fortemente modular** (ex: microserviços independentes ou criação de suítes de teste automatizadas desacopladas), onde os novos integrantes possam atuar em módulos isolados sem interferir ou depender da base principal mantida pelos veteranos.

---

## Parte F — Investigação

A ferramenta **4GL (Fourth-Generation Languages)** dos anos 1980 e 1990 foi comercializada com a promessa de eliminar a parte difícil do desenvolvimento de software, permitindo que usuários de negócios gerassem aplicações completas diretamente a partir de especificações de alto nível sem a necessidade de programadores. Na prática, entregou a automatização da geração de telas simples de cadastro e relatórios estáticos baseados em banco de dados. A promessa falhou ao tentar construir regras de negócio complexas, fluxos de exceção e algoritmos não triviais, onde o código gerado tornava-se rígido, ineficiente e difícil de manter. A ferramenta atacava e reduzia com sucesso a **dificuldade acidental** (a sintaxe braçal de linguagens de baixo nível e a criação de boilerplate de banco de dados), mas falhou ao tentar eliminar a **dificuldade essencial**, pois a especificação conceitual do domínio, a lógica de negócio complexa e a resolução de ambiguidades continuam exigindo o raciocínio humano.  
*Fonte:* BROOKS, Frederick P. *No Silver Bullet — Essence and Accident in Software Engineering*. IEEE Computer, vol. 20, no. 4, pp. 10-19, 1987.


Markdown
# Respostas — Partes A, B, C, D e F

## Parte A — Questões de Engenharia de Software vs. Programação

Os dois itens que parecem de programação, mas na verdade são de **Engenharia de Software**, são os itens **"um"** e **"f"** (com o item **"j"** também sendo um forte candidato).

* **Item "um" ("Como validar o formato do CPF informado?"):** Parece programação por remeter à escrita de uma função ou expressão regular (Regex). No entanto, trata-se de **Engenharia de Requisitos / Regras de Negócio**. É preciso definir conceitualmente o que o sistema considera um CPF válido (aceita formatação com pontos/hífen, valida apenas tamanho ou aplica a validação matemática dos dígitos verificadores) antes de qualquer código ser escrito.
* **Item "f" ("Qual banco de dados usar?"):** Parece uma decisão puramente técnica de codificação, mas na verdade é uma decisão de **Arquitetura de Software**. Escolher o banco exige avaliar atributos de qualidade não-funcionais (escalabilidade, consistência de dados, modelo ACID vs. NoSQL) e restrições institucionais de infraestrutura — como quando a instituição possui licenças vigentes de um único fornecedor ou equipe com capacidade operacional restrita a um único servidor, mudando a natureza do problema de implementação para projeto de software.

---

## Parte B — As quatro propriedades de Brooks

### Sistema escolhido: Instagram
Rede social voltada para o compartilhamento de fotos, vídeos e mensagens instantâneas, utilizada por bilhões de usuários comuns, criadores de conteúdo e empresas para entretenimento, comunicação e marketing.

#### Complexidade
A complexidade do Instagram se manifesta na enorme quantidade de estados e interações possíveis executadas simultaneamente em tempo real. O sistema precisa gerenciar feeds dinâmicos, Stories temporários, vídeos no Reels, mensagens diretas criptografadas e transmissões ao vivo para bilhões de usuários concorrentes. Essa escala massiva gera uma proliferação de casos de borda, problemas de sincronização de dados distribuídos e algoritmos de recomendação altamente personalizados sem comprometer a estabilidade.

#### Conformidade
A conformidade obriga o Instagram a adaptar sua estrutura lógica a restrições e regras impostas por agentes externos que ele não controla. O aplicativo precisa atender rigorosamente às legislações de privacidade de dados (como LGPD no Brasil e GDPR na Europa), às diretrizes de publicação e cobrança das lojas de aplicativos (Apple App Store e Google Play Store) e às leis de direitos autorais de mídia. Alterações nessas regras externas exigem modificações compulsórias no código.

#### Mutabilidade
O Instagram sofre constante pressão para mudar simplesmente porque é um software em uso contínuo em um mercado altamente competitivo. Ao longo dos anos, o sistema foi forçado a evoluir drasticamente em relação ao seu propósito original (que era apenas um feed de fotos quadradas com filtros) para incorporar funções complexas como Stories, Reels e ferramentas de e-commerce integradas. O software precisa ser continuamente reescrito para acompanhar a evolução dos hábitos dos usuários.

#### Invisibilidade
A estrutura conceitual do software do Instagram é invisível e carece de uma representação espacial no mundo físico. O usuário final interage apenas com a interface gráfica na tela do celular, sem conseguir visualizar espacialmente o grafo de conexões da rede social, os pipelines de transcodificação de vídeo na nuvem ou o fluxo de dados dos modelos de inteligência artificial. A ausência de uma forma física dificulta a visualização global de sua arquitetura.

---

## Parte C — Essencial e Acidental

### C1. Classificação de Dificuldades

* **um. Decidir quais serviços entram na primeira versão**
  * **Classificação:** Essencial
  * **Justificativa:** Envolve a definição do escopo e do modelo conceitual do sistema. Nenhuma ferramenta pode tomar essa decisão humana, pois ela exige negociação de prioridades, análise de custo-benefício e alinhamento estratégico com os interessados.

* **b. O ambiente de desenvolvimento leva dois dias para configurar**
  * **Classificação:** Acidental
  * **Contramedida:** Padronizar e automatizar a criação do ambiente de desenvolvimento utilizando contêineres (**Docker / Docker Compose**) ou scripts de *Infrastructure as Code*.

* **c. Entender por que uma pessoa de 68 anos abandona a tela de agendamento**
  * **Classificação:** Essencial
  * **Justificativa:** Refere-se à compreensão do modelo mental e comportamento do usuário (usabilidade e empatia). Ferramentas de métricas indicam o abandono, mas nenhuma ferramenta automatizada explica a razão humana da frustração.

* **d. O teste manual leva três horas a cada versão**
  * **Classificação:** Acidental
  * **Contramedida:** Implementar uma suíte de **testes automatizados** (unitários, de integração e *end-to-end* com ferramentas como Cypress ou Playwright) em um pipeline de CI/CD.

* **e. Conciliar a regra do decreto municipal com o que o secretário pediu**
  * **Classificação:** Essencial
  * **Justificativa:** Trata-se da resolução de conflitos conceituais e alinhamento de requisitos entre normativas legais e desejos dos *stakeholders*. Nenhuma ferramenta substitui a mediação humana.

* **f. O erro só aparece em produção, nunca no ambiente local**
  * **Classificação:** Acidental
  * **Contramedida:** Garantir a paridade de ambientes através de conteinização e adotar ferramentas de **observabilidade e monitoramento de erros** (como Sentry ou Datadog).

* **g. Descobrir que o morador frequentemente agenda para outra pessoa**
  * **Classificação:** Essencial
  * **Justificativa:** É a descoberta de um comportamento real e não previsto do domínio do problema. Ferramentas não antecipam a dinamicidade das relações humanas antes do uso real.

* **h. O código repete a mesma validação em quatorze lugares**
  * **Classificação:** Acidental
  * **Contramedida:** Realizar **refatoração de código** aplicando o princípio DRY (*Don't Repeat Yourself*), isolando a validação em um módulo ou *middleware* reutilizável.

### C2. Avaliação de Ferramenta Recente: GitHub Copilot

O **GitHub Copilot** (e assistentes de código baseados em IA generativa) ganhou enorme atenção no mercado por prometer revolucionar o desenvolvimento de software.

Na prática, o Copilot reduz de forma excelente **dificuldades acidentais**. Ele automatiza a escrita de código repetitivo (*boilerplate*), sugere sintaxes de linguagens, gera estruturas de testes automatizados e acelera a digitação de rotinas conhecidas. Essas tarefas referem-se estritamente à mecânica de traduzir uma solução lógica para uma linguagem de programação.

Por outro lado, a ferramenta **promete (ou aparenta) reduzir dificuldades essenciais sem conseguir**. O marketing frequentemente sugere que a IA "cria programas a partir de intenções em linguagem natural", mas ela não resolve o núcleo essencial da engenharia de software: descobrir o que construir, modelar o domínio do problema, validar regras de negócio complexas e negociar requisitos. O Copilot apenas prevê padrões de texto baseando-se em probabilidade; ele não possui modelo mental do domínio nem garante a corretude conceitual das regras do negócio. Portanto, ele elimina o trabalho braçal (acidental), mas mantém a carga de concepção (essencial) sob responsabilidade humana.

---

## Parte D — A crise do software

### D1. Caso Histórico de Fracasso: Therac-25
O Therac-25 era um sistema computadorizado de radioterapia médica projetado para administrar doses controladas de radiação em pacientes com câncer. Entre 1985 e 1987, falhas no software causaram overdoses massivas de radiação em pelo menos seis pacientes, resultando em mortes e graves sequelas. A causa técnica foi uma condição de corrida (*race condition*) no código: o sistema reaproveitava software do modelo anterior eliminando os intertravamentos físicos de segurança. Se o operador digitasse os comandos na interface de forma muito rápida, o sistema aceitava os parâmetros mas disparava o feixe na potência máxima sem posicionar o atenuador correto. A causa organizacional foi o excesso de confiança no software, testes inadequados e a postura defensiva da empresa diante dos relatórios de incidentes. As propriedades de Brooks mais evidentes no caso são **Complexidade** (interações de estados de concorrência não previstos no tempo) e **Invisibilidade** (o erro ocorria na lógica interna sem indicação visual na tela do operador).  
*Fonte:* https://en.wikipedia.org/wiki/Therac-25

### D2. A Lei de Brooks
A Lei de Brooks afirma que *"adicionar pessoas a um projeto atrasado o torna mais atrasado"*. Isso ocorre porque a produção de software não é uma atividade perfeitamente divisível.

Dois mecanismos concretos para a piora do desempenho são:
1. **Custo de Comunicação e Coordenação:** O número de canais de comunicação cresce exponencialmente com o tamanho da equipe ($n(n-1)/2$). Aumentar o grupo gera ruído, necessidade constante de alinhamento e reuniões excessivas para tomar decisões simples.
2. **Tempo de Ramp-up (Treinamento):** Novos membros exigem tempo da equipe veterana para entender o contexto do projeto, as regras de negócio e a base de código existente, desviando temporariamente os especialistas da produção.

**Condição em que adicionar pessoas funciona:**  
Adicionar pessoas pode funcionar se o trabalho for **altamente divisível e desacoplado**, com tarefas bem isoladas que exigem pouca comunicação ou contexto histórico do projeto. Para isso dar certo, o projeto precisa ter uma **arquitetura fortemente modular** (ex: microserviços independentes ou criação de suítes de teste automatizadas desacopladas), onde os novos integrantes possam atuar em módulos isolados sem interferir ou depender da base principal mantida pelos veteranos.

---

## Parte F — Investigação

A ferramenta **4GL (Fourth-Generation Languages)** dos anos 1980 e 1990 foi comercializada com a promessa de eliminar a parte difícil do desenvolvimento de software, permitindo que usuários de negócios gerassem aplicações completas diretamente a partir de especificações de alto nível sem a necessidade de programadores. Na prática, entregou a automatização da geração de telas simples de cadastro e relatórios estáticos baseados em banco de dados. A promessa falhou ao tentar construir regras de negócio complexas, fluxos de exceção e algoritmos não triviais, onde o código gerado tornava-se rígido, ineficiente e difícil de manter. A ferramenta atacava e reduzia com sucesso a **dificuldade acidental** (a sintaxe braçal de linguagens de baixo nível e a criação de boilerplate de banco de dados), mas falhou ao tentar eliminar a **dificuldade essencial**, pois a especificação conceitual do domínio, a lógica de negócio complexa e a resolução de ambiguidades continuam exigindo o raciocínio humano.  
Fonte: BROOKS, Frederick P.No Silver Bullet — Essence and Accident in Software Engineering*. IEEE Computer, vol. 20, no. 4, pp. 10-19, 1987.

