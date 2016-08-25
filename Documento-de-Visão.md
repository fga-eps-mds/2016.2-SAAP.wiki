**Sistema de Apoio à Atividade Parlamentar**

**Documento de Visão**

**Versão 0.5**

**Histórico Prévio da Revisão (Google Drive)**


  20 de Agosto de 2016   0.0      Template                                                                 **André**

  21 de Agosto de 2016   0.1      Introdução / Resumo dos Envolvidos                                       **Vinícius Rodrigues**

  22 de Agosto de 2016   0.2      Sentença de Posiçao do Produto                                           **Renata**

  22 de Agosto de 2016   0.3      Revisando sentença e adicionando informações do último campo.            **André**

  22 de Agosto de 2016   0.4      Adicionando informações corretas nos campos de "Descrição do Problema"   **André**

  22 de Agosto de 2016   0.5      Adicionando documento à Wiki do github e corrigindo problemas de markdown    **André**

  22 de Agosto de 2016   0.6      Revisando Sentença de Posiçao do Produto   **Renata**

  22 de Agosto de 2016   0.7      Resumo dos Usuários   **Mateus**

  23 de Agosto de 2016   0.8      Complementando Resumo dos Usuários   **Gabriela**

  24 de Agosto de 2016   0.9      Ambiente do Usuário   **Vinícius**

  24 de Agosto de 2016   1.0      Adicionando informações sobre os requisitos do sistema   **André**

  24 de Agosto de 2016   1.1      Perspectiva do produto adicionada   **Gabriela**

  24 de Agosto de 2016   1.2      Recursos do Produto   **Mateus**

  25 de Agosto de 2016   1.3      Atualizando a Wiki, utilizando Markdown   **Vinícius**

**Índice Analítico**

