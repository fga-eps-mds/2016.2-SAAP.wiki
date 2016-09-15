#  Manter Cidadão

## 1. Campos Corretamente Preenchidos

**Descrição:**
* O ator preenche corretamente as informações requisitadas.

**Pré-Condição:**
* Não estar cadastrado no sistema.

**Pós-Condição:** 
* Cadastro válido de um cidadão é efetuado.

## 2. Cadastrar Cidadão Com Campos em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando a existência de um campo em branco ao efetuar o cadastro.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher um dos campos de cadastro.

**Pós-Condição:**
* Cadastro de Cidadão não é efetuado.
* Mensagem de erro informando o campo que foi deixado em branco.
* Mensagem de alerta "Campo obrigatório em branco".

**Pós-Condição:**
* Cadastro de Cidadão não é efetuado.
* Mensagem de erro informando o campo que foi deixado em branco.
* Mensagem de alerta "Campo obrigatório em branco".

**Dados Necessários:**
* Nome Completo.
* Nome de Usuário.
* Email.
* Senha. 
* Data de Nascimento.
* Sexo.
* Município.
* Unidade Federativa.

## 3. Cadastro com Email inválido

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o email fornecido não foi preenchido corretamente.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher corretamente o campo de email.

**Pós-Condição:**
* Cadastro de Cidadão não é efetuado.
* Mensagem de erro informando o campo que o email foi preenchido incorretamente.
* Mensagem de alerta "Campo obrigatório em branco".

**Dados Necessários:**
* Email.

## 4. Cadastrar com Confirmação de Email Incorreta:

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o email confirmado não confere com o email fornecido.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Preencher o campo de Confirmação de Email com um email diferente.

**Pós-Condição:**
* Cadastro de Cidadão não é efetuado.
* Mensagem de erro informando que o email confirmado não confere com o email fornecido.

**Dados Necessários:**
* Email.

## 5. Cadastrar com Nome de Usuário Existente:

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o nome de usuário informado já existe.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Preencher o campo de Nome de Usuário com um usuário já existente.

**Pós-Condição:**
* Cadastro de Cidadão não é efetuado.
* Mensagem de erro informando que o Nome de Usuário já está em uso.

**Dados Necessários:**
* Nome de Usuário.

## 6. Cadastrar Senha Incorreta:

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que a senha fornecida possui menos de 6 caracteres.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Preencher o campo de senha com menos de 6 caracteres.

**Pós-Condição:**
* Cadastro de Cidadão não é efetuado.
* Mensagem de erro informando que a senha fornecida precisa ter 6 ou mais caracteres.

**Dados Necessários:**
* Senha.

## 7. Cadastrar com Confirmação de Senha Incorreta:

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que a senha confirmada não confere com a senha fornecida.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Preencher o campo de Confirmação de Senha com uma senha diferente.

**Pós-Condição:**
* Cadastro de Cidadão não é efetuado.
* Mensagem de erro informando que a senha confirmada não confere com a senha fornecida.

**Dados Necessários:**
* Senha.

## 8. Cadastrar com Data de Nascimento em Branco:

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que a data de nascimento não foi preenchida.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de Data de Nascimento.

**Pós-Condição:**
* Cadastro de Cidadão não é efetuado.
* Mensagem de erro informando que a data de nascimento não foi fornecida.

**Dados Necessários:**
* Data de Nascimento.

## 9. Cadastrar com Campo de Sexo em Branco:

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o campo de sexo não foi preenchido.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de Sexo.

**Pós-Condição:**
* Cadastro de Cidadão não é efetuado.
* Mensagem de erro informando que o sexo não foi fornecido.

**Dados Necessários:**
* Sexo.

## 10. Cadastrar com Município Em Branco:

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o campo referente ao Município não foi preenchido.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de Município.

**Pós-Condição:**
* Cadastro de Cidadão não é efetuado.
* Mensagem de erro informando que o campo do Município não foi preenchido.

**Dados Necessários:**
* Município.

## 11. Cadastrar com Unidade Federativa em Branco:

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o usuário não selecionou uma Unidade Federativa.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não selecionar uma Unidade Federativa durante o cadastro.

**Pós-Condição:**
* Cadastro de Cidadão não é efetuado.
* Mensagem de erro informando que o campo de Unidade Federativa está em branco.

**Dados Necessários:**
* Unidade Federativa.

#Manter Contato

## 1. Campos Corretamente Preenchidos

**Descrição:**
* O ator preenche corretamente as informações requisitadas

**Pré-Condição:**
* Esta logado no sistema

**Pós-Condição:**
*O sistema deve realizar as funções CRUD de acordo com o fluxo selecionado pelo usuário

##2. Cadastrar Contato Com Campos em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando a existência de um campo em branco ao efetuar o cadastro.

