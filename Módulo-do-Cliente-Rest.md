Módulo para consumir a [API Rest do zuraaa](https://github.com/zuraaa-projects/Zuraaa.com/wiki/Rest-API).

## new Client([options])

| Nome              | Tipo               | Obrigatório | Padrão | Descrição                 |
|-------------------|--------------------|-------------|--------|---------------------------|
| options           | [Object][obj-docs] | Não         | {}     | As opções para o cliente. |
| options.cacheSize | [Number][num-docs] | Não         | 100    | O tamanho do cache.       |

### Client#users

Endpoint de usuários

- Tipo: Users

### Client#bots

Endpoint de bots

- Tipo: Bots

[obj-docs]: https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Object
[num-docs]: https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Number