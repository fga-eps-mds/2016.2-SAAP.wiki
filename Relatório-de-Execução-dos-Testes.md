#Relatório de Execução dos Testes

##Histórico de Versão
| Data | Versão | Autor(es) |
| :---: | :---: | :---: |
| 21/09/2016 | 1.0 | Vinícius Rodrigues |

##Índice

1. [TFUC01 - Manter Cidadão]
2. [TFUC02 - Manter Organizador]
3. [TFUC03 - Enviar Ticket]
4. [TFUC04 - Manter Contato]

##Análise de Resultados
###Cadastro Cidadão

| Casos de teste | Entrada | Resultado esperado | Resultado obtido |
| :---: | :---: | :---: | :---: | :---: |
| Campos preenchidos corretamente | Nome, Sobrenome, Data de Nascimento, Sexo, Nome de usuário, Municipi, UF, e-mail, confirmar e-mail, senha, confirmar senha |  Cadastro efetuado | Cadastro efetuado |
| Cadastrar Cidadão Com Campos em Branco | Nome, Sobrenome, Data de Nascimento, Sexo, Nome de usuário, Municipi, UF, e-mail, confirmar e-mail, senha, confirmar senha |  Não efetuação do cadastro e da o seguinte aviso "Please fill out this field | Aviso "Please fill out this field |
| Cadastro com Email inválido | E-mail |  Não efetuação do cadastro e da o seguinte aviso "Please fill out this field" | Aviso "Please fill out this field |
| Cadastrar com Confirmação de Email Incorreta | E-mail |  Não efetuação do cadastro e da o seguinte aviso "Please fill out this field" | A execeção é mostrada ao usuário |
| Cadastrar com Nome de Usuário Existente | Nome de Usuário |  Não efetuação do cadastro e da o seguinte aviso "nome de usuário existente" | A execeção é mostrada ao usuário |
| Cadastrar Senha Incorreta | Senha |  Não efetuação do cadastro e da o seguinte aviso "senha inválida" | A execeção é mostrada ao usuário |
