# Roteiro da apresentação — Defesa do TCC 2

Tempo total estimado: cerca de 20 minutos (por volta de 140 palavras por minuto).
Os tempos de cada slide são uma referência; o que está em **negrito** é o que vale a pena enfatizar.

---

## Slide 1 — Capa (≈ 30 s)

Boa tarde a todos. Meu nome é Guilherme Vilela e vou apresentar o meu Trabalho de Conclusão de Curso, intitulado **"Cobertura de Testes e Manutenibilidade: Ampliação dos Testes Automatizados do Agromart Web"**, orientado pelo professor André Lanna.

Em uma frase: o Agromart Web praticamente não tinha testes automatizados, e o objetivo deste trabalho foi ampliar essa cobertura de forma planejada e medida, para que o sistema possa ser mantido e evoluído com mais segurança.

---

## Slide 2 — Contexto (≈ 1 min 15 s)

Para entender o projeto, começo pelo contexto. A agricultura familiar tem um peso grande no Brasil: segundo o Censo Agropecuário de 2017, ela reúne **77% dos estabelecimentos agropecuários** do país e **67% do pessoal ocupado** no setor.

Um dos modelos que apoiam esses produtores é a **Comunidade que Sustenta a Agricultura, a CSA**. Nela, os consumidores, chamados de coagricultores, pagam uma **cota fixa** e recebem **cestas semanais**, cuja quantidade varia com o clima e a safra. Com isso, o agricultor tem uma renda mais previsível e divide os riscos da produção com a comunidade, que também participa da gestão: as decisões sobre os alimentos, a sazonalidade e o valor das cotas são tomadas em assembleias.

O **Agromart** é um software livre para a gestão dessas CSAs. Ele nasceu em um hackathon da FCTE durante a pandemia e, desde então, foi evoluído por vários TCCs. O ponto importante aqui é que **cada um desses trabalhos seguiu regras próprias**, sem um critério comum de qualidade. E é justamente desse histórico que vem o problema que eu vou mostrar agora.

---

## Slide 3 — Problema (≈ 1 min 15 s)

Escolhi o repositório da aplicação web, o *interface-web*, por três motivos: é a aplicação usada na gestão da CSA, tinha cobertura próxima de zero e um tamanho compatível com o prazo do trabalho. Analisei esse repositório com o **SonarQube Cloud**, que antes se chamava SonarCloud e que eu vou chamar só de SonarQube, em junho de 2026. Essa análise é a linha de base do trabalho.

O resultado principal foi este: **0,5% de cobertura de testes**. Das 2.186 linhas que poderiam ser testadas, apenas 14 eram executadas por algum teste. E das 1.116 condições, apenas uma.

Na prática, isso significa que **quase todo o código podia ser alterado sem que nenhum teste apontasse uma regressão**. Em um projeto que passa de mão em mão a cada TCC, isso é um risco grande.

O portão de qualidade do SonarQube também estava **reprovado em duas de seis condições**: a cobertura do código novo, de 0,3%, e os pontos sensíveis de segurança não revisados. Se perguntarem por que 0,3% e não 0,5%: o 0,3% é só do código novo, o 0,5% é do código todo.

Vale notar que as outras métricas estavam em boa situação: o projeto tinha nota A de manutenibilidade, 30 más práticas de código e uma dívida técnica de apenas 0,2%. Por isso, **o foco do trabalho é a cobertura de testes**, que era claramente o ponto crítico.

---

## Slide 4 — Objetivos (≈ 1 min)

A partir desse diagnóstico, o objetivo geral do trabalho é **aumentar a qualidade do código do Agromart Web por meio de testes unitários**, priorizados a partir da análise, elevando a cobertura até um nível suficiente para apoiar a manutenção e a evolução com menor risco.

Para isso, defini cinco objetivos específicos: analisar o código e identificar os principais problemas de manutenibilidade; identificar as unidades mais relevantes e definir a ordem em que seriam testadas; ampliar a cobertura dessas unidades; avaliar o efeito dessa ampliação; e, por fim, documentar orientações de teste para quem for contribuir depois.

Como vou mostrar mais adiante, **cada um desses objetivos virou uma ação da solução**.

---

## Slide 5 — Fundamentação teórica (≈ 1 min 30 s)

