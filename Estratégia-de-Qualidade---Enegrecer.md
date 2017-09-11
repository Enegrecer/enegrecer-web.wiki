# Abordagem Preventiva

Desenvolvimento praticando TDD, todas as estórias devem contem no checklist um item sobre testes unitários cobrindo todo novo código fonte existente.

Envolver QAs desde o início do processo de desenvolvimento e trabalhando em par, na escrita das estórias, nas decisões técnicas e no desenvolvimento.

## Fluxo de qualidade
Uma estória é escrita, preferencialmente em par, onde o QA pode ajudar a escrever critérios de aceite, após isso, é feito um refinamento da estória com mais papéis envolvidos, preferencialmente um dev. Após o entendimento da estória, ela pode ser desenvolvida, em par. Quem desenvolver a estória deve se sentir a vontade para mostrar para um QA (ou outro papel) o que foi feito (caso este não tenha participado do desenvolvimento), e após isso, a estória vai para aceitação formal do time, passando pelo "desk check" de um BA e QA ou outra pessoa do time.  Após o aceite do time, a estória deve ser apresentada ao P.O/coletivo.

### Cobertura
- Todas as estórias e os critérios de aceite devem ser validados por QAs e BAs;
- Os testes devem levar em consideração o fluxo básico, alternativo e de exceção de cada requisito;

### Quando parar de Testar
- Quando nenhuma falha for encontrada após executar os testes e validação dos critérios de aceite pelo menos uma vez;
- Quando for encontrado um número excessivo de falhas logo no início dos testes;
- Quando for encontrada alguma falha que inviabilize a continuidade dos testes.
- Quando atingir no mínimo os seguintes critérios:
  - Critérios de aceite
    - 100% dos critérios de aceite passando. 
  - Defeitos 
    - 100% dos defeitos críticos corrigidos e revalidados; 
    - Defeitos com menos criticidade podem ser negociados com BA e QA, e devem conter uma tarefa no backlog;

### Em que momento reportar as falhas
- Reportar todas as falhas imediatamente após encontrá-las para o dev responsável e tentar resolver no mesmo momento! 
- Reportar no Waffle com a tag "bug" caso não seja possível resolver no momento ou caso a story já tenha sido fechada.

### Re-teste
- O re-teste será feito sobre a falha encontrada, um fluxo básico e um fluxo alternativo da estória, passando novamente pelos critérios de aceite.

# Controle de fontes e integração

Utilizando Github. Todas as novas estórias devem ser desenvolvidas em um novo branch e passar pelo fluxo de pool request. Cada novo branch deve ser nomeado de acordo com o padrão "número-descrição".

O pool request deve ser validado por outra pessoa do time que não tenha desenvolvido.

Utilizando Travis para integração contínua.

# Linguagem e idioma

O idioma padrão é o português, este é um projeto de inclusão social brasileiro que torna prioridade trabalhar com português.

Código, commits e documentação sempre em português, os termos técnicos podem ficar com seus nomes padrão em inglês, como por exemplo "factory" tendo um "usuarioFactory", "service", etc.

A estratégia para o que já está feito em inglês é: quando acontecer de dar manutenção, as coisas devem ser alteradas para português.

# Testes
## Testes estáticos
O desenvolvimento deve acontecer praticando TDD, por isso, a importância da descrição deste tipo de teste.

Testes de "caixa-branca", que se tem acesso ao código fonte e que não precisam executar a aplicação para serem executados.

### Estágio(s) de Teste
- Teste Unitário
  - Tipo  
     - Estrutural/Caixa Branca 
     - Funcional
  - Implementação
     - Automático
  - Objetivo
     - Validar a menor parte de um sistema de forma isolada, para garantir que funcione exatamente como é esperado.
     - Buscar por práticas ruins, erros de sintaxe e falhas de segurança.
 

- Testes integração entre componentes
  - Tipo  
     - Estrutural/Caixa Branca 
     - Funcional
  - Implementação
     - Automático
  - Objetivo
     - Validam se comunicação entre dois ou mais componentes está funcionando corretamente. Usaremos a abordagem de containers, para garantir que a integração entre eles funcione exatamente como é esperado.

### Ferramentas utilizadas 
- Estlint:
  - Define o padrão de desenvolvimento de código, com regras que devem ser seguidas na escrita;
  - As regras são validadas a cada PR..?
