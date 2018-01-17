## Direct download / CDN
[https://unpkg.com/basemodelts](https://unpkg.com/basemodelts)

[Unpkg.com](https://unpkg.com/) provides NPM-based CDN links. The above link will always point to the latest release on NPM.

## NPM

    npm install basemodelts --save

or

    npm i basemodelts -S

## ECMAScript versions & TypeScript
If using ES5 or commonjs, BaseModal should be imported as follows:

```js
var BaseModal = require('basemodalts');
```

ES6+/ES2015+:

```js
import BaseModal from 'basemodalts';
```

TypeScript supports types only with default imports:

```js
import BaseModal from 'basemodalts';
```

Directly in your html (global variable is `BaseModal`):

```html
<script src="https://unpkg.com/basemodelts"></script>
```