A fundamentação teórica se apoia em quatro ideias.

A primeira é a **ISO/IEC 25010**, que define as características de qualidade de um produto de software. Dentro da manutenibilidade, o foco deste trabalho é a **testabilidade**, ou seja, o quanto o código pode ser verificado por testes. E a cobertura de testes é a medida usada para acompanhá-la.

A segunda é a própria **cobertura de testes**: a proporção de linhas e condições exercitadas pelos testes. O portão de qualidade padrão do SonarQube, o *Sonar way*, exige 80% de cobertura no código novo. Como aqui o problema era uma dívida acumulada no código existente, **adotei os 80% como meta para o código todo**.

A terceira vem do livro do Michael Feathers: para ele, **código legado é simplesmente código sem testes**. E ele propõe os **testes de caracterização**, que registram o que o código de fato faz, e não o que ele deveria fazer. Isso foi importante porque o Agromart não tem uma especificação formal.

A quarta é a **análise estática**, que examina todo o código sem executá-lo. Ela é útil, mas não verifica o comportamento do programa: por isso, ela complementa os testes, e não os substitui.

---

## Slide 6 — Como o SonarQube calcula a cobertura (≈ 1 min)

Como toda a medição do trabalho passa pelo SonarQube, vale mostrar como ele calcula a cobertura. Segundo a documentação da ferramenta, a cobertura é **a soma das linhas e condições cobertas, dividida pela soma das linhas e condições a cobrir**.

Um detalhe: as condições a cobrir já contam separadamente os resultados verdadeiro e falso de cada condição.

Para dar um exemplo concreto, na linha de base: 14 linhas mais 1 condição cobertas, divididas por 2.186 linhas mais 1.116 condições, dá os 0,5% que eu mostrei.

Essa fórmula tem uma consequência prática que usei na priorização: **o que falta cobrir em cada arquivo é a soma de linhas e condições não cobertas**. Esse é o tamanho do trabalho em cada um.

---

## Slide 7 — Metodologia (≈ 1 min)

Sobre a metodologia: seguindo a classificação do Wazlawick, a pesquisa é **exploratória**, porque o código do Agromart nunca tinha sido analisado quanto à qualidade e à testabilidade. Ela não é experimental, porque não há grupos de controle, variáveis manipuladas nem comparação estatística. Ela é organizada em **ciclos de diagnóstico e intervenção**: em cada ciclo, eu escrevo testes, meço o efeito no SonarQube e uso esse resultado para orientar o ciclo seguinte.

Como parte do objeto de estudo é o funcionamento de uma ferramenta de mercado, também recorri à literatura cinza, como a documentação do SonarQube, sempre como complemento à literatura acadêmica.

As ferramentas usadas estão na tabela: o **SonarQube Cloud** para a linha de base e o acompanhamento das métricas; o **Jest** para executar os testes e coletar a cobertura; o **Vue Test Utils** para montar componentes e páginas em um navegador simulado; o **GitHub Actions** para rodar tudo a cada pull request; e o Git e o GitHub para versionamento e revisão.

---

## Slide 8 — Onde a proposta entra na arquitetura (≈ 1 min 30 s)

Este slide mostra onde o trabalho se encaixa na arquitetura do Agromart Web.

À esquerda está a aplicação, organizada em **três camadas**: as páginas, que são as telas completas; os componentes e layouts, que são partes reutilizáveis da interface; e a lógica em JavaScript, com as rotas, o gerenciamento de estado e a comunicação com a API. Os dados vêm da API do Agromart, feita em Strapi, que fica em outro repositório e está **fora do escopo** do trabalho.

À direita está a suíte de testes que eu construí. Ela **espelha as camadas da aplicação**: um grupo de testes para cada camada. E, como os testes não dependem da API real, as chamadas a ela são substituídas por simulações.

Embaixo está o fluxo do GitHub Actions. O repositório já tinha a instalação e o build. **Eu acrescentei o lint, a execução dos testes com cobertura e a análise no SonarQube**, que aparecem em destaque. O Jest gera o relatório de cobertura, o SonarQube importa esse relatório, e o resultado aparece no próprio pull request.

---

## Slide 9 — Solução: cinco ações (≈ 1 min)

