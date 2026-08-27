LISTA 1

Parte A

A1:

a. Programação
b. Engenharia de software (Cliente)
c. Engenharia de software (Cliente)
d. Programação
e. Engenharia de software (Cliente)
f. Engenharia de software (Desenvolvedor)
g. Engenharia de software (Cliente)
h. Engenharia de software (Cliente)
i. Engenharia de software (Cliente)
j. Programação

A2:

As perguntas que parecem ser de programação, mas são de engenharia de software, são:

"Qual banco de dados usar?" e "Como enviar a confirmação: SMS, e-mail, papel?

Elas podem parecer técnicas, mas elas envolvem principalmente decisões sobre o sistema, e não a escrita do código. A programação entra apenas depois pra implementar essas decisões.


Parte B

B1:

### Sistema escolhido: <Sistema acadêmico da faculdade>
É utilizado por professores, alunos e funcionários da instituição pra gerenciar e consultar informações acadêmicas. Nele, os usuários conseguem acessar disciplinas, frequência, documentos, notas, avisos, etc.

### Complexidade
O sistema tem muitas funcionalidades que precisam funcionar de maneira integrada, como lançameto de notas, matrícula, controle de frequência e emissão de documentos. Qualquer alteração em alguma dessas áreas pode afetar outras partes dos sistema.

### Conformidade
O sistema tem que seguir regras externas que não são definidas pelos desenvolvedores, que nem a LGPD, que estabelece requisitos pro tratamento e proteção dos dados pessoais dos funcionários e estudantes.

### Mutabilidade
O sistema acadêmico tem que sofrer alterações com frequência porque as regras da instituição podem mudar. Por exemplo, a faculdade pode mudar o processo de matrícula ou a forma de disponibilizar as informações aos alunos.

### Invisibilidade
Uma boa parte das estruturas e dos relacionamentos do sistema não pode ser visualmente representada de maneira simples, como quando um professor lança uma nota, daí o sistema pode atualizar automaticamente as médias, situaçaõ acadêmica, etc.

B2:

A mais séria seria a conformidade, porque ela depende de regras externas e atua com informações pessoais e acadêmicas. Uma mudança na legislação ou nos prazos poderia exigir alterações no sistema pra que ele continuasse funcionando corretamente.


Parte C

C1:

a. Essencial > É uma dificuldade ligada à definição do que realmente deve ser construído. Nenhuma ferramenta elimina a necessidade de decidir prioridades, porque isso depende de usuários, objetivos, etc.

b. Acidental > Utilizar Docker e um arquivo de configuração automatizada pra acelerar e padronizar a preparação do ambiente.

c. Essencial > É preciso compreender o comportamento e as necessidade reais do usuário. Ferramentas podem coletar dados, mas não tiram a necessidade de observação, pesquisa e testes com os usários.

d. Acidental > Automatizar testes de regressão com ferramentas como Cypress ou Playwright.

e. Essencial > Nenhuma ferramenta consegue decidir sozinha qual interpretação da regra deve prevalecer; é preciso decisão institucional e análise humana.

f. Acidental > Utilizar ambientes padronizados com Docker e uma pipeline de CI/CD que realize testes num ambiente parecido ao de produção.

g. Essencial > Ferramentas podem ajudar a identificar padrões, mas não tiram a necessidade de compreender o contexto e validar a necessidade com os usuários.

h. Acidental > Centralizar a validação numa função, componente ou módulo reutilizável e fazer os demais pontos usarem essa implementação.

C2:

### Ferramenta escolhida <GitHub Copilot>
O GitHub Copilot ganhou uma grande atenção nos últimos anos por usar IA pra ajudar na programação. Ele pode reduzir principalmente dificuldades acidentais, como a repetição de código. Por exemplo, na dificuldade H, pode sugerir uma função de validação reutilizável. Isso reduz o trabalho mecânico de escrever a mesma lógica em vários lugares. Também consegue ajudar a criar testes automatizados pra dificuldade D. Nesse caso, ele acelera na criação dos testes, mas não elimina a necessidade de serem executados e avaliados. Por um outro lado, o Copilot não resolve a dificuldade A, que envolve decidir quais serviços devem fazer parte da primeira versão. Essa decisão depende muito de prioridades, necessidades e objetivos dos usuários. Também não resolve a dificuldade C, pois descobrir por que uma pessoa abandona o agendamento exige compreender o seu comportamento. A IA pode até sugerir hipóteses, mas elas precisam ser verificadas com usuários reais. Do mesmo jeito, não consegue resolver sozinha a dificuldade E, que envolve interpretar regras externas e uma solicitação institucional. Por isso, o Copilot é bastante útil pra reduzir dificuldades acidentais, especialmente tarefas repetitivas de programação.


