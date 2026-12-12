# Planeamento até à 1.ª entrega intercalar

Versão 1, de 28 de setembro de 2026. Cobre o período entre a atribuição do tema (24/09/2026) e a 1.ª entrega intercalar (13/12/2026).

O relatório é enviado ao orientador a 04/12/2026. O regulamento exige pelo menos uma semana de antecedência em relação à data de entrega, e a data-limite real (06/12) cai num domingo.

Cada tarefa corresponde a uma issue deste repositório, indicada entre parênteses. O acompanhamento diário faz-se no quadro do GitHub Projects. Este documento é a referência com que o progresso vai ser comparado na entrega seguinte.

## Abordagem

Até dezembro a prioridade é o relatório. A 1.ª entrega avalia sobretudo a pertinência do tema, a engenharia da solução e o planeamento, e o código serve para mostrar que a arquitetura e o ambiente de desenvolvimento existem. Por isso o relatório e o código avançam em paralelo, mas o código fica limitado a:

- um teste técnico curto (spike) no fim de outubro, para confirmar cedo que a tecnologia escolhida permite guardar dados no telemóvel sem rede, que é o maior risco do projeto;
- um esqueleto que funcione de ponta a ponta (login e um primeiro ecrã) contra um simulador da API do AGIR, alojado fora do computador pessoal.

A sincronização, a deteção de conflitos e as notificações ficam para o período entre dezembro e março.

## Cronograma

```mermaid
gantt
    title Planeamento até à 1.ª entrega intercalar
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section Gestão
    GitHub Projects e planeamento (#1, #3)        :        g1, 2026-09-28, 2026-10-04
    Reunião com o orientador (#4)                 :        g2, 2026-10-12, 2026-10-18
    Levantamento da API do AGIR (#5)              :        g3, 2026-10-12, 2026-10-18
    Casos de uso fixados (#9)                     :milestone, g4, 2026-10-25, 0d

    section Relatório
    Esqueleto do relatório (#2)                   :        r1, 2026-10-05, 2026-10-11
    Cap. 1 e 2: problema e viabilidade (#6, #7)   :        r2, 2026-10-12, 2026-10-18
    Cap. 3: benchmarking (#8)                     :        r3, 2026-10-19, 2026-10-25
    Cap. 4.1: requisitos (#12)                    :        r4, 2026-10-26, 2026-11-01
    Cap. 4.2: modelos e rastreio (#13)            :        r5, 2026-11-02, 2026-11-08
    Cap. 5: solução proposta (#16)                :        r6, 2026-11-09, 2026-11-15
    Tecnologias, ambientes e método (#20)         :        r7, 2026-11-16, 2026-11-22
    Resumo, abstract e inquérito de IA (#23)      :        r8, 2026-11-23, 2026-11-29
    Revisão final (#24)                           :        r9, 2026-11-30, 2026-12-04

    section Desenvolvimento
    Spike: registo offline (#10)                  :        d1, 2026-10-19, 2026-10-25
    Spike: APK na cloud (#11)                     :        d2, 2026-10-26, 2026-11-01
    Estrutura do backend (#14)                    :        d3, 2026-11-02, 2026-11-08
    Simulador da API do AGIR (#15)                :        d4, 2026-11-02, 2026-11-08
    Login (#17)                                   :        d5, 2026-11-09, 2026-11-15
    Tarefas com rede (#18)                        :        d6, 2026-11-16, 2026-11-22
    Backend alojado e APK automático (#19)        :        d7, 2026-11-16, 2026-11-22
    Instruções em docs/ (#21)                     :        d8, 2026-11-23, 2026-11-29
    Vídeo da entrega (#22)                        :        d9, 2026-11-23, 2026-11-29

    section Entrega
    Envio ao orientador                           :milestone, e1, 2026-12-04, 0d
    Submissão na plataforma (#25)                 :        e2, 2026-12-07, 2026-12-13
```

## Semana a semana

