# Plano de Treinamento

## Treinamento de Linguagem

### Treinamento individual por tarefas

#### Python

Para o treinamento da equipe de MDS, a primeira iniciativa foi definir um [curso do Code Academy](https://www.codecademy.com/pt-BR/learn/python) para o treinamento da linguagem python. Este curso possui tarefas atômicas e desenvolvem conceitos importantes, com incrementos pequenos.

Dessa maneira foi criado um [repositório](https://github.com/Rapifire/python-git) onde a equipe efetuaria os commits de suas tarefas, cada um em sua branch (como [esta](https://github.com/Rapifire/python-git/tree/Renata)) para que toda a equipe pudesse acompanhar o progresso de cada integrante.

#### Django

Seguindo a mesma lógica, foi indicado o [tutorial oficial do Django](https://docs.djangoproject.com/pt-br/1.10/intro/tutorial01/) e também foi criado um [repositório](https://github.com/Treinamento-MDS/DjangoTuto/tree/master) para que os integrantes commitem seu progresso no decorrer dela, para que dessa forma o time pudesse acompanhar o desempenho e as necessidades de cada um integrante.

### Treinamento Presencial e em Conjunto

Cão realizadas todas as semanas, às terças-feiras e aos sábados, encontros com toda a equipe de GPP e MDS. Nesses encontros é oferecido suporte presencial a todo o grupo e também pequenos seminários a respeito das linguagens de programação e Dojos, para rotacionar o treinamento.

## Treinamento de Git e GCS

A maioria da equipe já possuía experiência prévia, pelo menos básica, de gerencia de configuração e mudanças através do git e Github, mas o objetivo é chegar em um nível de maturidade alto o suficiente para usar políticas de branches que maximizem o desenvolvimento. 

Dessa forma, serão redigidos manuais de utilização e workflows, para que todos sigam um padrão ao fazer modificações no código e que haja revisão efetiva das mudanças. Há planejado também a promoção de dojos de git avançado para o fortalecimento de conhecimentos referentes a squash de commits, boas práticas, rebases, entre outros, e uma situação típica de conflito e rebase será mostrada na primeira reunião de treinamento.

Além de gerencia de mudanças, irão ser aplicadas técnicas de GCS referentes a automatização de configuração de ambientes, tanto de desenvolvimento local, quanto de desenvolvimento em Homologação e em Produção, e para isso utilizaremos Vagrant, para orquestrar ambientes locais, Openbox, para levantar os ambientes virtualizados, Chef, para automatizar a configuração dos ambientes, e Digital Ocean, para ambientes de Homologação e produção. Isso requer que sejam criados manuais de utilização, e suporte presencial em nossas reuniões.

Um workflow preliminar se encontra [neste link](https://github.com/fga-gpp-mds/2016.2-Time09/wiki/Pol%C3%ADticas-de-Branchs) da wiki.

## Treinamento de Metodologia

Para forçar alguns aspectos de cada metodologia estudada por MDS, inicialmente serão estipulados papéis para que eles executem e entendam e, dessa forma, vivenciem o workflow de diversas perspectivas.

Inicialmente os seguintes papéis serão estipulados:

* Desenvolvedor (Todos);
* Designer de Testes e Testador;
* Designer;
* Atualizador;
* Especificador de Requisitos.


## Treinamento de Testes

Os testes iniciais serão feitos por GPP, até que se obtenha 20% de cobertura de uma quantidade considerável de código. Após essa marca ser atingida, será passado o desenvolvimento de testes para a equipe de MDS.

Para preparar MDS para fazer testes, serão passados material para estudo, direto dos tutoriais do django, e serão realizados dojos em horário de reunião.