# myAGIR: acompanhamento do TFC

Trabalho Final de Curso 2026/2027 · Licenciatura em Engenharia Informática · Universidade Lusófona (DEISI)

| | |
|---|---|
| **Autor** | Miguel Pereira Pinto Lopes (a22404033) |
| **Orientador** | Prof. Martijn Kuipers |
| **Entidade externa** | IQA |
| **Título** | App móvel do AGIR, com funcionamento offline |

O myAGIR é a aplicação móvel do AGIR, a plataforma de gestão da qualidade da IQA, para quem trabalha longe do computador: as tarefas, os processos e os documentos à mão no telemóvel, também sem rede.

## Para que serve este repositório

É o repositório público do trabalho. Tem tudo o que mostra o seu progresso e pode ser divulgado: as tarefas e o quadro do trabalho, o registo semanal de atividades, o histórico dos commits do código, o planeamento, a integração com o AGIR em termos funcionais e os relatórios de cada entrega.

O código da aplicação e do backend não está aqui. Pertence à IQA e fica num repositório privado, como define o acordo entre a IQA e a Universidade Lusófona (a adenda ao protocolo, em anexo no relatório).

## Como surgiu este repositório

Este repositório foi criado a 12/12/2026. Até aí, todo o trabalho (código, relatório, documentação e tarefas) estava num só repositório, privado, que o orientador acompanha. A adenda ao protocolo entre a IQA e a Universidade Lusófona, assinada a 02/12/2026, veio definir que o código pertence à IQA e não é partilhado. Por isso, quando a coordenação pediu os repositórios na organização do DEISI, criei este repositório com tudo o que pode ser público e copiei para cá o histórico do trabalho, com as datas originais:

- as tarefas (issues), com os mesmos números e, no fim de cada uma, as datas em que foi criada e fechada;
- o registo semanal de atividades, escrito ao longo do trabalho;
- a lista dos commits do código, com as datas.

O trabalho foi feito ao longo do semestre; a 12/12 mudou só o sítio onde é mostrado. O orientador, Prof. Martijn Kuipers, tem acesso ao repositório original e acompanhou o trabalho em reuniões regulares (19/10, 02/11, 17/11 e 03/12/2026), pelo que pode confirmar este histórico.

## Ligações

| | |
|---|---|
| Página do projeto | https://migueelopess.github.io/myagir-landing-page/ |
| Backend (verificação) | https://tfc.myagir.pt/api/health |
| Vídeo da 1.ª entrega | https://youtu.be/znitLyfINGU |

## Conteúdo

| Ficheiro | O que tem |
|---|---|
| [`registo-atividades.md`](registo-atividades.md) | O que foi feito em cada semana, atualizado todas as semanas |
| [`historico-commits.md`](historico-commits.md) | Todos os commits do repositório do código: data, título e partes do projeto |
| [`planeamento.md`](planeamento.md) | O planeamento inicial, com que o progresso é comparado |
| [`integracao-agir.md`](integracao-agir.md) | Como a aplicação se liga ao AGIR e o que fica pedido à IQA, em termos funcionais |
| `relatorios/` | O relatório de cada entrega, em PDF, depois de revisto pela IQA |

Os números entre parênteses nos documentos (por exemplo, #24) são as tarefas do trabalho.

## Tarefas e quadro

As tarefas estão nas [issues](https://github.com/migueelopess/myagir-tfc/issues) deste repositório e no [quadro do trabalho](https://github.com/users/migueelopess/projects/2), com etiquetas, uma milestone por entrega e um prazo na primeira linha de cada uma. Cada reunião com o orientador tem uma issue, com os temas a levar e as notas do que foi dito. As issues até 12/12/2026 foram copiadas do repositório do código, com os mesmos números; a partir daí são criadas aqui.

## Instalação e uso

Nesta fase ainda não há uma versão da aplicação para instalar: a 1.ª entrega mostra o ambiente configurado e os primeiros resultados. O que já se pode usar:

- o backend, publicado num servidor da IQA: abrir https://tfc.myagir.pt/api/health no browser, que responde "Olá Mundo";
- a página do projeto, com os mockups dos ecrãs: https://migueelopess.github.io/myagir-landing-page/

O instalável para Android (APK) e as instruções para o instalar e usar ficam para a 2.ª entrega (tarefas #11 e #21).

## Entregas

| Entrega | Data | Estado |
|---|---|---|
| 1.ª entrega intercalar | 13/12/2026 | Em curso |
| 2.ª entrega intercalar | 28/03/2027 | — |
| Entrega final | 28/05/2027 | — |

## Dados

O trabalho usa apenas o ambiente de testes da IQA, com contas e dados fictícios. Nunca são usados dados de clientes.