A solução foi organizada em **cinco ações**, uma para cada objetivo específico.

Primeiro, a **análise inicial**, que estabeleceu a linha de base. Segundo, o **mapeamento e a priorização** das unidades, que definiu a ordem dos arquivos. Terceiro e quarto, a **implementação dos testes** e o **acompanhamento das métricas**, que se repetem em três ciclos, um para cada grupo de unidades. E, por último, a **documentação** para contribuições futuras.

Cada ciclo terminou em um pull request próprio, analisado pelo SonarQube antes de seguir para o próximo grupo. Isso permitiu medir o efeito de cada etapa separadamente.

---

## Slide 10 — Mapeamento e priorização (≈ 1 min 30 s)

Para decidir a ordem, somei as linhas e condições não cobertas de cada arquivo. No total, eram **3.287 elementos** a cobrir.

Se eu ordenasse os arquivos só por esse número, as **páginas** viriam primeiro, porque concentravam quase metade do que faltava: **1.576 elementos, ou 48%**. Mas elas também são as mais difíceis de testar, porque dependem ao mesmo tempo do estado da aplicação, das rotas e da API.

Por isso, organizei os arquivos em três grupos, por camada, **das mais isoladas para as mais dependentes**. O Grupo 1, a lógica em JavaScript, com 846 elementos: são testes mais simples, e as simulações criadas ali seriam reaproveitadas depois. O Grupo 2, os componentes, com 865 elementos, começando pelos formulários, que tinham mais condições não cobertas. E, por último, o Grupo 3, as páginas.

Dentro de cada grupo, os arquivos seguiram do maior para o menor total.

---

## Slide 11 — Resultados: evolução da cobertura (≈ 1 min 30 s)

Aqui está o resultado principal: em três ciclos, **a cobertura passou de 0,5% para 88,0%**, acima da meta de 80%, que é a linha tracejada no gráfico.

O Grupo 1 levou a cobertura para 19,3%; o Grupo 2, para 36,5%; e o Grupo 3, das páginas, deu o maior salto, chegando a 88%, justamente porque as páginas concentravam quase metade do código não coberto.

Na tabela ao lado está a evolução da suíte: ela passou de **1 teste para 463**. Ao final, a cobertura de linhas ficou em 87,4% e a de condições em 89,6%. Esses valores vêm das análises dos pull requests de cada grupo no SonarQube e se referem ao **código completo do repositório**, e não só ao código alterado em cada pull request. É isso que permite comparar os ciclos entre si e com a linha de base.

---

## Slide 12 — O total a cobrir mudou sem o código mudar (≈ 1 min 15 s)

Durante o acompanhamento, encontrei um ponto que precisei investigar. O total de elementos a cobrir **caiu de 3.302 para 2.565**, mesmo sem nenhuma alteração no código da aplicação.

Para entender a causa, **comparei os relatórios de cobertura do Jest de dois ciclos, arquivo por arquivo**. Só os componentes carregados pelos novos testes tinham mudado de contagem: o **formulário de cestas, por exemplo, passou de 102 para 52 linhas e de 79 para 28 condições** ao ser carregado no Grupo 2, enquanto os arquivos ainda não testados mantiveram a contagem anterior. Ou seja, o Jest conta os arquivos **.vue** de outra forma a partir do momento em que algum teste os carrega. Os arquivos JavaScript mantiveram a mesma contagem em todos os ciclos.

A consequência é que parte do aumento percentual dos ciclos veio da **redução do denominador**, e não só de novos trechos cobertos. Por isso, olhei também os números absolutos: as linhas cobertas foram de 14 para 516, 803 e 1.562.

Para ter uma comparação justa, recalculei a cobertura de cada ciclo sobre o total final, que é a coluna da direita. Com isso, os ciclos intermediários **estavam subestimados em até cerca de 6 pontos**, no Grupo 1. Mas o **valor final de 88% não muda**, porque no último ciclo todos os arquivos já são contados da mesma forma.

---

## Slide 13 — Testes de caracterização (≈ 1 min 30 s)

Os testes também produziram resultados que o percentual de cobertura não mostra. Seguindo a abordagem do Feathers, **32 testes de caracterização** registraram comportamentos que divergem do esperado.

