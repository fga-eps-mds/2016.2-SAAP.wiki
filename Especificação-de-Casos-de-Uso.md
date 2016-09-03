# Especificação de Casos de Uso

**Versão atual: 1.9**

## Histórico de Revisão

>02 de Setembro de 2016 | 1.0 | Abertura do documento | **Mateus de Morais**
>
>02 de Setembro de 2016 | 1.1 | Adição do UC01 | **Mateus de Morais**
>
>02 de Setembro de 2016 | 1.2 | Adição do UC02 e edição do UC01 | **Mateus de Morais**
>
>02 de Setembro de 2016 | 1.3 | Adição do UC03 | **Mateus de Morais**
>
>02 de Setembro de 2016 | 1.4 | Adição do UC04 | **Mateus de Morais**
>
>02 de Setembro de 2016 | 1.5 | Adição do UC05 e edição do UC02 | **Mateus de Morais**
>
>02 de Setembro de 2016 | 1.6 | Adição do UC06 e edição do UC03 | **Mateus de Morais**
>
>02 de Setembro de 2016 | 1.7 | Adição do UC07, UC08, UC09 e UC10; e edição do UC06 | **Mateus de Morais**
>
>02 de Setembro de 2016 | 1.8 | Adição do UC11 | **Mateus de Morais**
>
>03 de Setembro de 2016 | 1.9 | Adição do UC12 | **Mateus de Morais**

# Índice

