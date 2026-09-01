# GARANTIA DE QUALIDADE EM SOFTWARE: UMA ANÁLISE COMPARATIVA ENTRE TESTES FUNCIONAIS E NÃO FUNCIONAIS

**Palloma Tiodosio de Sousa**

**ETEC Professor Basílides de Godoy**
**Curso Técnico em Desenvolvimento de Sistemas**

## 1 INTRODUÇÃO

No contexto atual da Engenharia de Software, a qualidade dos sistemas tornou-se um fator essencial para garantir a satisfação dos usuários e o bom funcionamento das aplicações. Com o crescimento da utilização de sistemas digitais em diferentes áreas, tornou-se necessário desenvolver mecanismos capazes de identificar falhas, verificar requisitos e garantir que os softwares funcionem de maneira adequada.

Nesse cenário, os testes de software representam uma etapa fundamental do processo de desenvolvimento. Eles permitem verificar se o sistema atende aos requisitos estabelecidos e se apresenta o comportamento esperado durante sua utilização.

Os testes podem ser divididos, entre outras classificações, em testes funcionais e testes não funcionais. Os testes funcionais estão relacionados às funções e aos comportamentos que o sistema deve apresentar, enquanto os testes não funcionais avaliam características relacionadas à qualidade do software, como desempenho, segurança, usabilidade, compatibilidade, confiabilidade e escalabilidade.

Dessa forma, esta pesquisa apresenta os principais conceitos relacionados aos testes de software, destacando as diferenças entre testes funcionais e não funcionais, seus objetivos, características, exemplos e principais tipos.

## 2 CONCEITO DE TESTE DE SOFTWARE

O teste de software é um processo utilizado para avaliar um sistema ou aplicação com o objetivo de identificar falhas e verificar se seu comportamento corresponde aos requisitos previamente estabelecidos.

Durante o desenvolvimento, os testes permitem comparar os resultados esperados com os resultados obtidos pelo sistema. Dessa maneira, é possível encontrar problemas antes que o software seja disponibilizado aos usuários.

Além da identificação de erros, os testes contribuem para aumentar a confiabilidade do sistema, reduzir custos relacionados à manutenção e melhorar a experiência dos usuários. A realização de testes durante diferentes etapas do desenvolvimento também permite detectar problemas de maneira antecipada, evitando que falhas mais graves sejam encontradas somente após a implantação do sistema.

Os testes de software podem avaliar tanto as funcionalidades de uma aplicação quanto suas características de qualidade. Por esse motivo, os testes funcionais e não funcionais possuem papéis complementares na garantia da qualidade de um software.

## 3 TESTES FUNCIONAIS

### 3.1 O que são testes funcionais

Os testes funcionais são responsáveis por verificar se as funções de um sistema estão funcionando de acordo com os requisitos definidos. Seu foco está no comportamento e nas funcionalidades que o software deve oferecer ao usuário.

Esse tipo de teste procura responder à seguinte questão: **“O sistema faz aquilo que deveria fazer?”**

Os testes funcionais podem ser realizados em diferentes níveis do desenvolvimento, desde pequenas unidades de código até o sistema completo.

### 3.2 Objetivo dos testes funcionais

O principal objetivo dos testes funcionais é verificar se cada funcionalidade do sistema produz o resultado esperado a partir de determinadas entradas.

Entre seus principais objetivos estão:

* verificar se os requisitos funcionais foram implementados corretamente;
* identificar erros nas regras de negócio;
* verificar se as entradas fornecidas pelo usuário são processadas corretamente;
* confirmar se os resultados apresentados pelo sistema estão corretos;
* identificar falhas nos fluxos de utilização do sistema;
* garantir que funcionalidades existentes continuem funcionando após alterações no código.

### 3.3 Principais características dos testes funcionais

Os testes funcionais apresentam as seguintes características:

* são baseados nos requisitos e nas funcionalidades do sistema;
* verificam entradas, processamento e saídas;
* podem ser realizados manualmente ou de forma automatizada;
* podem ser aplicados em diferentes níveis do software;
* verificam se o comportamento apresentado corresponde ao comportamento esperado;
* concentram-se principalmente no funcionamento das funcionalidades, e não na velocidade ou nos recursos utilizados pelo sistema.

### 3.4 Exemplos de testes funcionais

A seguir estão cinco exemplos de testes funcionais:

**Exemplo 1 – Login:** verificar se um usuário consegue acessar o sistema utilizando um nome de usuário e uma senha válidos.

**Exemplo 2 – Cadastro:** verificar se o sistema consegue cadastrar corretamente um novo usuário quando todos os dados obrigatórios são preenchidos.

**Exemplo 3 – Recuperação de senha:** verificar se o usuário consegue solicitar a recuperação de sua senha por meio do e-mail cadastrado.

**Exemplo 4 – Carrinho de compras:** verificar se um produto adicionado ao carrinho aparece corretamente e se a quantidade e o preço são atualizados.

**Exemplo 5 – Pagamento:** verificar se o sistema processa corretamente uma compra realizada por PIX e apresenta a confirmação do pagamento.

### 3.5 Tipos de testes funcionais

Entre os principais tipos de testes funcionais estão:

**Teste de unidade:** verifica pequenas partes isoladas do código, como funções, métodos ou classes.

**Teste de integração:** verifica se diferentes módulos, componentes ou serviços conseguem se comunicar corretamente.

**Teste de sistema:** avalia o sistema completo para verificar se suas funcionalidades funcionam de maneira integrada.

**Teste de regressão:** verifica se alterações ou atualizações realizadas no sistema não causaram problemas em funcionalidades que anteriormente funcionavam corretamente.

**Teste de aceitação:** verifica se o sistema atende às necessidades e aos requisitos estabelecidos pelo cliente ou usuário final.

## 4 TESTES NÃO FUNCIONAIS

### 4.1 O que são testes não funcionais

Os testes não funcionais avaliam características relacionadas à qualidade e ao funcionamento do sistema em diferentes condições de utilização. Enquanto os testes funcionais verificam **o que o sistema faz**, os testes não funcionais verificam **como o sistema realiza suas funções**.

Esse tipo de teste pode avaliar aspectos como velocidade, segurança, facilidade de utilização, compatibilidade e capacidade de suportar diferentes quantidades de usuários.

Os testes não funcionais estão relacionados a atributos de qualidade do software, que podem ser avaliados com base em modelos e padrões, como a ISO/IEC 25010.

### 4.2 Objetivo dos testes não funcionais

O principal objetivo dos testes não funcionais é verificar se o sistema apresenta um nível adequado de qualidade durante sua utilização.

Entre seus objetivos estão:

* avaliar o desempenho do sistema;
* identificar vulnerabilidades de segurança;
* verificar a facilidade de utilização da aplicação;
* garantir o funcionamento em diferentes dispositivos e ambientes;
* avaliar a estabilidade do sistema;
* verificar a capacidade de crescimento do software;
* identificar limitações relacionadas aos recursos utilizados pela aplicação.

### 4.3 Principais características dos testes não funcionais

Os testes não funcionais apresentam características diferentes dos testes funcionais. Entre elas estão:

* avaliam atributos de qualidade do software;
* analisam o comportamento do sistema sob diferentes condições;
* podem exigir ferramentas específicas de monitoramento e análise;
* podem envolver simulações de grande quantidade de usuários;
* avaliam aspectos como velocidade, segurança e estabilidade;
* podem ser realizados em diferentes ambientes, dispositivos e sistemas operacionais.

## 5 PRINCIPAIS CATEGORIAS DE TESTES NÃO FUNCIONAIS

### 5.1 Desempenho

Os testes de desempenho avaliam a velocidade e a eficiência de um sistema durante sua utilização. São analisados fatores como tempo de resposta, consumo de memória, utilização do processador e capacidade de processamento.

**Exemplo:** verificar quanto tempo uma página de um sistema leva para carregar quando vários usuários acessam a aplicação simultaneamente.

### 5.2 Segurança

Os testes de segurança procuram identificar vulnerabilidades que possam comprometer o sistema ou os dados dos usuários. Podem verificar mecanismos de autenticação, autorização, controle de acesso e proteção de informações.

**Exemplo:** tentar acessar uma área restrita utilizando uma conta que não possui permissão para acessá-la.

### 5.3 Usabilidade

Os testes de usabilidade avaliam se o sistema é fácil de compreender e utilizar. São analisados aspectos relacionados à interface, navegação, organização das informações e facilidade para realizar tarefas.

**Exemplo:** verificar se um novo usuário consegue realizar uma compra em uma loja virtual sem precisar de instruções externas.

### 5.4 Compatibilidade

Os testes de compatibilidade verificam se o software funciona corretamente em diferentes ambientes, como sistemas operacionais, navegadores, dispositivos e configurações de hardware.

**Exemplo:** verificar se um site apresenta corretamente suas funções no Google Chrome, Microsoft Edge e Mozilla Firefox.

### 5.5 Confiabilidade

Os testes de confiabilidade verificam a capacidade do sistema de funcionar de maneira estável durante determinado período e de lidar adequadamente com situações de falha.

**Exemplo:** manter um sistema funcionando continuamente durante várias horas para verificar se ocorrem interrupções, erros ou travamentos.

### 5.6 Escalabilidade

