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

## 4. Cadastrar com Confirmação de Email Incorreta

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

## 5. Cadastrar com Nome de Usuário Existente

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

## 6. Cadastrar Senha Incorreta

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

## 7. Cadastrar com Confirmação de Senha Incorreta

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

## 8. Cadastrar com Data de Nascimento em Branco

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

## 9. Cadastrar com Campo de Sexo em Branco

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

## 10. Cadastrar com Município Em Branco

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

## 11. Cadastrar com Unidade Federativa em Branco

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

## 4. Cadastrar com Confirmação de Email Incorreta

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

## 5. Cadastrar com Nome de Usuário Existente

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

## 6. Cadastrar Senha Incorreta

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

## 7. Cadastrar com Confirmação de Senha Incorreta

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

## 8. Cadastrar com Data de Nascimento em Branco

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

## 9. Cadastrar com Campo de Sexo em Branco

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

## 10. Cadastrar com Município Em Branco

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

## 11. Cadastrar com Unidade Federativa em Branco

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

## 3. Cadastrar com Tipo em Branco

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

## 4. Cadastrar com Assunto em Branco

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

## 5. Cadastrar com a Descrição em Branco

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

#  Manter Organizador

## 1. Campos Corretamente Preenchidos

**Descrição:**
* O ator preenche corretamente as informações requisitadas.

**Pré-Condição:**
* Não estar cadastrado no sistema.

**Pós-Condição:** 
* Cadastro válido de Contato é efetuado.

## 2. Cadastrar Contato Com Campos em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando a existência de um campo em branco ao efetuar o cadastro.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher um dos campos de cadastro.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando o campo que foi deixado em branco.
* Mensagem de alerta "Campo obrigatório em branco".

**Pós-Condição:**
* Cadastro de Contatos não é efetuado.
* Mensagem de erro informando o campo que foi deixado em branco.
* Mensagem de alerta "Campo obrigatório em branco".

**Dados Necessários:**
* Nome Completo.
* Telefone Celular.
* Telefone Residencial.
* Telefone Comercial.
* Fax.
* Endereço.
* Cidade.
* Estado.
* CEP.
* Email. 
* Data de Nascimento.
* Sexo.
* CPF.
* RG.
* Título.
* Título de Eleitor.
* Zona.
* Seção.
* Profissão.
* Cargo.
* Empresa.
* Nome do Dependente.
* Aniversário do Dependente.
* Parentesco do Dependente.
* Partido do Dependente.
* Data de Filiação do Dependente.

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

## 4. Cadastrar com Nome de Usuário Existente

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

## 5. Cadastrar com Data de Nascimento em Branco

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

## 6. Cadastrar com Campo de Sexo em Branco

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

## 7. Cadastrar com Endereço Em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o campo referente ao Endereço não foi preenchido.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de Endereço.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo do Endereço não foi preenchido.

**Dados Necessários:**
* Endereço.

## 8. Cadastrar com Cidade Em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o campo referente ao Cidade não foi preenchido.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de Cidade.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo do Cidade não foi preenchido.

**Dados Necessários:**
* Cidade.

## 9. Cadastrar com Estado Em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o campo referente ao Estado não foi preenchido.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de Estado.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo do Estado não foi preenchido.

**Dados Necessários:**
* Estado.

## 10. Cadastrar com CEP Em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o campo referente ao CEP não foi preenchido.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de CEP.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo do CEP não foi preenchido.

**Dados Necessários:**
* CEP.

## 11. Cadastrar com RG em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o usuário não preencheu o campo referente a RG.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de RG.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo de RG está em branco.

**Dados Necessários:**
* RG.

## 12. Cadastrar com CPF em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o usuário não preencheu o campo referente a CPF.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de CPF.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo de CPF está em branco.

**Dados Necessários:**
* CPF.

## 13. Cadastro com CPF inválido

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o CPF fornecido foi preenchido com menos que 11 dígitos..

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher corretamente o campo de CPF.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo CPF foi preenchido incorretamente.
* Mensagem de alerta "Campo obrigatório em branco".

**Dados Necessários:**
* CPF.

## 14. Cadastro com Telefone Celular inválido

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o Celular fornecido foi preenchido com menos que 9 dígitos.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher corretamente o campo de Celular.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo Celular foi preenchido incorretamente.
* Mensagem de alerta "Campo Inválido".

**Dados Necessários:**
* Telefone Celular.

## 15. Cadastro com Telefone Residencial inválido

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o Residencial fornecido foi preenchido com menos que 8 dígitos.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher corretamente o campo de Residencial.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo Residencial foi preenchido incorretamente.
* Mensagem de alerta "Campo Inválido".

**Dados Necessários:**
* Telefone Residencial.

## 16. Cadastro com Telefone Comercial inválido

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o Comercial fornecido foi preenchido com menos que 8 dígitos.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher corretamente o campo de Comercial.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo Comercial foi preenchido incorretamente.
* Mensagem de alerta "Campo Inválido".

**Dados Necessários:**
* Telefone Comercial.

## 17. Cadastro com DDD de Telefone Celular inválido

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o DDD fornecido foi preenchido com menos que 2 dígitos.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher corretamente o campo de DDD.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo DDD foi preenchido incorretamente.
* Mensagem de alerta "Campo Inválido".

