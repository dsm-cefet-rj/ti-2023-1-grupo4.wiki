# Arquitetura
Este documento tem como objetivo oferecer uma análise detalhada da arquitetura atual do projeto, com o intuito de identificar possíveis falhas de design e projeto, melhorar a facilidade de manutenção do sistema e otimizar os custos envolvidos. Por meio da avaliação da estrutura existente, iremos apresentar uma arquitetura recomendada, que contemplará representações abrangentes e elucidativas das diversas perspectivas relacionadas ao projeto.


# Arquitetura Is - As
O projeto adota uma arquitetura de camadas, seguindo um padrão comum na indústria. Cada camada desempenha um papel específico no funcionamento do sistema. As camadas principais são:

* Front-end: Responsável pela interação com o usuário, apresentando a interface gráfica e permitindo a entrada de dados e a exibição de informações.

* Back-end: Responsável pelas operações do sistema, incluindo a lógica de negócios, processamento de dados e comunicação com outras partes do sistema ou serviços externos.

* Banco de Dados: Responsável pelo armazenamento e recuperação de informações utilizadas pelo sistema. É utilizado para persistir dados de forma estruturada, garantindo a integridade e a disponibilidade dos mesmos.

Além disso, é possível observar uma sub-arquitetura seguindo o padrão MVC (Model-View-Controller) na camada de front-end. Essa abordagem divide o sistema em três componentes:

* Modelo (Model): Responsável pela representação e manipulação dos dados, bem como pela lógica de negócios relacionada a eles.

* Visão (View): Responsável pela apresentação dos dados ao usuário, exibindo informações de forma adequada e interativa.

* Controle (Controller): Responsável pela intermediação entre a visão e o modelo, gerenciando as interações do usuário e coordenando as ações correspondentes no sistema.

Essa estrutura no padrão MVC ajuda a promover a separação de responsabilidades, facilitando a manutenção e a evolução do projeto ao longo do tempo.
## Diagrama de Componentes

![projetoPACKAGE](https://github.com/dsm-cefet-rj/ti-2023-1-grupo4/assets/34262698/64960dc4-a068-4173-93cc-02b79d77e65b)

Link de Acesso à Imagem acima:[Diagrama de Componentes](https://drive.google.com/file/d/1Q3RIhT6vbqdDeZD7jknnIff1nNg0QDzy/view?usp=drive_link)

| Módulo | Ação |
| ------------- | ------------- |
| Models | |
| Controllers |
| utils |   |
| Middleware| |
| Configs| |
| Routes| |
| Services| |
| Pages | |
| Componentes| |
| Render | |
| Database | |

## Padrões de Software Utilizados
- **Singleton:** A biblioteca ` recoil` é utilizada para armazenar o estado global da aplicação, sempre acessível por todas as páginas e componentes. A qualquer momento, só existe uma instância do gerenciador de estado, compartilhado por toda a aplicação. Esse padrão é utilizado em diversas partes da aplicação, e podem ser observados no diretório `frontend/src/states/`.

- **Observer:** Esse padrão é utilizado para monitorar mudanças nos dados e atualizar os componentes do front-end para refletir as mudanças — a renderização condicional de componentes permite a alteração dos dados exibidos com base no estado armazenado internamente por cada componente. São exemplos desse padrão as funcionalidades de esvaziar carrinho; o bloqueio do botão de ‘Confirmar pedido’ quando o carrinho está vazio; além da atualização de status do pedido, emitida pelo restaurante, que é refletida na tela vista pelo usuário.

- **DAO:** Os objetos da aplicação são armazenados em um modelo de dados padronizado para permitir a uniformização do acesso e escrita aos dados de uma forma unificada. Isso pode ser observado na pasta `backend/src/models`.

# Arquitetura To - Be

## Diagrama de Componentes Modificado
![MelhoriasPKG](https://github.com/dsm-cefet-rj/ti-2023-1-grupo4/assets/34262698/93d97d50-9e86-4055-883e-729c81ad7a06)
Link de Acesso à imagem acima: [Modificação do Diagrama de Componentes](https://github.com/dsm-cefet-rj/ti-2023-1-grupo4/assets/34262698/93d97d50-9e86-4055-883e-729c81ad7a06)


Foram sugeridas as seguintes modificações a fim de atender uma arquitetura ideal para o projeto.

| Modificação | Justificativa |
| ------------- | ------------- |
| Remoção do Cabeçalho Admin de _frontend/src/componentes_| Criação de Apenas um cabeçalho que engloba tudo. Essa modificação serve para diminuir a quantidade de arquivos e trazer um padrão simples ao projeto.|
| Criação de um service para cada controller em _backend/src/services_ | Serve para criar uma camada de abstração suficiente evitando a manipulação direta do banco de dados e o service poderá cuidar de validações evitando conflitos e centralizando acesso aos dados.|


## Padrões de Software Sugeridos:

