O teste funcional, que também é conhecido como teste “caixa - preta”, são os testes definidos de acordo com os requisitos funcionais do software. Como não há conhecimento sobre a operação interna do programa, o analista concentra-se nas funções que o software contemplará. Baseado na especificação determina-se as saídas que são esperadas para um determinado conjunto de dados.

Esse tipo de teste reflete a ótica do usuário, o _stakeholder_ interessado em utilizar o programa, sem levar em conta os detalhes de sua construção. Comparado a outros modelos, sua concepção é relativamente simples.

_Fonte: [Testes Funcionais do Software](https://www.devmedia.com.br/testes-funcionais-de-software/23565)_.

Referente ao desenvolvimento deste projeto, os testes funcionais da aplicação encontram-se na pasta "Testes Funcionais". Estes estão divididos em dois arquivos conforme abaixo:
* **TesteParte1.side**: este arquive _.side_ engloba 6 (seis) testes, sendo eles:
   * Cadastro E-mail Invalido
        * Cenário: ;
   * Cadastro Usuario
        * Cenário: ;
   * Listagem de Entregas - Data do passado
        * Cenário: ;
   * Listagem de Entregas - Formato da data invalido
        * Cenário: ;
   * Login Invalido
        * Cenário: ;
   * Login Valido
        * Cenário: .

 - **TesteParte2.side**: este arquive _.side_ engloba outros 6 (seis) testes, sendo eles:
   * Gerar Rotas
        * Cenário: ;
   * Listagem de Entregas
        * Cenário: ;
   * Listagem de Entregas Invalidas - Sem Entrega
        * Cenário: ;
   * Marcar Pedido como Entregue
        * Cenário: ;
   * Resignar Entregas
        * Cenário: ;
   * Seleção de Entregas
        * Cenário: .

**Observação:** para execução de um arquivo de extensão _.side_, é necessário possuir o Selenium IDE como extensão no navegador. Com a extensão em execução, basta acessar a opção "Open an existing project" e selecionar o arquivo _.side_.