**Dados Necessários:**
*DDD.

## 18. Cadastro com DDD de Telefone Residencial inválido

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o DDD fornecido foi preenchido com menos que 2 dígitos.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher corretamente o campo de DDD.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo DDD foi preenchido incorretamente.
* Mensagem de alerta "Campo Inválido".

**Dados Necessários:**
*DDD.

## 19. Cadastro com DDD de Telefone Comercial inválido

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o DDD fornecido foi preenchido com menos que 2 dígitos.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher corretamente o campo de DDD.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo DDD foi preenchido incorretamente.
* Mensagem de alerta "Campo Inválido".

**Dados Necessários:**
*DDD.

## 20. Cadastro com DDD de FAX inválido

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o DDD fornecido foi preenchido com menos que 2 dígitos.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher corretamente o campo de DDD.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo DDD foi preenchido incorretamente.
* Mensagem de alerta "Campo Inválido".

**Dados Necessários:**
*DDD.

## 21. Cadastro com FAX inválido

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o Comercial fornecido foi preenchido com menos que 8 dígitos.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher corretamente o campo de Comercial.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo Comercial foi preenchido incorretamente.
* Mensagem de alerta "Campo Inválido".

**Dados Necessários:**
* Telefone Comercial.

## 22. Cadastrar com DDD de Celular em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o usuário não preencheu o campo referente a DDD.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de DDD.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo de DDD está em branco.

**Dados Necessários:**
* DDD.

## 23. Cadastrar com DDD de Telefone Residencial em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o usuário não preencheu o campo referente a DDD.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de DDD.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo de DDD está em branco.

**Dados Necessários:**
* DDD.

## 24. Cadastrar com DDD de Telefone Comercial em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o usuário não preencheu o campo referente a DDD.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de DDD.

**Pós-Condição:**
* Cadastro de Organizador não é efetuado.
* Mensagem de erro informando que o campo de DDD está em branco.

**Dados Necessários:**
* DDD.


## 25. Cadastrar com Título não selecionado

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o usuário não selecionou um título.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não selecionar o campo de Título.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo de Título não foi selecionado.
* Mensagem de alerta: "Selecione um título".

**Dados Necessários:**
* Título.

## 26. Cadastrar com Título de Eleitor em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o usuário não preencheu o campo referente a Título de Eleitor.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de Título de Eleitor.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo de Título de Eleitor está em branco.

**Dados Necessários:**
* Título de Eleitor.

## 27. Cadastro com Título de Eleitor inválido

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o Título de Eleitor fornecido foi preenchido com menos que 12 caracteres.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher corretamente o campo de Título de Eleitor.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo Título de Eleitor foi preenchido incorretamente.
* Mensagem de alerta "Campo inválido".

**Dados Necessários:**
* Título de Eleitor.

## 28. Cadastrar com Zona em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o usuário não preencheu o campo referente a Zona.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de Zona.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo de Zona está em branco.

**Dados Necessários:**
* Zona Eleitoral.
 
 
## 29. Cadastrar com Seção em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o usuário não preencheu o campo referente a Seção.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de Seção.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo Seção está em branco.

**Dados Necessários:**
* Título de Eleitor.

## 30. Cadastrar com Profissão em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o usuário não preencheu o campo referente a Profissão.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de Profissão.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo Profissão está em branco.

**Dados Necessários:**
* Profissão.


## 31. Cadastrar com Cargo em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o usuário não preencheu o campo referente a Cargo.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de Cargo.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo Cargo está em branco.

**Dados Necessários:**
* Cargo.


## 32. Cadastrar com Empresa em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o usuário não preencheu o campo referente a Empresa.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de Empresa.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo Empresa está em branco.

**Dados Necessários:**
* Empresa.

## 33. Cadastrar com Nome do Dependente em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o usuário não preencheu o campo referente a Nome.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de Nome.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo Nome está em branco.

**Dados Necessários:**
* Nome do Dependente.


## 34. Cadastrar com Aniversário do Dependente em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o usuário não preencheu o campo referente a Aniversário.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de Aniversário.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo Aniversário está em branco.

**Dados Necessários:**
* Aniversário do Dependente.


## 35. Cadastrar com Parentesco do Dependente em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o usuário não preencheu o campo referente a Parentesco.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de Parentesco.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo Parentesco está em branco.

**Dados Necessários:**
* Parentesco do Dependente.

## 36. Cadastrar com Partido do Dependente em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o usuário não preencheu o campo referente a Partido.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de Partido.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo Partido está em branco.

**Dados Necessários:**
* Partido do Dependente.


## 37. Cadastrar com Data de Filiação do Dependente em Branco

**Descrição:**
* O sistema deverá retornar uma mensagem de erro notificando que o usuário não preencheu o campo referente a Data de Filiação.

**Pré-Condição:**
* Não estar cadastrado no sistema.
* Não preencher o campo de Data de Filiação.

**Pós-Condição:**
* Cadastro de Contato não é efetuado.
* Mensagem de erro informando que o campo Data de Filiação está em branco.

**Dados Necessários:**
* Data de Filiação do Dependente.
