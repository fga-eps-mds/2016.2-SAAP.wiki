# Planejamento

<p align = "justify" >Para manter o padrão que definimos na primeira release, iremos seguir o mesmo planejamento e estratégia de monitoramento e controle de qualidade do código descrito nesse [link](https://github.com/fga-gpp-mds/2016.2-SAAP/wiki/Plano-de-Gerenciamento-de-Qualidade)

# Monitoramento e controle

<p align = "justify" >Para o monitoramento das métricas de qualidades que definimos, a coleta é feita assim que um Merge Request é feito, se os critérios não forem alcançados, o Merge Request não é aceito, mesmo que a implementação esteja correta. Após correções, se houver tempo para o fim da sprint, é encorajado que sejam alcançadas as metas, além dos critérios de qualidade (e de aceitação).

## PR de validações da R1

<p align = "justify" >O primeiro PR a ser revisado foi de correções de algumas validações que vinham da Release 1. A nota foi de 2.1 GPA do code climate, fruto de várias duplicações e métodos com alta complexidade ciclomática. Não Temos imagens desse relatório, mas após a refatoração requisitada, a nota subiu até a meta, tendo somente duas duplicações.

![](http://i.imgur.com/Yj9aB1m.png)

## PR de grupo de contatos

<p align = "justify" >O PR referente a implementação dos grupos de contatos que serão usados para envio de malas diretas teve um Merge Request com GPA muito baixo devido a diversas duplicações de código.

![](http://i.imgur.com/XWkZke8.png)

<p align = "justify" >Esse Merge Request foi fechado e essa branch foi assimilada a outra, onde teve esses problemas solucionados.

# PRs semelhantes

<p align = "justify" >Algo similar ocorreu com os seguintes PRs:

![](http://i.imgur.com/IuDUBW9.png)

![](http://i.imgur.com/KVD315X.png)

# Refatorações

Para alcançar os critérios, diversas refatorações foram efetuadas:

![](http://i.imgur.com/7igS86m.png)
![](http://i.imgur.com/mCjXW1T.png)
![](http://i.imgur.com/xJaQrFS.png)
![](http://i.imgur.com/KIZeeuz.png)
![](http://i.imgur.com/KGD4TyP.png)