Os testes de escalabilidade avaliam a capacidade de um sistema de suportar o aumento da quantidade de usuários, dados ou operações sem apresentar uma redução significativa de desempenho.

**Exemplo:** verificar se uma plataforma de vendas consegue continuar funcionando adequadamente quando o número de usuários simultâneos aumenta de mil para dez mil.

## 6 EXEMPLOS DE TESTES NÃO FUNCIONAIS

A seguir estão cinco exemplos de testes não funcionais:

**Exemplo 1 – Teste de carga:** verificar o comportamento do sistema quando milhares de usuários acessam a aplicação simultaneamente.

**Exemplo 2 – Teste de segurança:** verificar se usuários sem autorização conseguem acessar informações ou áreas restritas do sistema.

**Exemplo 3 – Teste de usabilidade:** avaliar se os usuários conseguem encontrar facilmente determinada função dentro da aplicação.

**Exemplo 4 – Teste de compatibilidade:** verificar se um site funciona corretamente em diferentes navegadores, sistemas operacionais e dispositivos.

**Exemplo 5 – Teste de escalabilidade:** aumentar gradualmente a quantidade de usuários conectados para verificar até que ponto o sistema consegue manter um desempenho adequado.

## 7 DIFERENÇAS ENTRE TESTES FUNCIONAIS E NÃO FUNCIONAIS

Os testes funcionais e não funcionais possuem objetivos diferentes, porém são complementares para a garantia da qualidade de um software.

Os **testes funcionais** verificam se as funcionalidades previstas nos requisitos estão funcionando corretamente. Seu foco está nas ações e nos resultados produzidos pelo sistema.

Já os **testes não funcionais** avaliam características relacionadas à qualidade da execução dessas funcionalidades, como velocidade, segurança, estabilidade, facilidade de utilização e capacidade de suportar diferentes condições.

Por exemplo, em um sistema de comércio eletrônico, um teste funcional pode verificar se o sistema calcula corretamente o valor total de uma compra. Um teste não funcional, por outro lado, pode verificar se o sistema consegue realizar esse cálculo rapidamente quando milhares de usuários estão utilizando a plataforma simultaneamente.

Portanto, um software pode apresentar todas as suas funcionalidades funcionando corretamente e, ainda assim, possuir problemas de qualidade. Uma aplicação pode, por exemplo, permitir que o usuário realize uma compra, mas apresentar um tempo de carregamento muito elevado. Da mesma maneira, um sistema pode ser extremamente rápido, mas apresentar erros no cálculo dos valores das compras.

Assim, a utilização conjunta dos dois tipos de teste é fundamental para garantir um software funcional, seguro, eficiente e confiável.

## 8 CONSIDERAÇÕES FINAIS

Os testes de software constituem uma etapa fundamental para garantir a qualidade, a confiabilidade e a segurança das aplicações desenvolvidas. Por meio deles, é possível identificar falhas, verificar requisitos e avaliar o comportamento do sistema antes e depois de sua disponibilização aos usuários.

Os testes funcionais possuem como principal finalidade verificar se as funcionalidades do sistema estão sendo executadas de acordo com os requisitos estabelecidos. Já os testes não funcionais avaliam aspectos relacionados à qualidade do software, como desempenho, segurança, usabilidade, compatibilidade, confiabilidade e escalabilidade.

A pesquisa demonstrou que os dois tipos de testes são complementares. A realização apenas de testes funcionais não garante que uma aplicação seja rápida, segura ou capaz de suportar muitos usuários. Da mesma forma, avaliar apenas os aspectos não funcionais não garante que as funcionalidades estejam produzindo os resultados corretos.

Dessa forma, a combinação de testes funcionais e não funcionais proporciona uma avaliação mais completa do software, contribuindo para a criação de sistemas mais confiáveis, eficientes, seguros e adequados às necessidades dos usuários.

## REFERÊNCIAS

INTERNATIONAL ORGANIZATION FOR STANDARDIZATION. **ISO/IEC 25010:2023: Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model**. Geneva: ISO, 2023. Disponível em: https://www.iso.org/standard/78176.html. Acesso em: 1 set. 2026.

INTERNATIONAL SOFTWARE TESTING QUALIFICATIONS BOARD. **ISTQB Glossary: Functional Testing**. [S. l.]: ISTQB, 2026. Disponível em: https://istqb-glossary.page/pt/teste-funcional/. Acesso em: 1 set. 2026.

INTERNATIONAL SOFTWARE TESTING QUALIFICATIONS BOARD. **ISTQB Glossary: Non-Functional Testing**. [S. l.]: ISTQB, 2026. Disponível em: https://istqb-glossary.page/pt/teste-nao-funcional/. Acesso em: 1 set. 2026.
