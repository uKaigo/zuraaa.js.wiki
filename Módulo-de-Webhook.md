Webhook
=======

## new Webhook([options])

- \<[Object][obj-docs]\> options - As opções para o webhook. Todos os parâmetros são opcionais.
  - \<[EventEmitter][evem-docs]?\> emitter - Um emitter adicional que será disparado o evento `zuraaaVote`.
  - \<[Number][num-docs]?\> port - A porta que o servidor será aberto. O padrão é 8080.
  - \<[String][str-docs]?\> auth - A chave de autenticação configurada.

### Webhook#start()

Inicia o servidor na porta especificada.

### Webhook#close()

Fecha o servidor.

### Evento 'ready'

O servidor está pronto.

- <Number> port - A porta do servidor.

### Evento 'error'

Ocorreu um erro ao iniciar o servidor.

- \<[Object][obj-docs]\> error - Informações sobre o erro
- \<[String][str-docs]\> type - O tipo de erro. `ERRADDRINUSE` e `EACCES` são tratados especialmente pelo wrapper.
- \<[Number][num-docs]\> port - A porta que o servidor está rodando.
- \<[String][str-docs]\> message - A mensagem do erro (criada pelo wrapper). Apenas disponível para `ERRADDRINUSE` e `EACCES`.

[evem-docs]: https://nodejs.org/api/events.html#events_class_eventemitter
[obj-docs]: https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Object
[num-docs]: https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Number
[str-docs]: https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/String