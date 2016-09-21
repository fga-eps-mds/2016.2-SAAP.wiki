# Primeiro Merge Request

Seguindo o Plano de Gerenciamento de Qualidade, Merge requests só são aceitos de passam nos critérios de aceitação estabelecidos. Além disso, é estimulada a correção do código até que se alcancem as metas de qualidade do Plano.

No primeiro Merge request o estatus foi o seguinte:

![pr-status](http://i.imgur.com/9itz7wr.png)
Status do Merge Request mostrando que a build está passando na integração contínua, mas tem 8 issues relacionadas a duplicação de código e complexidade ciclomática.

![arquivo-nota](http://i.imgur.com/udvRDFQ.png)
Todos os problemas estão presentes no arquivo views.py do app autenticacao.

![nota-geral](http://i.imgur.com/obBUh04.png)
A nota geral coleta foi bem abaixo do critério de aceitação, assim como a nota individual do arquivo que possui as issues. Dessa maneira o Merge Request foi recusado até que MDS resolvesse esses problemas.


## Correções e Revisão

Após correções, o status do Merge Request foi o seguinte:

![nota-geral](http://i.imgur.com/bQYXffQ.png)

A nota geral subiu para a nota máxima, superando o critério de aceitação e chegando na meta.

![nota-arquivo](http://i.imgur.com/O0m1zVv.png)
O mesmo aconteceu para a nota individual do arquivo autenticacao/views.py

# Merge Requests Ticket

Todos os Merge Requests do caso de uso de Enviar Ticket foram aceitos já com nota geral máxima. 

![ticket-nota](http://i.imgur.com/VaOZ69M.png)

O mesmo para nota individual de arquivos, considerando duplicação e complexidade ciclomática.

![ticket-nota](http://i.imgur.com/Nm15qNr.png)

# Merge Reuests de Manter Contato

O primeiro Merge Request desse caso de uso alcançou a meta.

![contato-nota](http://i.imgur.com/TOlWoRX.png)

Mas MDS ainda seguiu resolvendo as issues para alcançar a meta.

![issues-nota](http://i.imgur.com/nhfISKF.png)

# Cobertura Final

![cob-fin](http://i.imgur.com/Gog3fil.png)
