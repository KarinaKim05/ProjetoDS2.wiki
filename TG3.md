# TG3

## Requisitos funcionais:
### Caso de uso criar torneio:
* Permitir que um usuário possa criar um torneio com as informações que desejar.
* Possibilitar o usuário pré-visualize a página antes de confirmar a criação do torneio.

### Caso de uso editar torneio:
* Permitir o organizador editar qualquer informação após a criação do torneio.

### Caso de uso fechar torneio:
* Permitir que o organizador feche o torneio antes de seu iniciamento.

### Caso de uso inscrever:
* Permitir a inscrição de competidores em torneios que iram acontecer.
* Possibilitar o pagamento da inscrição caso tenha.
* Possibilitar o competidor a editar informações da inscrição.

### Caso de uso acompanhar torneio:
* Permitir que o usuário visualize os resultados e o chaveamento do torneio.

### Caso de uso logar no sistema:
* Permitir o usuário a entrar na sua conta no sistema.
* Permitir o usuário a criar sua conta no sistema caso não tenha.

## Requisitos não-funcionais:
### Usabilidade
* As informações do site devem ser fáceis de visualizar e navegar independente da máquina que o usuário usa.
* Mandar uma mensagem para todos os participantes de um torneio, caso este seja fechado.
* Poder fazer o pagamento da inscrição no site sem ter que abrir outro.
 
### Desempenho
O sistema deve ter uma atualização dos resultados e chaveamento rápida para que competidores e espectadores saibam o mais rápido o possível como o torneio está avançando. O objetivo é obter esta atualização em cerca de 10 segundos.
### Confiabilidade
Caso ocorra alguma falha ao pagar uma inscrição ou ocorrer algum imprevisto durante uma partida entre competidores, possibilitar a mandar um aviso para um dos organizadores sobre isso, para que possam tentar resolver o problema.
### Segurança
* Todas as ações, que requerem informações que o usuário coloque ou confirme, deve requer a autenticação do usuário.
* Mandar um email associado a conta logada de aviso, caso o login for feito em uma máquina diferente.
* O organizador pode colocar o resultado de uma partida.
### Questões legais
Permitir que o organizador coloque documentos legais na criação do torneio, caso seja preciso.
## Regras de Negócio:
### Regras de torneios pré-requisitos para um outro torneio:
Para torneios cujo o pré-requisito é só um torneio específico:
* O competidor ou o time precisam ficar no mínimo em oitavo lugar.

Para torneios cujo o pré-requisito são vários torneios:
* O competidor ou time precisam ficar em primeiro lugar.

