Módulo que cria um servidor interno pronto para ser usado.

## new Webhook([options])

| Nome            | Tipo                      | Obrigatório | Padrão | Descrição                                                 |
|-----------------|---------------------------|-------------|--------|-----------------------------------------------------------|
| options         | [Object][obj-docs]        | Não         | {}     | As opções para o webhook.                                 |
| options.emitter | [EventEmitter][evem-docs] | Não         | null   | Um emitter adicional para disparar o evento `zuraaaVote`. |
| options.port    | [Number][num-docs]        | Não         | 8080   | A porta que o servidor será aberto.                       |
| options.auth    | [String][str-docs]        | Não         | null   | A string para usar como autenticação.                     |

### Webhook#start()

Inicia o servidor na porta especificada.

### Webhook#close()

Fecha o servidor.

### Evento 'vote'

Um voto foi recebido.

| Nome    | Tipo               | Descrição                 |
|---------|--------------------|---------------------------|
| user_id | [String][str-docs] | ID do usuário que votou.  |
| bot_id  | [String][str-docs] | ID do bot que foi votado. |
| votes   | [Number][num-docs] | Contagem de votos do bot. |

### Evento 'ready'

O servidor está pronto.

| Nome | Tipo               | Descrição                 |
|------|--------------------|---------------------------|
| port | [Number][num-docs] | A porta que ficou pronta. |

### Evento 'error'

Ocorreu um erro ao iniciar o servidor.

| Nome          | Tipo               | Descrição                                                                      |
|---------------|--------------------|--------------------------------------------------------------------------------|
| error         | [Object][obj-docs] | Informações sobre o erro.                                                      |
| error.type    | [String][str-docs] | Tipo do erro.                                                                  |
| error.port    | [Number][num-docs] | A porta do servidor que deu erro.                                              |
| error.message | [String][str-docs] | A mensagem do erro. Apenas disponível para os tipos `ERRADDRINUSE` e `EACCES`. |

[evem-docs]: https://nodejs.org/api/events.html#events_class_eventemitter
[obj-docs]: https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Object
[num-docs]: https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Number
[str-docs]: https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/String