- Jester e Enzyme:
  - Jest como framework de testes para JS e Enzyme para auxiliar nos testes em componentes React;
- Codeclimate:
  - Avalia a cobertura de testes em relação ao código fonte escrito e existente.

## Testes dinamicos

Testes de "caixa-preta", onde não se tem acesso ao código fonte e a aplicação precisa ser executada para que a validação aconteça.

### Estágio(s) de Teste
- Teste de Sistema
  - Tipo  
     - Exploratório 
     - Funcional
  - Implementação
     - Manual
  - Objetivo
     - Acontecem na camada da interface de usuário e normalmente envolvem todas as camadas da aplicação testada para validar um cenário de negócio.
     - Realizar testes exploratórios visando identificar possíveis problemas nas implementações (ou até mesmo nas definições) antes da liberação. Deve ser validada a funcionalidade como um todo, seus critérios de aceite e se fazem sentido junto com o resto da aplicação, então, deve ser validado padrão de navegação, comportamentos, identidade visual, etc.

- Teste de Aceitação (Homologação)
  - Tipo
    - Funcional
  - Implementação
    - Manual

Vale formalizar que não serão validadas as ferramentas, bibliotecas e APIs de terceiros que o projeto utiliza, como por exemplo, componente de mapa. 

Quanto a testes funcionais, por enquanto, serão realizados no ambiente de dev devido a minimização de ambientes, mas, vale lembrar que assim que possível a criação de um segundo ambiente, estes testes devem ser rodados neste outro ambiente mais confiável. Deve-se considerar a inclusão no pipeline do CI. ;)

# Política para inclusão de frameworks, ferramentas, bibliotecas e APIs de terceiros no projeto

Antes de escolher, avaliar:

- Popularidade;
  - Está sendo utilizada pela comunidade? 
  - Há vários downloads por dia?
- É ativo? Pense na continuidade do projeto e atividade da comunidade envolvida:
  - Tem recebido commits, o projeto tem movimento..? 
  - Os devs estão apoiando?
  - Há bastante gente envolvida?
- Maturidade;
  - Há muitas issues?
  - Há quanto tempo existe? 
  - E o quão robusta é a solução?
  - Quais são os limites?
    - Podemos lidar com eles?
- Documentação; 
  - O projeto tem uma documentação razoável para instalação, configuração e resolução de problemas?
- Faz uso de boas práticas?

## Dicas

Pergunte-se: qual é a melhor biblioteca para este problema em específico, e não simplesmente "qual é a melhor???", pense em:
- Qual o grau de correspondência entre a biblioteca e o problema que temos que resolver;
- Quão frequentes são as versões, ou os commits...

Tente compreender o que é só "hype"(moda) e o que realmente é bom e funciona! E cuidado com o que se lê na internê!
 
Tentar evitar curiosidade, amor ou capricho, tentar ter argumentos embasados e não de valor "emocional" somente, evite trazer coisas por:
- Já usei e amey!
- O Facebook usa e é lindo!
- Todos mundo está usando.
Tente manter o foco em argumentos tecnicos! <3
 
E por fim:
Simplicidade e necessidade! E ah! Abandone anseios pessoais! <3

# Ambientes
No desenvolvimento do MVP, só haverá um ambiente, que suporta desenvolvimento, testes e aceitação. Também será o ambiente de demonstração para o P.O/coletivo.

A decisão acima tem o intuito de simplificar a criação e manutenção de ambientes, já que, não há nada em produção ainda. 

Quando acontecer a entrega do MVP, esta decisão deve ser repensada, levando em consideração a forma de trabalho do Firebase, que não permite replicar ambientes.

# Arquitetura do Projeto
## Camadas
- Back: firebase, que contem DB, auth e hosting;
- Front: react e redux (este, gerenciando estados da aplicação);
- Ligação entre front e back: redux saga.

## Mobile
- Para o MVP, não serão desenvolvidos aplicativos mobile, porém, deve ser possível utilizar a aplicação a partir de um device mobile, mesmo que com usabilidade falha. 

# Comunicação e controle de tarefas
Waffle para controle de tarefas, estórias, etc.

Gitter para comunicação, integra com Github e Travis, que são ferramentas que usamos.

Qualquer artefato envolvido no projeto deve ir para o Github.




