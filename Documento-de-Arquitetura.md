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
> 02 de Setembro de 2016   0.7      Visão de Casos de Uso e Visão lógica **Renata**
>
> 03 de Setembro de 2016   0.8      Revisão de Referências **Gabriela**
>
> 03 de Setembro de 2016   0.9      Revisão de Realizações de Casos de Uso **Renata**
>
> 03 de Setembro de 2016   1.0      Visão lógica **Gabriela**
>
> 03 de Setembro de 2016   1.1      Visão de Implementação **Renata**  
>
> 04 de Setembro de 2016   1.2      Revisão da Representação da Arquitetura **Gabriela**    
> 
> 06 de Setembro de 2016   1.3      Diagrama de Classes **Renata**
>
> 06 de Setembro de 2016   1.4      Diagrama de Classes **Mateus**
>
> 06 de Setembro de 2016   1.5      Digrama de Classes **Gabriela**
>
> 06 de Setembro de 2016   1.6      Revisão de do documento **Gabriela**
>
> 06 de Setembro de 2016   1.7      Visão de Implementação **Renata**
>
> 06 de Setembro de 2016   1.8      Visão de Implementação **Gabriela**
#Introdução

Neste documento iremos detalhar as principais partes da arquitetura proposta para o desenvolvimento do sistema SAAP (Sistema de Apoio a Atividade Parlamentar). A arquitetura é apresentada através de um conjunto de visões que juntas visam cobrir os principais aspectos técnicos relativos ao desenvolvimento e implantação do sistema em questão. O objetivo é capturar e formalizar as principais decisões tomadas com relação à arquitetura do sistema. Este, também pretende-se reforçar e amadurecer a concepção de cada integrante quanto ao sistema.

##Finalidade

A finalidade do Documento de Arquitetura é definir um modelo arquitetural para ser aplicado ao desenvolvimento do software. Tal documento serve para estabelecer decisões significativas do ponto de vista da arquitetura tomadas a respeito do projeto.

##Escopo

Este Documento de Arquitetura explica detalhadamente o modelo de arquitetura utilizado no desenvolvimento do software SAAP. A implementação dos casos de uso do sistema a ser desenvolvido fará uso dessa arquitetura.

##Referências

