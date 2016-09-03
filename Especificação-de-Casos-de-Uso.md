# Especificação de Casos de Uso

**Versão atual: 2.9**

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
>
>03 de Setembro de 2016 | 2.0 | Adicionando UC13 | **André Bedran**
>
>03 de Setembro de 2016 | 2.1 | Editando atores, UC13 vira UC15, adição do UC13 e UC14 | **Mateus de Morais**
>
>03 de Setembro de 2016 | 2.2 | Adicionando escopo negativo de fluxos alternativos | **André Bedran**
>
>03 de Setembro de 2016 | 2.3 | Corrigindo especificação de atores dentro do escopo dos Casos de Uso | **André Bedran**
>
>03 de Setembro de 2016 | 2.4 | Adicionando UC16 | **André Bedran**
>
>03 de Setembro de 2016 | 2.5 | Edição do UC02 | **Mateus de Morais**
>
>03 de Setembro de 2016 | 2.6 | Adicionando UC17 | **André Bedran**
>
>03 de Setembro de 2016 | 2.7 | Atualizando casos de uso, remoção do UC16 e UC17 vira UC16 | **André Bedran**
>
>03 de Setembro de 2016 | 2.8 | Adição do UC17 e UC18 | **Mateus de Morais**
>
>03 de Setembro de 2016 | 2.9 | Adição do UC19 | **André Bedran**

# Índice

