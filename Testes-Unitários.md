Os testes unitários procuram aferir a corretude do código, em sua menor fração. Em linguagens orientadas a objetos, essa menor parte do código pode ser um método de uma classe. Sendo assim, os testes unitários são aplicados a esses métodos, a partir da criação de classes de testes.

O verdadeiro propósito do teste unitário é fornecer-lhe feedback quase instantâneo sobre o projeto e a implementação de seu código.

_Fonte: [E aí? Como você testa seus códigos?](https://www.devmedia.com.br/e-ai-como-voce-testa-seus-codigos/39478)_.

_Fonte: [O que é teste de unidade?](https://www.digite.com/pt-br/agile/testes-unitarios/)_.

Para o desenvolvimento deste projeto, os testes foram realizados sobre as classes julgadas mais críticas para a aplicação, sendo elas as classes de serviço (_service_):
 * CadastroUsuarioService;
 * ConsumidorEntregasService;
 * DirectionsGoogleApiService;
 * TokenService;
 * UsuarioService.

Foi tido como aceitável para os testes unitários a cobertura de mais de 70% (setenta por cento) de cada classe contemplada acima. A pasta contendo os testes unitários da aplicação encontra-se neste [link](https://github.com/software-projetolivres/ProjetoLivres-backend-entregas/tree/main/src/test/java).

Para realização destes, foi utilizado o framework [JUNIT 5](https://junit.org/junit5/).