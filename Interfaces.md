Interfaces usadas na API.

## interface UserDetails

### Atributos

| Nome        | Tipo                | Descrição                     |
|-------------|---------------------|-------------------------------|
| description | [String][str-docs]  | A biografia do usuário.       |
| role        | [Number][num-docs]? | O cargo do usuário no zuraaa. |

## interface UserDates

### Atributos

| Nome       | Tipo               | Descrição                                         |
|------------|--------------------|---------------------------------------------------|
| firstSeen  | [String][str-docs] | Data da criação da conta do usuário.              |
| lastBotAdd | [String][str-docs] | Data do ultimo bot que o usuário adicionou        |
| nextVote   | [String][str-docs] | Data da expiração do cooldown de voto do usuário. |

## interface BotDates

| Nome     | Tipo               | Descrição                  |
|----------|--------------------|----------------------------|
| sent     | [String][str-docs] | Data de envio do bot.      |
| approved | [String][str-docs] | Quando o bot foi aprovado. |

## interface BotVotes

| Nome     | Tipo                 | Descrição                                          |
|----------|----------------------|----------------------------------------------------|
| current  | [Number][num-docs]   | Numero atual de votos do bot.                      |
| voteslog | [String][str-docs][] | Id das pessoas que votaram a partir de 19/09/2020. |

## interface BotDetails

| Nome             | Tipo                 | Descrição                               |
|------------------|----------------------|-----------------------------------------|
| tags             | [String][str-docs][] | As categorias do bot.                   |
| otherOwners      | [String][str-docs][] | Id dos outros donos do bot.             |
| prefix           | [String][str-docs]   | O prefixo do bot.                       |
| customInviteLink | [String][str-docs]   | Link customizado para o convite do bot. |
| library          | [String][str-docs]   | Biblioteca que o bot foi programado.    |
| shortDescription | [String][str-docs]   | Descrição curta do bot.                 |
| longDescription  | [String][str-docs]   | Descrição longa formatada em MarkDown.  |
| htmlDescription  | [String][str-docs]   | Descrição longa formatada em HTML.      |
| website          | [String][str-docs]   | Site do bot.                            |
| isHTML           | [String][str-docs]   |                                         |
| supportServer    | [String][str-docs]   | Id do convite do Discord.               |
| customURL        | [String][str-docs]?  | Url customiza da pagina do bot.         |

[str-docs]: https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/String
[num-docs]: https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Number