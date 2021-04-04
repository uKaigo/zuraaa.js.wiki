Os modelos retornado pelo Client.

## new User()

### Atributos

| Nome          | Tipo                                            | Descrição                         |
|---------------|-------------------------------------------------|-----------------------------------|
| name          | [String][str-docs]                              | O nome do usuário.                |
| id            | [String][str-docs]                              | O ID do usuário.                  |
| discriminator | [String][str-docs]                              | O discriminador do usuário.       |
| tag           | [String][str-docs]                              | O nome#discriminator do usuário.  |
| avatar        | [String][str-docs]?                             | O avatar do usuário               |
| details       | [UserDetails](Interfaces#interface-userdetails) | Os detalhes sobre o usuário       |
| dates         | [UserDates](Interfaces#interface-userdates)     | As datas relacionadas ao usuário. |

### User#getBots()

Busca pelos bots do usuário. Equivalente à [Users#getBots(id)](Endpoints#usersgetbotsid-fetchowner).

**Tipo de retorno:** [Promise][pros-docs]\<[Bot](#new-bot)[]\>

## new Bot()

### Atributos

| Nome          | Tipo                                          | Descrição                          |
|---------------|-----------------------------------------------|------------------------------------|
| id            | [Number][num-docs]                            | O ID do bot.                       |
| username      | [String][str-docs]                            | O nome do bot.                     |
| discriminator | [String][str-docs]                            | O discriminador do bot.            |
| tag           | [String][str-docs]                            | O name#discriminator do bot.       |
| avatar        | [String][str-docs]?                           | O avatar do bot.                   |
| owner         | [User](#new-user) \| [String][str-docs]       | O objeto do dono ou seu id.        |
| status        | [String][str-docs]                            | O status do bot.                   |
| dates         | [BotDates](Inferfaces#interface-botdates)     | As datas relacionadas ao bot.      |
| details       | [BotDetails](Interfaces#interface-botdetails) | Os detalhes do bot.                |
| votes         | [BotVotes](Interfaces#interface-botdates)     | Informações sobre os votos do bot. |
| approvedBy    | [String][str-docs]                            | Quem aprovou o bot.                |
| count         | [Object][obj-docs]                            |                                    |

[str-docs]: https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/String
[pros-docs]: https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Promise 
[num-docs]: https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Number
[obj-docs]: https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Object