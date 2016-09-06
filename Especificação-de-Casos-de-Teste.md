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
* Mensagem de alerta "Campo obri

**Pós-Condição:**
* Cadastro de Cidadão não é efetuado.
* Mensagem de erro informando o campo que foi deixado em branco.
* Mensagem de alerta "Campo obrigatório em branco".
gatório em branco".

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