|**ID**|**Artefato**|**Versão**|**Nome do documento**|
| :---: | --- | --- | --- |
|REF01|Documento de visão|1.7|[Documento de Visão](https://github.com/fga-gpp-mds/2016.2-Time09/wiki/Documento-de-Vis%C3%A3o)|
|REF02|Glossário|0.1|[Glossário](https://github.com/fga-gpp-mds/2016.2-Time09/wiki/Gloss%C3%A1rio)|

Materiais consultados para a realização do documento:

|**ID**|**Nome**|**Data**|**Disponível em**|
| :---: | --- | --- | --- |
|REF03|Resumo sobre padrões de projeto|19 de Junho de 2007|[Link](http://www.cin.ufpe.br/~ggc/dotreply/arquivos/2007.06.19%20padroes.doc)|
|REF04|Fábrica de Software: As camadas MVC|16 de Junho de 2013|[Link](http://fabrica.ms.senac.br/2013/06/as-camadas-mvc/)| 

##Visão Geral

* Introdução
* Representação da Arquitetura
* Metas e Restrições de Arquitetura
* Visão de Casos de Uso
* Visão Lógica

#Representação da Arquitetura

O padrão arquitetural utilizado no desenvolvimento do sistema SAAP será o MVC(Model-View-Controller). Esse padrão de arquitetura divide a aplicação em camadas: Controladores (Controller) que tratam o fluxo da aplicação, a camada Modelo (Model) que provê as principais funcionalidades do sistema e a camada Visão (View) que mostra ao usuário as informações. O objetivo é separar dados ou lógica de negócios (Model) da interface do usuário (View) e do fluxo da aplicação (Controller).


![MVC](http://i.imgur.com/bggVjec.png)


Na utilização do Django, framework web de alto nível escrito em Python, o padrão arquitetural MVC será respeitado, porém o nome dado ás camadas sofrem modestas alterações. A camada de Controle chama-se View, a camada de Visão chama-se Template e a camada de Modelo chama-se Model. A interação entre as camadas permanece a mesma, apesar da mudança nominal.  


![MVC-Django](https://2.bp.blogspot.com/-Q0ERCQLUfdU/V8r7RUQLryI/AAAAAAAABaE/oaQo_TmYfW4sYHjEx2P-WCrnZNOcm_wEwCLcB/s640/DjangoGeneral.png)


#Metas e Restrições de Arquitetura

A aplicação do padrão de arquitetura para esse projeto possui algumas metas e restrições:

* Modularidade: O sistema deve seguir a arquitetura em camadas MVC (model, view, controller), em que um módulo define bem uma interação interna. 
* Manutenibilidade: a estrutura arquitetural em módulos facilita a manutenção do software e define as interfaces de interação entre elas.
* Reusabilidade: a estrutura deve permitir a economia e o reuso de código, favorecendo a qualidade do software.
* O framework utilizado será o django 1.10, compatível com a linguagem python3.
* A base de dados relacionais do sistema será o PostgreSQL.
* Será utilizada uma API (Interface de programação de aplicação), tendo como meta um software final RESTful.
  
#Visão de Casos de Uso

**Atores**

Os atores do sistema estão representados na figura abaixo. A seguir, haverá a descrição das ações de cada um.

![imagemAtores](http://i.imgur.com/HQ5TtTc.png)

* Administrador do Sistema:

O administrador do sistema é o responsável por criar, exibir, atualizar e deletar um gabinete dentro do sistema. Além disso, ele designa qual usuário será o administrador do gabinete criado.

* Administrador do gabinete:

O administrador do gabinete pode criar e enviar boletins eletrônicos ou documentos; pode também gerenciar e responder tickets que são recebidos do ator Cidadão. Além disso, poderá importar e exportar os dados do gabinete. Designa organizador de contato e agenda.

* Organizador de Contato

Gerencia e cadastra todos os contatos do seu respectivo gabinete.

* Organizador de Agenda

Gerencia e cadastra todos os eventos e tarefas do seu respectivo gabinete.

* Cidadão

Responsável por criar, visualizar, editar e deletar seu próprio cadastro. Pode enviar um ou mais tickets a um administrador de gabinete.

**Diagrama de caso de uso**
![Diagrama de Casos de uso](http://i.imgur.com/rWMCOeZ.png)

##Realizações de Casos de Uso

1.**Designar administradores do gabinete**

* O ator Administrador de sistema pode delegar a alguém a função de administrador do gabinete.

2.**Enviar mala direta**

* O ator Administrador de gabinete, após ser integrado ao sistema pelo Administrador de sistema, poderá acessá-lo por meio de seu login. Assim, poderá enviar mala direta a uma lista de contatos.

3.**Manter contatos**

* O ator Organizador de contatos mantém os contatos por cadastrar, exibir, atualizar e deletar contatos. 

4.**Enviar tickets**

* O ator Cidadão pode ter acesso ao gabinete cadastrado e saber de algumas atividades desenvolvidas por ele. Também pode fazer o envio de tickets e estabelecer uma interação. 

#Visão Lógica

##Visão Geral

A aplicação do modelo de arquitetura MVC, no caso MVT em Django, obedece a organização do framework Python/django organizada em pacotes.

![VL](https://4.bp.blogspot.com/-wmftVnN5KWc/V8sJs2zXv9I/AAAAAAAABag/Bq72km0ED5cFPIzxy7qivHXenI9VPGfgACLcB/s1600/pkg%2Bpython.png) 

#Visão de Implementação

O diagrama abaixo descreve o modo como o sistema será implementado:

![VI](http://i.imgur.com/vUfAbhp.png)

* **Diagrama de Classes**

![Diagrama de Classes](http://i.imgur.com/GvFTz1Rg.png)

Pode-se fazer o download do diagrama de classes por meio desse link :  [Diagrama de Classes](http://i.imgur.com/GvFTz1Rg.png)


