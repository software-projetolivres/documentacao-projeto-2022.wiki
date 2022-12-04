O teste funcional, que também é conhecido como teste “caixa - preta”, são os testes definidos de acordo com os requisitos funcionais do software. Como não há conhecimento sobre a operação interna do programa, o analista concentra-se nas funções que o software contemplará. Baseado na especificação determina-se as saídas que são esperadas para um determinado conjunto de dados.

Esse tipo de teste reflete a ótica do usuário, o _stakeholder_ interessado em utilizar o programa, sem levar em conta os detalhes de sua construção. Comparado a outros modelos, sua concepção é relativamente simples.

_Fonte: [Testes Funcionais do Software](https://www.devmedia.com.br/testes-funcionais-de-software/23565)_.

Referente ao desenvolvimento deste projeto, os testes funcionais da aplicação encontram-se na pasta [Testes Funcionais](https://github.com/software-projetolivres/documenta-o-papyrus/tree/main/Testes%20Funcionais). Estes estão divididos em dois arquivos conforme abaixo:

* **TesteParte1.side**: este arquive _.side_ engloba 6 (seis) testes, sendo eles:

   * Cadastro E-mail Invalido
        * Cenário: 
        1. No momento da realização do cadastro, validar se:
              1. O e-mail inserido é um endereço de e-mail válido;
              2. O endereço de e-mail já não se encontra cadastrado.

   * Cadastro Usuario
        * Cenário: Para esta tarefa da feature Cadastro Usuário, os seguintes testes serão executados nesta funcionalidade:
        1. Ao realizar o cadastro, dois e-mails deverão ser disparados:
              1. Um e-mail deve ser disparado ao usuário informando que é necessário aguardar a confirmação;
              1. Um e-mail deve ser disparado ao(s) gestor(es) para realizar a confirmação do cadastro;
        2. Com o token enviado (o mesmo na etapa 1 do teste) expirado, tentar autenticar o usuário, o que ocasionará:
              1. A geração de um novo token e o disparo de um novo e-mail com este token para ativação do usuário;
        3. Ativar o usuário a partir do novo token (o da etapa 2 do teste):
              1. Quem realizar a ativação do usuário receberá uma mensagem “O usuário foi confirmado com sucesso!”;
              2. O usuário receberá um e-mail informando que a conta foi ativada com sucesso.

   * Listagem de Entregas - Data do passado
        * Cenário: Para esta tarefa da feature Listagem de Entregas, deverá ser testado:
           1. Recusar inserir data passada;

   * Listagem de Entregas - Formato da data invalido
        * Cenário: Para esta tarefa da feature Listagem de Entregas, deverá ser testado:
           1. Recusar seleção de dias inválidos (diferente de terça e sábado).

   * Login Invalido
        * Cenário: Para esta tarefa da feature Login, deverá ser testado:
           1. Verificação de mensagem de erro em caso de dados inválidos.

   * Login Valido
        * Cenário: Para esta tarefa da feature Login, deverá ser testado:
           1. Autenticação do usuário caso seus dados de login e senha estejam corretos.

 - **TesteParte2.side**: este arquive _.side_ engloba outros 6 (seis) testes, sendo eles:

   * Gerar Rotas
        * Cenário: Os seguintes testes serão executados nesta funcionalidade:
           1. Selecionar três entregas. Deverá ser verificado:
              1. Se a origem foi o endereço da sede do Livres;
              2. Se escolheu a melhor rota;
              3. Se o caminho foi gerado corretamente no mapa;
           2. Selecionar mais do que três entregas. Deverá ser verificado:
              1. Se a origem foi o endereço da sede do Livres;
              2. Se após cada grupo de três entregas, há um retorno à sede do Livres;
              3. Se escolheu a melhor rota a cada “volta” (ou seja, retorna à sede do Livres);
              4. Se o caminho foi gerado corretamente no mapa.

   * Listagem de Entregas
        * Cenário: Os seguintes testes serão executados nesta funcionalidade:
           1. Inserção da data
              1. Verificar se o valor digitado para data está sendo aceito
              1. Verificar seleção da data através do calendário exibido para o campo (a ser ajustado para              
 contemplação do aplicativo mobile)
              1. Recusar inserir data passada
              1. Recusar seleção de dias inválidos (diferente de terça e sábado)
           2. Exibição das entregas
              1. Verificar se as entregas estão sendo devidamente exibidas em formato de listagem.

   * Listagem de Entregas Invalidas - Sem Entrega
        * Cenário: Esta funcionalidade contemplará os seguintes testes:
           1. Teste de geração do arquivo contendo a listagem das entregas inválidas (arquivo em extensão .txt);
           2. Teste de exibição da listagem das entregas inválidas em tela.

   * Marcar Pedido como Entregue
        * Cenário: Para esta feature, deverão ser testados:
           1. Se está sendo possível marcar uma entrega como “Entregue”.
           2. Ao marcar como “Entregue”, verificar se está contabilizando corretamente como entregue.

   * Resignar Entregas
        * Cenário: O seguinte teste será executado nesta funcionalidade:
           1. Com uma entrega que estava antes selecionada a um determinado entregador (usuário), ela precisa ser selecionada, utilizando a opção “resignar” para atualizá-la. Desta forma, não haverá mais entregador responsável por ela e esta ficará disponível para ser designada para outro entregador.

   * Seleção de Entregas
        * Cenário: Para esta feature, deverão ser testados: 
           1. Se está sendo possível selecionar as entregas;
           2. Não deve ser permitido a inserção de mais de 9 entregas de uma vez.

**Observação 1:** para execução de um arquivo de extensão _.side_, é necessário possuir o Selenium IDE como extensão no navegador. Com a extensão em execução, basta acessar a opção "Open an existing project" e selecionar o arquivo _.side_.

**Observação 2:** a execução dos testes funcionais foram realizados através do link de hospedagem da aplicação no Heroku. Deste modo, como um pré-requisito, deve ser alterado o link para o endpoint correto do Frontend. Esta alteração deve-se ao fato de, encerrado este projeto, a aplicação não mais se encontrará no Heroku.

**Observação 3**: devido a parametrizações de datas e de IDs para obtenção das devidas entregas, para executar os Testes Funcionais do arquivo "TesteParte2.side", é necessário efetuar as seguintes alterações nos testes abaixo:

* <b>Gerar Rotas</b>: Alterar a data da entrega, e o ID das entregas selecionadas;
* <b>Listagem de Entregas</b>: Alterar a data da entrega, e o ID das entregas selecionadas;
* <b>Listagem de Entregas Invalidas - Sem Entrega</b>: Alterar a data da entrega;
* <b>Marcar Pedido Como Entregue</b>: Alterar a data da entrega, e o ID das entregas selecionadas;
* <b>Resignar Entrega</b>: Alterar a data da entrega, e o ID das entregas selecionadas;
* <b>Seleção de Entregas</b>: Alterar a data da entrega, e o ID das entregas selecionadas.