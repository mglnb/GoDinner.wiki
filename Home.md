<div align="center">
<img alt="Logo Senac" src="https://mglnb.github.io/RealTaste/wiki/SenacLogo.jpg">
</div>
<a href="#">
<img src="https://mglnb.github.io/RealTaste/public/Logo-Final/2x/Logo-RPrancheta%201xhdpi.png" alt="RealTaste Logo" title="RealTaste" align="right" height="60" />
</a>

RealTaste
======================

Plataforma para gerenciamento de pedidos de restaurantes e lancherias.  

## Orientando
Miguel Novack Boanova - miguelboanova@hotmail.com

## Orientador
Professor Mestre Angelo Gonçalves Luz  
  

# Motivação/Justificativa
<p align="justify">Hoje em dia é normal chegar em um restaurante, e ter que ficar esperando para que desocupe uma mesa, ou então saímos de casa pensando em ir em algum estabelecimento que não esteja muito cheio. Chegando no restaurante, se faz o pedido, o mesmo começa a demorar e já se quer saber qual o andamento do mesmo. Visando estas dificuldades, ter um software que teria todas essas informações em tempo real, tanto através de um aplicativo quanto em um sistema web.</p>

# Objetivos
Nessa sessão serão abordados o objetivo geral e os específicos.
## Objetivo Geral
<p align="justify">O sistema tem como objetivo facilitar a vida do cliente visando as dificuldades que o mesmo tem ao realizar pedidos.  </p>
  

<p align="justify">O sistema conta com tecnologias onde o cliente pode se cadastrar, visualizar cardápio, reservar uma mesa, realizar o pedido, identificar quais mesas estão sendo ocupadas em tempo real através de uma tecnologia que mostra a planta do estabelecimento destacando as mesas ocupadas no momento da consulta, receber notificações sobre o pedido informando o estado de produção, o mesmo terá tanto acesso pelo aplicativo próprio do sistema quanto pelo sistema web que é responsivo a dispositivos móveis.  </p>
  
<p align="justify">Já para o restaurante, o sistema contará com a possibilidade de cadastrar seu restaurante, tendo assim acesso a rede social interna do sistema, podendo realizar postagens, criar promoções e divulgar seu restaurante.</p>
  
<p align="justify">Poderá também, cadastrar pedidos e cardápio, acompanhar em tempo real as mesas e seus pedidos, receber notificação de pedidos em tempo real, poderá reservar e desocupar mesas através de um <i>QR Code</i> que estará disponível nas mesas, no momento que algum cliente realizar um pedido, automaticamente virará cliente daquele restaurante.</p>
  
<p align="justify">Em ambos os casos tanto o cliente quanto o restaurante terão acesso a rede social interna, mas apenas o restaurante poderá fazer postagens, os clientes poderão interagir com tais postagens através de comentários, <i>likes</i> e compartilhamento em redes sociais parceiras.</p>


## Objetivos Específicos
* Adquirir conhecimento das tecnologias utilizadas no projeto
* Modelar Diagrama ER
* Modelar Interface e Experiencia do Usuário.
* Estudar WebSockets
* Estudar WebGL
* Estudar Sistemas Semelhantes
* Escrever Relatório
* Desenvolver Sistema
* Desenvolver Testes
* Implantar sistema em um servidor.

# Requisitos  

As técnicas utilizadas para o levantamento de requisitos foram _brainstorm_ e observação. A seguir serão listados os Requisitos Funcionais e os Requisitos Não-Funcionais.

### Funcionais

* Restaurante
  * [RF01] Gerenciamento de Restaurantes.  
  O sistema irá permitir cadastrar, editar e excluir restaurantes.
  * [RF02] Gerenciamento de Clientes.  
  O sistema irá permitir a visualização de clientes.  
  * [RF03] Gerenciamento de Pedidos.  
  O sistema irá permitir cadastrar, editar e excluir pedidos.
  * [RF04] Gerenciamento de Mesas.  
  O sistema irá permitir cadastrar, editar e excluir mesas.
  * [RF05] Gerenciamento de Cardápio.  
  O sistema irá permitir cadastrar, editar e excluir e ativar promoções no cardápio.
  * [RF06] Gerenciamento de Reservas (Opcional).  
  O sistema irá permitir o restaurante escolha se aceitará reservas, e então cadastrar, editar e excluir elas.
  * [RF07] Modelar Planta do Restaurante.  
  O sistema contará com uma tecnologia para modelagem de planta do estabelecimento que chamará _Planner_.
  * [RF08] Gerenciar postagens na rede social interna.  
  O sistema permitirá cadastrar, editar e excluir postagens.
