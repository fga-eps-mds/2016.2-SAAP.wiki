# Especificação de Casos de Uso
# Índice

13. [**UC1 - Manter Cidadão***](#uc1---manter-cidadão)
14. [**UC2 - Manter Organizador***](#uc2---manter-organizador)
15. [**UC3 - Enviar Ticket***](#uc3---enviar-ticket)
16. [**UC4 - Manter Contato***](#uc4---manter-contato)

***

# UC1 - Manter Cidadão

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

# UC2 - Manter Organizador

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

# UC3 - Enviar Ticket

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

# UC4 - Manter Contato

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