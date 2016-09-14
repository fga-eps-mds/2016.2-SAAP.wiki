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

**Pré-condições:** 
- O ator deve estar logado no sistema caso seja um Administrador de Sistema. Caso contrário, não há pré-condições.
-  Para se cadastrar, é necessário que o cidadão não possua um cadastro válido no sistema

**Pós-condições:** Cadastro válido de um cidadão específico no sistema.

**Fluxo básico:**

O fluxo básico começa quando o ator seleciona a opção de criar um cadastro como cidadão no sistema.

    1. O ator acessa a página principal do sistema.[Ver FA01~FA03]
    2. O ator acessa a área de cadastro.
    3. O ator preenche as informações requisitadas pelo sistema.[Ver RN01]
    4. O sistema valida as informações fornecidas .[Ver RN04~RN05, Ver FE01]
    4. O sistema cria o usuário.
    5. O sistema mostra ao usuário a tela de login.
    6. O fluxo básico é encerrado.

**Fluxo alternativo FA01: Alterar Dados**

    1. O ator realiza o login no sistema.
    2. O ator redireciona-se a página de dados.
    3. O ator atualiza os campos que quer alterar.[Ver RN02]
    4. O sistema valida as alterações e as salva.[Ver RN03]
    5. O sistema pula para o passo 6 do fluxo básico.

**Fluxo alternativo FA02: Excluir Conta**

    1. O ator realiza o login no sistema.
    2. O ator redireciona-se a página de dados.
    3. O ator seleciona a opção de excluir conta.
    4. O sistema solicita a senha do usuário para remover o cadastro.[Ver RN06]
    5. O sistema realiza o logout do usuário e remove seu cadastro.
    6. O sistema pula para o passo 6 do fluxo básico.

**Fluxo de exceção FE01: Usuário não único**

    1. O sistema informa ao usuário que este já possui um cadastro válido no sistema.
    2. O sistema pula para o passo 3 do fluxo básico.

# UC2 - Manter Organizador

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite que organizadores sejam criados, visualizados, editados e removidos.

**Ator Primário:** Administrador de Gabinete.

**Pré-condições:** O ator deve estar logado no sistema, Para que um organizador seja visualizado, editado ou removido, é necessário que se crie um organizador antes.

**Pós-condições:** Organizador criado, editado ou removido. Ou nenhuma, para a visualização de gabinete.

**Fluxo básico:**

    1. O ator seleciona a opção de criar um novo organizador.
    2. O ator preenche as informações requisitadas pelo sistema. [Ver RN06]
    3. O sistema verifica as informações.[Ver RN07]
    4. O organizador é criado pelo sistema.
    5. O caso de uso é encerrado.[Ver FA01]

**Fluxo alternativo FA01: Visualizar Organizadores**

    1. O ator seleciona a opção de visualizar um organizador [FE01]. 
    2. O sistema exibe os organizadores existentes.
    3. O ator seleciona um dos organizadores para visualizar.
    4. O sistema exibe as informações do organizador selecionado.
    5. O caso de uso é encerrado.

**Fluxo alternativo FA02: Editar Organizadores**

    1. O ator seleciona a opção de editar um organizador [FE01].
    2. O sistema exibe os organizadores existentes.
    3. O ator seleciona um dos organizadores para editar.
    4. O sistema exibe as informações do organizador selecionado de forma editável.[Ver RN08]
    5. O ator realiza as alterações.
    6. As alterações são registradas pelo sistema.
    7. O caso de uso é encerrado.

**Fluxo alternativo FA03: Remover Organizadores**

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

**Pré-condições:** 
- O ator deve estar logado no sistema
- Deve existir algum gabinete.

**Pós-condições:** Ticket enviado.

**Fluxo básico:**

O fluxo básico é iniciado quando o ator seleciona a opção de enviar um novo ticket:

    1. O ator seleciona a opção de enviar um novo ticket.
    2. O ator seleciona um dos gabinetes para enviar o ticket [FE01].
    3. O ator especifica o título do ticker [RN12].
    4. O ator digita o texto a compor o ticket [RN13].
    5. O sistema envia o documento para o gabinete selecionado.
    6. O caso de uso é encerrado.

**Fluxo alternativo:** Não existem fluxos alternativos para este caso de uso.

**Fluxo de exceção: **Não existem Fluxos de Exceção para este caso de uso.

# UC4 - Manter Contato

[Clique aqui para voltar ao índice](#Índice)

**Descrição sucinta:** Permite ao Organizador de Contatos gerenciar os contatos do parlamentar.

**Ator Primário:** Organizador de Contatos

**Pré-condições:** 
- O ator deve estar logado no sistema. 
- Devem haver contatos no sistema

**Pós-condições:** O sistema deve realizar as funções CRUD de acordo com o fluxo selecionado pelo usuário.

**Fluxo básico:**

O fluxo básico se inicia quando o ator seleciona a opção de criar um contato no sistema.

    1. O ator preenche as informações do contato.
    2. O sistema verifica as informações. [Ver RN11]
    2. O sistema salva o contato.
    3. O fluxo básico é encerrado.

**Fluxo alternativo [FA01]: Editar Contatos**

    1. O ator preenche os campos que deseja atualizar.
    2. O sistema atualiza os campos preenchidos.
    3. O sistema pula para o passo 3 do fluxo básico

**Fluxo alternativo [FA02]: Remover Contatos**

    1. O ator seleciona os contatos que deseja remover.
    2. O sistema verifica se o ator deseja remover os contatos selecionados e os remove.
    3. O sistema pula para o passo 3 do fluxo básico.

**Fluxo de exceção [FE01]: Visualizar contatos sem prévia existência de um**

    1. O sistema informa que não há contatos cadastrados.
    2. O sistema pula para o passo 3 do fluxo básico.