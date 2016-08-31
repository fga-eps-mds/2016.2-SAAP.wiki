# Plano de Treinamento

## Treinamento de Linguagem

### Treinamento individual por tarefas

#### Python

A primeira iniciativa que ja foi tomada para o treinamento da linguagem python da equipe de MDS foi o de passar um [curso](https://www.codecademy.com/pt-BR/learn/python) do Code Academy para que eles façam todas as tarefas.

Essas tarefas são bem atômicas e desenvolvem conceitos importantes e com incrementos pequenos.

Dessa maneira criamos um [repositório](https://github.com/Rapifire/python-git) para que a equipe faça commits de suas tarefas, cada um em sua [branch](https://github.com/Rapifire/python-git/tree/Renata), para que possamos seguir o progresso de cada integrante.

#### Django

Seguindo a mesma lógica, indicamos o [tutorial oficial do Django](https://docs.djangoproject.com/pt-br/1.10/intro/tutorial01/) para que os integrantes commitem seu progresso em um [repositório](https://github.com/Treinamento-MDS/DjangoTuto/tree/master), e dessa forma possamos acompanhar o desempenho e necessidades de cada um.

### Treinamento Presencial e em Conjunto (Linguagens)

Teremos todas as semanas, aos sábados, encontros com toda a equipe de GPP e MDS. Nesses encontros iremos oferecer suporte presencial a todo o grupo. Além disso planejamos ministrar pequenos seminários a respeito das linguagens, e Dojos, para rotacionar o treinamento.

## Treinamento de git (GCS em geral)

A maioria da equipe já possui experiência, pelo menos básica, de como utilizar gerencia de configuração e mudanças através do git e github. Mas pretendemos chegar em um nível de maturidade suficiente para usar políticas de Branchs que maximizem o desenvolvimento.

Dessa forma, iremos redigir manuais de utilização, e workflows para que todos sigam um padrão ao fazer modificações no código, e para que haja revisão efetiva das mudanças.

Um workflow preliminar se encontra [nesse](https://github.com/fga-gpp-mds/2016.2-Time09/wiki/Pol%C3%ADticas-de-Branchs) link da wiki.

Para fixar a prática de utilização do git, uma situação típica de conflito e rebase será mostrada na primeira reunião de treinamento.

### Treinamento Presencial e em Conjunto (Git - GCS)

Assim como o treinamento em conjunto das linguagens, pretendemos promover Dojos de git mais avançado, fortalecendo conhecimentos referentes a squash de commits, boas práticas, rebases etc.

Além de gerencia de mudanças, pretendemos aplicar técnicas de GCS referentes a automatização de configuração de ambientes, tanto de desenvolvimento local, quanto de desenvolvimento em Homologação e em Produção.

Para isso utilizaremos Vagrant, para orquestrar ambientes locais, openbox para levantar os ambientes virtualizados, Cehf, para automatizar a configuração dos ambientes, e Digital Ocean para ambientes de Homologação e produção. Isso requere que façamos manuais de utilização, e suporte presencial em nossas reuniões.

## Treinamento de Metodologia

Para forçar alguns aspectos de cada metodologia estudada por MDS, inicialmente iremos estipular Papéis para que eles executem, e entendam, dessa forma, o workflow de diversas perspectivas.

Inicialmente pensamos em estipular os seguintes papéis:

* Desenvolvedor (Todos sempre serão)
* Designer de Testes e Tester (pensamos em colocar uma só pessoa para esse papel)
* Designer (arte, interação, views)
* Updater (algumas revisoes de mudanças e responsavel por passar informações para canais oficiais)
* Especificador de Requisitos

Fazer com que MDS rotacione nesses papéis, sempre forçando que cada um sempre tenha tarefas de sua áera irá forçar o exercício da metodologia.

## Treinamento de Testes

Os testes iniciais serão feitos por GPP, até que se obtenha 20% de cobertura de uma boa porção de código. Após essa marca, iremos passar o desenvolvimento de testes para a equipe de MDS.

Para preparar MDS para fazer testes, realizaremos dojos em horário de reunião, aos sábados. Também passaremos material para estudo, direto dos tutoriais do django.