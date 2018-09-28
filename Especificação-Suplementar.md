# Especificação Suplementar

**Histórico de Revisão**

> 04 de Setembro de 2016    1.0  Versão Inicial    Vinícius
>
>
>

# Introdução 

## Finalidade

Este documento tem como finalidade a captura de requisitos de sistema que não foram identificados no modelo de Casos de Uso. Neste documentos temos como objetivo maior, identificar os requisitos não funcionais do sistema. 

## Escopo

Essa Especificação Suplementar se aplica ao Sistema de Apoio à Atividade Parlamentar que será desenvolvido por alunos das disciplinas de Método de Desenvolvimento de Software e Gestão de Portifólio e Projeto de Software da Universidade de Brasília do campus Gama. 

O objetivo do projeto é gerenciar as informações com facilidade e eficácia, assim melhorando a interação entre parlamentares, pessoas, grupos e organizações.

# Usuabilidade

## Facilidade de Uso

O sistema não exigirá treinamento do usuário além de saber utilizar um navegador da Web. Isso será verificado pelos testes de utilidade durante o período beta.

Em caso de erro, o sistema deverá apresentar mensagens, para ajudar o usuário a identificar o problema.

# Confiabilidade

## Disponibilidade 

O sistema deve funcionar 24 horas por dia, 7 dias na semana.

# Suportabilidade

O sistema deve ser suportado pelo sistema operacional Linux com conexão de internet banda-larga.

# Restrições de Design

## Responsividade

Os conteúdos exibidos, devem se adequar ao tamanho da tela.

# Interfaces

## Interfaces do Usuário

### Acessadas por todos os usuários

* Tela Inicial;
* Tela de Cadastro Cidadão;
* Tela de Login.

### Acessadas pelos cidadãos

* Tela de Editar Cidadão;
* Tela de Perfil do Cidadão;
* Tela de Tickets Enviados;
* Tela de Enviar Ticket.

### Acessadas pelos Administradores do Gabinete

* Tela de Editar Organizador;
* Tela Adicionar Organizador;
* Tela de Organizador;
* Tela de Documentos;
* Tela de Boletim Eletrônico;
* Tela de criar Documento;
* Tela de criar Template;
* Tela Editar Template;
* Tela de Gerenciamento de Tickets.

### Acessadas pelos Administradores de Sistema

* Tela de criar Gabinete;
* Tela de editar Gabinete;
* Tela de adicionar Administrador de Gabinete;
* Tela de enviar Boletim Eletrônico.


### Acessadas pelos Organizadores de Contatos

* Tela de criar Contato;
* Tela de editar Contato;
* Tela de criar Grupo de Contatos;
* Tela de editar Grupo de Contatos.

## Interfaces de Hardware

* Computador.

## Interfaces de Software

* Sistema Operacional Linux;
* Servidor baseado em nuvem com suporte a REST/SOAP API.

# Requisitos de Licenciamento 

Não é necessário nenhuma licença para utilização do software.

# Padrões Aplicáveis

Padrão arquitetural Model-View-Controller.
 