* Cliente
  * [RF09] Gerenciamento de Perfil.  
  O sistema irá permitir o cliente se cadastrar, editar e excluir seu perfil.  
  * [RF10] Gerenciamento de Pedidos.  
  O sistema irá permitir o cliente realizar pedidos, visualizar o andamento e cancelar.
  * [RF11] Verificar mesas ocupadas em tempo real.  
  O sistema irá permitir o cliente verificar quais mesas estão ocupadas através da planta.
  * [RF12] Gerenciamento de Reservas.  
  O sistema irá permitir o cliente reservar e cancelar sua reserva.    
  * [RF13] Ocupar mesa.  
  O sistema irá permitir o cliente alterar o estado da mesa para ocupada.  
  * [RF14] Navegar na rede social interna.  
  O sistema irá permitir o cliente visualizar e interagir com comentários, _likes_, e compartilhar as postagens dos restaurantes.
## Não Funcionais
* [RNF01] Terá um sistema web responsivo.
* [RNF02] Utilizar React para o Sistema Web.
* [RNF03] Utilizar React Native para Mobile.
* [RNF04] Consumirá API do ViaCep para cadastros.  
  Durante o cadastro o endereço do cliente será preenchido automaticamente ao digitar o cep.
* [RNF05] Terá integração com API do Facebook e Google+ para autenticação.  
  Permitirá que o cliente se cadastre ou entre utilizando as credenciais do Facebook e Google.

# Cronograma
|                                                | Mar | Abr | Mai | Jun | Jul | Ago | Set | Out | Nov | Dez |
|------------------------------------------------|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Estudar Tecnologias que serão utilizadas       | ✔️ | 🚧 | 🚧  |     |     |     |     |     |     |     |
| Modelar Diagrama ER                            |    | 🚧 | 🚧  |     |     |     |     |     |     |     |
| Criar layout do sistema                        |     |    | 🚧  | 🚧  | 🚧 |     |     |     |     |     |
| Desenvolver _CRUD_ de Restaurante              |     |     | 🚧  | 🚧 |     |     |     |     |     |     |
| Desenvolver _CRUD_ de Clientes                 |     |     | 🚧  | 🚧 |     |     |     |     |     |     |
| Desenvolver _CRUD_ de Pedidos                  |     |     |     | 🚧 | 🚧  |     |     |     |     |     |
| Desenvolver _CRUD_ de Mesas                    |     |     |     | 🚧 | 🚧  |     |     |     |     |     |
| Desenvolver _CRUD_ de Cardápio                 |     |     |     | 🚧 | 🚧  |     |     |     |     |     |
| Desenvolver _CRUD_ de Reserva                  |     |     |     | 🚧 | 🚧  |     |     |     |     |     |
| Desenvolver _CRUD_ de Postagens                |     |     |     | 🚧 | 🚧  |     |     |     |     |     |
| Implementar sistema no servidor                |     |     |     | 🚧 | 🚧  |     |     |     |     |     |
| Implementar Autenticação                       |     |     |     |    | 🚧  |  🚧 |     |     |     |     |
| Desenvolver QR Code para mesas                 |     |     |     |     |     | 🚧 | 🚧  |     |     |     |
| Desevolver Visualização de mesas em tempo real |     |     |     |     |     | 🚧 | 🚧  | 🚧  |     |     |
| Desenvolver Telas para o Aplicativo            |     |     |     |     |     |    | 🚧  | 🚧  | 🚧  |     |
| Desenvolver _Planner_                          |     |     |     |     |     | 🚧 | 🚧  | 🚧  | 🚧  |     |

Legenda:  
  
🚧 : Em andamento.  
✔️ : Concluído.  
⚠️ : Atrasado.  
