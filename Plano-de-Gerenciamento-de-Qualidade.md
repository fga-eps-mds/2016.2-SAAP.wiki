# Plano de Gerenciamento de Qualidade

Este plano fornece os métodos e ferramentas necessárias para assegurar que o projeto alcance, ou exceda, as necessidades identificadas. Assim pode-se: 

- Aumentar o grau de confiabilidade. 
- Reduzir riscos e falhas.
- Identificar oportunidades de melhoria contínua. 


## Métricas 

Para assegurar a qualidade deste projeto as seguintes métricas foram definidas com base na ferramenta de Análise estática de código Code Climate. Esta ferramenta aponta erros diversos no código analisado, dando uma nota sobre o código num geral.

Parâmetros de comparação sobre a nota do Code Climate ( GPA ) 

| Valor | Descrição |
| --- | --- |
| GPA > 3.7  |  Ótimo   |
| GPA > 3.5 e GPA < 3.6 | Bom     |
| GPA > 3 e GPA < 3.5  | Mediano  |
| GPA > 2.5 e GPA < 3  | Péssimo  |

**Critério:** Merge Requests serão recusados se o GPA for menor que 3.5 (< Bom)

**Meta:** Merge Requests com GPA 3.7 ou maior.

### Percentual de Cobertura de Código
A cobertura de código permite que os desenvolvedores identifiquem as partes do código que estão testadas. É ideal que a cobertura de testes esteja sempre alta a cada incremento de código. Para efeitos de medição, tem-se os seguintes valores


| Percentual de Cobertura | Descrição |
| --- | --- |
|  Cobertura maior que 90%  |  Ótimo    |
|  Cobertura entre 70% e 89% | Bom |
| Cobertura 51% e 69% | Mediano |
| Cobertura menor que 50%  | Péssimo |

O framework de testes a ser utilizado será o pytest, em detrimento do unittest, pois é uma restrição que o interlegis definiu. A cobertura será coletada pela extensão do pytest (pytest-cov). Isso será exibido pelo coveralls.

**Critério:** Cobertura mínima de 30% para o final da primeira Release. 90% Para o final da segunda release.

**Meta:** Cobertura de 90% para o final da primeira Release. 100% Para o final da segunda release.


### Replicação de código
Replicação de código dificulta o entendimento do software assim como sua manutenibilidade. Para a qualidade ser assegurada a duplicação de código deve ser corrigida imediatamente. Para efeitos de qualidade tem-se as seguintes regras:

| Tipo | Descrição |
| --- | --- |
| Replicação de Código em  _Views_* | Código duplicado em Views são mais críticos devido ao fator de manutenibilidade e devem ser refatorados pela equipe de desenvolvimento dentro do período de 2 dias após sua descoberta.  |
| Replicação de código em _Models_* | Código duplicado em Models apresentam criticidade alta, pois essas mostram relações de entidades que podem ser melhoradas. Após sua descoberta deve-se sofrer uma ação de correção dentro do período de 2 dias.  |
| Replicação de código de _Templates_*  | Código duplicado em Templates tem criticidade mediana. É ideal que pedaços de template que apareçam em mais de um local sejam abstraídos para evitar a complexidade de implementação e facilidade de reuso  |

**Critério:** Duplicação de código de código em arquivos com nota C serão recusados.

**Meta:** Nenhuma duplicação, ou somente em arquivos com nota A.

### Complexidade Ciclomática
Mede a quantidade de caminhos de execução independentes a partir de um código fonte. Quanto maior seu valor, mais complexo é a implementação de modo que a manutenibilidade e possibilidade de evolução são afetados negativamente. 

| Valor | Descrição |
| --- | --- |
| Maior que 6  |  Péssimo    |
| 4 e 5 | Ruim |
| 2 e 3 | Bom |
| Menor que 2 | Ótimo |

**Critério:**  Complexidade Ciclomática de código em arquivos com nota C serão recusados.

**Meta:** Somente em arquivos com nota A.

*A Arquitetura padrão do Framework [Django](https://docs.djangoproject.com/en/1.10/) faz uso do modelo Model-View-Template onde:
- Model é estruturado para a manipulação de dados da aplicação. Análogo à "Model" do clássico MVC
- View é onde a lógica de processamento das requisições do usuário são feitas. Análogo à "Controller" do clássico MVC
- Template é onde a informação é apresentada para o usuário . Análogo à "View" do clássico MVC