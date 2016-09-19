# Gerência de Requisitos 

   A abordagem de Gerenciamento de Requisitos adotada neste projeto será baseada em um conjunto de artefatos e  conceitos do Processo Unificado.


## 1. Da rastreabilidade dos requisitos 

 A rastreabilidade de requisitos ajuda o gerente de projeto a estimar mudanças no cronograma e nos custos do projeto. Não somente, ajuda também na alocação de requisitos e componentes, resolver conflitos entre requisitos, correção de defeitos por possibilitar a identificação da origem do erro, analisar o impacto na evolução do sistema, gerenciar riscos e reuso dos componentes (SAYÃO, 2004) 

Existem dois conceitos importantes que serão usados abaixo. Forwards e Backwards 
 - Forwards - A capacidade de rastrear um requisito até seus refinamentos.
 - Backwards - A capacidade de rastrear dos refinamentos até a origem.

### 1.1 Rastreabilidade Vertical dos Requisitos
    
Com a finalidade de garantir uma contínua concordância entre os requisitos e os interessados os artefatos seguintes serão produzidos ao longo do processo de desenvolvimento. 

 - [[Documento de Visão]]
 - [[Especificação de Casos de Uso]]
 - [[Especificação de Casos de Teste]]

  ![Rastreabilidade Vertical](https://i.imgur.com/S0Msuls.png)
 
Nesta abordagem adota-se a seguinte esquemática para ordenação hierárquica dos requisitos elicitados e suas origens:

 - Tema de Investimento 
 - Problema
 - Necessidade 
 - Característica
 - Caso de Uso
 - Requisitos Funcionais

Desta hierarquia, é possível atribuir acrônimos para identificar mais facilmente o componente. 
 
 - Prefixo 'P' para problemas. Ex: P.1 - Problema 1
 - Prefixo 'N' para Necessidades. Ex: N.1 - Necessidade 1
 - Prefixo 'C' para Características. Ex: C.1 - Característica 1
 - Prefixo 'UC' para Casos de Uso. Ex: UC01 - Caso de Uso 1
 - Prefixo 'RF' para Requisitos Funcionais. Ex: RN01 Requisito Funcional 1

Para o controle efetivo das mudanças e rastreabilidade foi adotado o seguinte formato de identificação horizontal: 
 
 * Do problema P1 foram identificadas 2 necessidades, logo: 
     - Necessidade 1 derivada do Problema P1 é identificada como: N.1.1. Sendo o primeiro 1 o número do problema. 
     - Necessidade 2 derivada do Problema P1 é identificada como: N.1.2. 

## Atributos dos Requisitos

Atributos Classificam os requisitos e fornecem informações significativas sobre o estado do sistema. Foram adotados os seguintes critérios para classificar o sistema: 

 - Prioridade
 - Dificuldade 
 - Status

### Prioridade 
  
Declaração da importância do requisito em relação a outros requisitos. Bom para identificar quais são os requisitos que entregam maior valor ao cliente. 

- Alta


- Média 


- Baixa

 

 