| Semana | Datas | Relatório | Desenvolvimento e gestão |
|---|---|---|---|
| 0 | 28/09 a 04/10 | | GitHub Projects, milestones e labels (#1); este planeamento (#3) |
| 1 | 05/10 a 11/10 | Esqueleto do relatório a partir do modelo do Moodle (#2) | |
| 2 | 12/10 a 18/10 | Capítulos 1 e 2 (#6, #7) | Reunião com o orientador (#4); levantamento da API do AGIR (#5) |
| 3 | 19/10 a 25/10 | Capítulo 3, benchmarking (#8) | Spike de registo offline (#10); casos de uso fixados até 25/10 (#9) |
| 4 | 26/10 a 01/11 | Capítulo 4.1, requisitos (#12) | Spike do APK e confirmação da stack (#11) |
| 5 | 02/11 a 08/11 | Capítulo 4.2, modelos e matriz de rastreio (#13) | Estrutura do backend (#14); simulador da API do AGIR (#15) |
| 6 | 09/11 a 15/11 | Capítulo 5, solução proposta (#16) | Login (#17) |
| 7 | 16/11 a 22/11 | Tecnologias, ambientes, método e planeamento (#20) | Tarefas com rede (#18); backend alojado e APK automático (#19) |
| 8 | 23/11 a 29/11 | Resumo, abstract, bibliografia, glossário, inquérito de IA (#23) | Instruções de instalação (#21); vídeo (#22) |
| 9 | 30/11 a 06/12 | Revisão final e envio ao orientador a 04/12 (#24) | |
| 10 | 07/12 a 13/12 | Correções do orientador | Submissão na plataforma até 13/12 (#25) |

## Pontos de controlo

Em cada uma destas datas verifico se o trabalho está onde devia. Se não estiver, aplico a medida indicada e registo o desvio.

| Data | O que tem de estar feito | Se não estiver |
|---|---|---|
| 04/10 | Repositório, gestão do projeto e planeamento | Resolver antes de avançar para o relatório |
| 18/10 | Reunião com o orientador e levantamento da API | Tudo o que vem a seguir depende disto; reagendar de imediato |
| 25/10 | Casos de uso fixados | Os requisitos não podem avançar; decidir com a informação disponível |
| 01/11 | Spike concluído; capítulos 1 a 3 em rascunho | Reduzir o spike ou reforçar horas nessa semana |
| 15/11 | Capítulo 4 pelo menos a meio | Reduzir o código de dezembro ao ambiente e a um ecrã |
| 29/11 | Esqueleto a correr fora do computador pessoal; vídeo gravado | Fechar primeiro o relatório; o código fica no ponto em que estiver |

## Se for preciso cortar

Por esta ordem:

1. O primeiro caso de uso fica só com leitura, sem ações (#18).
2. Os mockups ficam estáticos em vez de interativos (#16).
3. O backend é alojado numa cloud gratuita, se a infraestrutura do DEISI ainda não estiver disponível (#19).

Não se cortam os capítulos 1 a 5, o planeamento, o inquérito de IA, o vídeo nem o envio ao orientador a 04/12.

## Riscos principais

| Risco | Efeito | Mitigação |
|---|---|---|
| A API do AGIR não tem os endpoints de tarefas | O caso de uso das tarefas não liga ao AGIR real | Simulador da API desde a semana 5; decisão até 25/10 (#9) |
| Pouco tempo disponível (cerca de 7 horas por semana) | Atrasos acumulados | Pontos de controlo acima; ordem de cortes definida |
| O funcionamento offline revelar-se mais difícil do que o previsto | O principal diferencial do projeto fica em risco | Spike no fim de outubro, antes de desenhar a solução |
| Distribuição em iOS exige conta Apple Developer | Sem instalável para iPhone | Confirmar com a IQA (#5) e com o orientador (#4); o APK garante a entrega |

## Alterações a este planeamento

As alterações ficam registadas aqui, com a data e o motivo, para que na próxima entrega se possa comparar o previsto com o realizado.

| Data | Alteração | Motivo |
|---|---|---|
| 28/09/2026 | Versão inicial | |
| 30/10/2026 | Casos de uso fixados com a app híbrida (#9) | Precisava das respostas da IQA sobre a API |
| 05/11/2026 | O motor que executa as regras dos formulários no telemóvel passa a ser o núcleo do trabalho; segundo protótipo (#32) em vez do esqueleto de ponta a ponta | Todos os workflows dos clientes têm regras próprias, escritas para a página web |
| 04/11/2026 | Simulador da API (#15) adiado para dezembro | A IQA já tem as primeiras operações da API reais |
| 11/11/2026 | Mockups (#30) passam para a semana de 16 a 22/11 | Desenham-se melhor depois de o capítulo 5 fixar a arquitetura |
| 18/11/2026 | Inquérito feito aos colaboradores da IQA (#27); relatório ao orientador a 29/11 (#24); vídeo e apresentação a 02/12 (#22, #36) | Pedidos do orientador na reunião de 17/11 |
| 24/11/2026 | Backend, login e lista de tarefas (#14, #17, #18, #19) passam para dezembro; nova versão do planeamento, abaixo | Ponto de controlo de 29/11: o relatório primeiro |

# Planeamento até à 2.ª entrega intercalar

Versão 2, de 24 de novembro de 2026. Cobre o período entre a 1.ª entrega (13/12/2026) e a 2.ª (28/03/2027), em que o desenvolvimento tem de estar concluído. Esforço estimado: cerca de 120 horas, perto de 7 horas por semana. É também a Tabela 7.1 do relatório.

| Unidade de trabalho | Casos de uso e user stories | Horas | Quando |
|---|---|---|---|
| Correções e submissão da 1.ª entrega | — | 6 | 1.ª quinzena de dezembro |
| Backend: estrutura, sessões, login pela API e alojamento | UC01, UC02; US01, US15 | 14 | Dezembro |
| Motor, fase 2: resultado do passo, consultas ao processo, tabelas, listas | UC06, UC07; US06, US07 | 24 | 2.ª quinzena de dezembro a 1.ª de fevereiro |
| Hoje e consultar um processo, com dados reais | UC03, UC05; US02, US11 | 10 | 1.ª quinzena de janeiro |
| Executar um passo e criar um registo, com submissão à API | UC06, UC07; US04, US05, US10 | 14 | 2.ª quinzena de janeiro a 1.ª de fevereiro |
| Trabalho sem rede: envios pendentes, repetições e conflitos | UC08; US08, US12 | 14 | Fevereiro |
| Página do AGIR como recurso, em modo app | UC09; US14 | 4 | 2.ª quinzena de fevereiro |
| Avisos de tarefas novas | UC04; US03 | 6 | 1.ª quinzena de março |
| Documentos (primeiro corte) | UC11; US13 | 8 | 1.ª quinzena de março |
| Testes automáticos e de equivalência do motor; tablets | Todos; RNF-11 | 10 | 2.ª quinzena de janeiro a 1.ª de março |
| Piloto com colaboradores da IQA, relatório e vídeo | — | 10 | Março |

Depende da IQA: a operação que entrega o script e o formulário de cada workflow (início de dezembro), as operações para criar um processo e executar uma tarefa com o resultado das regras, e o servidor do backend. Se alguma se atrasar, avança-se contra o simulador. Ordem de cortes: documentos, avisos de tarefas novas; os códigos QR só entram se sobrar tempo.
