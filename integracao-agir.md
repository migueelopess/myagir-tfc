# Integração com o AGIR

Levantamento feito em outubro de 2026 (issue #5), revisto a 28/10/2026, quando o âmbito passou a ser genérico, a 30/10/2026, depois das medições feitas com a IQA (issue #9), a 04/11/2026, quando a IQA confirmou que todos os workflows dos clientes usam regras próprias, a 11/11/2026, com o motor de regras na aplicação, e a 08/12/2026, com o feedback do orientador ao relatório. Descreve, em termos funcionais, o que o AGIR já tem, como a aplicação o usa e o que fica pedido à IQA. Os pormenores internos do AGIR não são descritos aqui: o AGIR é da IQA e não faz parte deste trabalho. A fronteira entre os dois é a API.

## O que o AGIR já tem

- **Definição dos formulários num formato estruturado.** Cada formulário de workflow tem uma definição com separadores, campos, tipos, campos obrigatórios, opções das listas (fixas, ou o tipo de lista quando as opções vêm de utilizadores, departamentos, cargos, sites ou de outros workflows) e a ligação dos campos aos passos. O AGIR gera-a sempre que o formulário é gravado no seu editor. Os formulários que não voltaram a ser gravados desde que esta funcionalidade existe ainda não a têm; a IQA vai gravá-los em lote.
- **Valores de cada processo num formato estruturado**, campo a campo.
- **Regras de visibilidade dos separadores por passo**: o AGIR sabe que parte do formulário cabe a cada pessoa em cada passo.
- **Uma página web adaptada ao telemóvel** para abrir e executar um processo. Usa a mesma definição dos formulários, por isso só está disponível nos formulários que a têm; nos outros, o telemóvel mostra a página normal.
- **Operações de API antigas** para criar processos, anexar ficheiros e mudar o estado de um processo. Atuam em nome do sistema, não de um utilizador, por isso não servem para a aplicação.
- **No módulo de documentos:** revisões com PDF, registo de consultas, tomada de conhecimento, favoritos e comentários.

## Regras próprias dos clientes

Os formulários têm regras escritas para cada cliente, em JavaScript, que correm no navegador dentro da página do AGIR. Mostram e escondem campos, tornam-nos obrigatórios, preenchem valores, decidem o estado seguinte ou os próximos responsáveis, impedem ou substituem a submissão e, nalguns casos, escrevem dados noutro sítio. Segundo a IQA, todos os workflows dos clientes usam estas regras.

Estas regras foram feitas para a página web: apoiam-se numa biblioteca do AGIR que mexe diretamente na página. A aplicação não usa essa biblioteca. Tem um motor próprio, que implementa as funções das regras a partir de uma especificação escrita pela IQA (decidido com a IQA em novembro de 2026).

## Como a aplicação cria registos e executa passos

**Nos ecrãs da aplicação, com as regras no motor da aplicação.** Para cada formulário, a API entrega o documento do formulário, as regras e o contexto do processo (estado, separadores visíveis e editáveis, tarefa). O motor corre as regras num ambiente isolado, sem acesso à rede, e a aplicação desenha os ecrãs nativos a partir do resultado: campos visíveis, obrigatórios e editáveis, valores, mensagens, validação ao submeter e estado seguinte. Um teste técnico em novembro de 2026 (issue #32) correu as regras reais de um workflow de teste num telemóvel, com o mesmo comportamento que na web.

**Recurso: a página do AGIR dentro da aplicação.** O motor é construído por fases. Antes de abrir um formulário, a aplicação verifica se suporta todas as funções usadas nas regras. Se não suportar, abre a página móvel do AGIR dentro da aplicação, já com a sessão do utilizador iniciada, e as regras correm como no computador. Para não se notar a diferença, a IQA acrescenta a essa página um modo próprio para a aplicação: sem os menus do AGIR, com o aspeto da aplicação e com aviso à aplicação quando o registo é submetido, recusado ou cancelado.

Tudo o resto é nativo em todos os workflows: as tarefas do dia, a lista de processos, a consulta de um processo, os documentos, as notificações e a leitura de códigos QR.

**Cobertura do motor.** Numa medição da IQA no ambiente de testes (novembro de 2026), só com as funções da primeira fase cerca de 5% dos workflows correm inteiros no motor; com as fases 1 e 2 e as tabelas, previstas até março, cerca de 23%; e perto de 70% com as consultas ao servidor mais usadas, que dependem de operações que a IQA acrescenta à API. A meta mínima é que os workflows de referência corram inteiros no motor; os restantes usam a página do AGIR dentro da aplicação.

**Preencher sem rede.** Nos formulários que o motor suporta, preencher e submeter sem rede faz-se nos ecrãs da aplicação, com as regras a correr no telemóvel, e o envio segue quando a rede volta. Nos formulários que precisam da página do AGIR (funções que o motor ainda não tem ou, sem rede, regras que consultam o servidor), a aplicação avisa antes de começar que é preciso rede, e a tarefa fica marcada para quando a rede voltar. Até 08/12/2026 previa-se preencher estes formulários na aplicação e submetê-los depois na página já preenchida; deixou de ser assim porque nunca foi testado e podia pedir campos que as regras escondem.

## O que fica pedido à IQA

Todas as operações atuam **em nome do utilizador autenticado** e aplicam as mesmas permissões que a plataforma web.

| Prioridade | Até | Operações |
|---|---|---|
| P1 | meados de novembro de 2026 | Autenticar com utilizador e password (incluindo Active Directory), com sessões que expiram, se renovam e podem ser revogadas; listar as tarefas pendentes, as mesmas que a pessoa vê no computador, com a página onde cada uma se executa; listar os processos a que tem acesso e os workflows que pode iniciar; detalhe de um processo (estado, valores, separadores visíveis, tarefa pendente do utilizador); definição dos formulários dos workflows de referência |
| P2 (motor) | início de dezembro de 2026, depois por fases | O documento do formulário, as regras e o contexto do processo; depois, criar e executar aceitando o resultado das regras (estado seguinte, responsáveis, prazo) e as funções das regras que dependem do servidor |
| P2 | meados de janeiro de 2027 | Abrir a página web já autenticada a partir da aplicação; criar um processo com valores e anexos, sem duplicados se o envio se repetir; executar uma tarefa (decisão, justificação, campos do passo, próximos responsáveis quando o passo o pede), respeitando as aprovações por várias pessoas; validar no servidor os campos obrigatórios e os tipos; indicar a versão de processos e tarefas e recusar operações feitas sobre uma versão antiga, com o motivo; modo da página móvel do AGIR para a aplicação; definição de todos os formulários; listas de referência (utilizadores, departamentos, cargos, sites) para os campos de lista |
| P3 | fevereiro de 2027 | Documentos: pastas e documentos visíveis; o PDF da revisão que o utilizador deve ver; registar consulta e tomada de conhecimento para a revisão vista e com a hora real; favoritos; comentários; revisões novas desde uma data; se a instalação permite guardar documentos no telemóvel |
| Depois do TFC | — | Autenticação em dois fatores e autenticação única; aviso imediato de tarefas novas ao backend deste trabalho |

O contrato da API (formato dos pedidos, das respostas e dos erros) é proposto e validado entre os dois lados. As operações do P1 já estão acordadas.

Até cada operação estar disponível, a aplicação é desenvolvida e testada contra um simulador (`agir-simulator/`) que implementa o mesmo contrato com dados fictícios.

## Documentos

- Alguns clientes não permitem cópias dos documentos fora do sistema. A API indica, por instalação, se a aplicação pode guardar documentos no telemóvel; se não indicar, a aplicação não guarda e só mostra os documentos com rede.
- Quando a revisão que o utilizador deve ver não tem PDF, a aplicação mostra os dados do documento e abre-o na página web do AGIR.

## Consequências para o funcionamento sem rede

| Operação | Conflito possível | Tratamento |
|---|---|---|
| Preencher um registo ou um passo | Nenhum enquanto está no telemóvel | Nos formulários que o motor suporta, fica guardado como rascunho; nos outros, a aplicação avisa que é preciso rede |
| Submeter (quando houver rede) | Outra pessoa executou o mesmo passo, a tarefa foi reatribuída ou o processo mudou | A página do AGIR recusa como no computador; a aplicação mostra o motivo e o estado atual |
| Criar e executar sem rede, com as regras na aplicação (objetivo) | Os mesmos, mais o risco de duplicar se o envio se repetir | Identificador gerado no telemóvel e recusa, com motivo, de operações sobre uma versão antiga |
| Ler um documento | Nenhum | Só nas instalações que o permitem. A cópia guardada fica marcada como desatualizada quando sai uma revisão nova; consultas e tomadas de conhecimento feitas sem rede são enviadas depois, com a hora real |

O AGIR não envia notificações para telemóveis. Até haver aviso imediato de tarefas novas, o backend deste trabalho pergunta periodicamente à API e é ele que envia as notificações.

## Ambiente de testes

Desenvolvimento e testes no ambiente de testes da IQA, acessível de fora da rede da empresa, com contas fictícias e workflows de referência. O backend deste trabalho fica num servidor da IQA. Não são usados dados de clientes.