[*1. Introdução*](http://www.wthreex.com/rup/webtmpl/templates/req/#1.)

> [*1.1
> Referências*](http://www.wthreex.com/rup/webtmpl/templates/req/#1.1)

[*2.
Posicionamento*](http://www.wthreex.com/rup/webtmpl/templates/req/#2.)

> [*2.1 Descrição do
> Problema*](http://www.wthreex.com/rup/webtmpl/templates/req/#Statement)
>
> [*2.2 Sentença de Posição do
> Produto*](http://www.wthreex.com/rup/webtmpl/templates/req/#Statement)

[*3. Descrições dos Envolvidos e dos
Usuários*](http://www.wthreex.com/rup/webtmpl/templates/req/#Descriptions)

> [*3.1 Resumo dos
> Envolvidos*](http://www.wthreex.com/rup/webtmpl/templates/req/#Summary)
>
> [*3.2 Resumo dos
> Usuários*](http://www.wthreex.com/rup/webtmpl/templates/req/#Summary)
>
> [*3.3 Ambiente do
> Usuário*](http://www.wthreex.com/rup/webtmpl/templates/req/#Environment)
>
> *[3.4](http://www.wthreex.com/rup/webtmpl/templates/req/#Profiles)
> [Resumo das Principais Necessidades dos Envolvidos ou dos
> Usuários](http://www.wthreex.com/rup/webtmpl/templates/req/#3.4)*
>
> [*3.5 Alternativas e
> Concorrência*](http://www.wthreex.com/rup/webtmpl/templates/req/#Competition)

[*4. Visão Geral do
Produto*](http://www.wthreex.com/rup/webtmpl/templates/req/#Overview)

> [*4.1 Perspectiva do
> Produto*](http://www.wthreex.com/rup/webtmpl/templates/req/#Perspective)
>
> [*4.2 Suposições e
> Dependências*](http://www.wthreex.com/rup/webtmpl/templates/req/#Dependencies)

[*5. Recursos do
Produto*](http://www.wthreex.com/rup/webtmpl/templates/req/#Features)

**Visão**

> **1. Introdução**

A finalidade deste documento é coletar, analisar e definir as
características e necessidades de alto nível do Sistema de Apoio à
Atividade Parlamentar. Ele se concentra nos recursos necessários aos
envolvidos e aos usuários-alvo e nas razões que levam a essas
necessidades.

> **1.1 Referências**
>
> http://www.wthreex.com/rup/
>
> **2. Posicionamento**
>
> **2.1 Descrição do Problema**

  > **O problema de**           Sistema legado, que utiliza tecnologia ultrapassada, com interface de usuário desagradável e pouco intuitiva.
  ----------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  > **Afeta**                   Tanto administradores quanto os outros papéis de usuário do sistema SAAP.
  > **Cujo impacto é**          Má utilização do sistema, desuso da ferramenta e perda de efetividade das soluções previamente apresentadas pelo mesmo.
  > **Uma boa solução seria**   Refazer o sistema, utilizando ferramentas de desenvolvimento, bem como frameworks e linguagens, mais novas, facilitando a evolução do código e possibilitando a criação de uma interface de usuário mais amigável.

> **2.2 Sentença de Posição do Produto**

  > **Para**                                         Casas Legislativas do país
  -------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  > **Que**                                          Quiserem gerenciar as informações com facilidade e eficácia.
  > **O Sistema de Apoio à Atividade Parlamentar**   É um software
  > **Que**                                          Gerencia interações de atividades entre parlamentares e pessoas, grupos e organizações.
  > **Ao contrário de**                              O estado atual que requer um esforço para gerenciar as informações sem padrão lógico, assim como o trabalho manual para encontrar informações sobre o histórico clínico do paciente.
  > **Nosso produto**                                Controla as informações de maneira fácil e eficaz, gerando diversos relatórios padronizados, o que mantém os envolvidos com acesso seguro e fiel às informações coletadas.

> **3. Descrições dos Envolvidos e dos Usuários**
>
> **3.1 Resumo dos Envolvidos**

  **Nome**                      **Descrição**                                                                                                       **Responsabilidades**
  ----------------------------- ------------------------------------------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------
  Cliente                       Requerente do produto                                                                                               Oferecer dados e informações relevantes para melhor obtenção das condições, exigências e restrições do software a fim de resolver o problema proposto.
  Equipe de desenvolvedores     Estudantes da disciplina de Métodos de Desenvolvimento de Software na Universidade de Brasília                      Desenvolvimento do projeto para entrega do produto descrito neste documento.
  Equipe de Gestão do Projeto   Estudantes de disciplina de Gestão de Portifólios e Projetos de Software na Universidade de Brasília                Auxiliar o desenvolvimento do projeto, fazendo com que os erros sejam minimizados.
  Coachs                        Monitores das disciplinas de Métodos de Desenvolvimento de Software e Gestão de Portifólio e Projetos de Software   Monitora as equipes de Desenvolvimento e de gestão do projeto.
  Professores                   Professores da disciplina e convidados.                                                                             Acompanhar a evolução do software e das equipes envolvidas.

> **3.2 Resumo dos Usuários**

  -----------------------------------------------------------------------------------------------------------------------
  **Nome**         **Descrição**                                 **Responsabilidades**         **Envolvido**
  ---------------- --------------------------------------------- ----------------------------- --------------------------
  Oftalmologista   Responsável pela realização das  consultas.   - Cadastro de Consulta        Clínicas Oftalmológicas.
                                                                                               
                                                                 - Gera diversos relatórios.   

  Recepcionista    Responsável pelo agendamento das consultas.   - Cadastro de Pacientes       Clínicas Oftalmológicas.
                                                                                               
                                                                 - Agendamento de consultas    
  -----------------------------------------------------------------------------------------------------------------------

> **3.3 Ambiente do Usuário**

A proposta do produto é oferecer ao usuário a melhor experiência de uso possível. Para que isso ocorra sem muitos problemas, haverá disponibilidade de um pequeno tutorial inicial para conhecer as ferramentas SAAP. Deseja-se, também, desenvolver uma interface limpa, objetiva e de facil interação com o usuário, assim tentando ao máximo propor clareza às funcionalidades da aplicação. O SAAP estará disponível na plataforma digital, e será necessário uma instalação da aplicação a partir do sitio do Interlegis (http://www.interlegis.leg.br/) assim como um navegador, como o Google Chrome ou o Mozilla Firefox.  

> **3.4 Principais Necessidades dos Usuários ou dos Envolvidos**

  **Necessidade**                                                                                                                                  **Prioridade**   **Preocupações**   **Solução Atual**                                                              **Soluções Propostas**
  ------------------------------------------------------------------------------------------------------------------------------------------------ ---------------- ------------------ ------------------------------------------------------------------------------ ----------------------------------------------------------------------------------------------------------------------------------------------------------------- --
  Consultar histórico clínico e demais informações  coletadas anteriormente do paciente, de modo a fornecer condições para o melhor diagnóstico.   Alta             Tempo              Consulta de forma manual em fichas arquivadas e/ou arquivos em computadores.   Centralizar as informações pertinentes a um paciente de forma padronizada e compartilhada entre todos os consultórios que poderão consultá-las de forma eficaz.
                                                                                                                                                                                                                                                                      

> **3.5 Alternativas e Concorrência**

Atualmente não há produtos especificamente voltados para a gerência de necessidades parlamentares como o SAAP. Devido à falta de concorrência direta, e também ao fato de o SAAP ser um software livre, o produto está estrategicamente posicionado no mercado.

> **4. Visão Geral do Produto**
>
> **4.1 Perspectiva do Produto**

A atividade parlamentar abrange inumeras interações entre pessoas, grupos e organizações com parlamentares, nas diversas Casas Legislativas do país. Além disso, inclui também serviços de escritório como emissão de mala direta, correspondências, cadastro de demandas, acompanhamento de projetos e entre outros serviços. Faz-se necessário, portanto, um sistema que gerêncie essas interações e serviços e o SAAP - Serviço de Apoio a Atividade Parlamentar supre justamente essa necessidade.
O objetivo do SAAP é fornecer um conjunto de funcionalidades integradas que facilite e melhore as tarefas realizada pelos parlamentares. 

> **4.2 Suposições e Dependências**

 Requisitos mínimos do sistema:

>*Máquina com sistema operacional Linux;
>*Servidor baseado em nuvem com suporte a REST/SOAP API;
>*Conexão a internet de banda-larga;


> **5. Recursos do Produto**

>*Manipulação de Processos (C.R.U.D.);
>*Gerenciamento de Contatos;
>*Mala Direta;
>*Manipulação de Vistas (C.R.U.D.);
>*Manipulação de Agenda (C.R.U.D.);
>*Manipulação de Tarefas (C.R.U.D.);
>*Impressão de relatórios;
>*Boletim (e­-mails enviados a grupos de pessoas);
>*Importação de Dados;
>*Exportação de Dados;
>*Configuração de Layout e Personalização;
>*Gerenciamento de Áreas de Trabalho (espaços onde cada parlamentar pode gerir seus conteúdos - processos, agendas, documentos etc.);
>*Importação e Exportação das Áreas de Trabalho.

