# Documento de Visão

**Versão 0.5**

**Histórico Prévio da Revisão (Google Drive)**


>  20 de Agosto de 2016   0.0      Template                                                                 **André**
>
>  21 de Agosto de 2016   0.1      Introdução / Resumo dos Envolvidos                                       **Vinícius Rodrigues**
>
>  22 de Agosto de 2016   0.2      Sentença de Posiçao do Produto                                           **Renata**
>
>  22 de Agosto de 2016   0.3      Revisando sentença e adicionando informações do último campo.            **André**
>
>  22 de Agosto de 2016   0.4      Adicionando informações corretas nos campos de "Descrição do Problema"   **André**
>
>  22 de Agosto de 2016   0.5      Adicionando documento à Wiki do github e corrigindo problemas de markdown    **André**
>
>  22 de Agosto de 2016   0.6      Revisando Sentença de Posiçao do Produto   **Renata**
>
>  22 de Agosto de 2016   0.7      Resumo dos Usuários   **Mateus**
>
>  23 de Agosto de 2016   0.8      Complementando Resumo dos Usuários   **Gabriela**
>
>  24 de Agosto de 2016   0.9      Ambiente do Usuário   **Vinícius**
>
>  24 de Agosto de 2016   1.0      Adicionando informações sobre os requisitos do sistema   **André**
>
>  24 de Agosto de 2016   1.1      Perspectiva do produto adicionada   **Gabriela**
>
>  24 de Agosto de 2016   1.2      Recursos do Produto   **Mateus**
>
>  25 de Agosto de 2016   1.3      Atualizando a Wiki, utilizando Markdown   **Vinícius**
>
>  27 de Agosto de 2016   1.4      Corrigindo erros no documento   **Gabriela**
>
>  27 de Agosto de 2016   1.5      Tabela de alternativas e concorrência **Gabriela**
>
>  27 de Agosto de 2016   1.6      Tabela de Requisitos Funcionais   **Vinícius**
>
>  01 de Setembro de 2016   1.7      Glossário   **Vinícius**


# Introdução

A finalidade deste documento é coletar, analisar e definir as
características e necessidades de alto nível do Sistema de Apoio à
Atividade Parlamentar. Ele se concentra nos recursos necessários aos
envolvidos e aos usuários-alvo e nas razões que levam a essas
necessidades.

## Referências
>
> https://app.assembla.com/spaces/modelo_projeto_uml/wiki/Documento_de_Vis%C3%A3o_
>
>

## Glossário 
* CRUD - Create, Read, Update e Delete na língua Inglesa.
* SAAP - Sistema de Apoio a Atividade Parlamentar
* Parlamentares - um membro de um parlamento, o qual exerce o poder legislativo. 
* MDS - Método de desenvolvimento de Software
* GPP - Gestão de Portifolios e Projetos de Software

# Posicionamento

## Descrição do Problema

|**O problema de** |Falta de organização das atividades realizadas pelos parlamentares.|
| :---: | --- |
|**Afeta**|Parlamentares e partes que interagem com eles.|
|**Cujo impacto é** | Dificuldade de interação entre parlamentares, pessoas, grupos e organizações.|
|**Uma boa solução seria**|Construir um software que gerencie essas interações de forma eficaz.|

## Sentença de Posição do Produto

|**Para**|Casas Legislativas do país |
| :---: | --- |
|**Que**|Quiserem gerenciar as informações com facilidade e eficácia|
|**O Sistema de Apoio à Atividade Parlamentar**|É um software|
|**Que**|Gerencia interações de atividades entre parlamentares e pessoas, grupos e organizações.|
|**Ao contrário de**|O estado atual que requer um esforço para gerenciar as informações sem padrão lógico,|
|**Nosso produto**|Controla as informações de maneira fácil e eficaz, gerando diversos relatórios padronizados, o que mantém os envolvidos com acesso seguro e fiel às informações coletadas.|


# Descrições dos Envolvidos e dos Usuários

## Resumo dos Envolvidos

|**Nome** |**Descrição**  | **Responsabilidades**|
| :---: | --- |---| 
|Cliente|Requerente do produto|Oferecer dados e informações relevantes para melhor obtenção das condições, exigências e restrições do software a fim de resolver o problema proposto.|
|Equipe de desenvolvedores |  Estudantes da disciplina de Métodos de Desenvolvimento de Software na Universidade de Brasília| Desenvolvimento do projeto para entrega do produto descrito neste documento.|
|Equipe de Gestão do Projeto|  Estudantes de disciplina de Gestão de Portifólios e Projetos de Software na Universidade de Brasília| Auxiliar o desenvolvimento do projeto, fazendo com que os erros sejam minimizados.|
|  Coachs     |                   Monitores das disciplinas de Métodos de Desenvolvimento de Software e Gestão de Portifólio e Projetos de Software  | Monitora as equipes de Desenvolvimento e de gestão do projeto.|
|  Professores    |               Professores da disciplina e convidados. |                                                                            Acompanhar a evolução do software e das equipes envolvidas.|

## Resumo dos Usuários