1. [UC01 - Manter Gabinete](#uc01---manter-gabinete)
2. [UC02 - Designar Administrador de Gabinete](#uc02---designar-administrador-de-gabinete)
3. [UC03 - Enviar Boletim Eletrônico](#uc03---enviar-boletim-eletrônico)
4. [UC04 - Buscar Boletim Eletrônico](#uc04---buscar-boletim-eletrônico)
5. [UC05 - Designar Organizadores](#uc05---designar-organizadores)
6. [UC06 - Enviar Documento](#uc06---enviar-documento)
7. [UC07 - Enviar Mala Direta](#uc07---enviar-mala-direta)
8. [UC08 - Enviar Ofício](#uc08---enviar-ofício)
9. [UC09 - Enviar Carta](#uc09---enviar-carta)
10. [UC10 - Enviar Etiqueta](#uc10---enviar-etiqueta)
11. [UC11 - Buscar Documento](#uc11---buscar-documento)
12. [UC12 - Gerenciar Tickets](#uc12---gerenciar-tickets)
13. [UC13 - Buscar Tickets](#uc13---buscar-tickets)
14. [UC14 - Responder Ticket](#uc14---responder-ticket)
15. [UC15 - Importar/Exportar Dados](#uc15---importarexportar-dados)
16. [UC16 - Gerenciar Agenda](#uc16---gerenciar-agenda)
17. [UC17 - Manter Tarefas](#uc17---manter-tarefas)
18. [UC18 - Manter Eventos](#uc18---manter-eventos)
19. [UC19 - Manter Contatos](#uc19---manter-contatos)
20. [UC20 - Manter Cidadão](#uc20---manter-cidadão)
21. [UC21 - Acessar Gabinete](#uc21---acessar-gabinete)
22. [UC22 - Enviar Ticket](#uc22---enviar-ticket)

***

# UC01 - Manter Gabinete

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite que gabinetes sejam criados, visualizados, editados e removidos.

**Ator(es):** Administrador do Sistema.

**Pré-condições:** Para a criação de novos gabinetes não há pré-condições, porém para que um gabinete seja visualizado, editado ou removido, é necessário que se crie um gabinete antes.

**Pós-condições:** Gabinete criado, editado ou removido. Ou nenhuma, para a visualização de gabinete.

**Regras de Negócio:**

**[RN01]** - Para que um gabinete seja visualizado, editado ou removido, é necessário que se crie um gabinete antes.

**Fluxo básico FB01:**

    1. O usuário seleciona a opção de criar um gabinete.
    2. O usuário preenche as informações requisitadas pelo sistema.
    3. O caso de uso é encerrado.

**Fluxo básico FB02:**

    1. O usuário seleciona a opção de visualizar um gabinete [FE01].
    2. O sistema exibe os gabinetes existentes.
    3. O usuário escolhe um dos gabinetes para visualizar.
    4. O sistema exibe as informações do gabinete selecionado.
    5. O caso de uso é encerrado.

**Fluxo básico FB03:**

    1. O usuário seleciona a opção de editar um gabinete [FE01].
    2. O sistema exibe os gabinetes existentes.
    3. O usuário escolhe um dos gabinetes para editar.
    4. O sistema exibe as informações do gabinete selecionado de forma editável.
    5. O usuário realiza as alterações.
    5. O caso de uso é encerrado.

**Fluxo básico FB04:**

    1. O usuário seleciona a opção de remover um gabinete [FE01].
    2. O sistema exibe os gabinetes existentes.
    3. O usuário escolhe um dos gabinetes para remover.
    4. O gabinete é removido do sistema.
    5. O caso de uso é encerrado.

**Fluxo de exceção FE01:**

Caso não exista nenhum gabinete cadastrado [RN01]:

    1. O sistema informa ao usuário que não existe nenhum gabinete cadastrado.
    2. O sistema vai para o último passo do Fluxo Básico que estava (somente FB02, FB03 e FB04).

# UC02 - Designar Administrador de Gabinete

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite que sejam designados Administradores de Gabinete.

**Ator(es):** Administrador do Sistema.

**Pré-condições:** Existência de um gabinete sem administrador.

**Pós-condições:** O gabinete selecionado com o administrador selecionado.

**Regras de Negócio:**

**[RN01]** - Deve existir pelo menos um gabinete.

**[RN02]** - Somente pode existir um administrador por gabinete.

**Fluxo básico:**

    1. O sistema exibe os gabinetes existentes [FE01] [FE02]
    2. O usuário seleciona um dos gabinetes existentes.
    3. O usuário seleciona o novo administrador.
    4. O sistema define a pessoa selecionada como administrador do gabinete.
    5. O caso de uso é encerrado.

**Fluxo de exceção FE01:**

Caso não exista nenhum gabinete [RN01]:

    1. O sistema informa que não existe nenhum gabinete.
    2. O sistema vai para o passo 4 do fluxo básico.

**Fluxo de exceção FE02:**

Caso todos os gabinetes já possuam administrador [RN02]:

    1. O sistema informa que todos os gabinetes já possuem administrador.
    2. O sistema vai para o passo 4 do fluxo básico.

# UC03 - Enviar Boletim Eletrônico

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite enviar boletins eletrônicos para os contatos cadastrados nos contatos.

**Ator(es):** Administrador de Gabinete.

**Pré-condições:** Ter contato(s) cadastrados.

**Pós-condições:** Boletim eletrônico enviado.

**Regras de Negócio:**

**[RN01]** - O boletim eletrônico deve ter um título.

**[RN02]** - Deve-se haver algum contato cadastrado para enviar o boletim eletrônico.

**Fluxo básico:**

    1. O usuário digita o título do boletim eletrônico [RN01].
    2. O usuário seleciona o(s) contato(s) que receberão o boletim eletrônico [RN02].
    3. O usuário digita o texto do boletim eletrônico.
    4. O sistema envia o boletim eletrônico para o(s) contato(s) selecionado(s).
    5. O caso de uso é encerrado.

# UC04 - Buscar Boletim Eletrônico

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite visualizar boletins eletrônicos enviados anteriormente.

**Ator(es):** Administrador de Gabinete.

**Pré-condições:** Boletim eletrônico enviado anteriormente.

**Pós-condições:** Não há.

**Regras de Negócio:**

**[RN01]** - É necessário que haja algum boletim eletrônico enviado anteriormente.

**Fluxo básico:**

    1. O sistema exibe os boletins eletrônicos enviados anteriormente [FE01].
    2. O usuário seleciona um boletim eletrônico.
    3. O sistema exibe o boletim eletrônico para o usuário.
    4. O caso de uso é encerrado.

**Fluxo de exceção FE01:**

Caso não haja algum boletim eletrônico enviado anteriormente [RN01]:

    1. O sistema informa que não há nenhum boletim eletrônico enviado anteriormente.
    2. O sistema vai para o passo 4 do fluxo básico.

# UC05 - Designar Organizadores

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite que sejam designados Organizadores (de Agenda e de Contatos).

**Ator(es):** Administrador de Gabinete.

**Pré-condições:** Não há.

**Pós-condições:** O usuário selecionado como Organizador de Agenda ou Organizador de Contatos.

**Fluxo básico:**

    1. O usuário seleciona o novo organizador.
    2. O usuário seleciona a opção de Organizador de Agenda ou Organizador de Contatos.
    3. O sistema define a pessoa selecionada como Organizador de Agenda ou Organizador de Contatos.
    4. O caso de uso é encerrado.

# UC06 - Enviar Documento

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Este caso de uso é extendido por outros quatro casos de uso, e permite enviar documentos ([Mala Direta](#uc07---enviar-mala-direta), [Ofício](#uc08---enviar-ofício), [Carta](#uc09---enviar-carta) e [Etiqueta](#uc10---enviar-etiqueta)) para os contatos cadastrados nos contatos.

**Ator(es):** Administrador de Gabinete.

**Pré-condições:** Ter contato(s) cadastrados.

**Pós-condições:** Documento enviado.

**Regras de Negócio:** 

**[RN01]** - Um documento deve ter um tipo ([Mala Direta](#uc07---enviar-mala-direta), [Ofício](#uc08---enviar-ofício), [Carta](#uc09---enviar-carta) ou [Etiqueta](#uc10---enviar-etiqueta)).

**Fluxo básico:**

Especificado em:

1. [UC07 - Enviar Mala Direta](#uc07---enviar-mala-direta)
2. [UC08 - Enviar Ofício](#uc08---enviar-ofício)
3. [UC09 - Enviar Carta](#uc09---enviar-carta)
4. [UC10 - Enviar Etiqueta](#uc10---enviar-etiqueta)

# UC07 - Enviar Mala Direta

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite enviar uma Mala Direta para os contatos cadastrados nos contatos.

**Ator(es):** Administrador de Gabinete.

**Pré-condições:** Ter contato(s) cadastrados.

**Pós-condições:** Mala Direta enviada.

**Regras de Negócio:** 

**[RN01]** - Deve haver um título.

**[RN02]** - O remetente deve ser especificado.

**[RN03]** - Deve-se haver algum contato cadastrado.

**[RN04]** - O documento deve ter corpo (não nulo).

**Fluxo básico:**

    1. O usuário especifica o título do documento [RN01].
    2. O usuário especifica o remetente do documento [RN02].
    2. O usuário seleciona o(s) contato(s) que receberão o documento [RN03].
    4. O usuário digita o texto a compor o documento [RN04].
    5. O sistema envia o documento para o(s) contato(s) selecionado(s).
    6. O caso de uso é encerrado.

# UC08 - Enviar Ofício

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite enviar um Ofício para os contatos cadastrados nos contatos.

**Ator(es):** Administrador de Gabinete.

**Pré-condições:** Ter contato(s) cadastrados.

**Pós-condições:** Ofício enviado.

**Regras de Negócio:** 

**[RN01]** - Deve haver um título.

**[RN02]** - O remetente deve ser especificado.

**[RN03]** - Deve-se haver algum contato cadastrado.

**[RN04]** - O documento deve ter corpo (não nulo).

**Fluxo básico:**

    1. O usuário especifica o título do documento [RN01].
    2. O usuário especifica o remetente do documento [RN02].
    2. O usuário seleciona o(s) contato(s) que receberão o documento [RN03].
    4. O usuário digita o texto a compor o documento [RN04].
    5. O sistema envia o documento para o(s) contato(s) selecionado(s).
    6. O caso de uso é encerrado.

# UC09 - Enviar Carta

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite enviar uma Carta para os contatos cadastrados nos contatos.

**Ator(es):** Administrador de Gabinete.

**Pré-condições:** Ter contato(s) cadastrados.

**Pós-condições:** Carta enviada.

**Regras de Negócio:** 

**[RN01]** - Deve haver um título.

**[RN02]** - O remetente deve ser especificado.

**[RN03]** - Deve-se haver algum contato cadastrado.

**[RN04]** - O documento deve ter corpo (não nulo).

**Fluxo básico:**

    1. O usuário especifica o título do documento [RN01].
    2. O usuário especifica o remetente do documento [RN02].
    2. O usuário seleciona o(s) contato(s) que receberão o documento [RN03].
    4. O usuário digita o texto a compor o documento [RN04].
    5. O sistema envia o documento para o(s) contato(s) selecionado(s).
    6. O caso de uso é encerrado.

# UC10 - Enviar Etiqueta

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite enviar uma Etiqueta para os contatos cadastrados nos contatos.

**Ator(es):** Administrador de Gabinete.

**Pré-condições:** Ter contato(s) cadastrados.

**Pós-condições:** Etiqueta enviada.

**Regras de Negócio:** 

**[RN01]** - Deve haver um título.

**[RN02]** - O remetente deve ser especificado.

**[RN03]** - Deve-se haver algum contato cadastrado.

**[RN04]** - O documento deve ter corpo (não nulo).

**Fluxo básico:**

    1. O usuário especifica o título do documento [RN01].
    2. O usuário especifica o remetente do documento [RN02].
    2. O usuário seleciona o(s) contato(s) que receberão o documento [RN03].
    4. O usuário digita o texto a compor o documento [RN04].
    5. O sistema envia o documento para o(s) contato(s) selecionado(s).
    6. O caso de uso é encerrado.

# UC11 - Buscar Documento

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite visualizar documentos enviados anteriormente.

**Ator(es):** Administrador de Gabinete.

**Pré-condições:** Documento enviado anteriormente.

**Pós-condições:** Não há.

**Regras de Negócio:**

**[RN01]** - É necessário que haja algum documento enviado anteriormente.

**Fluxo básico:**

    1. O sistema exibe os documentos enviados anteriormente [FE01].
    2. O usuário seleciona um documento.
    3. O sistema exibe o documento para o usuário.
    4. O caso de uso é encerrado.

**Fluxo de exceção FE01:**

Caso não haja algum documento enviado anteriormente [RN01]:

    1. O sistema informa que não há nenhum documento enviado anteriormente.
    2. O sistema vai para o passo 4 do fluxo básico.

# UC12 - Gerenciar Tickets

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Este caso de uso é extendido por outros dois casos de uso, e permite gerenciar tickets ([Buscar Tickets](#uc13---buscar-tickets) e [Responder Ticket](#uc14---responder-ticket)).

**Ator(es):** Administrador de Gabinete.

**Pré-condições:** Ticket enviado anteriormente.

**Pós-condições:** Ticket respondido, quando se responde um ticket.

**Regras de Negócio:** 

**[RN01]** - É necessário que haja algum ticket enviado anteriormente.

**Fluxo básico:**

Especificado em:

1. [UC13 - Buscar Tickets](#uc13---buscar-tickets)
2. [UC14 - Responder Ticket](#uc14---responder-ticket)

# UC13 - Buscar Tickets

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** 

**Ator(es):** 

**Pré-condições:** 

**Pós-condições:** 

**Regras de Negócio:** 

**Fluxo básico:**

    1. 
    2. 

**Fluxo alternativo:**

    1. 
    2. 

**Fluxo de exceção:**

    1. 
    2. 

# UC14 - Responder Ticket

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** 

**Ator(es):** 

**Pré-condições:** 

**Pós-condições:** 

**Regras de Negócio:** 

**Fluxo básico:**

    1. 
    2. 

**Fluxo alternativo:**

    1. 
    2. 

**Fluxo de exceção:**

    1. 
    2. 

# UC15 - Importar/Exportar Dados

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** 

**Ator(es):** 

**Pré-condições:** 

**Pós-condições:** 

**Regras de Negócio:** 

**Fluxo básico:**

    1. 
    2. 

**Fluxo alternativo:**

    1. 
    2. 

**Fluxo de exceção:**

    1. 
    2. 

# UC16 - Gerenciar Agenda

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** 

**Ator(es):** 

**Pré-condições:** 

**Pós-condições:** 

**Regras de Negócio:** 

**Fluxo básico:**

    1. 
    2. 

**Fluxo alternativo:**

    1. 
    2. 

**Fluxo de exceção:**

    1. 
    2. 

# UC17 - Manter Tarefas

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** 

**Ator(es):** 

**Pré-condições:** 

**Pós-condições:** 

**Regras de Negócio:** 

**Fluxo básico:**

    1. 
    2. 

**Fluxo alternativo:**

    1. 
    2. 

**Fluxo de exceção:**

    1. 
    2. 

# UC18 - Manter Eventos

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** 

**Ator(es):** 

**Pré-condições:** 

**Pós-condições:** 

**Regras de Negócio:** 

**Fluxo básico:**

    1. 
    2. 

**Fluxo alternativo:**

    1. 
    2. 

**Fluxo de exceção:**

    1. 
    2. 

# UC19 - Manter Contatos

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** 

**Ator(es):** 

**Pré-condições:** 

**Pós-condições:** 

**Regras de Negócio:** 

**Fluxo básico:**

    1. 
    2. 

**Fluxo alternativo:**

    1. 
    2. 

**Fluxo de exceção:**

    1. 
    2. 

# UC20 - Manter Cidadão

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** 

**Ator(es):** 

**Pré-condições:** 

**Pós-condições:** 

**Regras de Negócio:** 

**Fluxo básico:**

    1. 
    2. 

**Fluxo alternativo:**

    1. 
    2. 

**Fluxo de exceção:**

    1. 
    2. 

# UC21 - Acessar Gabinete

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** 

**Ator(es):** 

**Pré-condições:** 

**Pós-condições:** 

**Regras de Negócio:** 

**Fluxo básico:**

    1. 
    2. 

**Fluxo alternativo:**

    1. 
    2. 

**Fluxo de exceção:**

    1. 
    2. 

# UC22 - Enviar Ticket

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** 

**Ator(es):** 

**Pré-condições:** 

**Pós-condições:** 

**Regras de Negócio:** 

**Fluxo básico:**

    1. 
    2. 

**Fluxo alternativo:**

    1. 
    2. 

**Fluxo de exceção:**

    1. 
    2. 