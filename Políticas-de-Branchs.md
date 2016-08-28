Para ter uma melhor dinâmica de mudanças de codigo, é importante que tenhamos uma boa política de branches e de Merge Requests.

A idéia é que o que está na Master sempre está redondo e testado. A dev é identica à master logo após releases, e as branches de desenvolviemnto de cada feature e de cada coisa pontual são criadas a partir da dev.

Para ir para a master, só é possível via requisição aqui na interface do github. E a branch tem q estar "rebased", ou seja, sem conflitos, com os commits que estão na master (e os commits q entraram na master) e o acréscimo dos commits que foram feitos efetivamente pela sua branch.

![Branches](https://backlogtool.com/git-guide/en/img/post/stepup/capture_stepup1_5_6.png)

Para exemplificar vejamos um exemplo:

Antes de mais nada, iremos clonar o fork que está na org. de MDS. Esse fork será o origin de MDS, e o repo em que MDS irá realmente commitar.

    git clone git@github.com:Treinamento-MDS/Sistema-de-Apoio-Atividade-Parlamentar.git # se você tem chave ssh configurada

ou

    git clone https://github.com/Treinamento-MDS/Sistema-de-Apoio-Atividade-Parlamentar.git # se você não tem chave ssh configurada

executanto um 

    remote -v

É possível ver que o remote padrão origin é o repo na org de MDS. Mas para mandar as modificações para o repo official, precisamos ter o remote da org que a professora criou.

Adicionamos o repo da org da Disciplina como gpp (ou algum outro nome que preferir):

    remote add gpp git@github.com:fga-gpp-mds/2016.2-Time09.git # se você tem chave ssh configurada

ou

    remote add https://github.com/fga-gpp-mds/2016.2-Time09.git # se você não tem chave ssh configurada

O git remote -v agora mostrará os dois remotes, gpp e origin.

Estando na master, sempre tentamos mantê-la atualizada, primeiro atualizando quais branches foram criadas ou deletadas no remoto, e dps dando pull na master:

    git fetch -p --all

a opção -p, ou --prune serve pra tbm deletar localmente as branchs q foram deletadas no remoto. --all serve para olhar para outros remotes (github, gitlab se tiver)

    git pull origin master

isso atualiza a master, e por padrão não deve haver conflito.

origin é o remoto padrão, o primeiro cadastrado. é a url do repositório.

Para ter certeza de que estamos na master:

    git checkout master

e a partir da master criamos a dev:

    git checkout -b dev # (nosso repo ja tem isso... nao rode "-b" com branches ja existentes)

A partir da dev diversos developers irão criar novas funcionalidades. Como exemplo podemos criar uma nova branch para desenvolver:

    git checkout -b nova-func

Nessa nova branch iremos fazer diversos commits, de preferencia um commit a cada ponto importante, para termos pra onde voltar se algo der errado.

Ao finalizar o desenvolvimento, damos push nessa nossa branch (com frequencia tbm).

    git add -u
    git commit -s
    # escreva mensagem
    git push origin nova-func

Ao final de toda a funcionalidade temos que mandar o que fizemos para a branch dev, para de la mandar pra master via merge request.

Mas outras pessoas provavelmente ja mandaram modificações para a dev, de suas respectivas branchs. isso pode gerar conflitos, commits de merge, entre outras coisas indesejadas.

uma boa pratica é:

ir para dev:

    git checkout dev

fazer um pull, mas usando o --rebase, para evitar commits de merge. (uma alternativa é apagar a branch de dev local, dar um fetch, e dar um checkout pra ela)

    git pull origin dev --rebase

ou
    
    git branch -D dev # estando em outra branch qualquer
    git fetch -p
    git checkout dev 

isso atualiza a branch dev.

É interessante olhar os commits que estão acrescentados à dev por outras pessoas:

    git log

Agora de volta em nossa branch:

    git checkout nova-func

olhamos nossos commits e contamos quantos foram os que fizemos:

    git log

É uma boa pratica juntar esses commits em um só, para facilitar revisão do merge request q será feito no futuro:

    git rebase -i HEAD~5

Iremos remodelar os 5 ultimos commits, seguindo esse exemplo.

o git joga na tela um documento de texto mostrando os commits

    0 pick a246746 Applying flake8
    1 pick efc7eb5 ssh fix, exceptions and tests                                      
    2 pick 5565fcc Implementing Travis and Nosetests                                  
    3 pick c885d62 Solving travis problem                                             
    4 pick 5445361 Solvinf -c flag                                                    
    5                                                                                 
    6 # Rebase 22243e3..5445361 onto 22243e3 (5 command(s))                           
    7 #                                                                               
    8 # Commands:                                                                     
    9 # p, pick = use commit                                                          
    10 # r, reword = use commit, but edit the commit message                           
    11 # e, edit = use commit, but stop for amending                                   
    12 # s, squash = use commit, but meld into previous commit                         
    13 # f, fixup = like "squash", but discard this commit's log message               
    14 # x, exec = run command (the rest of the line) using shell                      
    15 # d, drop = remove commit                                                       
    16 #                                                                               
    17 # These lines can be re-ordered; they are executed from top to bottom.          
    18 #                                                                               
    19 # If you remove a line here THAT COMMIT WILL BE LOST.                           
    20 #                                                                               
    21 # However, if you remove everything, the rebase will be aborted.                
    22 #                                                                               
    23 # Note that empty commits are commented out


Exemplo acima mostra os 5 commits e as opções de manipulação dos commits. Queremos juntar os commits em um só, para facilitar a vida do revisor:

    0 pick a246746 Applying flake8
    1 s    efc7eb5 ssh fix, exceptions and tests                                      
    2 s    5565fcc Implementing Travis and Nosetests                                  
    3 s    c885d62 Solving travis problem                                             
    4 s    5445361 Solvinf -c flag                                                    
    5                                                                                 
    6 # Rebase 22243e3..5445361 onto 22243e3 (5 command(s))                           
    7 #                                                                               
    8 # Commands:                                                                     
    9 # p, pick = use commit                                                          
    10 # r, reword = use commit, but edit the commit message                           
    11 # e, edit = use commit, but stop for amending                                   
    12 # s, squash = use commit, but meld into previous commit                         
    13 # f, fixup = like "squash", but discard this commit's log message               
    14 # x, exec = run command (the rest of the line) using shell                      
    15 # d, drop = remove commit                                                       
    16 #                                                                               
    17 # These lines can be re-ordered; they are executed from top to bottom.          
    18 #                                                                               
    19 # If you remove a line here THAT COMMIT WILL BE LOST.                           
    20 #                                                                               
    21 # However, if you remove everything, the rebase will be aborted.                
    22 #                                                                               
    23 # Note that empty commits are commented out

Fazemos então o squash dos commits em um commit só (tem q ter pelo menos um pick). E então salvamos esse arquivo.

Agora uma mensagem de commits customizada é mostrada, com todas as mensagens dos commits squashados juntos. Escolha uma só mensagem, ou apague todas e escreva uma nova que sintetize tudo o que foi feito e salve.

o git então dá mensagem de sucesso, ou de erro caso haja conflito.

Se houver conflito basta dar

    git status

corrigir o conflito no arquivo. Dar git add no mesmo, e entao

    git rebase --continue

Se nao houver conflito o rebase local ja está feito.

Para subir isso pro remoto é necessário usar a flag -f pois vamos fazer uma alteração na branch que não é somente acrescentar um commit a frente de tudo. Essas alterações demandam a flag force.

    git push origin nova-fun -f

mas ainda nao podemos mandar nada pra dev, por conta dos commits de outras pessoas q ja entraram la.

Para solucionar isso fazemos um rebase com a dev:

    git rebase dev

os commits q estão diferentes na branch dev, são aplicados à branch nova-func.

Se houver conflito, temos que resolver da mesma maneira:

    git status

editar os arquivos com conflito, dar git add, e entao git rebase --continue

Assim que a branch nova fun estiver "rebased" podemos, ou fazer um merge request para a dev, ou mergir direto na dev, ja que a deve nao precisa de tanta revisão. Isso vai depender da certeza de que as modificações estão ok.

para mergir direto, vá para a branch dev, e fazer um 

    git merge nova-func # ou rebase
    git push  origin dev # de maneira geral nao precia de -f, ja q a dev nao foi ""rebased""

Já que os rebases foram feitos, nao haverá conflito, por padrão.


Para efetuar um merge request, basta ir na interface do github e apertar o botão, e mandar comparar as branchs (dev, e nova-func). e Assinar um revisor para aceitar ou não o merge request.

Para mandar da dev para a master da org oficial só é possível via merge request, com branches rebased e sem conflitos. Nunca a pessoa que trabalhou na branch pode ser o próprio revisor. Deve-se ter cuidado ao aceitar merge requests na master, pois por padrão ela é uma brach protegida e que não pode sofrer nenhum rebase.