1. [UC01 - Manter Gabinete](#uc01---manter-gabinete)
2. [UC02 - Manter Administrador de Gabinete](#uc02---manter-administrador-de-gabinete)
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
15. [UC15 - Manter Grupo de Contatos](#uc15---manter-grupo-de-contatos)
16. [**UC16 - Manter Cidadão***](#uc16---manter-cidadão)
17. [**UC17 - Manter Organizador***](#uc17---manter-organizador)
18. [**UC18 - Enviar Ticket***](#uc18---enviar-ticket)
19. [**UC19 - Manter Contato***](#uc19---manter-contato)

***

# UC01 - Manter Gabinete

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite que gabinetes sejam criados, visualizados, editados e removidos.

**Ator Primário:** Administrador do Sistema.

**Ator(es) Secundário(s):** Não existe(m).

**Pré-condições:** O ator deve estar logado no sistema.

**Pós-condições:** Gabinete criado, editado ou removido. Ou nenhuma, para a visualização de gabinete.

**Regras de Negócio:**

**[RN01]** - Para que um gabinete seja visualizado, editado ou removido, é necessário que se crie um gabinete antes.

**Fluxo básico:**

O fluxo básico é iniciado quando o ator seleciona a opção de criar um novo gabinete:

    1. O ator seleciona a opção de criar um gabinete.
    2. O ator preenche as informações requisitadas pelo sistema.
    3. O gabinete é criado pelo sistema.
    4. O caso de uso é encerrado.

**Fluxo alternativo FA01:**

O fluxo alternativo FA01 é iniciado quando o ator seleciona a opção de visualizar um gabinete:

    1. O ator seleciona a opção de visualizar um gabinete [FE01].
    2. O sistema exibe os gabinetes existentes.
    3. O ator escolhe um dos gabinetes para visualizar.
    4. O sistema exibe as informações do gabinete selecionado.
    5. O caso de uso é encerrado.

**Fluxo alternativo FA02:**

O fluxo alternativo FA02 é iniciado quando o ator seleciona a opção de editar um gabinete:

    1. O ator seleciona a opção de editar um gabinete [FE01].
    2. O sistema exibe os gabinetes existentes.
    3. O ator escolhe um dos gabinetes para editar.
    4. O sistema exibe as informações do gabinete selecionado de forma editável.
    5. O ator realiza as alterações.
    6. O caso de uso é encerrado.

**Fluxo alternativo FA03:**

O fluxo alternativo FA03 é iniciado quando o ator seleciona a opção de remover um gabinete:

    1. O ator seleciona a opção de remover um gabinete [FE01].
    2. O sistema exibe os gabinetes existentes.
    3. O ator escolhe um dos gabinetes para remover.
    4. O gabinete é removido do sistema.
    5. O caso de uso é encerrado.

**Fluxo de exceção FE01:**

Caso não exista nenhum gabinete cadastrado [RN01]:

    1. O sistema informa ao ator que não existe nenhum gabinete cadastrado.
    2. O sistema vai para o último passo do fluxo alternativo que estava (somente FA01, FA02 e FA03).

# UC02 - Manter Administrador de Gabinete

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite que administradores de gabinete sejam criados, visualizados, editados e removidos.

**Ator Primário:** Administrador do Sistema.

**Ator(es) Secundário(s):** Não existe(m).

**Pré-condições:** O ator deve estar logado no sistema.

**Pós-condições:** Administrador de gabinete criado, editado ou removido. Ou nenhuma, para a visualização do administrador de gabinete.

**Regras de Negócio:**

**[RN01]** - Deve existir pelo menos um gabinete.

**[RN02]** - Somente pode existir um administrador por gabinete.

**[RN03]** - Para que um administrador de gabinete seja visualizado, editado ou removido, é necessário que se crie um administrador de gabinete antes.

**Fluxo básico:**

O fluxo básico é iniciado quando o ator seleciona a opção de criar um novo administrador de gabinete:

    1. O ator seleciona a opção de criar um administrador de gabinete [FE01] [FE02].
    2. O ator preenche as informações requisitadas pelo sistema.
    3. O administrador de gabinete é criado pelo sistema.
    4. O caso de uso é encerrado.

**Fluxo alternativo FA01:**

O fluxo alternativo FA01 é iniciado quando o ator seleciona a opção de visualizar um administrador de gabinete:

    1. O ator seleciona a opção de visualizar um administrador de gabinete [FE03].
    2. O sistema exibe os administradores de gabinetes existentes.
    3. O ator escolhe um dos administradores de gabinete para visualizar.
    4. O sistema exibe as informações do administrador de gabinete selecionado.
    5. O caso de uso é encerrado.

**Fluxo alternativo FA02:**

O fluxo alternativo FA02 é iniciado quando o ator seleciona a opção de editar um administrador de gabinete:

    1. O ator seleciona a opção de editar um administrador de gabinete [FE03].
    2. O sistema exibe os administradores de gabinete existentes.
    3. O ator escolhe um dos administradores de gabinete para editar.
    4. O sistema exibe as informações do administrador de gabinete selecionado de forma editável.
    5. O ator realiza as alterações.
    6. As alterações são registradas pelo sistema.
    7. O caso de uso é encerrado.

**Fluxo alternativo FA03:**

O fluxo alternativo FA03 é iniciado quando o ator seleciona a opção de remover um administrador de gabinete:

    1. O ator seleciona a opção de remover um administrador de gabinete [FE03].
    2. O sistema exibe os administradores de gabinete existentes.
    3. O ator escolhe um dos administradores de gabinete para remover.
    4. O administrador de gabinete é removido do sistema.
    5. O caso de uso é encerrado.

**Fluxo de exceção FE01:**

Caso não exista nenhum gabinete [RN01]:

    1. O sistema informa que não existe nenhum gabinete.
    2. O sistema vai para o passo 4 do fluxo básico.

**Fluxo de exceção FE02:**

Caso todos os gabinetes já possuam administrador [RN02]:

    1. O sistema informa que todos os gabinetes já possuem administrador.
    2. O sistema vai para o passo 4 do fluxo básico.

**Fluxo de exceção FE03:**

Caso não exista nenhum administrador de gabinete cadastrado [RN03]:

    1. O sistema informa ao ator que não existe nenhum administrador de gabinete cadastrado.
    2. O sistema vai para o último passo do fluxo alternativo que estava (somente FA01, FA02 e FA03).

# UC03 - Enviar Boletim Eletrônico

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite enviar boletins eletrônicos para os contatos cadastrados nos contatos.

**Ator Primário:** Administrador do Sistema.

**Ator(es) Secundário(s):** Não existe(m).

**Pré-condições:** O ator deve estar logado no sistema. Ter contato(s) cadastrados.

**Pós-condições:** Boletim eletrônico enviado.

**Regras de Negócio:**

**[RN01]** - O boletim eletrônico deve ter um título.

**[RN02]** - Deve-se haver algum contato cadastrado para enviar o boletim eletrônico.

**Fluxo básico:**

    1. O ator digita o título do boletim eletrônico [RN01].
    2. O ator seleciona o(s) contato(s) que receberão o boletim eletrônico [RN02].
    3. O ator digita o texto do boletim eletrônico.
    4. O sistema envia o boletim eletrônico para o(s) contato(s) selecionado(s).
    5. O caso de uso é encerrado.

**Fluxo Alternativo:** Não existem fluxos alternativos para este caso de uso.

# UC04 - Buscar Boletim Eletrônico

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite visualizar boletins eletrônicos enviados anteriormente.

**Ator Primário:** Administrador de Gabinete.

**Ator(es) Secundário(s):** Não existe(m).

**Pré-condições:** O ator deve estar logado no sistema. Boletim eletrônico enviado anteriormente.

**Pós-condições:** Não há.

**Regras de Negócio:**

**[RN01]** - É necessário que haja algum boletim eletrônico enviado anteriormente.

**Fluxo básico:**

    1. O sistema exibe os boletins eletrônicos enviados anteriormente [FE01].
    2. O ator seleciona um boletim eletrônico.
    3. O sistema exibe o boletim eletrônico para o ator.
    4. O caso de uso é encerrado.

**Fluxo Alternativo:** Não existem fluxos alternativos para este caso de uso.

**Fluxo de exceção FE01:**

Caso não haja algum boletim eletrônico enviado anteriormente [RN01]:

    1. O sistema informa que não há nenhum boletim eletrônico enviado anteriormente.
    2. O sistema vai para o passo 4 do fluxo básico.

# UC05 - Designar Organizadores

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite que sejam designados Organizadores (de Agenda e de Contatos).

**Ator Primário:** Administrador de Gabinete.

**Ator(es) Secundário(s):** Não existe(m).

**Pré-condições:** O ator deve estar logado no sistema.

**Pós-condições:** O ator selecionado como Organizador de Agenda ou Organizador de Contatos.

**Fluxo básico:**

    1. O ator seleciona o novo organizador.
    2. O ator seleciona a opção de Organizador de Agenda ou Organizador de Contatos.
    3. O sistema define a pessoa selecionada como Organizador de Agenda ou Organizador de Contatos.
    4. O caso de uso é encerrado.

**Fluxo Alternativo:** Não existem fluxos alternativos para este caso de uso.

# UC06 - Enviar Documento

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Este caso de uso é extendido por outros quatro casos de uso, e permite enviar documentos ([Mala Direta](#uc07---enviar-mala-direta), [Ofício](#uc08---enviar-ofício), [Carta](#uc09---enviar-carta) e [Etiqueta](#uc10---enviar-etiqueta)) para os contatos cadastrados nos contatos.

**Ator Primário:** Administrador de Gabinete.

**Ator(es) Secundário(s):** Não existe(m).

**Pré-condições:** O ator deve estar logado no sistema. Ter contato(s) cadastrados.

**Pós-condições:** Documento enviado.

**Regras de Negócio:**

**[RN01]** - Um documento deve ter um tipo ([Mala Direta](#uc07---enviar-mala-direta), [Ofício](#uc08---enviar-ofício), [Carta](#uc09---enviar-carta) ou [Etiqueta](#uc10---enviar-etiqueta)).

**Fluxo básico:**

Especificado em:

1. [UC07 - Enviar Mala Direta](#uc07---enviar-mala-direta)
2. [UC08 - Enviar Ofício](#uc08---enviar-ofício)
3. [UC09 - Enviar Carta](#uc09---enviar-carta)
4. [UC10 - Enviar Etiqueta](#uc10---enviar-etiqueta)

**Fluxo Alternativo:** Não existem fluxos alternativos para este caso de uso.

# UC07 - Enviar Mala Direta

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite enviar uma Mala Direta para os contatos cadastrados nos contatos.

**Ator Primário:** Administrador de Gabinete.

**Ator(es) Secundário(s):** Não existe(m).

**Pré-condições:** O ator deve estar logado no sistema. Ter contato(s) cadastrados.

**Pós-condições:** Mala Direta enviada.

**Regras de Negócio:**

**[RN01]** - Deve haver um título.

**[RN02]** - O remetente deve ser especificado.

**[RN03]** - Deve-se haver algum contato cadastrado.

**[RN04]** - O documento deve ter corpo (não nulo).

**Fluxo básico:**

    1. O ator especifica o título do documento [RN01].
    2. O ator especifica o remetente do documento [RN02].
    2. O ator seleciona o(s) contato(s) que receberão o documento [RN03].
    4. O ator digita o texto a compor o documento [RN04].
    5. O sistema envia o documento para o(s) contato(s) selecionado(s).
    6. O caso de uso é encerrado.

**Fluxo Alternativo:** Não existem fluxos alternativos para este caso de uso.

# UC08 - Enviar Ofício

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite enviar um Ofício para os contatos cadastrados nos contatos.

**Ator Primário:** Administrador de Gabinete.

**Ator(es) Secundário(s):** Não existe(m).

**Pré-condições:** O ator deve estar logado no sistema. Ter contato(s) cadastrados.

**Pós-condições:** Ofício enviado.

**Regras de Negócio:**

**[RN01]** - Deve haver um título.

**[RN02]** - O remetente deve ser especificado.

**[RN03]** - Deve-se haver algum contato cadastrado.

**[RN04]** - O documento deve ter corpo (não nulo).

**Fluxo básico:**

    1. O ator especifica o título do documento [RN01].
    2. O ator especifica o remetente do documento [RN02].
    2. O ator seleciona o(s) contato(s) que receberão o documento [RN03].
    4. O ator digita o texto a compor o documento [RN04].
    5. O sistema envia o documento para o(s) contato(s) selecionado(s).
    6. O caso de uso é encerrado.

**Fluxo Alternativo:** Não existem fluxos alternativos para este caso de uso.

# UC09 - Enviar Carta

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite enviar uma Carta para os contatos cadastrados nos contatos.

**Ator Primário:** Administrador de Gabinete.

**Ator(es) Secundário(s):** Não existe(m).

**Pré-condições:** O ator deve estar logado no sistema. Ter contato(s) cadastrados.

**Pós-condições:** Carta enviada.

**Regras de Negócio:**

**[RN01]** - Deve haver um título.

**[RN02]** - O remetente deve ser especificado.

**[RN03]** - Deve-se haver algum contato cadastrado.

**[RN04]** - O documento deve ter corpo (não nulo).

**Fluxo básico:**

    1. O ator especifica o título do documento [RN01].
    2. O ator especifica o remetente do documento [RN02].
    2. O ator seleciona o(s) contato(s) que receberão o documento [RN03].
    4. O ator digita o texto a compor o documento [RN04].
    5. O sistema envia o documento para o(s) contato(s) selecionado(s).
    6. O caso de uso é encerrado.

**Fluxo Alternativo:** Não existem fluxos alternativos para este caso de uso.

# UC10 - Enviar Etiqueta

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite enviar uma Etiqueta para os contatos cadastrados nos contatos.

**Ator Primário:** Administrador de Gabinete.

**Ator(es) Secundário(s):** Não existe(m).

**Pré-condições:** O ator deve estar logado no sistema. Ter contato(s) cadastrados.

**Pós-condições:** Etiqueta enviada.

**Regras de Negócio:**

**[RN01]** - Deve haver um título.

**[RN02]** - O remetente deve ser especificado.

**[RN03]** - Deve-se haver algum contato cadastrado.

**[RN04]** - O documento deve ter corpo (não nulo).

**Fluxo básico:**

    1. O ator especifica o título do documento [RN01].
    2. O ator especifica o remetente do documento [RN02].
    2. O ator seleciona o(s) contato(s) que receberão o documento [RN03].
    4. O ator digita o texto a compor o documento [RN04].
    5. O sistema envia o documento para o(s) contato(s) selecionado(s).
    6. O caso de uso é encerrado.

**Fluxo Alternativo:** Não existem fluxos alternativos para este caso de uso.

# UC11 - Buscar Documento

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite visualizar documentos enviados anteriormente.

**Ator Primário:** Administrador de Gabinete.

**Ator(es) Secundário(s):** Não existe(m).

**Pré-condições:** O ator deve estar logado no sistema. Documento enviado anteriormente.

**Pós-condições:** Não há.

**Regras de Negócio:**

**[RN01]** - É necessário que haja algum documento enviado anteriormente.

**Fluxo básico:**

    1. O sistema exibe os documentos enviados anteriormente [FE01].
    2. O ator seleciona um documento.
    3. O sistema exibe o documento para o ator.
    4. O caso de uso é encerrado.

**Fluxo Alternativo:** Não existem fluxos alternativos para este caso de uso.

**Fluxo de exceção FE01:**

Caso não haja algum documento enviado anteriormente [RN01]:

    1. O sistema informa que não há nenhum documento enviado anteriormente.
    2. O sistema vai para o passo 4 do fluxo básico.

# UC12 - Gerenciar Tickets

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Este caso de uso é extendido por outros dois casos de uso, e permite gerenciar tickets ([Buscar Tickets](#uc13---buscar-tickets) e [Responder Ticket](#uc14---responder-ticket)).

**Ator Primário:** Administrador de Gabinete.

**Ator(es) Secundário(s):** Não existe(m).

**Pré-condições:** O ator deve estar logado no sistema. Ticket enviado anteriormente.

**Pós-condições:** Ticket respondido, quando se responde um ticket.

**Regras de Negócio:**

**[RN01]** - É necessário que haja algum ticket enviado anteriormente.

**Fluxo básico:**

Especificado em:

1. [UC13 - Buscar Tickets](#uc13---buscar-tickets)
2. [UC14 - Responder Ticket](#uc14---responder-ticket)

**Fluxo Alternativo:** Não existem fluxos alternativos para este caso de uso.

# UC13 - Buscar Tickets

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite visualizar tickets enviados anteriormente.

**Ator Primário:** Administrador de Gabinete.

**Ator(es) Secundário(s):** Não existe(m).

**Pré-condições:** O ator deve estar logado no sistema. Ticket enviado anteriormente.

**Pós-condições:** Não existe.

**Regras de Negócio:**

**[RN01]** - É necessário que haja algum ticket enviado anteriormente.

**Fluxo básico:**

    1. O sistema exibe os tickets enviados anteriormente [FE01].
    2. O ator seleciona um ticket.
    3. O sistema exibe o ticket para o ator.
    4. O caso de uso é encerrado.

**Fluxo Alternativo:** Não existem fluxos alternativos para este caso de uso.

**Fluxo de exceção FE01:**

Caso não haja algum ticket enviado anteriormente [RN01]:

    1. O sistema informa que não há nenhum ticket enviado anteriormente.
    2. O sistema vai para o passo 4 do fluxo básico.

# UC14 - Responder Ticket

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite responder um ticket enviado anteriormente.

**Ator Primário:** Administrador de Gabinete.

**Ator(es) Secundário(s):** Não existe(m).

**Pré-condições:** O ator deve estar logado no sistema. Ticket enviado anteriormente.

**Pós-condições:** Ticket respondido.

**Regras de Negócio:**

**[RN01]** - É necessário que haja algum ticket enviado anteriormente.

**Fluxo básico:**

    1. O sistema exibe os tickets enviados anteriormente [FE01].
    2. O ator seleciona um ticket.
    3. O ator responde o ticket.
    4. O sistema registra a resposta do ticket.
    5. O caso de uso é encerrado.

**Fluxo Alternativo:** Não existem fluxos alternativos para este caso de uso.

**Fluxo de exceção FE01:**

Caso não haja algum ticket enviado anteriormente [RN01]:

    1. O sistema informa que não há nenhum ticket enviado anteriormente.
    2. O sistema vai para o passo 5 do fluxo básico.

# UC15 - Manter Grupo de Contatos

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite que seja criado um grupo de contatos, de qualquer tamanho, para utilização no sistema.

**Ator Primário:** Organizador de Contatos.

**Ator(es) Secundário(s):** Não existe(m).

**Pré-condições:** O ator deve estar logado no sistema. Deve haver pelo menos um contato cadastrado no sistema.

**Pós-condições:** O sistema deve apresentar um grupo de contatos segundo as especificações dadas pelo ator.

**Regras de Negócio:**

**[RN01]** - É necessário que haja algum contato cadastrado no sistema.
**[RN02]** - O grupo de contatos deve possuir uma identificação.

**Fluxo básico:**

O fluxo básico é iniciado quando o ator seleciona a opção de criar um grupo de contatos.

    1. O ator define um nome para o grupo de contatos.
    2. O ator escolhe os contatos que farão parte do grupo.
    3. O sistema cria o grupo de contatos.
    4. O caso de uso é encerrado.

**Fluxo alternativo FA01:**

O fluxo alternativo FA01 é iniciado quando o ator escolhe a opção de remover um grupo de contatos do sistema.

    1. O sistema mostra os grupos de contatos existentes no sistema.
    2. O ator escolhe os grupos que deseja remover.
    3. O sistema confirma que o ator deseja remover os grupos selecionados.
    4. O sistema remove os grupos selecionados pelo ator.
    5. O sistema vai para o passo 4 do fluxo básico.

**Fluxo alternativo FA02:**

O fluxo alternativo FA02 é iniciado quando o ator escolhe a opção de editar um grupo de contatos do sistema.

    1. O sistema mostra os grupos de contatos existentes no sistema.
    2. O ator escolhe o grupo que deseja editar.
    3. O ator atualiza os campos que deseja alterar.
    4. O sistema salva as alterações feitas.
    5. O sistema vai para o passo 4 do fluxo básico.

**Fluxo alternativo FA03:**

O fluxo alternativo FA03 é iniciado quando o ator escolhe a opção de deletar um grupo de contatos do sistema.

    1. O sistema mostra os grupos de contatos existentes no sistema.
    2. O ator escolhe os grupos que deseja deletar.
    3. O sistema confirma que o ator deseja deletar os grupos selecionados.
    4. O sistema deleta os grupos selecionados.
    5. O sistema vai para o passo 4 do fluxo básico.

**Fluxo de exceção FE01:**

O fluxo de exceção é iniciado quando o ator tenta realizar o fluxo básico sem que haja contatos previamente cadastrados no sistema [RN01].

    1. O sistema informa que não há contatos cadastrados no sistema.
    2. O sistema vai para o passo 4 do fluxo básico.

**Fluxo de exceção FE02:**

O fluxo de exceção é iniciado quando o ator tenta realizar os fluxos descritos em [FA01], [FA02] e [FA03] sem que haja grupos de contatos previamente cadastrados no sistema.

    1. O sistema informa que não há grupos de contatos cadastrados no sistema.
    2. O sistema vai para o passo 4 do fluxo básico.

# UC16 - Manter Cidadão

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite que cidadãos sejam criados, visualizados, editados e removidos.

**Ator Primário:** Cidadão.

**Ator(es) Secundário(s):** Administrador do Sistema.

**Pré-condições:** O ator deve estar logado no sistema caso seja um Administrador de Sistema. Caso contrário, não há pré-condições.

**Pós-condições:** Cadastro válido de um cidadão específico no sistema.

**Regras de Negócio:** 

**[RN01]** - Para se cadastrar, é necessário que o cidadão não possua um cadastro válido no sistema.

**[RN02]** - Apenas o Administrador de Sistema pode deletar o cadastro de um cidadão.

**Fluxo básico:**

O fluxo básico começa quando o ator seleciona a opção de criar um cadastro como cidadão no sistema.

    1. O ator preenche as informações requisitadas pelo sistema.
    2. O sistema valida as informações fornecidas e cria o cadastro do ator.
    3. O sistema mostra ao usuário a tela de login.
    4. O fluxo básico é encerrado.

**Fluxo alternativo FA01:**

O fluxo alternativo FA01 começa com o ator logado, quando este seleciona a opção de editar o cadastro.

    1. O ator atualiza os campos que quer alterar.
    2. O sistema valida as alterações e as salva.
    3. O sistema pula para o passo 4 do fluxo básico.

**Fluxo alternativo FA02:**

O fluxo alternativo FA02 começa com o ator logado, quando este seleciona a opção de remover o cadastro.

    1. O sistema valida que o usuário quer remover o cadastro.
    2. O sistema realiza o logout do usuário e remove seu cadastro.
    3. O sistema pula para o passo 4 do fluxo básico.

**Fluxo alternativo FA03:**

O fluxo alternativo FA03 começa com o ator logado, quando este seleciona a opção de deletar o cadastro.

    1. O sistema checa as credenciais do ator[RN02].
    2. O ator seleciona os cadastros que deseja deletar.
    3. O sistema valida que o ator deseja deletar os cadastros selecionados.
    4. O sistema deleta os cadastros permanentemente.
    5. O sistema pula para o passo 4 do fluxo básico.

**Fluxo de exceção FE01:**

Ocorre caso a **[RN01]** não seja cumprida no fluxo básico.

    1. O sistema informa ao usuário que este já possui um cadastro válido no sistema.
    2. O sistema pula para o passo 3 do fluxo básico.

**Fluxo de Exceção FE02:**

Ocorre caso a **[RN02]** não seja cumprida no **[FA03]**.

    1. O sistema informa que o ator não possui as permissões necessárias para realizar esse tipo de ação.
    2. O sistema pula para o passo 4 do fluxo básico.

# UC17 - Manter Organizador

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite que organizadores sejam criados, visualizados, editados e removidos.

**Ator Primário:** Administrador de Gabinete.

**Ator(es) Secundário(s):** Não existe(m).

**Pré-condições:** O ator deve estar logado no sistema.

**Pós-condições:** Organizador criado, editado ou removido. Ou nenhuma, para a visualização de gabinete.

**Regras de Negócio:**

**[RN01]** - Para que um organizador seja visualizado, editado ou removido, é necessário que se crie um organizador antes.

**Fluxo básico:**

O fluxo básico é iniciado quando o ator seleciona a opção de criar um novo organizador:

    1. O ator seleciona a opção de criar um organizador.
    2. O ator preenche as informações requisitadas pelo sistema, inclusive escolhendo o tipo de organizador (de Agenda ou de Contatos).
    3. O organizador é criado pelo sistema.
    4. O caso de uso é encerrado.

**Fluxo alternativo FA01:**

O fluxo alternativo FA01 é iniciado quando o ator seleciona a opção de visualizar um organizador:

    1. O ator seleciona a opção de visualizar um organizador [FE01].
    2. O sistema exibe os organizadores existentes.
    3. O ator escolhe um dos organizadores para visualizar.
    4. O sistema exibe as informações do organizador selecionado.
    5. O caso de uso é encerrado.

**Fluxo alternativo FA02:**

O fluxo alternativo FA02 é iniciado quando o ator seleciona a opção de editar um organizador:

    1. O ator seleciona a opção de editar um organizador [FE01].
    2. O sistema exibe os organizadores existentes.
    3. O ator escolhe um dos organizadores para editar.
    4. O sistema exibe as informações do organizador selecionado de forma editável.
    5. O ator realiza as alterações.
    6. As alterações são registradas pelo sistema.
    7. O caso de uso é encerrado.

**Fluxo alternativo FA03:**

O fluxo alternativo FA03 é iniciado quando o ator seleciona a opção de remover um organizador:

    1. O ator seleciona a opção de remover um organizador [FE01].
    2. O sistema exibe os organizadores existentes.
    3. O ator escolhe um dos organizadores para remover.
    4. O organizador é removido do sistema.
    5. O caso de uso é encerrado.

**Fluxo de exceção FE01:**

Caso não exista nenhum organizador cadastrado [RN01]:

    1. O sistema informa ao ator que não existe nenhum organizador cadastrado.
    2. O sistema vai para o último passo do fluxo alternativo que estava (somente FA01, FA02 e FA03).

# UC18 - Enviar Ticket

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite enviar um ticket para um dos gabinetes disponíveis.

**Ator Primário:** Cidadão.

**Ator(es) Secundário(s):** Não existe(m).

**Pré-condições:** O ator deve estar logado no sistema.

**Pós-condições:** Ticket enviado.

**Regras de Negócio:**

**[RN01]** - Deve existir algum gabinete.

**[RN02]** - O ticket deve ter um título.

**[RN03]** - O ticket deve ter corpo (não nulo).

**Fluxo básico:**

O fluxo básico é iniciado quando o ator seleciona a opção de enviar um novo ticket:

    1. O ator seleciona a opção de enviar um novo ticket.
    2. O ator seleciona um dos gabinetes para enviar o ticket [FE01].
    3. O ator especifica o título do ticker [RN02].
    4. O ator digita o texto a compor o ticket [RN03].
    5. O sistema envia o documento para o gabinete selecionado.
    6. O caso de uso é encerrado.

**Fluxo alternativo:** Não existem fluxos alternativos para este caso de uso.

**Fluxo de exceção FE01:**

Caso não exista nenhum gabinete cadastrado [RN01]:

    1. O sistema informa ao ator que não existe nenhum gabinete cadastrado.
    2. O sistema vai para o último passo do fluxo alternativo que estava (somente FA01, FA02 e FA03).

# UC19 - Manter Contato

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite ao Organizador de Contatos gerenciar os contatos do parlamentar.

**Ator Primário:** Organizador de Contatos

**Ator(es) Secundário(s):** Não existem.

**Pré-condições:** O ator deve estar logado no sistema

**Pós-condições:** O sistema deve realizar as funções CRUD de acordo com o fluxo selecionado pelo usuário.

**Regras de Negócio:** 

**[RN01]** - Para que um contato seja deletado ou removido, deve haver algum contato cadastrado no sistema.

**Fluxo básico:**

O fluxo básico se inicia quando o ator seleciona a opção de criar um contato no sistema.

    1. O ator preenche as informações do contato.
    2. O sistema salva o contato.
    3. O fluxo básico é encerrado.

**Fluxo alternativo [FA01]:**

O **[FA01]** se inicia quando o ator seleciona a opção de editar um contato.

    1. O ator preenche os campos que deseja atualizar.
    2. O sistema atualiza os campos preenchidos.
    3. O sistema pula para o passo 3 do fluxo básico

**Fluxo alternativo [FA02]:**

O **[FA02]** se inicia quando o ator seleciona a opção de remover um contato.

    1. O ator seleciona os contatos que deseja remover.
    2. O sistema verifica se o ator deseja remover os contatos selecionados e os remove.
    3. O sistema pula para o passo 3 do fluxo básico.

**Fluxo alternativo [FA03]:**

O **[FA03]** se inicia quando o ator seleciona a opção de deletar um contato.

    1. O ator seleciona os contatos que deseja deletar.
    2. O sistema verifica se o ator deseja deletar os contatos selecionados e os deleta.
    3. O sistema pula para o passo 3 do fluxo básico.

**Fluxo de exceção [FE01]:**

O **[FE01]** se inicia se o ator selecionar o **[FA02]** ou o **[FA03]** sem um contato previamente cadastrado no sistema.

    1. O sistema informa que não há contatos cadastrados.
    2. O sistema pula para o passo 3 do fluxo básico.