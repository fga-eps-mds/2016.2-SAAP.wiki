# Planejamento

Assim como as métricas de qualidade, o planejamento para o controle e monitoramento da cobertura foi definido no [Plano de Qualidade](https://github.com/fga-gpp-mds/2016.2-SAAP/wiki/Plano-de-Gerenciamento-de-Qualidade) da Release 1.

# Monitoramento

Além de rodar os testes, nossa integração contínua também verifica a cobertura em todos os commits. Na imagem a baixo é possível ver o comando `pytest --cov` que roda os testes e extrai a cobertura.

![](http://i.imgur.com/78GMhY5.png)

Nosso histórico de builds do codeship fica sempre disponível para a equipe. A imagem mostra o histórico disponível no codeship.

![](http://i.imgur.com/i7VmKE5.png)

A cobertura de testes final do código foi de 95%.

![](http://i.imgur.com/R7ugmzz.png)