Parte D

D1:

### Caso <Ariane 5 - Voo 501>
Em 4 de junho de 1996, o Ariane fez seu primeiro voo e devia colocar em órbita os satélites científicos da missão Cluster. O sistema de orientação e controle deveria manter o foguete na trajetória correta durante o lançamento. Cerca de 37 segundos após a decolagem, os dois sistemas de referência inercial perderam simultaneamente suas informações de orientação. Como consequência, os bocais dos propulsores foram movidos para posições extremas e o foguete saiu bruscamente de sua trajetória. A estrutura foi danificada e o sistema de segurança acionou a autodestruição da aeronave. A investigação identificou erros de especificação e projeto no software do sistema de referência inercial. Um função que havia sido necessária no Ariane 4 continuava ativa durante o voo do Ariane 5, embora não fosse preciso depois da decolagem. Além disso, os testes não reproduziram de forma adequada as condições da trajetória do Ariane 5. A propriedade de Brooks que aparece com mais força é a complexidade, pois o comportamento resultou da interação entre software, hardware, sistemas de orientação e condições específicas do novo foguete.

Fonte: https://www.esa.int/Newsroom/Press_Releases/Ariane_501_-_Presentation_of_Inquiry_Board_report?utm_source

D2:

A Lei de Brooks afirma que "acrescentar pessoas a um projeto atrasado o torna mais atrasado" pois, em muitos projetos de software, o aumento da equipe não produz um aumento proporcional de produtividade.
No primeiro mecanismo, temos a comunicação, onde, quando novas pessoas entram, precisam se comunicar com os integrantes que já conhecem o projeto. Quanto maior a equipe, maior a tendência de ser a quantidade de interações necessárias.
E no segundo mecanismo, temos o treinamento, onde as pessoas novas precisam aprender a arquitetura, as regras de negócio, o código e as decisões que já foram tomadas. Os desenvolvedores antigos tem que interromper seu próprio trabalho pra explicar essas informações.
O acréscimo de pessoas em um projeto atrasado pode funcionar quando o trabalho restante puder ser dividido em tarefas bem independentes, com pouca necessidade de comunicação entre os novos integrantes. Por isso, se o projeto tiver tarefas independentes, arquitetura bem definida e uma documentação adequada, esses custos podem ser mais baixos e a contratação de novos integrantes pode realmente ser útil.


Parte F

### Caso <ferramentas CASE>

As ferramentas CASE (Computer-Aided Software Engineering) foram apresentadas como uma maneira de automatizar importantes partes do desenvolvimento e aumentar a produtividade e a qualidade do software. A promessa era tornar o desenvolvimento mais barato, previsível, fácil de gerenciar e, em alguns casos, apoiar praticamente todo o ciclo de vida. Na prática, elas automatizaram atividades específicas e trouxeram ganhos de qualidade e produtividade em alguns contextos. Mas, estudos da época mostraram que os resultados variavam bastante de acordo com a experiência e o treinamento dos desenvolvedores. A promessa não se cumpriu completamente porque integrar ferramentas diferentes e apoiar todo o ciclo de desenvolvimento se mostrou muito mais complexo que o esperado. O próprio SEI constou que afirmações exageradas de fornecedores e expectativas irreais contribuíram para fracassos na adoção de CASE. Desse modo, CASE não eliminou a necessidade de decisões, conhecimento do domínio e coordenação entre as pessoas. Sua contribuição mais concreta foi automatizar tarefas acidentais, como documentação, geração de código e algumas atividades repetitivas.














