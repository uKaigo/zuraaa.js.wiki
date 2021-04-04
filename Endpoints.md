Os endpoints da API Rest

## new Users()

### Users#get(id)

Busca por um usuário na API

| Nome | Tipo               | Obrigatório | Descrição        |
|------|--------------------|-------------|------------------|
| id   | [Number][num-docs] | Sim         | ID do usuário.   |

**Tipo de retorno:** [Promise][pros-docs]\<[User](Modelos#new-user)\>

### Users#getBots(id, fetchOwner)

Busca pelos bots do usuário.

| Nome       | Tipo                 | Obrigatório | Padrão | Descrição                                     |
|------------|----------------------|-------------|--------|-----------------------------------------------|
| id         | [Number][num-docs]   | Sim         |        | O ID do usuário.                              |
| fetchOwner | [Boolean][bool-docs] | Não         | true   | Faz um request adicional para incluir o dono. |

**Tipo de retorno:** [Promise][pros-docs]\<[Bot](Modelos#new-bot)\>

## new Bots()

### Bots#get(id, fetchOwner)

| Nome       | Tipo                 | Obrigatório | Padrão | Descrição                                     |
|------------|----------------------|-------------|--------|-----------------------------------------------|
| id         | [Number][num-docs]   | Sim         |        | O ID do bot.                                  |
| fetchOwner | [Boolean][bool-docs] | Não         | true   | Faz um request adicional para incluir o dono. |

**Tipo de retorno:** [Promise][pros-docs]\<[Bot](Modelos#new-bot)[]\>

[pros-docs]: https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Promise
[bool-docs]: https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Boolean
[num-docs]: https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Number