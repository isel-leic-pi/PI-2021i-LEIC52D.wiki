**Aulas**
* _06-10-2020_ - [Lesson 01 - Apresentação](#aula-01)
* _08-10-2020_ - [Lesson 02 - Scopes, Tipos](#aula-02)
* _09-10-2020_ - [Lesson 03 - Funções, Objectos e _Prototype_](#aula-03)
* _13-10-2020_ - [Lesson 04 - Constructor, Prototype e Class](#aula-04)
* _15-10-2020_ - Lesson 05 - Lab 1 - Functional Javascript Workshop
* _15-10-2020_ - Lesson 06 - Lab 2 - Functional Javascript Workshop
* _16-10-2020_ - Lesson 07 - Lab 3 - Functional Javascript Workshop
* _20-10-2020_ - [Lesson 08 - _calling convention_](#aula-08)
* _22-10-2020_ - [Lesson 09 - Node.js](#aula-09)
* _22-10-2020_ - [Lesson 10 - Sync versus Async](#aula-10)
* _23-10-2020_ - Lesson 11 - Lab 4 - Functional Javascript Workshop
* _27-10-2020_ - [Lesson 12 - Developing asynchronous API](#aula-12)
* _30-10-2020_ - [Lesson 13 - Web App and Enterprise Applications](#aula-13)
* _30-10-2020_ - [Lesson 14 - Service](#aula-14)
* _31-10-2020_ - Lesson 15 - Lab 5 - TPC06
* _03-11-2020_ - Lesson 16 - Lab 6 - TPC06 e workshop Learn you Node
* _05-11-2020_ - [Lesson 17 - Unit tests, coverage and mocks](#aula-17)
* _05-11-2020_ - [Lesson 18 - App Web and routing](#aula-18)
* _06-11-2020_ - Lesson 19 - Lab 7 - TPC07 adição de testes unitários JEST
* _10-11-2020_ - [Lesson 20 - App Web and routing](#aula-20)
* _12-11-2020_ - [Lesson 21 - App Web and Integration Tests](#aula-21)
* _12-11-2020_ - [Lesson 22 - Express](#aula-22) (Chap 7- Advantages of Express and Serving APIs)
* _13-11-2020_ - [Lesson 23 - Lab 8 - Implementing Vinyl web app and integration tests](#aula-23)
* _17-11-2020_ - Lesson 24 - Lab 9 - Implementing Vinyl web app and integration tests
* _19-11-2020_ - Lesson 25 - Lab 10 - Assignment Part 1
* _19-11-2020_ - Lesson 26 - Lab 11 - Assignment Part 1
* _20-11-2020_ - Lesson 27 - Lab 12 - Assignment Part 1
* _24-11-2020_ - Lesson 28 - Lab 13 - Assignment Part 1
* _26-11-2020_ - [Lesson 29 - HTTP and ElasticSearch](#aula-29) (Chap 6 -- Commanding Databases)
* _26-11-2020_ - [Lesson 30 - Manipulating Documents RESTfully](#aula-30) (Chap 7)
* _27-11-2020_ - Lesson 31 - Lab 14 - Assignment Part 1
* _10-12-2020_ - [Lesson 32 - Sequential vs Concurrent](#aula-32)
* _10-12-2020_ - [Lesson 33 - Simplifying Code Flows with Promises (Chapter 7)](#aula-33)
* _11-12-2020_ - Lesson 34 - Lab 15 - Assignment Part 2
* _15-12-2020_ - [Lesson 35 - Promises (Chapter 7)](#aula-35)
* _17-12-2020_ - [Lesson 36 - Web app and Template Engine](#aula-36)
* _17-12-2020_ - Lesson 37 - Lab 16 - Assignment Part 2
* _18-12-2020_ - Lesson 38 - Lab 17 - Assignment Part 2 and 3
* _05-01-2021_ - [Lesson 39 - Forms](#aula-39)
* _07-01-2021_ - [Lesson 40 - Cookies and Session](#aula-40)
* _07-01-2021_ - [Lesson 41 - Authentication and `passport](#aula-41)
* _08-01-2021_ - Lesson 42 - Lab 18 - Assignment Part 3
* _12-01-2021_ - [Lesson 43 - Frontend Js, DOM and fetch()](#aula-43)
* _14-01-2021_ - [Lesson 44 - Frontend Js, DOM and fetch()](#aula-44)
* _14-01-2021_ - Lesson 45 - Lab 18 - Assignment Part 3
* _15-01-2021_ - Lesson 46 - Lab 18 - Assignment Part 3


**Livro de Referência**: 
* [Eloquent JavaScript - 3rd edition (Marijn Haverbeke)](https://eloquentjavascript.net/)
* [Node.js 8 the Right Way](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)

---

## <a name="aula-01">Lesson 01 - Apresentação</a>
_06-10-2020_

* Apresentação da disciplina de Programação na Internet -- PI
* Regras de avaliação
* Bibliografia
* Documentação suplementar: [nodeschool.io](https://nodeschool.io/)
* Evolução histórica do Javascript desde o seu aparecimento em 1995 com o objectivo inicial de uma linguagem de _scripting_ para o **browser** até à sua execução no ambiente **Node.js**
* Papel da linguagem Javascript como: alto nível (e.g. Java, C, etc) e intermédia (e.g. bytecodes, IL).
* SLIDES: [pi-52d-aula01.pdf](slides/pi-52d-aula01.pdf)


## <a name="aula-02">Lesson 02 - Scopes, Tipos</a>
_08-10-2020_

* Análise das características da linguagem de programação Javascript como: **dinâmica**, **untyped**, e **interpretada**.
* [Duck Typing](https://en.wikipedia.org/wiki/Duck_typing)
* Dinâmica -- Adicionar e remover propriedades em Tempo de Execução:
   * `obj.nova_prop` -- adicionar uma propriedade que não existe
   * `delete obj.prop` -- remover uma propriedades existente 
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
* SLIDES: [pi-52d-aula02.pdf](slides/pi-52d-aula02.pdf)


## <a name="aula-03">Lesson 03 - Funções, Objectos e _Prototype_</a>
_09-10-2020_

* **Node.js**:
  * = `AVE` +  gestão de dependencias (bibliotecas)
  * = `V8 ` +  `NPM` _package manager_
* **V8 JavaScript Engine** projecto _open-source_ de uma máquina virtual da Google, parte integrante do Browser Chrome, lançado em 2008.
* **V8** como um **Ambiente Virtual de Execução** com as mesmas características de outros ambientes como JVM, ou CLR.
* Os componentes são distribuídos em código fonte JavaScript, podendo o JavaScript ter também uma perspectiva de **linguagem intermédia** como _target_ de compiladores de linguagens como o TypeScript, Python, entre outras.
***
* Uma propriedade que armazena uma função é um **método**
* **Função Construtora** --- tem uma **propriedade explícita** `prototype`.
* Objecto ––– `constructor` –––\> função Construtora (código) ––– `prototype` –––\> objecto Protótipo.
* O protótipo tem a semântica do **padrão de desenho Prototype**
* O protótipo serve de “_modelo_” à criação de novos objectos
* Exemplos de actualização do `prototype` e reflexo nos objectos com esse `prototype`
* _Properties Lookup_ (**o objecto tem precedência sobre o protótipo**)
   * Primeiro procura no objecto uma propriedade com o nome igual 
   * Caso não encontre, então procura no `prototype` uma propriedade com esse nome
***
* **Funções** são **first-class objects** -- as funções têm todas funcionalidades que tem qualquer outro objecto JavaScript:
   * Podem ser atribuídas a variáveis
   * Podem ser passadas por parâmetro
   * Podem ter propriedades definidas pelo programador (campos ou métodos)
* **Funções** têm uma capacidade adicional sobre os objectos que é poderem ser **invocadas**.,
***
* Introspecção sobre objectos em Javascript  (comparação com Reflexão via .Net ou Java):
   * Enumeração sobre nomes das propriedades  de um objecto – `for(let key in objRef)`
   * Aceder a uma **propriedade** com nome dado por uma expressão: `obj[exp]`
   * Chamar um método com nome dado por uma expressão: `obj[exp]()`
***
* SLIDES: [pi-52d-aula03.pdf](slides/pi-52d-aula03.pdf)
* [TPC2](https://github.com/isel-leic-pi/PI-2021i-LEIC52D/wiki/TPC#tpc-02)

## <a name="aula-04">Lesson 04 - Constructor, Prototype e Class</a>
_13-10-2020_

***
* **Função Construtora**
* Chamada realizada com o operador prefixo `new`
* O construtor retorna implicitamente o novo objecto (`this`) a não ser que haja retorno explícito
* Associação de método de instância por via do **Prototype**
  * e.g. `Point.prototype.module = function() {return Math.sqrt(this.x*this.x + this.y*this.y)}`
***
* Definição equivalente com `class` em ECMAScript 6
* Os métodos correspondem a proprieades _not enumerable_ `<=>`:
```js
Object.defineProperty(Point.prototype, 'module', {
    value: function() {
        return Math.sqrt(this.x*this.x + this.y*this.y)
    }
})
```
***
* Enumerar propriedades visíveis: `for(let propName in obj)`
* Enumerar todas as propriedades: `for(let propName of  Object.getOwnPropertyNames(obj))`
***
* SLIDES: [pi-52d-aula03-objectos-and-functions.pdf](slides/pi-52d-aula03-objectos-and-functions.pdf)
* [TPC3](https://github.com/isel-leic-pi/PI-2021i-LEIC52D/wiki/TPC#tpc-03)

## <a name="aula-08">Lesson 08 - _calling convention_</a>

* As funções são declaradas como **literais** que criam um **valor função**. 3 formas:
  * função com nome e.g. `function foo() {}`
  * função sem nome e.g. `function () {}` (função anónima)
  * **arrow function** e.g. `() => {}` (função anónima)
***
* Uma função tem uma propriedade `name` que guarda o nome declarado na função.
* **Funções anónimas têm a propriedade name igual `""` string vazia**.
* O **nome da variável que refere uma função** `!=` da propriedade `name` dessa função
***
* Todas as funções recebem dois parâmetros implícitos: `this` e `arguments`
* `arguments` é uma colecção com o mesmo comportamento de array mas **sem os seus métodos**.
* O número de **argumentos**, não tem que coincidir com o número de **parâmetros**
* 4 formas de chamar uma função:
  * Como uma função (sem _target_) => `this` igual a `undefined`
  * Como um método de instância -- `this` igual ao `target` e.g. `target.methodName()`
  * Como construtor -- `this` igual ao objecto criado e.g. `new funcName()`
  * com `apply()` ou `call()`
***
* **Função Construtora**
* Chamada realizada com o operador prefixo `new`
* O operador `new` altera o significado do `this` que refere o objecto criado;
* O construtor retorna implicitamente o novo objecto (`this`) a não ser que haja retorno explícito;
***
**Closure**:
  * Por cada chamada a uma função é criado um novo conjunto de variáveis com o contexto dessa função;
  * As funções internas têm acesso às variáveis locais (parâmetros, ou não);
  * NESTE caso, o ciclo de vida das variáveis externas é prolongado (apenas se for usada a função interna).
***
* SLIDES: [pi-52d-aula04-constructor-prototype-class.pdf](slides/pi-52d-aula04-constructor-prototype-class.pdf)
* [TPC4](https://github.com/isel-leic-pi/PI-2021i-LEIC52D/wiki/TPC#tpc-04)


## <a name="aula-09">Lesson 09 - Node.js</a>

* `package.json`
* `npm init`
* `npm install <pkg> --save` -- download módulo `<pkg>` e actualiza `package.json`
* repositório local `node_modules` -- Adicionar ao `.gitignore`
* `npm install` -- download das bibliotecas especificadas em `package.json`
***
* **CommonJS** -- definição do formato dos módulos.
* `require(‘nome’)` -- incorpora um módulo Node na forma de um objecto.
* `module.exports`
* `fs = require('fs')` -- módulo _file system_
* Exemplos de utilização da API síncrona de `sync-request`: 
    * `req('GET', 'http://example.com').getBody().toString()`
***
* Node.js:  Google's **V8 JavaScript engine** + **event loop** + **low-level I/O API**;
* **Event Loop** para executar **operações** (na forma de **callbacks**) quando um **evento** ocorre. 
* _Felix Geisendörfer_: “everything runs in parallel except your code.”
* Vários **callbacks** podem responder a um mesmo evento, **mas só um** é executado em cada instante – **sequencialmente**.
* Os **callbacks NÃO são interrompidos por outros callbacks**, nem correm em paralelo com outros callbacks.
* Do ponto de vista da linguagem JavaScript o Node.js oferece um ambiente _single-threaded_.
* Todas as operações de IO do Node.js podem ser executadas emsimultaneo e.g. ler ficheiros; peidos HTTP,….
* As operações de IO usam técnicas **non-blocking**.
****
[github.com/maxogden/art-of-node](https://github.com/maxogden/art-of-node)
* SLIDES: [pi-52d-aula08-calling-convention.pdf](slides/pi-52d-aula08-calling-convention.pdf)

## <a name="aula-10">Lesson 10 - Sync versus Async</a>

* Distinção entre modelo de chamada **síncrono** versus **assíncrono**. Exemplos.
* Exemplificação em **Node Js** de uma sequência de pedidos Http de forma Síncrona versus Assíncrona através dos módulos `sync-request` vs `request`.
* **Idiomatic Node.js callback convention** -- `(err, data) => void`
* Características do modelo de _callback_ do node.js: 
    * `(err, data) => void`
    * O _callback_ é o último parâmetro passado a um método assíncrono.
    * Idioma: `if(err) return cb(err)`
    * Em caso de sucesso: `cb(null, data)`
****
[github.com/maxogden/art-of-node](https://github.com/maxogden/art-of-node)
* SLIDES: [pi-52d-aula09-node-intro.pdf](slides/pi-52d-aula09-node-intro.pdf)


## <a name="aula-12">Lesson 12 - Developing asynchronous API</a>

* Revisão do modelo Assíncrono baseado em _Callback_
* Menção a outras formas de utilização de um modelo de chamada assíncrono (tratado na UC de Programação Concorrente):
   * _Promises_
   * `async`/`await`
* Características do modelo de _callback_ do node.js: 
    * `(err, data) => void`
    * O _callback_ é o último parâmetro passado a um método assíncrono.
    * Idioma: `if(err) return cb(err)`
    * Em caso de sucesso: `cb(null, data)`
* Implementação de uma API assíncrona baseada em _callback_
* Retornar o tamanho do ficheiro e outra função que calcula o somatório dos ficheiros.
****
* [TPC5](https://github.com/isel-leic-pi/PI-2021i-LEIC52D/wiki/TPC#tpc-05)
* SLIDES: [pi-52d-aula12-dev-async-API](slides/pi-52d-aula12-dev-async-API.pdf)

## <a name="aula-13">Lesson 13 - Web App and Enterprise Applications</a>

* Martin Fowler “_Enterprise applications are about the display, manipulation, and storage of large amounts of often complex data and the support or automation of business processes with that data_” [Fowler, 2003]. 
* Simplistic view: &#128194; `-->` `Data Layer` `-->` `Domain` `-->` `UI` `-->` &#128100;
* 3 Layers or Tiers
* Exemplo: BD SQL `-->` JDBC `-->` Model + Services `-->` HTML + CSS + Css `-->` &#127760;
* **vinyl** -- Desenho de uma aplicação Web para gestão de listas de bandas favoritas por utilizador.
* **vinyl**:
```
Last.fm API     ---> urllib ---> lastfm \
                                         ---> vinyl ---> UI
users.json File ---> fs     ---> users  /
```
* `lastfm` - Análise da fontes de dados Last.fm API
* `users` - Desenho do formato de dados para armazenar utilizadores e suas bandas favoritas
****
* [TPC6](TPC#tpc-06)
* SLIDES: [pi-52d-aula13-services](slides/pi-52d-aula13-services.pdf)

## <a name="aula-14">Lesson 14 - Service</a>

* **vinyl** -- obter o top das músicas das bandas favoritas de um utilizador.
* Implementação dos módulos da aplicação **vinyl**: 1. `lastfm`, 2. `users` e 3. `vinyl`:
  1. `lastfm` -- `getTopTracks(artist, cb)`
  2. `users` -- `function getUser(username, cb)`
  3. `vinyl` -- `function getTopTracks(username, limit, cb)`
* Documentação da API com JSDoc
****
* [TPC6](TPC#tpc-06)

## <a name="aula-17">Lesson 17 - Unit tests, coverage and mocks</a>

* JavaScript Testing Frameworks: _nodeunit_, _mocha_, _jest_, etc
* Using _jest_:
  1. `npm install --save-dev jest`  
  3. `npm install --save-dev @types/jest` -- To provide full typing and e.g. intellisense in VS Code
  3. `jest --init` -- Generate a basic configuration file
  4. `npm run test` calls `jest` to run tests
  5. `jest --coverage` to check code coverage
* Code Coverage
* Testing Asynchronous Code
* **Mock** - simulated objects that mimic the behavior of real objects.
* Implementing a  _mock_ for `urllib`
  1. `jest.mock('urllib')`
  2. `urllib.request.mockImplementationOnce(function ....)`

## <a name="aula-18">Lesson 18 - App Web and routing</a>

* **URIs**, **Resources** and **Representation**
* **Schemes**, e.g. _scheme_ `http://`-- protocolo http
* App WEB: HTTP Server; _Routing_; _Representation_ (e.g. HTML, Json, CSV, other; aka _Views_)
* _Request Methods_: `GET`, `POST`, `PUT`, `DELETE`.
* Idempotent property defined by RFC 7231.
* `PUT` `<versus>` `POST`
* Designing routes for _vinyl_ web application:
```js
GET    /vinyl/users/<username>          => getUser()
GET    /vinyl/users                     => getUsers()
DELETE /vinyl/users/<username>          => removeUser()
PUT    /vinyl/users/<username>          => addUser()   // unique usernames
POST   /vinyl/users/<username>/artists  => addArtist() // allows repetitions
```
***
* `const server = http.createServer((req, res) => ...)` - instance of HTTP server.
* `server.listen(8000)` - run and listen on port.
* `res.writeHead(statusCode[, statusMessage][, headers])`
* `res.write(chunk)` -  sends a chunk of the response body.
* `res.end([data])` - signals that response headers and body have been sent
****
* [TPC7](TPC#tpc-07)
* SLIDES: [pi-52d-aula18-web-app-and-routing](slides/pi-52d-aula18-web-app-and-routing.pdf)

## <a name="aula-20">Lesson 20 - App Web and routing</a>

* Some headers: _Host_; _content-type_; _content-length_;
* **Internet Media Types** e.g. `text/xhtml`, `image/png`, `application/json`, etc (RFC2046)
* HTTP status codes
* Inconsistent responses:
    * Uncomplete HTTP response
    * Absence of `content-type`
***
* _Vinyl_ web app
* Implement `routes-vinyl`
* Handling errors and distinguishing between errors on server or client side
* Parsing _route parameters_ and _query string_
* Modules `url` and `querystring`
****
* [TPC8](TPC#tpc-08)
* SLIDES: [pi-52d-aula18-web-app-and-routing](slides/pi-52d-aula18-web-app-and-routing.pdf)

## <a name="aula-21">Lesson 21 - App Web and Integration Tests</a>

* Solving the [TPC8](TPC#tpc-08)
* Highlight the difference between changing the Resource versus its Representation
***
* Distinguish between Unit and Integration tests.
* Mention different alternatives and approaches for integration tests of a web API.
* E.g. Postman, frisby js
* Validate responses status codes and JSON content.
* `expect(handler, [...args])`
* `handler`: `status`, `header` and `json`
* Ensure that Web API server is running before starting tests.
* `beforeAll(() => server = fork('./index', ... )`

## <a name="aula-22">Lesson 22 - Express</a>

* _Routing_ : `app.METHOD(PATH, HANDLER)`
  * `app` is an instance of express.
   * `METHOD` is an HTTP request method, in lowercase.
   * `PATH` is a path on the server.
   * `HANDLER` is the function executed when the route is matched.
* `HANDLER` - handling _middleware_ function - `function(req, resp, next)`
* `app.use(PATH, HANDLER)` - for any method.
* `app.use(HANDLER)      ` - for any method and any path.
* _route parameters_ - `/path/:param1/`
* `req.params` - route parameters specified in path
* `req.query` - query string parameters
* `resp.send()` -- includes call to `end()` and `content-type` as HTML
* `resp.json()` -- serializes (`JSON.stringify`) to  JSON and `content-type` as JSON.
* Error Handler -- added at the end of the pipeline by default.
* Error Handler custom - `function(err, req, resp, next)`
***
* Composing _pipelines_ through [express.Router](https://expressjs.com/en/api.html#router): 
   * _A router object is an isolated instance of middleware and routes. You can think of it as a “mini-application,” capable only of performing middleware and routing functions. Every Express application has a built-in app router._
***
* [TPC9](TPC#tpc-09)
***
Node.js 8 the right way: 
* Chapter 7 - Advantages of Express
* Chapter 7 - Serving APIs with Express

## <a name="aula-23">Lesson 23 - Lab 8 - Implementing Vinyl web app and integration tests</a>

* POST passing parameters in HTTP body rather than in query-string
* [Using express `body-parser` middleware](http://expressjs.com/en/resources/middleware/body-parser.html)
* `app.use(bodyParser.json())` for _application/json_
* `app.use(bodyParser.multipart({ extended: false }))` for _application/x-www-form-urlencoded_

## <a name="aula-29">Lesson 29 - HTTP; ElasticSearch</a>

***
* Download: https://www.elastic.co/downloads/elasticsearch
* ElasticSearch - Resources are JSON documents
* ElasticSearch - _schema-free_ + RESTful + NoSQL
* ElasticSearch - Stores and indexes JSON documents  via HTTP:
  * [Elasticsearch Reference [7.10] » REST APIs » Document APIs » Index API](https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-index_.html)
* _run_: `> elasticsearch`
* RESTFull API: HTTP based + Resources by URI
  * HTTP GET - returns a resource
  * HTTP PUT - updates a resource identified by given URI
  * HTTP POST - inserts a new resources and generates a new URI
  * HTTP DELETE - removes a resource
* URI = `<elastic host>:<port>/index/type/<_id>`
* URI e.g. `localhost:9200/tasks/_doc_/t01`
* Use cases:
   * `curl http://localhost:9200/_cat           ` -- info about the _cluster_
   * `curl http://localhost:9200/_cat/indices   ` -- listing _indexes_
   * `curl http://localhost:9200/_cat/indices?v ` -- v stands for verbose
   * `curl http://localhost:9200/_all           ` -- details about all _indexes_
   * `curl http://localhost:9200/tasks          ` -- details about a particular _index_, e.g. `tasks`
   * `curl http://localhost:9200/tasks/_search  ` -- listing documents of an _index_, e.g. `tasks`
   * `curl http://localhost:9200/tasks/_doc_/t01` -- details of a document with `_id` = `t01` and `type` = `_doc`
* Manipulate: 
   * `curl -X PUT http://localhost:9200/tasks             ` -- Creates an index e.g. `tasks`
   * `curl -X DELETE http://localhost:9200/tasks/_doc_/t01` -- Removes the document with `_id` = `t01`
   * `curl -X POST` versus `PUT` to create or update a document, e.g. `task1.json`:
```
> curl -X PUT --data "@task1.json" -H "Content-Type: application/json" http://localhost:9200/tasks/_doc/t01
> curl -X POST --data "@task2.json" -H "Content-Type: application/json" http://localhost:9200/tasks/_doc
```
***
* Node.js 8 the right way (2nd Edition) -  Chapter 6 -- Commanding Databases
* SLIDES: [pi-52d-aula29-Commanding-Databases-via Rest.pdf](slides/pi-52d-aula29-Commanding-Databases-via-Rest.pdf)

## <a name="aula-30">Lesson 30 - _Manipulating Documents RESTfully_ (Chapter 7)</a>

* _Project Gutenberg_ -- Project Gutenberg is a library of over 60,000 free eBooks.
* `databases/rdf-to-bulk.js` -- JavaScript app that migrates RDF filed in XML  `-->` JSON (i.e. `bulk_pg.js`)
* Insert JSON documents into ElasticSearch in  _bulk_ with content from`bulk_pg.json`:
```
curl -X POST 
     -H "Content-Type: application/json" 
     --data-binary "@bulk_pg.ldj" 
     http://localhost:9200/books/_bulk
```
* Sample of a bundle: 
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
* module `Bundle` service:
  * `create(name, cb)`
  * `delete(id, cb)`
  * `get(id, cb)`
  * `addBook(id, pgId, cb)` `=>` includes 3 HTTP requests:
     1. GET `/localhost:9200/bundles/bundle/<pgid>`
     2. GET `/localhost:9200/books/book/<pgid>`
     3. PUT `/localhost:9200/bundles/bundle/<pgid>` novo `bundle`
* **ALERT** for the _sequential_ execution of 1. and 2. that could be performed _concurrently_ instead.
* Implement a function `parallel(tasks, callback)` that:
  * _Run the `tasks` array of functions in parallel. If any of the functions
  pass an error to its callback, the main `callback` is immediately called 
  with the value of the error. Once the `tasks` have completed, the results
  are passed to the final `callback` as an array._


## <a name="aula-32">Lesson 32 - Sequential vs Concurrent</a>

* Highlight the _sequential_ execution of tasks: 1. _get bundle_ and 2. _get book_.
* Compare the two possible approaches to perform those tasks: _sequential_ vs _concurrent_
* Modify `addBook(id, pgid, cb)` of `bundles` to run 1. _get bundle_ and 2. _get book_ concurrently.
* Modify `addArtist(id, pgid, cb)` of `vinyl` to run 1. _get user_ and 2. _search artist_ concurrently.
* Extract to a distinct module the logic of running tasks concurrently and aggregating their results.
* Implement in module `asyncutils` a function `parallel(tasks, callback)` that:
  * "Run the tasks array of functions concurrently. If any of the functions pass
    an error to its callback, the main _callback_ is immediately called with the
    value of the error. Once the tasks have completed, the results are passed to
    the final callback as an array."
* !!!ALERT!!! to the order of the results in aggregation array.
* Implement a unit test to validate `parallel(...)` of `asyncutils`
* Update `bundles` and `vinyl` to take advantage of `parallel(...)`, e.g.:
```js
const task1 = cb => users.getUser(username, cb)
const task2 = cb => lastfm.searchArtist(artist, cb)
asyncutils.parallel([task1, task2], (err, res) => {
   if(err) return cb(err)
   const [user, arr] = res
   if(arr.length == 0) return cb(Error('There is no artist with name ' + artist))
   users.addArtist(user.username, arr[0].name, cb) 
})
``` 

## <a name="aula-33">Lesson 33 - Simplifying Code Flows with Promises (Chapter 7)</a>

* _https://en.wikipedia.org/wiki/Futures_and_promises_
* _Promise_ - Container for an asynchronous result: _successful_ or _failure_.
* Asynchronous alternatives examples:
   1. _callback_ `(err, data) => {...}` -- `err` and `data` are 2 possible results.
   2. `EventEmitters` `.on('error’, callback)` e `.on('data’, callback)`.
   3. _Promise_  - e.g. Java `CompletableFuture`, .Net `Task`, Js `Promise`, etc
   4. `async`/`await` -- in most environments e.g. Dotnet, Python, Js, etc. except Java.
   5. suspend functions, e.g. Kotlin
* Js `Promise`:
  * 3 possible states: _Pending_, _Fulfilled_ (success) or _Rejected_ (error) 
  * chaining a callback: `….then(callback)` or `….catch(callback)`
  * `then()` and `catch()` return new `Promise` objects
* Implement `delay(timeout, success)` that returns a `Promise`
* Chaining `Promises` through `then()` that behaves like `flatMap()`
***
Node.js 8 the right way: 
* Chapter 7 - Simplifying Code Flows with Promises
* SLIDES: [pi-52d-aula32-sequential-vs-concurrent.pdf](slides/pi-52d-aula32-sequential-vs-concurrent.pdf)

## <a name="aula-35">Lesson 35 - Promises (Chapter 7)</a>

* Refactoring `vinyl` app to use `Promises` rather than _callbacks_
* `async` / `await` -- "_allows you to write pseudo-synchronous code to describe asynchronous computation._":
  * Forgetting `try/catch` may lead to Unresolved Promises Warning!
  * Chaining consecutive `await` calls may lead to a _sequential_ execution!
* Module `require('fs').promises`
* Module `fetch-node`
* _Jest_ with promises
* _Jest_ mocking `fetch-node`
* Chaining continuations:
```js
function getTopTracks(username, limit) {
  return users
    .getUser(username)                                                   // P<User>
    .then(user => user.artists)                                          // P<Array<Artist>>
    .then(artists => artists.map(artist => lastfm.getTopTracks(artist))) // P<Array<P<Array<String>>>>
    .then(arr => Promise.all(arr))                                       // P<Array<Array<String>>>
    .then(tracks => tracks.map(arr => arr.slice(0, limit)))              // P<Array<Array<String>>>
    .then(tracks => tracks.flat())                                       // P<Array<String>>>
}

```
***
Node.js 8 the right way: 
* Chapter 7 - Emulating Synchronous Style with async and await
* SLIDES: [pi-52d-aula35-promises.pdf](slides/pi-52d-aula35-promises.pdf)

## <a name="aula-36">Lesson 36 - Web app and Template Engine</a>

* HTML: structure and content semantics
* E.g. semantic elements: `<caption>`, `<thead>`, `<nav>`, etc
* Elements, Tags and Attributes
* Text nodes
* HTML basics:
   * `<!DOCTYPE html>`
   * `<html>`, `<body>`
   * `<head>`
   * `<meta charset="utf-8">`
* _self-closing elements_: `<img>`, `<br>`, `<hr>`, etc
***
* CSS: styling language to define HTML content presentation.
* CSS: _Selector_, _Properties_ e _Values_
* Syntax: `selector{propriedade:valor; ...}`
* _inline_, _internal_ e _external_ styles.
***
* **GetBootstrap**
* `<link href="bootstrap.min.css" rel="stylesheet">`
* Responsive, mobile-first front-end web development
***
* _View_ -- Template for HTML presentations
* **handlebars** _semantic templates_
* `data` -- **context object** -- referência na _view_ através de `{{.}}`
* Layouts and `{{{body}}}`
* Express with handlebars:
  1. `npm install --save hbs`
  2. `app.set('view engine', 'hbs')` and `app.set('views', './lib/views')`
  4. `resp.render(<view name>, <object>)`
*  _view handlebars_ : 
   * `{{#each property-array}} … {{/each}}`
   * `{{#if }} ...{{else }}`
***
* SLIDES: [pi-52d-aula36-web-app.pdf](slides/pi-52d-aula36-web-app.pdf)

## <a name="aula-39">Lesson 39 - Forms</a>

* HTML, Handlebars and CSS
* CSS frameworks e.g. Bootstrap
* CSS use of classes e.g. `container`, `table`, `table-striped`, etc
* External CSS
* Serving static resources. E.g. `express.static()`
***
* Forms
* Submiting data through POST
* `enctype` `application/x-www-form-urlencoded`
* `app.use(bodyParser.urlencoded({ extended: false }))`
* Body parameters on `req.body`
* Post/Redirect/Get (PRG) idiom that lets the page shown after a form submission be reloaded, shared, or bookmarked without ill effects.
***
* SLIDES: [pi-52d-aula36-web-app.pdf](slides/pi-52d-aula36-web-app.pdf)

## <a name="aula-40">Lesson 40 - Cookies and Session</a>

* **Authentications** includes:
     * 1x Credentials `--->` User `--->` User Id (on session state)
     * Further requests: User ID `---->` User (on Web App)
***
* **Cookies** keep stateful information across different HTTP requests.
* Request header `Cookie` and response header `Set-Cookie`
* **Cookies** attributes: `expires`, `domain` e `path`.
* Module `cookie-parser`.
* Use cases:
   * Read: `req.cookies`
   * Write: `resp.cookie(key, value)`
* Setup Middleware for session state: `app.use(expressSession({...}))`
* `req.session` - read write properties kept in session state
***
Node.js 8 the right way: 
* Chapter 9 - Managing User Sessions in Express
***
* SLIDES: [pi-52d-aula40-cookies-session-authentication.pdf](slides/pi-52d-aula40-cookies-session-authentication.pdf)

     
## <a name="aula-41">Lesson 41 - Authentication and `passport`</a>

* **Authentications** includes:
     * 1x Credentials `--->` User `--->` User Id (on session state)
     * Further requests: User ID `---->` User (on Web App)
* `passport` includes:
   1. `passport.session()` - _middleware_ to keep User Id in session state.
   2. `passport.initialize()` - _middleware_ that setup `req` with methods: 
      * `req.login(user, cb)` `--->` updates `req.user` and stores User Id in session.
      * `req.logout()` `--->` deletes `req.user` and User Id from session.
      * `req.isAuthenticated()` `--->` `true` or `false` as a result of`req.login()` or `req.logout()`.
* `req.login(user, callback)`:
   * Error if it fails to create a new session for the user.
   * Uses  **`passport.serialize`** to get the User Id that is stored in session.
* `passport.session()` uses **`passport.deserialize`** to build the User instance from the User Id.
***
* SLIDES: [pi-52d-aula40-cookies-session-authentication.pdf](slides/pi-52d-aula40-cookies-session-authentication.pdf)

## <a name="aula-43">Lesson 43 - Frontend Js, DOM and fetch()</a>

* _front-end_ -- Resources in HTML, CSS and JavaScript to produce a GUI
* `<script type='text/javascript' src='/js/vinyl.js'></script>`
* [JavaScript DOM API](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction):
  * Data representation of the objects that comprise the structure and content of a document on the web.
  * API that enables the connection between web pages to scripts/programming languages.
* `fetch()` - Browser API to perform HTTTP request in Javascript.
  * `node-fetch` shares the same API of `fetch()`
***
* Use cases of Javascript DOM:
  * `window` - reference to a `Window` object that contains a `document`
  * `document` – reference to root `Element`
  * `document.location` – information about the URL of the document
  * `document.getElementById(<String>)` - return an `Element` by its id
  * `<Element>.addEventListener(type: String, listener: Function)`
  * `<Node>.querySelector(<selector>)` – first occurrence 
  * `<Node>.querySelectorAll(<selector>)` – returns a list of `Node` objects with all occurrences
  * `<Node>.insertAdjacentHTML(position, String)` - where `position` may be: `'afterbegin'`, `'beforeend'`, etc
  * `<Node>.innerHTML` - gets or sets the HTML or XML markup contained within the element.
  * `<Node>.remove()` - removes the node from the document it belongs to.
***
* `Event` – _EventHandler_ and _EventListener_
```js
interface EventTarget : Node{ 
   void  addEventListener(String type, EventListener listener, bool Capture/Buble);
}
```
* e.g. `buttonElement.addEventListener('click', function (event) {...})`
* Alternative: `node.["on" + type] = handler()`: **AVOID** it in HTML documents.
  * Event handler property as a placeholder, to which a single event handler can be assigned.
***
* SLIDES: [pi-52d-aula43-javascript-dom-and-fetch.pdf](slides/pi-52d-aula43-javascript-dom-and-fetch.pdf)

## <a name="aula-44">Lesson 44 - Frontend Js, DOM and fetch()</a>

Vinyl Web App:
* Implement server routes to handle delete on `/api/vinyl/users/:username/artists/:artist`
* Implement service for `removeArtist()` on module `users` and unit tests.
* Using `fetch('api/...', {method: 'DELETE', ...})` to former route.
* **NOTICE** the browser does not refresh (nor redirect) on response status 300 for a request via `fetch()`.
* [HTML data attributes](https://developer.mozilla.org/en-US/docs/Learn/HTML/Howto/Use_data_attributes) for extensibility and data that should be associated with elements.
* Alternatives: 
  * [Hidden input](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/hidden)
  * ~~User programmer own attributes~~ Avoid it
  * HTML data attributes.
***
* SLIDES: [pi-52d-aula43-javascript-dom-and-fetch.pdf](slides/pi-52d-aula43-javascript-dom-and-fetch.pdf)
