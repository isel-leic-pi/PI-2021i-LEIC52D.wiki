**Aulas**
* [Aula 01 - Apresentação](#aula-01)

**Livro de Referência**: 
* [Eloquent JavaScript - 3rd editition (Marijn Haverbeke)](https://eloquentjavascript.net/)
* [Node.js 8 the Right Way](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)

---

## <a name="aula-01">Aula 01 - Apresentação</a>
_11-09-2018_

**Sumário**
* Apresentação da disciplina de Programação na Internet -- PI
* Regras de avaliação
* Bibliografia
* Documentação suplementar: [nodeschool.io](https://nodeschool.io/) e [github.com/maxogden/art-of-node](https://github.com/maxogden/art-of-node)
* Standard de uma linguagem de script. **ECMA – 262**
* Evolução histórica do Javascript desde o seu aparecimento em 1995 com o objectivo inicial de uma linguagem de _scripting_ para o **browser** até à sua execução no ambiente **Node.js**
* Papel da linguagem Javascript como: alto nível (e.g. Java, C, etc) e intermédia (e.g. bytecodes, IL).
* Análise das características da linguagem de programação Javascript como: **dinâmica**, **untyped**, e **interpretada**.
* [Duck Typing](https://en.wikipedia.org/wiki/Duck_typing)
* Dinâmica -- Adicionar e remover propriedades em Tempo de Execução:
   * `obj.nova_prop` -- adicionar uma propriedade que não existe
   * `delete obj.prop` -- remover uma propriedades existente 


## <a name="aula-03">Aula 03 - Scopes, Tipos</a>
_14-09-2018_

* Ambiente de desenvolvimento:
   * Modo `use strict`
   * **ESLint** -- Javascript _linter_
   * Editor e.g. Visual Code, Notepad, InteliJ, etc.
* Scopes:
   * `let` e `const` – variáveis que **NÃO** podem ser usadas fora do bloco em que foram declaradas. _Temporal Dead Zone_
   * `var` - scope da função onde é declarada. Recomendação de **NÃO** usar.
* Sistema de tipos EcmaScript edição 6: `Object` e **Primitivos** (todos os outros que não são `Object`)
* Tipos Primitivos: `Undefined`, `Null`, `Boolean`, `Number`, `String`.
* operador `typeof` e `instanceof`
* **Objecto Literal**: `{ prop1: valor1, prop: valor2, …}`
* **propriedades** são membros de um objecto que armazenam valores.


## <a name="aula-04">Aula 04 - Objectos e Funções</a>
_18-09-2018_

* Uma propriedade que armazena uma função é um **método**

* Introspecção sobre objectos em Javascript  (comparação com Reflexão Java):

   * Enumeração sobre nomes das propriedades  de um objecto – `for(let prop in objRef)`
   * Aceder a uma **propriedade** com nome dado por uma expressão: `obj[exp]`
   * Chamar um método com nome dado por uma expressão: `obj[exp]()`
   * Utilização do `Function.call(thisArg, arg1, arg2, ...)` ou `Function.apply(thisArg, [argsArray])`

* **Exercício**: implementação da função `inspect(obj)` que lista os valores das
propriedades de `obj` e executa os seus métodos.
   
***

* **Funções** são **first-class objects** -- as funções têm todas funcionalidades que tem qualquer outro objecto JavaScript:
   * Podem ser atribuídas a variáveis
   * Podem ser passadas por parâmetro
   * Podem ter propriedades definidas pelo programador (campos ou métodos)
* **Funções** têm uma capacidade adicional sobre os objectos que é poderem ser **invocadas**.
* 4 formas de chamar uma função:
  * Como uma função -- `this` igual a `undefined`
  * Como um método -- `this` igual ao `target` e.g. `target.methodName()`
  * Como construtor -- `this` igual ao objecto criado e.g. `new funcName()`
  * com `apply()` ou `call()`

**Closure**:

  * Por cada chamada a uma função é criado um novo conjunto de variáveis com o contexto dessa função;
  * As funções internas têm acesso às variáveis locais (parâmetros, ou não);
  * Exemplo de captura de parâmetros na definição de métodos de um objecto.
  
  
## <a name="aula-05">Aula 05 - Laboratório</a>
_21-09-2018_

Esclarecimento de dúvidas dos workshops:
* [Javascripting](https://github.com/sethvincent/javascripting)
* [Functional Javascript](https://github.com/timoxley/functional-javascript-workshop)
* [Planet Proto](https://github.com/sporto/planetproto)


## <a name="aula-06">Aula 06 - Laboratório</a>
_21-09-2018_

Esclarecimento de dúvidas dos workshops:
* [Javascripting](https://github.com/sethvincent/javascripting)
* [Functional Javascript](https://github.com/timoxley/functional-javascript-workshop)
* [Planet Proto](https://github.com/sporto/planetproto)
  
## <a name="aula-07">Aula 07 - Funções e Prototype</a>
_25-09-2018_

* As funções são declaradas como **literais** que criam um **valor função**. 3 formas:
  * função com nome e.g. `function foo() {}`
  * função sem nome e.g. `function () {}` (função anónima)
  * **arrow function** e.g. `() => {}` (função anónima)

***

* Todas as funções recebem dois parâmetros implícitos: `this` e `arguments`
* `arguments` é uma colecção com o mesmo comportamento de array mas **sem os seus métodos**.
* O número de **argumentos**, não tem que coincidir com o número de **parâmetros**

***

* **Função Construtora**
* Chamada realizada com o operador prefixo `new`
* O operador `new` altera o significado do `this` que refere o objecto criado;
* O construtor retorna implicitamente o novo objecto (`this`) a não ser que haja retorno explícito;
* **Função Construtora** --- tem uma **propriedade explícita** `prototype`.
* Objecto ––– `constructor` –––\> função Construtora (código) ––– `prototype` –––\> objecto Protótipo.
* O protótipo serve de “_modelo_” à criação de novos objectos
* Cada objecto tem uma **propriedade implícita** que **refere o seu protótipo**.
* Exemplos de actualização do `prototype` e reflexo nos objectos com esse `prototype`
* `__proto__` -- !!!!**Não standard**!!!!!!
* `Object.create(prototipo)` -- cria um novo objecto cujo protótipo é o parâmetro recebido
* `Object.setPrototypeOf()`
* `Object.getPrototypeOf()`
* Utilização de `Function::call()` para chamar um construtor "_base_"

***

* _Properties Lookup_ (**o objecto tem precedência sobre o protótipo**)
   * Primeiro procura no objecto uma propriedade com o nome igual 
   * Caso não encontre, então procura no `prototype` uma propriedade com esse nome
* **_prototype chain_**
* Sobreposição de propriedades e comportamento do **_prototype chain_**

## <a name="aula-08">Aula 08 - Node.js, Async vs Sync</a>
_28-09-2018_


* Node.js:  Google's **V8 JavaScript engine** + **event loop** + **low-level I/O API**;
* **Event Loop** para executar **operações** (na forma de **callbacks**) quando um **evento** ocorre. 
* _Felix Geisendörfer_: “everything runs in parallel except your code.”
* Vários **callbacks** podem responder a um mesmo evento, **mas só um** é executado em cada instante – **sequencialmente**.
* Os **callbacks NÃO são interrompidos por outros callbacks**, nem correm em paralelo com outros callbacks.
* Do ponto de vista da linguagem JavaScript o Node.js oferece um ambiente _single-threaded_.
* Todas as operações de IO do Node.js podem ser executadas em paralelo e.g. ler ficheiros; pedidos HTTP,….
* As operações de IO usam técnicas **non-blocking**.

***

Distinção entre os modelos:
* _multi-threaded_
* single-threaded com IO bloqueante
* single-threaded com IO não-bloqueante assíncrono

Distinção entre modelo de chamada **síncrono** versus **assíncrono**.
* Esquematização num diagrama de sequência que evidencia a diferença entre o modelo de chamada síncrono vs assíncrono.

Exemplo de bloqueio da thread principal Node.js


## <a name="aula-09">Aula 09 - Módulos, Async vs Sync</a>
_28-09-2018_  

* `require(‘nome’)` -- incorpora um módulo Node na forma de um objecto.
* **módulo** -- biblioteca Javascript que disponibiliza funcionalidades.
* `fs = require('fs')` -- módulo _file system_

* `process.argv` - _arguments vector_ -- argumentos da linha de comando.
* **template strings** -- suporte para _expression interpolation_ `=>` `${expression}`
* **Idiomatic Node.js callback convention** -- `(err, data) => void`:
  * Sucesso: `err` é `null` ou `undefined`
  * Falha: `err` tem um objecto `Error`
  
***
  
* Exemplo de utilização de IO Síncrono versus Assíncrono em Java.

***

Node.js 8 the right way (2nd Edition): 
* Capítulo 1 - How Node.js Applications Work
* Capítulo 2 - Programming for the Node.js Event Loop
* Capítulo 2 - Reading and Writing Files Asynchronously

**TPC**
1. [TPC4: Learn you node](https://github.com/isel-leic-pi/PI-1819i-LI52D/wiki/TPC#tpc-04)

## <a name="aula-10">Aula 10 - Networking</a>
_2-10-2018_  

* Serviços de Rede: 1) **ligam** _endpoints_ e 2) **transmitem** dados entre os endpoints.
* Serviços Socket TCP, servidor - cliente:
  * servidor - _bind_ num porto com número.
  * clientes - _connect_ ao porto do servidor.
  
* _Networking_, modulo `require(‘net’)`
* `server = require(‘net’).createServer(socket => void )`
* `server.listen(port)` -- vincula o port especificado
* `Socket` é do tipo `EventEmitter` e permite escutar nos eventos. e.g. `socket.on('close', () => void)`
* Ex: servidor envia ao cliente notificações de:
   * início de escuta sobre o ficheiro
   * alterações sobre o ficheiro
* Implementação do servidor e teste a partir de uma consola com **telnet**

* Definição dos handlers dos eventos do servidor: `onNewConnection`, `onFileChanged` e `onConnectionClose`.
* Captura de contexto nos handlers `onFileChanged` -- **Closure**.
* Utilização de `bind()`.


***

Node.js 8 the right way (2nd Edition): 
* Capítulo 3 - Listening for Socket Connections


**TPC**
1. [TPC4: Learn you node](https://github.com/isel-leic-pi/PI-1819i-LI52D/wiki/TPC#tpc-04)
2. [TPC5](https://github.com/isel-leic-pi/PI-1819i-LI52D/wiki/TPC#tpc-05)

## <a name="aula-11">Aula 11 - Networking</a>
_9-10-2018_

* Resolução do TPC05: suporte para observar alterações de mais que um ficheiro.

***

* Implementação de um protocolo baseado em JSON
* `JSON.stringfy` e `JSON.parse`
* Implementação do `tcp-client`
* `client = require('net').connect(port) `
* `client.on('error',  err => console.log('ERROR: ' + err.message))`
* `client.on('data', data => { ... }`

***

* Limites dos **Eventos** `!=` Limites das **Mensagens**
* Exemplo de erros: 
  1. Evento `data` com 2 mensagens JSON
  2. Mensagem JSON dividida em 2 ocorrências do Evento `data`.
* Reestruturação do Cliente `tcp-client`: 
  1. _Buffering incoming data_ (objecto `StreamJsonParser`)
  2. _Handle each message_
* `tcp-client` `<---- msg ---` `:StreamJsonParser` `<--- data ---` `:Socket`
* Especificação do módulo `stream-json-parser` que extende `EventEmitter`
* `EventEmitter` - canal de eventos e gestão de _listeners_ desses eventos.
* `EventEmitter` método `emit(eventName[, ...args])`
* `Socket` `----|>` `Stream` `----|>` `EventEmitter`

***

Node.js 8 the right way (2nd Edition): 
* Capítulo 3 - Extending Core Classes in Custom Modules

**TPC**
1. [TPC6](https://github.com/isel-leic-pi/PI-1819i-LI52D/wiki/TPC#tpc-06)


## <a name="aula-12">Aula 12 - CommonJS, NPM e package.json</a>
_2-10-2018_  

* Simulação do erro `test-json-service.js`

***

* Definição de módulos em Node.js segundo o formato **CommonJS**
  * Objecto exportado: `module.exports`
  * Utilização do módulo: `require('./module-name');`,

* Utilização de `class`, `extends`, `constructor`, `static`, `super`:
  * `extends` `<=>` `FuncCtor.prototype = Object.create(CtorBase.prototype)`
  * `super()` `<=>` `CtorBase.call(this, ...)`
  * `static` `<=>` `FuncCtor.nomeProp = ....`
  * método de instância `<=>` `FuncCtor.prototype.nomeMetodo = function() {...}`

***

* `package.json` -- guarda a decrição das **dependências**
* `npm init`
* `npm install` -- download das bibliotecas especificadas em `package.json`
* `npm install <pkg> --save` -- download módulo `<pkg>` e actualiza `package.json`
* Repositório local `node_modules` -- incluir no `.gitignore`
* Runtime vs Dev _dependencies_
* E.g. `npm install --save-dev --save-exact mocha@3.4.2`
* `npm install --production` -- **não** instala as dev dependencies.
* _Semantic Version_

***

Node.js 8 the right way (2nd Edition): 
* Capítulo 3 - Installing with npm; Semantic Versioning;

## <a name="aula-13">Aula 13 - Testes Unitários</a>
_8-10-2018_  

* Estrutura de um teste unitário
* Desenho de um teste unitário que replique o erro do `test-json-service.js`
* Testes Unitários com [Mocha](https://mochajs.org/#interfaces)
* _Behavior-driven development_ (BDD) 
* _Behavior-Driven Development with Mocha and Chai_
* _Chai’s expect style_
* `assert.equal(expected, actual)` vs `expect(actual).to.have.a....`

**TPC**:
1. [TPC7](https://github.com/isel-leic-pi/PI-1819i-LI52D/wiki/TPC#tpc-07)
2. **Concluir** o [TPC4: Learn you node](https://github.com/isel-leic-pi/PI-1819i-LI52D/wiki/TPC#tpc-04)

***

Node.js 8 the right way (2nd Edition): 
* Capítulo 3 - Developing Unit Tests with Mocha
* Capítulo 5 - Behavior-Driven Development with Mocha and Chai

## <a name="aula-14">Aula 14 - HTTP; ElasticSearch</a>
_16-10-2018_

* Características do HTTP: nível aplicacional; _stateless_; pedido-resposta; o protocolo subjacente deve suportar entrega fiável – e.g. TCP.
* Sintaxe de um pedido e resposta HTTP;
* Alguns headers; _Host_; _content-type_; _content-length_;
* **Schemes**, e.g. _scheme_ `http://`--DNS e protocolo http
* Pedidos e resposta HTTP via _telnet_:
```
> set crlf
> open www.example.com 80
> PRES ENTER
> GET / HTTP/1.1
> Host: www.example.com
> duas vezes CRLF
```
* Demonstração de pedidos e resposta HTTP via _curl_ e _browser_;
* Gamas de códigos de estado HTTP: 100, 200, 300, 400 e 500.
* HTTP status code `200 ok` e `201 Created`.
* Parâmetros em _query-string_
* **URIs**, **recursos** e sua **representação**. 
* Exemplo do mesmo *recurso* com duas representações XML ou json:
  * [api.worldweatheronline.com/past-weather.ashx?format=xml](http://api.worldweatheronline.com/premium/v1/past-weather.ashx?q=37.017,-7.933&date=2018-04-01&enddate=2018-04-30&tp=24&format=xml&key=2b47b86dfc2a4212b9f95738181610)
  * [api.worldweatheronline.com/past-weather.ashx?format=json](http://api.worldweatheronline.com/premium/v1/past-weather.ashx?q=37.017,-7.933&date=2018-04-01&enddate=2018-04-30&tp=24&format=json&key=2b47b86dfc2a4212b9f95738181610)

***

* ElasticSearch - _schema-free_ + RESTful + NoSQL
* ElasticSearch - Armazena e indexa documentos JSON via HTTP
* _run_: `> elasticsearch`
* RESTFull - baseado em HTTP + recursos identificados por URI
  * HTTP GET - retorna um recurso
  * HTTP PUT - actualiza um recurso identificado por um URI
  * HTTP POST - quando o URI não é conhecido
  * HTTP DELETE - remove um recurso
* Elastic - Recursos = Documentos JSON
* Documentos JSON URI = `elastic host``/``indice``/``type`
   * `curl http://localhost:9200/_cat` -- informação do cluster
   * `curl http://localhost:9200/_cat/indices` -- listar índices
   * `curl http://localhost:9200/_all` -- detalhes de todos os índice
   * `curl http://localhost:9200/books` -- detalhes de um índice, e.g. `books`
   * `curl http://localhost:9200/books/_search` -- listar documentos de um índice, e.g. `books`
   * `curl http://localhost:9200/books/book/pg1001` -- detalhes de um documento com `_id` = `pg1001` e `type` = `book`
* Manipular: 
   * `curl -X PUT http://localhost:9200/books` -- Criar um índice, e.g. `books`
   * `curl -X DELETE http://localhost:9200/books/book/pg1001` -- Apagar o documento com `_id` = `pg1001`
   * `curl -X POST` versus `PUT` para criar um documento com o conteúdo do ficheiro `The-Art-of-War.json`.

```
> curl -X PUT --data "@task1.json" -H "Content-Type: application/json" http://localhost:9200/tasks/task/t01
> curl -X POST --data "@task2.json" -H "Content-Type: application/json" http://localhost:9200/tasks/task
```

***

Node.js 8 the right way (2nd Edition): 
* Capítul 6 -- Commanding Databases

## <a name="aula-15">Aula 15 - Laboratório 3</a>
_19-10-2018_

[Enunciado do Laboratório 3](https://github.com/isel-leic-pi/PI-1819i-LI52D/wiki/Laborat%C3%B3rio-3)


* módulo `request`
* `request.<method>(options, (err, res, body) => { ... })`
* `options`: 
  * `uri` -- _fully qualified uri _
  * `body` -- `Buffer`, `String` ou `ReadStream`.
  * `json` -- se `true` então:
    * o valor de `body` é serializado em JSON
    * adiciona o header `Content-type: application/json`
    * faz parse do `body` da resposta como JSON
* ElasticSearch `_serch?q=...` permite definir uma query na forma `propertyName:value`

## <a name="aula-16">Aula 16 - Laboratório 3</a>
_19-10-2018_

[Enunciado do Laboratório 3](https://github.com/isel-leic-pi/PI-1819i-LI52D/wiki/Laborat%C3%B3rio-3)

## <a name="aula-17">Aula 17 - Laboratório 3</a>
_23-10-2018_

Esclarecimento de dúvidas e avaliação da implementação do [Laboratório 3](https://github.com/isel-leic-pi/PI-1819i-LI51N/wiki/Laborat%C3%B3rio-3).

## <a name="aula-18">Aula 18 - _Manipulating Documents RESTfully_ (Cap 7)</a>

* **Abordagem ao Capítulo 7 ainda será SEM `Express` e SEM `Promise`**

***

* _Project Gutenberg_ -- catálogo de  ficheiros RDF (Resource Description Framework) de mais de 53000 livros.
* `databases/rdf-to-bulk.js` -- Migrar dados de XML `-->` JSON (i.e. `bulk_pg.js`)
* Inserir no ElasticSearch documentos em _bulk_ com o conteúdo do ficheiro `bulk_pg.json`:
```
curl -X POST 
     -H "Content-Type: application/json" 
     --data-binary "@bulk_pg.json" 
     http://localhost:9200/books/book/_bulk
```

***
* Passagem de parâmetros/dados por:
   1. _query-string_ 
   2. corpo do pedido
   3. _route parameters_

* Especificação de uma RESTful API para grupos de livros (`bundle`) com endpoints:
  * `POST   /api/bundle?name=<name>`  -- insere um novo _bundle_
  * `DELETE /api/bundle/id`  -- insere um novo _bundle_
  * `GET    /api/bundle/<id>` -- lê um _bundle_ com o `id`
  * `PUT    /api/bundle/<id>/book/<pgid>` -- adiciona o livro `pgid` ao _bundle_ 
  
* Exemplo de um bundle: 
```js
{
    "name": "light reading",
    "books": [{
        "id": "pg132",
        "title": "The Art of War"
    },{
        "id": "pg2680",
        "title": "Meditations",
    },{
        "id": "pg6456",
        "title": "Public Opinion"
    }]
}
```

## <a name="aula-19">Aula 19 - Composição de operações assíncronas</a>

* Desenvolver o módulo `Bundle` de suporte à RESTful API com métodos:
  * `create(name, cb)`
  * `delete(id, cb)`
  * `get(id, cb)`
  * `addBook(id, pgId, cb)` `=>` 3 pedidos HTTP:
     * GET `/localhost:9200/bundles/bundle/<pgid>`
     * GET `/localhost:9200/books/book/<pgid>`
     * PUT `/localhost:9200/bundles/bundle/<pgid>` novo `bundle`

* Implementação de uma função `parallel(tasks, callback)` -- _Run the `tasks` array of functions in parallel. If any of the functions pass an error to its callback, the main `callback` is immediately called with the value of the error. Once the `tasks` have completed, the results are passed to the final `callback` as an array._

***

* Cap 7 -- Manipulating Documents RESTfully

***

**TPC**
[**TPC9: `parallel(tasks, callback)`**](https://github.com/isel-leic-pi/PI-1819i-LI52D/wiki/TPC#tpc-09)


## <a name="aula-20">Aula 20 - Servidor Web; Módulo http</a>
_30-10-2018_

* `const http = require('http')` -- modulo `http`
* `http.createServer(requestListener).listen(port)`
* `const requestListener = (req, resp) => {...}`:
   * `req.method` -- método HTTP
   * `req.url` -- URL do pedido HTTP
   * `req.headers` -- cabeçalhos do pedido HTTP
   * `const {pathname, query} = require('url').parse(url, true)`
   * `resp.statusCode = 200`
   * `resp.setHeader('Content-Type', 'application/json')`
   * `resp.end(...)`

* Postman -- _API Development Environment_
* Desenvolvimento de `bundles-server` e `bundles-web-api` sobre um _mock_ do serviço de `bundle` -- `bundle-mock`: 
   * `bundles-server` -- servidor Web e router
   * `bundles-web-api` -- Definição das rotas e seu registo no servidor Web
* <a name="layout-web-api">Layout de `bundles-web-api`</a>:

```js
module.exports = (app) => {
    app.use(postBundle)
    app.use(getBundle)
    ...
    app.use(resourceNotFound)

    function postBundle(req, res) {
        if(req.method == 'POST' && pathname == '/api/bundle') {
            ...
            return true
        }
        return false
    }
    function getBundle(req, res) { ... }
    ...
}
```

* Layout de `bundles-server`:

```js
const app = new WebServer()
require('./bundle-web-api')(app)
http
    .createServer(app.router)
    .listen(3000)

function WebServer() {
    const routes = []
    this.use = (route) => routes.push(route)
    this.router = (req, res) => routes.find(route => route(req, resp))
}
```

****
* _Destructuring Assignment_
* [Anatomy of an HTTP Transaction](https://nodejs.org/en/docs/guides/anatomy-of-an-http-transaction/)

## <a name="aula-21">Aula 21 - Laboratório parte 1 do trabalho</a>
_2-11-2018_

Esclarecimento de dúvidas da [parte 1 do trabalho](trabs/PI-1819-1-Trab-P1.pdf).

1. Implementar o ponto 1 do enunciado: "_Desenhar e documentar as rotas da API da aplicação FOCA ..._".
2. Apresentar a solução resultante do ponto 1. ao docente, antes de iniciar qualquer implementação.
3. Implementar o ponto 2 do enunciado "_Criar uma coleção no Postman (exº Foca) ..._":
   1. Adicionar a essa coleção um pedido para cada uma das rotas definidas em 1 (neste momento não será possível realizar estes pedidos, mas ficam já definidos e guardados na colecção Foca).
   2. **NOTA**: outros pedidos para o `football-data` ou base de dados devem ser guardados noutra colecção para o efeito, `football-data` ou `foca-db`.
3. Implementar no `foca-server.js` o atendimento de 3 pedidos da colecção Foca do Postman (usando dados locais)
   1. Para os 3 pedidos adicionar os respectivos testes unitários no Postman.
   2. Estruturar e dividir o código de `foca-server.js` entre: `foca-server.js` e `web-api/foca-web-api.js`. Pode seguir a abordagem da [aula 20](#layout-web-api)
   3. Verificar que os testes unitários dos 3 pedidos continuam a passar no Postman.
   4. Estruturar e dividir o código de `web-api/foca-web-api.js` entre:  `web-api/foca-web-api.js` e `services/foca-service-mock.js`
4. Criar a estrutura final do projeto com os seguintes ficheiros:
   * `package.json`
   * `foca-server.js`
   * `web-api/foca-web-api.js`
   * `services/foca-service.js`
   * `data/football-data.js`
   * `data/foca-db.js`
   * `tests/foca-web-api-tests.js`
   * `tests/foca-service-tests.js`
5. Prosseguir com a implementação das restantes rotas do ponto 1. em `web-api/foca-web-api.js` e respectivo serviço em `services/foca-service-mock.js`.

## <a name="aula-22">Aula 22 - Laboratório parte 1 do trabalho</a>
_2-11-2018_
Esclarecimento de dúvidas da [parte 1 do trabalho](trabs/PI-1819-1-Trab-P1.pdf)

## <a name="aula-23">Aula 23 - Resolução do TPC09 -- função parallel</a>
_6-11-2018_

* Implementação de uma função `parallel(tasks, callback)` -- _Run the `tasks` array of functions in parallel. If any of the functions pass an error to its callback, the main `callback` is immediately called with the value of the error. Once the `tasks` have completed, the results are passed to the final `callback` as an array._

## <a name="aula-24">Aula 24 - Laboratório parte 1 do trabalho</a>
_9-11-2018_

Esclarecimento de dúvidas da [parte 1 do trabalho](https://github.com/isel-leic-pi/PI-1819i-LI51D/wiki/PI-1819-1-Trab-P1)

## <a name="aula-25">Aula 25 - Laboratório parte 1 do trabalho</a>
_9-11-2018_

Esclarecimento de dúvidas da [parte 1 do trabalho](https://github.com/isel-leic-pi/PI-1819i-LI51D/wiki/PI-1819-1-Trab-P1)

## <a name="aula-26">Aula 26 - _Router_ </a>
_13-11-2018_

* Gestão de dependências
* `Router` API 

## <a name="aula-27">Aula 27 - Laboratório parte 1 do trabalho</a>
_16-11-2018_

## <a name="aula-28">Aula 28 - Laboratório parte 1 do trabalho</a>
_16-11-2018_


## <a name="aula-29">Aula 29 - Express</a>
_20-11-2018_

* `express`: extensão do `connect`
* `express`: `connnect` + funcionalidades:
    * _Routing_ -- API com suporte para cada método HTTP, e.g. `app.get(path, …)`, `app.post(path, …)`, etc
    * `resp.send()` -- inclui chamada ao `end()` no fim e assume um `content-type` HTML
    * `resp.json()` -- serializa (`JSON.stringify`) objecto em JSON e assume `contente-type` JSON.
* `express`/`connect` -- forma um _stack_ de _Middlewares_
* _Middleware_ - Componente de SW que pode ser agregado com outros _**Middlewares**_ formando um _**stack**_ para atendimento de pedidos HTTP.
* _Middleware_:
    * função com o descritor `(req, resp, next) => void`
    * **1)** passa ao próximo _mw_ (i.e. `next()`) ou **2)** termina a execução do _stack_
* API do `express`:
    * `const express = require('express')` -- uma função
    * `const app = express()` -- instancia de um _Stack_
    * `app.use((req, resp, next) => {…})` -- adiciona um _Middleware_ ao _stack_
    * `http.createServer(app)` -- adiciona o _stack_ como _handler_ do servidor HTTP
* Middleware de erro: `(err, req, resp, next) => void` e utilização de `next(err)`
* _Route parameters_ : `app.use('/path1/:<argName>', (req, res) => { req.params.<argName>}`
* Utilização do Middleware `morgan` para _logging_

***

Node.js 8 the right way: 
* Capítulo 7 - Advantages of Express
* Capítulo 7 - Serving APIs with Express

## <a name="aula-30">Aula 30 - Promises</a>
_23-11-2018_

* Execução de uma função termina com: conclusão (_sucesso_) `^` excepção (_falha_);
* Modelos assíncronos: 
  1. _callback_ `(err, data) => {...}` -- `err` e `data` traduzem os 2 casos de _sucesso_ ou _falha_.
  2. `EventEmitters` usam dois eventos distintos `.on('error')` e `.on('data')`.
  3. `Promise` é um objecto que encapsula os dois possíveis resultados: _sucesso_ ou _falha_
  4. `async` / `await` -- semelhante ao idioma síncrono.
* Uma `Promise` pode: 
  * ser concluída com sucesso (`resolved`) ou falha (`rejected`)
  * adicionar um callback a cada caso através de `.then()` ou `.catch()`
  * ter um dos 3 estados: `pending`, `resolved`, ou  `rejected`
* Exemplo `delay(timeout, success)`
* `then()` como um `map()` ou `flatMap()`

***

Node.js 8 the right way: 
* Capítulo 7 - Simplifying Code Flows with Promises

## <a name="aula-31">Aula 31 - `Promise.all`</a>
_23-11-2018_

* `Promise.all()` substituição do `parallel()`
* Transformar a API do serviço `bundle` de _callback_ para `Promise`
* Tecnica de passagem de mais que 1 valor entre continuações: 
```js
    return Promise.all(                  // P<[String, Bundle]>
                [                        // [P<String>, P<Bundle>]
                    Promise.resolve(id), // P<String>
                    service.get(id)])    // P<Bundle>
```

## <a name="aula-32">Aula 32 - `async` / `await`</a>
_27-11-2018_

* `async` / `await` -- chamada assíncrona escrita num idioma semelhante ao síncrono.

***

Node.js 8 the right way: 
* Capítulo 7 - Emulating Synchronous Style with async and await

## <a name="aula-33">Aula 33 - `async` / `await` and `Promise.all()`</a>
_30-11-2018_

* Resolução do TPC
* Reformulação de `bundle-web-api` para utilização de `Promise`
* **Problema** de não tratamento do caso de falha -- ausência do `.catch(...)`
* **Problema** derivado da ausência do `try/catch`
* Comparação entre o idioma com `Promise` versus `async` / `await`
* Problema da chamada sequencial entre `await`s independentes.

***

Node.js 8 the right way: 
* Capítulo 7 - Emulating Synchronous Style with async and await

## <a name="aula-34">Aula 34 - HTML e CSS</a>
_30-11-2018_

* HTML: estrutura e significado do conteúdo
* Elementos, Tags e Atributos
* Nós de texto
* Estrutura obrigatória de um Documento HTML:
   * `<!DOCTYPE html>`
   * `<html>`, `<body>`
   * `<head>`
   * `<meta charset="utf-8">`
* _self-closing elements_: `<img>`, `<br>`, `<hr>`, etc
* Elementos para organização semântica: `<caption>`, `<thead>`, `<nav>`, etc

***

* CSS: linguagem de apresentação para definir a aparência do conteúdo
* CSS: _Selector_, _Properties_ e _Values_
* Sintaxe: `selector{propriedade:valor; ...}`
* _inline_, _internal_ e _external_ styles.
* Default styles. CSS resets e.g. Eric Meyers reset

***

* **GetBootstrap**
* `<link href="bootstrap.min.css" rel="stylesheet">`
* Estilos adequados para dispositivos móveis
* Exemplos: barras de navegação e formulários.

## <a name="aula-35">Aula 35 - Middleware para servir recursos estáticos</a>
_4-12-2018_

* Implementação de um Middleware para o `express` que serve os recursos estáticos tais como: HTML, CSS, fav.ico, etc.
* ALERTA da importancia do `Content-Type`.
* Exemplo do IE que não processa a CSS quando não é indicado o `Content-Type=text/css`
* Utilização do _Middleware_ `express.static()`
* Atençao ao código `304` e de como o `express.static()` mantém uma cache dos recursos.

## <a name="aula-36">Aula 36 - front-end Javascript</a>
_7-12-2018_

* Ligação do `bookSearch.html` ao JavaScript front-end `bookSearch.js`:
  1. Faz um pedido de pesquisa à rota `/api/books/search` -- **AJAX**
  2. Actualiza a UI via **DOM**
* _front-end_ -- conjunto de recursos HTML, CSS e JavaScript, processados pelo browser que produzem a UI.
* Distinção entre rotas: 
  * RESTFul -- respostas com _payload_ em JSON e.g. `/api/bundle`
  * Servem recursos estáticos e.g. `/public`
* `AJAX` -- _Asynchronous JavaScript And XML_
* `XMLHttpRequest` -- suporte do browser para AJAX. 
* `fetch()` alternativa com API baseada em `Promise`
* `fetch()` utilização em `bookSearch.js` para pedido à rota `/api/books/search`

* DOM -- Define a estrutura lógica, forma de acesso e manipulação de documentos.
* Obter elementos. `document`: `document::getElementById()` e `document::querySelector()`
* `document.body`
* Propriedade DOM de manipulação de elementos: 
  * `innerHtml` -- `String` com conteudo HTML dos elementos descendentes

***
  
Node.js 8 the right way: 
* Capítulo 8 - Listing Objects in a View

## <a name="aula-37">Aula 37 - front-end Templates</a>
_7-12-2018_

`Event` – _EventHandler_ and _EventListener_

    interface EventTarget:Node{ 
         void  addEventListener( String type, EventListener listener, bool Capture/Buble);
    }

* `node.["on" + type] = callback`;
* 1º fase de captura: percorre a árvore desde a raiz até ao nó destinatário
* 2ª fase bubble: o inverso.
* `Event.preventDefault()` - cancela a captura;
* `Event.stopPropagation()` - cancela a propagação bubble;

***

* _View_ -- templates das representações HTML
* **handlebars** _semantic templates_
   1. `const handlebars = require('handlebars')`
   2. `const template = handlebars.compile(source)`
   3. `const html = template(data)`
* `data` -- **objecto contexto** -- referência na _view_ através de `{{.}}`
* Instruções de controlo de fluxo na _view handlebars_ : 
   * `{{#each property-array}} … {{/each}}`
   * `{{#if }} ...{{else }}`

***

* Recursos estáticos constituintes do _front-end_ na pasta `public`: 

<img src="https://raw.githubusercontent.com/wiki/isel-leic-pi/PI-1819i-LI51N/front-end-public.jpg" width="200"/>

* Dependências especificadas em `bookSearch.html`:

```html
    <link rel="stylesheet" href="bootstrap.css"> 
    <script src="handlebars.js"></script> <!-- Adds a global object Handlebars -->
    <script src="bookSearch.js"></script>        
</head>
<body>
        <iframe src="bookSearchResults.hbs" id="frameSearchResults" style="width:0; height:0; border:0; border:none"></iframe>
```

***
  
Node.js 8 the right way: 
* Capítulo 8 - Templating HTML with Handlebars
* Capítulo 8 - Listing Objects in a View
* Capítulo 8 - Saving Data with a Form

## <a name="aula-38">Aula 38 - Webpack -- front-end builder</a>
_11-12-2018_

* Webpack -- _bundle your assets_
* _Combines **assets** into a single javascript file - **bundle.js**_ 
* Vantagens: 
  * Reutilização de módulos node.js entre cliente (font-end) e servidor(back-end)
  * _Transpiling_ para versões anteriores JS
  * Reduzir o número de pedidos HTTP
* `webpack.config.js`: `module.exports = { entry: './src/index.js' };`
* `webpack.config.js` `--->` `entry`  `--->` _root file_
* `webpack.config.js`: `output`, `loaders`, `plugins`
   * **loader** -- resolve o `require` no _front-end_
      * Exemplo: `style-loader` e `css-loader`
   * Modelo de **plug-ins**. Exemplo: `html-webpack-plugin`
      * `html-webpack-plugin` -- `plugins: [new HtmlWebpackPlugin()]`
* `html-loader` -- resolução de fontes imagens. 
* `devtool: 'source-map'`


***

Node.js 8 the right way: 
* Capítulo 8 - Getting Started with webpack
* Capítulo 8 - Generating Your First webpack Bundle
* ~**`webpack-dev-server`**~


## <a name="aula-39">Aula 39 - SPA hash-based routing</a>

* Organização das pastas do _Front-end_: `app/js`, `app/img`, `app/views`
* Distinção entre _Single-page App_ e _Multi-page Application_
* Transformação de aplicação `b4` numa SPA:
  1. Utilização do comportamento default de `new HtmlWebpackPlugin()`
  2. Criar um _layout_ comum `main.html` com navegação e _footer_
  3. `entry.js` `=>` `document.body.innerHTML = mainView`
  4. Adicionar `#` como prefixo dos _paths_ de navegação
  5. Interceptar evento `window.onhashchange` e actualizar `divMain` com a view.

***

Node.js 8 the right way: 
* Capítulo 8 - Implementing hashChange Navigation

  
## <a name="aula-40">Aula 40 - Webpack middleware e nconf</a>

* Reestruturação do `bundle_server` para dois modos de uso do webpack:
  1. `development` `=>` `webpack-dev-middleware`
  2. `production` `=>` `express.static('dist')`
* `nconf`
* `NODE_ENV`

***

Node.js 8 the right way: 
* Capítulo 9 - Setting Up the Initial Project

## <a name="aula-41">Aula 41 - Cookies; Session</a>

* **Autenticação** inclui:
     * Credenciais `--->` Identidade de um utilizador
     * _User ID_ (_token_) em pedidos HTTP seguintes – `COOKIE  ---> user`.

***

* Introdução à manutenção de estado no cliente (_browser_) através de Cookies
* Parametrização de cookies com: `expires`, `domain` e `path`
* Módulo _node js_ `cookie-parser`
* Exempos de utilização:
   * Leitura: `req.cookies`
   * Escrita: `resp.cookie(nome, valor)`
* Setup Mw de manutenção de sessão: `app.use(expressSession({...}))`
* Introspecção do objecto `req.session`

***

Interrupção para inquérito de um trabalho de mestrado de Química co-orientado por
um docente de Matemática. 

***

Node.js 8 the right way: 
* Capítulo 9 - Managing User Sessions in Express


      
## <a name="aula-42">Aula 42 - Autenticação e `passport`</a>

* **Autenticação** inclui:
     * Credenciais `--->` Identidade de um utilizador
     * _User ID_ (_token_) em pedidos HTTP seguintes --- `COOKIE  ---> user`.

* `passport` inclui:
   1. `passport.session()` - _middleware_ que: `session` `--->` `user`
   2. `passport.initialize()` - _middleware_ que adiciona a `req`: 
      * `req.login(user, cb)` `--->` `req.user` + `userId` em sessão (usado pelo Mw do ponto 1.)
      * `req.isAuthenticated()` `--->` `true` ou `false`, consoante `req.login()` ou `req.logout()`
      * `req.logout()` `--->` limpa: `req.user` + `userId` da sessão 

***

* `body-parser` inclusão no `bundles_server`
* BD: 
   1. novo índice para `users` estrutura `{username, fullname, password}`
   2. relação `bundles::user_id` `---->` `users`
* serviço `lib/bundle.js`:
   1. API com `userId`
   2. suporte para `refresh` API ([_Near real-time search_](https://www.elastic.co/guide/en/elasticsearch/guide/current/near-real-time.html))
* Front-end Views:
   * `main.html` -- com 3 zonas:`divMain`, `divAlerts` e `divNavbar`
   * `app/views/navbar.hbs` -- objecto contexto `{auth: boolean, fullname: string}`
   * `app/views/alerts.hbs` -- objecto contexto `{type: string, message: string}`
   * `app/views/bundlesCreate.hbs` -- formulário
   * `app/views/bundlesList.hbs` -- tabela de _bundles_ de um utilizador
* Front-end JS:
   * `app/js/entry.js` -- `fetch` sessão, estado de autenticação e render _navbarView_
   * `app/js/bundles.js` -- `New` _handler_ `=>` 
      1. Lê `txtBundleName`
      2. `fetch('api/bundle', {method: 'POST', ...})`
      3. `fetch('api/bundle')` obtém todos os bundles
      4. `<table>.remove()` e `divMain.insertAdjacentHTML()`

* **ALERTA**: `...innerHTML += ...` `<versus>` `....insertAdjacentHTML()`

DOM:
* `document.insertAdjacentHTML()`
* `Element.remove()`

## <a name="aula-43">Aula 43 -  Autenticação e `passport`</a>

* Rotas `auth-web-api.js`: 
  * setup do `passport`
  * `app.get('/api/auth/session')` `=>` `{'auth': req.isAuthenticated(), fullname}`
  * `app.post('/api/auth/signup')` `=>` cria utilizador na BD e **`req.login()`** (inicia sessão)
  * `app.post('/api/auth/login')` `=>` valida credenciais e **`req.login()`**
  * `app.post('/api/auth/signout')` `=>` limpa sessão com **`req.logout()`** **TPC**
* `req.login(user, callback)`:
   * o `callback` recebe `error` caso falhe a criar a sessão para o user.
   * usa o **`passport.serialize`** para obter o identificador que guarda na sessão.
* serviço `lib/auth.js`:
  * `createUser(fullname, username, password)`
  * `getUser(userId)` `=>` chamado pelo **`passport.deserialize`**
  * `authenticate(username, password)`
* Rotas `bundles-web-api` protegidas por `checkAuthentication`:
  * valida **`req.isAuthenticated()`** e se `false` retorna `401 Not authorized`
* _front-end_ `app/js/bundles` valida sessão e dá alerta caso `auth` seja `false`.