|**Nome** | **Descrição**  |**Responsabilidades**|**Envolvido**|
| :---: | --- |---| --- | 
|  Administrador |  Administrador do Terminal de Gerenciamento (permissão ilimitada)  | Acesso à administração (somente para o usuário proprietário da área),criar áreas, administrar usuários, atualizar tabelas de países e tabelas de partidos| Casas Legislativas.|
|  Usuário (não proprietário)  |  Usuário registrado (com senha) e acesso limitado ao sistema.  | Acesso ao atendimento, contatos, documentos, envio de mala direta, visita, agenda e usuário (para os usuários não proprietários). | Funcionários.|
| Dono da Área de Trabalho | Administra conteúdo dentro de sua área de trabalho | Com esse perfil de usuário, pode-se adicionar e alterar conteúdo dentro de sua área de trabalho. Como dono do conteúdo, somente ele pode manipular o conteúdo que ele criou. Também pode revisar  documentos produzidos pelos Editores, que serão definidos por ele. | Envolvidos em interações parlamentares.|
| Editor | Função delegada pelo dono da área de trabalho | Perfil dado aos usuários que podem inserir documentos na área de trabalho. | Envolvidos em interações parlamentares.|
| Leitor | Usuário sem permissão para manipular dados dentro do SAAP | Perfil dado aos usuários que somente podem ler o conteúdo cadastrado na área de trabalho | Envolvidos em interações parlamentares.|

## Ambiente do Usuário


A proposta do produto é oferecer ao usuário a melhor experiência de uso possível. Deseja-se desenvolver uma interface limpa, objetiva e de fácil interação com o usuário, assim tentando ao máximo propor clareza às funcionalidades da aplicação. O SAAP estará disponível na plataforma digital, e será necessário um navegador, como o Google Chrome ou o Mozilla Firefox para acessá-lo.  

## Principais Necessidades dos Usuários ou dos Envolvidos

|Necessidades|Problema|Solução Atual|Solução Proposta|
|---|---|---|---|
|Facilitar interação dos parlamentares com pessoas, grupos e orgs.|||
|Organizar as atividades diárias dos parlamentares||||

## Alternativas e Concorrência

|Funcionalidades|**Gespar** | **SAAP**  | 
| --- |---| --- |
| Sistema Web | x | x |
| Controle de Acesso | x | x | 
| Diferentes perfis de usuário | x | x | 
| Cadastro de Pessoal | x | x |
| Cadastro Institucional | x | x |
| Mala Direta | x | x |
| Gerenciamento de Usuários | x | x | 
| Ferramenta de acompanhamento de demandas | x | x | 
| Software Livre |  | x |
 

# Visão Geral do Produto

## Perspectiva do Produto

A atividade parlamentar abrange inumeras interações entre pessoas, grupos e organizações com parlamentares, nas diversas Casas Legislativas do país. Além disso, inclui também serviços de escritório como emissão de mala direta, correspondências, cadastro de demandas, acompanhamento de projetos e entre outros serviços. Faz-se necessário, portanto, um sistema que gerêncie essas interações e serviços e o SAAP - Serviço de Apoio a Atividade Parlamentar supre justamente essa necessidade.

O objetivo do SAAP é fornecer um conjunto de funcionalidades integradas que facilite e melhore as tarefas realizada pelos parlamentares. 

## Suposições e Dependências

 Requisitos mínimos do sistema:

* Máquina com sistema operacional Linux;
* Servidor baseado em nuvem com suporte a REST/SOAP API;
* Conexão a internet de banda-larga;

# Principais Requisitos

Aqui são abordadas brevemente descrições acerca dos recursos do software

|**Identificador**|**Requisito**|**Depende de**|**Prioridade**| 
| :---: | --- | --- | --- |
| RF01 | O sistema deve permitir que a criação de um usuário | - | Alta |
| RF02 | O sistema deverá permitir que o usuário altere seus dados cadastrais | RF01 | Alta |
| RF03 | O sistema deverá permitir que o usuário delete sua conta | RF01 | Alta |
| RF04 | O sistema deverá permitir que o usuário visualize seus próprios dados | RF01 | Alta |
| RF05 | O sistema deverá permitir que o usuário faça login | RF01 | Alta |
| RF06 | O sistema deverá permitir que o usuário crie documentos | RF05 | Alta |
| RF07 | O sistema deverá permitir que o usuário exclua documentos | RF06 | Alta |
| RF08 | O sistema deverá permitir que o usuário visualize os documentos | RF06 | Alta |
| RF09 | O sistema deverá permitir que o usuário edite os documentos | RF06 | Alta |
| RF10 | O sistema deverá permitir que o usuário crie tarefas na agenda | RF05 | Alta |
| RF11 | O sistema deverá permitir que o usuário exclua tarefas | RF10 | Alta |
| RF12 | O sistema deverá permitir que o usuário visualize as tarefas | RF10 | Alta |
| RF13 | O sistema deverá permitir que o usuário edite as tarefas | RF10 | Alta |
| RF14 | O sistema deverá permitir que o usuário crie os contatos | RF05 | Alta |
| RF15 | O sistema deverá permitir que o usuário exclua os contatos | RF14 | Alta |
| RF16 | O sistema deverá permitir que o usuário visualize os contatos | RF14 | Alta |
| RF17 | O sistema deverá permitir que o usuário edite os contatos | RF14 | Alta |
| RF18 | O sistema deverá permitir que o usuário crie boletins | RF05 | Alta |
| RF19 | O sistema deverá permitir que o usuário exclua boletins | RF18 | Alta |
| RF20 | O sistema deverá permitir que o usuário visualize boletins | RF18 | Alta |
| RF21 | O sistema deverá permitir que o usuário edite os contatos | RF18 | Alta |



# Recursos do Produto

* Manipulação de Processos (C.R.U.D.);
* Gerenciamento de Contatos;
* Mala Direta;
* Manipulação de Vistas (C.R.U.D.);
* Manipulação de Agenda (C.R.U.D.);
* Manipulação de Tarefas (C.R.U.D.);
* Impressão de relatórios;
* Boletim (e­-mails enviados a grupos de pessoas);
* Importação de Dados;
* Exportação de Dados;
* Configuração de Layout e Personalização;
* Gerenciamento de Áreas de Trabalho (espaços onde cada parlamentar pode gerir seus conteúdos - processos, agendas, documentos etc.);
* Importação e Exportação das Áreas de Trabalho.