**Pré-Condição:**
* Contato não cadastrado no sistema.
* Não preencher um dos campos de cadastro.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando o campo que foi deixado em branco.
* Mensagem de alerta "Campo obrigatório em branco".

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando o campo que foi deixado em branco.
* Mensagem de alerta "Campo obrigatório em branco".

**Dados Necessários:**
* Nome Completo.
* Nome de Usuário.
* Email.
* Senha. 
* Data de Nascimento.
* Sexo.
* Município.
* Unidade Federativa.

## 3. Cadastro com Email inválido

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o email fornecido não foi preenchido corretamente.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher corretamente o campo de email.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando o campo que o email foi preenchido incorretamente.
* Mensagem de alerta "Campo obrigatório em branco".

**Dados Necessários:**
* Email.

## 4. Cadastrar com Confirmação de Email Incorreta:

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o email confirmado não confere com o email fornecido.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Preencher o campo de Confirmação de Email com um email diferente.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o email confirmado não confere com o email fornecido.

**Dados Necessários:**
* Email.

## 5. Cadastrar com Nome de Usuário Existente:

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o nome de usuário informado já existe.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Preencher o campo de Nome de Usuário com um usuário já existente.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o Nome de Usuário já está em uso.

**Dados Necessários:**
* Nome de Usuário.

## 6. Cadastrar Senha Incorreta:

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que a senha fornecida possui menos de 6 caracteres.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Preencher o campo de senha com menos de 6 caracteres.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que a senha fornecida precisa ter 6 ou mais caracteres.

**Dados Necessários:**
* Senha.

## 7. Cadastrar com Confirmação de Senha Incorreta:

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que a senha confirmada não confere com a senha fornecida.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Preencher o campo de Confirmação de Senha com uma senha diferente.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que a senha confirmada não confere com a senha fornecida.

**Dados Necessários:**
* Senha.

## 8. Cadastrar com Data de Nascimento em Branco:

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que a data de nascimento não foi preenchida.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de Data de Nascimento.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que a data de nascimento não foi fornecida.

**Dados Necessários:**
* Data de Nascimento.

## 9. Cadastrar com Campo de Sexo em Branco:

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o campo de sexo não foi preenchido.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de Sexo.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o sexo não foi fornecido.

**Dados Necessários:**
* Sexo.

## 10. Cadastrar com Município Em Branco:

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o campo referente ao Município não foi preenchido.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de Município.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo do Município não foi preenchido.

**Dados Necessários:**
* Município.

## 11. Cadastrar com Unidade Federativa em Branco:

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o usuário não selecionou uma Unidade Federativa.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não selecionar uma Unidade Federativa durante o cadastro.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo de Unidade Federativa está em branco.

**Dados Necessários:**
* Unidade Federativa.

#  Enivar Ticket

## 1. Campos Corretamente Preenchidos

**Descrição:**
* O ator preenche corretamente as informações requisitadas.

**Pré-Condição:**
* Estar devidamente cadastrado no sistema.
* Estar devidamente logado no sistema.

**Pós-Condição:** 
* Ticket é enviado com sucesso.

## 2. Enviar Ticket Com Campos Obrigatórios Todos em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando a existência de 
  um campo, cujo preenchimento é obrigatório, em branco.

**Pré-Condição:**
* Estar devidamente cadastrado no sistema.
* Estar devidamente logado no sistema.
* Não preencher os campos obrigatórios de envio do ticket.

**Pós-Condição:** 
* Envio de Ticket não é efetuado.
* Mensagem de erro informando que campos obrigatórios foram deixados em branco.


**Dados Necessários:**
* Tipo 
* Assunto
* Descrição

## 3. Cadastrar com Tipo em Branco:

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o Tipo não foi preenchido.

**Pré-Condição:**
* Estar devidamente cadastrado no sistema.
* Estar devidamente logado no sistema.
* Não preencher o campo Tipo.

**Pós-Condição:** 
* Envio de Ticket não é efetuado.
* Mensagem de erro informando que o Tipo foi deixado em branco.

**Dados Necessários:**
* Tipo.

## 4. Cadastrar com Assunto em Branco:

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o Assunto não foi preenchido.

**Pré-Condição:**
* Estar devidamente cadastrado no sistema.
* Estar devidamente logado no sistema.
* Não preencher o campo Assunto.

**Pós-Condição:** 
* Envio de Ticket não é efetuado.
* Mensagem de erro informando que o Assunto foi deixado em branco.

**Dados Necessários:**
* Assunto.

## 5. Cadastrar com a Descrição em Branco:

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que a Descrição não foi preenchida.

**Pré-Condição:**
* Estar devidamente cadastrado no sistema.
* Estar devidamente logado no sistema.
* Não preencher o campo Descrição.

**Pós-Condição:** 
* Envio de Ticket não é efetuado.
* Mensagem de erro informando que a Descrição foi deixada em branco.

**Dados Necessários:**
* Descrição.