São **13 defeitos**, como um token rejeitado pelo servidor que não encerra a sessão do usuário. São **16 funcionalidades simuladas ou incompletas**, como salvar o perfil, a senha ou a loja, que mostram uma mensagem de sucesso sem enviar nada para a API. E são **3 comportamentos a confirmar**, que podem ser decisões de projeto, como uma rota inexistente levar ao login em vez de uma página de erro.

O achado mais grave é o da **página de cestas**. A API entrega os dados em um formato achatado, mas a página ainda lê o formato antigo. Com dados reais, o usuário não vê as cestas cadastradas, nem o aviso de lista vazia.

Nenhum desses comportamentos foi corrigido no trabalho. Eles ficaram registrados nos testes, de modo que **a correção futura faça o teste falhar e seja uma mudança consciente**.

---

## Slide 14 — Documentação (≈ 1 min)

A última ação foi a documentação, para que esse ganho de cobertura não se perca nas próximas contribuições.

Criei um guia de testes no próprio repositório, o arquivo **docs/TESTES.md**, referenciado no README. Ele explica como executar os testes localmente e no GitHub Actions, como a pasta de testes está organizada, as funções auxiliares que criei, exemplos para cada camada, boas práticas de simulação da API e como tratar os testes de caracterização.

O guia também define **critérios mínimos para aceitar um pull request**: incluir testes para o comportamento novo ou alterado, passar em toda a suíte e atingir pelo menos 80% de cobertura no código novo, que é a condição do portão de qualidade padrão do SonarQube.

---

## Slide 15 — Discussão (≈ 1 min 30 s)

Alguns pontos de discussão sobre esses números.

Primeiro, **a ordem dos grupos se pagou**: as simulações da API e as funções de montagem construídas nos dois primeiros ciclos foram reaproveitadas nos testes das páginas. Começar pelas páginas exigiria construir toda essa base de uma só vez.

Segundo, sobre os **12% que ficaram sem cobertura**: são 226 linhas e 81 condições, concentradas principalmente em código que não é usado pela aplicação e em tratamentos de erro que o comportamento atual não permite alcançar. Testar esses trechos aumentaria o número sem aumentar a confiança na aplicação.

Terceiro, **as outras métricas do Sonar não mudaram**, porque o código da aplicação não foi alterado. O efeito do trabalho está na testabilidade: o código não mudou, mas agora pode ser mudado com segurança. Isso quer dizer que o quarto objetivo, avaliar o efeito sobre a manutenibilidade, foi respondido **só de forma qualitativa**, e essa é uma limitação do trabalho. Medir esse efeito em números exigiria acompanhar as próximas alterações no código.

E, por fim, as **ameaças à validade**, organizadas segundo o Wohlin. De **construção**: o denominador que mudou entre os ciclos e as pequenas diferenças de contagem entre o Jest e o SonarQube. **Interna**: os testes e o comportamento esperado foram definidos por mim, já que não havia especificação formal, e os valores vêm de pull requests ainda não integrados. **Externa**: é um único repositório, pequeno, então os resultados não se generalizam para o aplicativo móvel, a API ou outros projetos. Além disso, os testes são apenas de unidade e de componente, com a API simulada.

---

## Slide 16 — Conclusão e trabalhos futuros (≈ 1 min 15 s)

Para concluir: o objetivo do trabalho foi alcançado. A cobertura chegou a **88%**, acima da meta de 80%, com **463 testes automatizados**, e os testes de caracterização deixaram **32 comportamentos divergentes documentados**.

A principal contribuição é deixar o **Agromart Web em condições de ser alterado com segurança**: o código existente está coberto por testes, os defeitos conhecidos estão registrados, e o guia define critérios para que novas contribuições mantenham esse nível.

Como trabalhos futuros, proponho: corrigir os defeitos registrados, começando pela página de cestas; adicionar testes de integração com a API real e testes de ponta a ponta; tornar o portão de qualidade obrigatório para novos pull requests; e estender essa abordagem para o aplicativo móvel e a API do Agromart.

---

## Slide 17 — Encerramento (≈ 15 s)

Com isso, encerro a apresentação. Muito obrigado pela atenção. Fico à disposição para as perguntas da banca.
