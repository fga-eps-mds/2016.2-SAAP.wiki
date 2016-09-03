# Documento de Arquitetura

**Versão 1.0**

**Histórico de Revisão**


> 29 de Agosto de 2016   0.0      Criando Markdown, Introdução   **Vinícius**
>
> 01 de Setembro de 2016   0.1      Finalidade   **Vinícius**
>
> 02 de Setembro de 2016   0.2      Escopo   **Gabriela**   
>
> 02 de Setembro de 2016   0.3      Definições, Acrônimos e Abreviações **Gabriela**
>
> 02 de Setembro de 2016   0.4      Referências e Visão Geral **Gabriela** 
>
> 02 de Setembro de 2016   0.5      Representação e Restrições de Arquitetura e Bibliografia **Gabriela**
>
> 02 de Setembro de 2016   0.6      Metas e Restrições de Arquitetura **Renata** 
>
>02 de Setembro de 2016    0.7      Visão de Casos de Uso e Visão lógica **Renata**
       

#Introdução

Neste documento iremos detalhar as principais partes da arquitetura proposta para o desenvolvimento do sistema SAAP (Sistema de Apoio a Atividade Parlamentar). A arquitetura é apresentada através de um conjunto de visões que juntas visam cobrir os principais aspectos técnicos relativos ao desenvolvimento e implantação do sistema em questão. O objetivo é capturar e formalizar as principais decisões tomadas com relação à arquitetura do sistema. Este, também pretende-se reforçar e amadurecer a concepção de cada integrante quanto ao sistema.

##Finalidade

A finalidade do Documento de Arquitetura de Software do Sistema de Apoio a Atividade Parlamentar é definir um modelo arquitetural para ser aplicado ao desenvolvimento do software.

##Escopo

Este Documento de Arquitetura explica detalhadamente o modelo de arquitetura utilizado no desenvolvimento do software SAAP. A implementação dos casos de uso do sistema a ser desenvolvido fará uso dessa arquitetura.

##Definições, Acrônimos e Abreviações

Consultar o documento de Glossário.

##Referências

