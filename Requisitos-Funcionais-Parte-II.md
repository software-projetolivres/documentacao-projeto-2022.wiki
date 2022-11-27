# O que são Requisitos Funcionais?

Eles dizem respeito às funções e informações que o software deve possuir, ou seja, ao seu comportamento: a como ele deve reagir a entradas específicas, como ele irá se portar em determinadas situações, e até mesmo declarar o que o sistema não deve fazer. _Fonte: [Requisitos de Software: Funcionais e Não-Funcionais](https://softdesign.com.br/blog/requisitos-de-software-funcionais-e-nao-funcionais#:~:text=Requisitos%20Funcionais,o%20sistema%20n%C3%A3o%20deve%20fazer.)_.

Abaixo, seguem-se os requisitos funcionais conforme proposto para a Parte II do desenvolvimento do projeto Livres (referente ao 2º semestre do ano de 2022).

# Requisitos Funcionais do Projeto

**Obs.**: atente-se aos Termos e Abreviações conforme documentado na página **[Termos e Abreviações](https://github.com/software-projetolivres/documenta-o-papyrus/wiki/Termos-e-Abrevia%C3%A7%C3%B5es)**.

- **[RF001]** Em cada entrega devem conter os dados: comunidade, nome do cliente, telefone, endereço e valor da entrega. _(Importante)_

- **[RF002]** A interação dos usuários que têm a posição de administradores ou ecobikers pode ocorrer online e offline. _(Desejável)_

- **[RF003]** Os ecobikers devem ter seu login específico para a verificação das entregas do dia. _(Essencial)_

- **[RF004]** As entregas devem ser atualizadas a cada ação de “Selecionar entregas”. Ou seja, sempre que um usuário clicar no botão “Selecionar entregas”, da página Home, as entregas serão atualizadas. _(Importante)_

- **[RF005]** Todos os usuários devem ser divididos entre membros da comunidade e não membros. _(Importante)_

- **[RF006]** Os pedidos devem ser divididos igualmente entre os ecobikers. _(Importante)_

- **[RF007]** O sistema deve ter acessibilidade para pessoas com deficiências visuais. _(Desejável)_

- **[RF008]** O sistema deve manter um histórico de endereços e usuários já clientes, para que não haja o retrabalho. _(Importante)_

- **[RF009]** O usuário não poderá selecionar mais que 9 rotas para entrega. _(Importante)_

- **[RF010]** O usuário não pode fazer alterações no pedido enquanto estiver em uma rota de entrega. _(Importante)_

- **[RF011]** Ecobikers devem ter uma tela com as entregas selecionadas e que irão realizar a entrega no dia. _(Essencial)_

- **[RF012]** As entregas selecionadas pelos ecobikers devem ter uma rota específica para a realização das entregas. _(Importante)_

- **[RF013]** As entregas selecionadas por um ecobiker devem sair da listagem de pedidos para que outro ecobiker não consiga selecioná-las novamente. _(Essencial)_	

- **[RF014]** O sistema deve traçar as rotas selecionadas pelo ecobiker através da API do Google Maps. _(Essencial)_	

- **[RF015]** A cada 3 (três) entregas, o ecobiker deve ser direcionado ao Centro de Distribuição do Livres. _(Essencial)_

- **[RF016]** A rota traçada deve partir do Centro de Distribuição do Livres. _(Essencial)_

- **[RF017]** Após o cadastro primário do ecobiker deve haver uma validação feita através do e-mail do responsável pela ativação do usuário, para que o ecobiker tenha acesso às entregas e ao sistema. _(Essencial)_

- **[RF018]** A validação do cadastro do ecobiker deve ser feita em até 2 horas após o cadastramento. _(Essencial)_

- **[RF019]** As entregas apenas ocorrem às terças-feiras e sábados. _(Essencial)_