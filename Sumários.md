**Aulas**
* _06-10-2020_ - [Aula 01 - Apresentação](#aula-01)
* _08-10-2020_ - [Aula 02 - Scopes, Tipos](#aula-02)
* _09-10-2020_ - [Aula 03 - Objectos e Funções](#aula-03)

**Livro de Referência**: 
* [Eloquent JavaScript - 3rd editition (Marijn Haverbeke)](https://eloquentjavascript.net/)
* [Node.js 8 the Right Way](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)

---

## <a name="aula-01">Aula 01 - Apresentação</a>
_06-10-2020_

* Apresentação da disciplina de Programação na Internet -- PI
* Regras de avaliação
* Bibliografia
* Documentação suplementar: [nodeschool.io](https://nodeschool.io/)
* Evolução histórica do Javascript desde o seu aparecimento em 1995 com o objectivo inicial de uma linguagem de _scripting_ para o **browser** até à sua execução no ambiente **Node.js**
* Papel da linguagem Javascript como: alto nível (e.g. Java, C, etc) e intermédia (e.g. bytecodes, IL).
* SLIDES: [pi-52d-aula01.pdf](slides/pi-52d-aula01.pdf)


## <a name="aula-02">Aula 02 - Scopes, Tipos</a>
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


## <a name="aula-03">Aula 03 - Objectos e Funções</a>
_09-10-2020_

* **Node.js**:
  * = `AVE` +  gestão de dependencias (bibliotecas)
  * = `V8 ` +  `NPM` _package manager_
* **V8 JavaScript Engine** projecto _open-source_ de uma máquina virtual da Google, parte integrante do Browser Chrome, lançado em 2008.
* **V8** como um **Ambiente Virtual de Execução** com as mesmas características de outros ambientes como JVM, ou CLR.
* Os componentes são distribuídos em código fonte JavaScript, podendo o JavaScript ter também uma perspectiva de **linguagem intermédia** como _target_ de compiladores de linguagens como o TypeScript, Python, entre outras.
***