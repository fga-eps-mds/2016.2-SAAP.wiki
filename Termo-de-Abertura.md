# 1. Introdução

No contexto das disciplinas de Metodologias de Desenvolvimento de Software e de Gestão de Portfólios e Projetos, juntamente com o programa de modernização do Legislativo Brasileiro (Interlegis), esse documento formaliza o início do projeto de adaptação do Sistema de Apoio a Atividade Parlamentar (SAAP) de modo que atribua responsabilidades, descreva os requisitos iniciais, principais entregas, premissas e restrições.

# 2. Descrição do Projeto

O projeto consiste, inicialmente, em migrar uma aplicação existente para outro framework de desenvolvimento web (atualmente em python/zope será migrado para python/django). Após migração para um framework que facilita manutenibilidade e evolução, o projeto irá seguir para desenvolvimento de novas funcionalidades. 

O objetivo do SAAP - Sistema de Apoio a Atividade Parlamentar é prover um conjunto de funcionalidades integradas que permite a otimização das tarefas relativas à atividade parlamentar. Isso envolve principalmente o gerenciamento das interações de parlamentares com pessoas, grupos e organizações, nas diversas Casas Legislativas do país, além de prover serviços de escritório como emissão de mala direta, para correspondências, cadastro de demandas, acompanhamento de projetos, entre outros.

# 3. Propósito e justificativa do Projeto

O Sistema de Apoio à Atividade Parlamentar é um software que integra funcionalidades diversas, tais como serviços de mala direta, gerenciador de tarefas, grupos e organizações das casas legislativas do país. Atualmente esse software é mantido em python/zope, entretanto o Interlegis especializou-se em desenvolvimento com python/django. Esta diferença fez com que as despesas, tanto por tempo ou dinheiro, fossem demasiadamente grandes para que os Desenvolvedores pudessem realizar a manutenção.

# 4. Restrições do Projeto

* Deve ter seu código final em python com framework web Django;
* O sistema deve funcionar no Sistema Operacional Ubuntu;
* O sistema deve ser construído utilizando ferramentas de software livre. 

# 5. Riscos do Projeto

|Risco | Impacto | Ação |
| :---: | --- | :---: |
| Abandono por parte de um membro da equipe |  Desestabilizar o progresso do time e aumentar o número de tarefas para cada membro   |  Manter a equipe interessada por meio de desafios, encontros, FeedBacks positivos, além de manter boa relação com a equipe.    |
| Migrar a aplicação ser demasiadamente difícil | Atraso na entrega do produto e aumento dos custos | Organizar estudos a respeito do Framework Django e nivelar o conhecimento entre os membros. Caso necessário os desenvolvedores com melhor desempenho realizarão Workshops para os demais.|
|  A equipe ter dificuldade de manter um ambiente de desenvolvimento homogêneo |  Aumento no custos, retrabalho e atraso no desenvolvimento | Utilizar de Gerencia de configuração para ter ambientes idênticos e automatizados entre os integrantes. Uso de ferramentas tais como Chef, Vagrant. |
| Reunião Semanal ser cancelada | Atraso no Desenvolvimento, Queda na produtividade. Atrapalhar o nivelamento do conhecimento | Definir previamente um cronograma e sempre estar atento às mudanças e possíveis variações de volume de trabalho da equipe. |


# 6. Custos do Projeto

De acordo com o relatório de gestão da Universidade de Brasília (UnB), um aluno de Engenharia de Software gera a despesa de R$ 11.020,00 por ano e, em média, um aluno cursa por volta de 6 matérias de 4 créditos por semestre, totalizando 48 créditos por ano. Levando em consideração o Guia do Calouro da Universidade de Brasília, um semestre letivo possui 17 semanas e uma disciplina de 4 créditos tem a carga equivalente de 60 horas, portanto, cada crédito se equivale a 15 horas, com o custo de aproximadamente R$ 15,30 por hora. A tabela abaixo exibe o custo estimado do projeto para a carga de trabalho de 10 horas semanais para todos os 9 integrantes da equipe durante o período de um semestre.

| Recurso      | Custo (R$) | 
|------------|--------|
| Recursos Humanos | 23409,40   | 
| Laptops | 43500,00    | 
| Espaço Imobiliário | 3.750,00   | 
| Internet | 800,40   | 
| Total | 72409,40   |



# 7. Stakeholders (Partes interessadas)

## 7.1. Gestão de Portfólios e Projetos - Equipe


| Nome                   | E-mail                     | Github              |
|-----------------------|----------------------------|---------------------|
|Gustavo Sabino |gustavo.sabino@hotmail.com|[@Rapifire](https://github.com/Rapifire)|
|Anna Larissa |annalarissa.mmm@gmail.com |[@annalari] (https://github.com/annalari) |
|Lucas Severo |lucassalves65@gmail.com| [@aldarionsevero](http://github.com/aldarionsevero) |
|Halê Valente |halegal@gmail.com| [@halevalente](http://github.com/halevalente)| 

## 7.1. Metodologias de Desenvolvimento de Software - Equipe



| Nome                  | E-mail                     | Github              |
|-----------------------|----------------------------|---------------------|
|André Bedran|affbedran@gmail.com|[@affbedran](https://github.com/affbedran)|
|Matheus de Morais |mateusmorais@hotmail.com.br|[@mateusdemorais](https://github.com/mateusdemorais)|
|Renata F. Souza |renata.rfsouza@gmail.com|[@Renatafsouza](https://github.com/Renatafsouza)|
|Gabriela Gama|gabrielaalvesdagama@gmail.com|[@gag2502](https://github.com/gag2502)| 
|Vinícius Rodrigues|vinifladf@gmail.com|[@vinicinolivera](https://github.com/vinicinolivera)| 

## 7.2. Monitores


| Nome                  | Disciplina | E-mail                     | Github              |
|-----------------------|:----------:|----------------------------|---------------------|
|Marcelo Cristiano| MDS|marceloabk@hotmail.com |@marceloabk|
|Jônnatas|GPP|jonatas_lenon@hotmail.com |@jonnatas|

## 7.3. Docente

Professor das matérias de GPP e MDS que tem a responsabilidade de avaliar os alunos responsáveis pelo projeto.

| Nome                  | Github     |
|-----------------------|:----------:|
| Carla Rocha          | [@rochaCarla](https://github.com/RochaCarla) |

## 7.4. Usuários

Marcio Mazza <mazza@interlegis.leg.br>


# 8. Produto do Projeto

Software com funcionalidades que se assemelhem as do produto atual. 