|**ID**|**Artefato**|**Versão**|**Nome do documento**|
| :---: | --- | --- | --- |
|REF01|Documento de visão|1.7|[Documento de Visão](https://github.com/fga-gpp-mds/2016.2-Time09/wiki/Documento-de-Vis%C3%A3o)|
|REF02|Glossário|0.1|[Glossário](https://github.com/fga-gpp-mds/2016.2-Time09/wiki/Gloss%C3%A1rio)|

##Visão Geral

* Introdução
* Representação e restrições de Arquitetura
* Metas e Restrições de Arquitetura
* Visão de Casos de Uso
* Visão Lógica

#Representação e Restrições de Arquitetura

O padrão arquitetural utilizado no desenvolvimento do sistema SAAP será o MVC(Model-View_Controller). Esse padrão de arquitetura divide a aplicação em camadas: Controladores (Controller) que tratam as entradas dos usuários e interação entre View e Model, a camada Modelo (Model) que provê as principais funcionalidades do sistema e a camada Visão (View) que mostra ao usuário as informações. O objetivo é separar dados ou lógica de negócios (Model) da interface do usuário (View) e do fluxo da aplicação (Controller).

![MVC](http://www.dsc.ufcg.edu.br/~jacques/cursos/map/html/arqu/mvc/_mvc.gif)

Na utilização do Django, framework web de alto nível escrito em Python, o padrão arquitetural MVC será respeitado, porém o nome dado ás camadas sofrem modestas alterações. A camada de Controle chama-se View, a camada de Visão chama-se Template e a camada de Modelo chama-se Model. A interação entre as camadas permanece a mesma, apesar da mudança nominal.  

![MVC-Django](https://2.bp.blogspot.com/-Q0ERCQLUfdU/V8r7RUQLryI/AAAAAAAABaE/oaQo_TmYfW4sYHjEx2P-WCrnZNOcm_wEwCLcB/s640/DjangoGeneral.png)

#Metas e Restrições de Arquitetura

A aplicação do padrão de arquitetura para esse projeto possui algumas metas e restrições:

* Modularidade: O sistema deve seguir a arquitetura em camadas MVC (model, view, controller), em que um módulo define bem uma interação interna. 
* Manutenibilidade: a estrutura arquiteturial em módulos facilita a manutenção do software e define as interfaces de interação entre elas.
* Reusabilidade: a estrutura deve permitir a economia e o reuso de código, favorecendo a qualidade do software.
* O framework utilizado será o django 1.10, compatível com a linguagem python3.
* A base de dados relacionais do sistema será o PostgreSQL.
* Será utilizada uma API (Interface de programação de aplicação), tendo como meta um software final RESTful.
* Portabilidade: o sistema deve funcionar em navegadores como Google Chrome, Mozilla Firefox e Internet Explorer. 
  

#Visão de Casos de Uso

**Atores**

Os atores do sistema estão representados na figura abaixo. A seguir, haverá a descrição das ações de cada um.

![imagemAtores](http://i.imgur.com/HQ5TtTc.png)

O ator Administrador do Sistema terá funções de:

* Designar administrador de gabinete;
* Manter gabinete;
* Excluir gabinete.

O ator Administrador do gabinete pode ter as seguintes ações no sistema:

* Enviar e buscar boletim eletrônico;
* Designar organizadores;
* Enviar e buscar documentos;
* Enviar mala direta, ofícios, cartas e etiquetas;
* Gerenciar tickets, que envolve buscar e responder tickets;
* Importar e exportar dados.

As ações do Organizador de agenda abrange gerenciar agenda, podendo manter tarefas e manter eventos.
O Organizador de contatos tem função de manter os contato, importar e exportar dados.
O Cidadão é o ator que pode acessar gabinete, podendo enviar ticket e ainda envolve a função de manter cidadão.

Os atores de maior foco do sistema são o Administrador do sistema e o Administrador do gabinete, já que realizam a maioria das atividades parlamentares, propostas a serem atendidas pelo software.

**Diagrama de caso de uso**
![Diagrama de Casos de uso](https://docs.google.com/uc?authuser=0&id=0B0uzJNhWz_wtRjY5ZDZNRzhuQU0&export=download)

##Realizações de Casos de Uso

1.**Designar administradores do gabinete**
* O ator Administrador de sistema pode gerenciar quem é o administrador do gabinete.

2.**Enviar mala direta**
* O ator Administrador de gabinete, após ser aceito no sistema pelo Administrador de sistema, entrará no sistema por meio de login. Entre várias funções, pode enviar mala direta a vários contatos ao mesmo tempo.

3.**Manter contatos**
* O ator Organizador de contatos mantém os contatos, o que envolvem ações de inserir novos contatos, vazer alterações de dados cadastrais de cada um, permitir consulta e busca de cada um.

4.**Enviar tickets**
* O ator Cidadão pode ter acesso ao gabinete cadastrado e saber de algumas atividades desenvolvidas por ele. Também pode fazer o envio de tickets e estabelecer uma interação. 

#Visão Lógica

A aplicação do modelo de arquitetura MVC obedece a organização do framework Python/django, nesse caso aplicado como MVT (model, template e controller) organizada em pacotes.

##Visão Geral

[Esta subseção descreve toda a decomposição do modelo de design em termos de camadas e de hierarquia de pacotes.]

##Pacotes de Design Significativos do Ponto de Vista da Arquitetura

[Para cada pacote significativo, inclua uma subseção com o respectivo nome, uma breve descrição e um diagrama com todos os pacotes e classes significativos nele contidos.
Para cada classe significativa no pacote, inclua o respectivo nome, uma breve descrição e, opcionalmente, uma descrição de algumas de suas responsabilidades, operações e atributos mais importantes.]

#Visão de Processos

[Esta seção descreve a decomposição do sistema em processos leves (threads simples de controle) e processos pesados (agrupamentos de processos leves). Organize a seção em grupos de processos que se comunicam ou interagem. Descreva os modos principais de comunicação entre processos, como transmissão de mensagens e interrupções.]

#Visão de Implantação

[Esta seção descreve uma ou mais configurações da rede física (hardware) na qual o software é implantado e executado. Ela é uma visão do Modelo de Implantação. Para cada configuração, ela deve indicar no mínimo os nós físicos (computadores, CPUs) que executam o software e as respectivas interconexões (barramento, LAN, ponto a ponto e assim por diante.) Inclua também um mapeamento dos processos da Visão de Processos nos nós físicos.]

#Visão de Implementação

[Esta seção descreve a estrutura geral do modelo de implementação, a divisão do software em camadas e subsistemas no modelo de implementação e todos os componentes significativos do ponto de vista da arquitetura.]

##Visão Geral

[Esta subseção nomeia e define as diversas camadas e o seu conteúdo, as regras que determinam a inclusão em uma camada específica e as fronteiras entre as camadas. Inclua um diagrama de componentes que mostre os relacionamentos entre as camadas. ]

##Camadas

[Para cada camada, inclua uma subseção com o respectivo nome, uma lista dos subsistemas localizados na camada e um diagrama de componentes.]

#Tamanho e Desempenho

[Uma descrição das principais características de dimensionamento do software que têm um impacto na arquitetura, bem como as restrições do desempenho desejado.]

#Qualidade

[Uma descrição de como a arquitetura do software contribui para todos os recursos (exceto a funcionalidade) do sistema: extensibilidade, confiabilidade, portabilidade e assim por diante. Se essas características tiverem significado especial, como, por exemplo, implicações de proteção, segurança ou privacidade, elas devem ser claramente delineadas.]

#Bibliografia 
* Resumo sobre padrões de projeto. 19 de Junho de 2007. Disponível em: < www.cin.ufpe.br/~ggc/dotreply/arquivos/2007.06.19%20padroes.doc
* Fábrica de Software: As camadas MVC. 16 de Junho de 2013. Disponível em: < http://fabrica.ms.senac.br/2013/06/as-camadas-mvc/