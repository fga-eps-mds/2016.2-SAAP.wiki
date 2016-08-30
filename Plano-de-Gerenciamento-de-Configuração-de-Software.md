# Introdução

Esse documento tem como objetivo definir como será o processo para gerência de configuração de ambientes, gerência de mudanças e configuração de software em geral.

# Mudanças

Para o Gerenciamento de mudanças utilizaremos ferramentas que auxiliam o controle e execução dessas modificações. Para versionamento, controle local e remoto de alterações, utilizaremos o Git juntamente com Github.

## Mudanças em Artefatos do tipo Documento

Todos os documentos estarão hospedados na [Wiki](https://github.com/fga-gpp-mds/2016.2-Time09/wiki) disponibilizada pelo Github para cada Repositório. O controle de modificação será feito pelo histórico de revisões de cada artigo, e pelo histórico de commits do repositório específico da wiki.

A auditoria de cada documento será feita por integrantes da disciplina de Gestão de Portifólio e Projeto de Software e por monitores (Coaches) dessa mesma disciplina e da disciplina de Metodologias de Desenvolvimento de Software.

## Mudanças em Código da Aplicação

Para o controle de mudanças do código, definimos uma [política de branches](https://github.com/fga-gpp-mds/2016.2-Time09/wiki/Pol%C3%ADticas-de-Branchs) e de revisão de Merge Rquests. Essa revisão será feita por integrantes da disciplina de Gestão de Portifólio e Projeto de Software.

# Configuração de Ambientes

Será padrão do projeto tentar automatizar o máximo de passos possíveis dentro do workflow de trabalho, tanto dos desenvolvedores, quanto dos gerentes. Dessa maneira, utilizaremos algumas ferramentas para otimizar a configuração dos ambientes.

## Ambiente de Desenvolvimento e testes locais

Para esses ambientes utilizaremos o conceito de virtualização para simular sempre um ambiente similar a um ambiente de produção. Isso será alcançado utilizando o Vagrant como orquestrador dessa virtualização, o Virtualbox como provedor, e uma Box Ubuntu Xenial (16.04) como ambiente simulado. Tudo é definido pelo Gerente de Configuração de Software em arquivos de configuração, e os desenvolvedores só executam comandos que garantem que essas configurações se propaguem.

Ferramentas utilizadas:

* **Vagrant:** Orquestrador da virtualização local
* **Virtualbox:** Provedor da virtualização local
* **Box Ubuntu Xenial (16.04):** Ambiente Simulado
* **Chef:** Provisionador da virtualização local (Ferramenta de gerência de configuração de ambientes que facilita execução de scripts em ambientes)
* **Rake:** Ferramenta de gerenciamento de Tasks (Facilitará a interação com o Chef)
* **Chake:** Ferramenta para facilitar gereciamento de nodes, Wrapper do chef-solo

## Ambientes de Desenvolvimento remoto, Homologação e Produção

Utilizaremos Máquinas virtuais hospedadas no Cloud Service da DigitalOcean. Já que temos um padrão automatizado de deploy local e remoto, o workflow e as ferramentas são praticamente as mesmas.

Ferramentas utilizadas:

* **DigitalOcean:** Orquestrador e Cloud Service da virtualização Remota
* **Imagem Ubuntu Xenial (16.04):** Ambiente Real
* **Chef:** Provisionador da virtualização Remota (Ferramenta de gerência de configuração de ambientes que facilita execução de scripts)
* **Rake:** Ferramenta de gerenciamento de Tasks (Facilitará a interação com o Chef)
* **Chake:** Ferramenta para facilitar gerenciamento de nodes, Wrapper do chef-solo

## Workflow para todos os ambientes

Siga esse [link](https://github.com/fga-gpp-mds/2016.2-Time09/wiki/Configurar-Ambiente) para a descrição completa de como preparar qualquer dos ambientes citados.