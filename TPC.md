## <a name="tpc-01">TPC 01</a> ##

* Instalar o [node.js](https://nodejs.org)
* Instalar o workshop [Javascripting do nodeschool.io/](https://github.com/sethvincent/javascripting)
* Resolver o maior número de exercícios do workshop Javascripting 

## <a name="tpc-02">TPC 02</a> ##

Implementar `function inspect(obj)`:
* Escreve na console os pares nome valor de propriedades de obj:`nome-prop = valor`
* Se a propriedade for um método (função) apresenta o resultado da chamada à função.
  * só para métodos sem parametros. Os métodos com parametros são ignorados.

=> Colocar a resolução num repositório  Github e adicionar `fmcarvalho`


## <a name="tpc-03">TPC 03</a> ##

* Resolver o workshop [Functional Javascript](https://github.com/timoxley/functional-javascript-workshop)

## <a name="tpc-04">TPC 04</a> ##

* Resolver o workshop [Learn you node](https://github.com/workshopper/learnyounode)

## <a name="tpc-05">TPC 05</a> ##

Implementar uma função que recebe um array de URLs e devolve a soma dos tamanhos dos corpos das respostas HTTP a esses URLs.
```js
function sumBodiesLength()
```
Requisitos: 
* Tirar partido da função anterior `bodyLength` (assíncrona) que pode ser modificada.
* Não usar variáveis globais.
* Resultados deixam de ser dados pelas funções em `console.log()`, excepto na aplicação final.

## <a name="tpc-05">TPC 06</a> ##

Implementar as funções:

* módulo `users` - `function addUser(username, cb)` - Grava no ficheiro um novo objecto `User` com com o username dado. Nao aceita repetições e dá erro caso já exista um `User` com o `username` dado