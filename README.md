# @magic/tags

exports arrays of html and svg elements.

[![NPM version][npm-image]][npm-url]

[npm-image]: https://img.shields.io/npm/v/@magic/tags.svg
[npm-url]: https://www.npmjs.com/package/@magic/tags

#### installation:

```javascript
  npm install @magic/tags
```

#### usage:

##### import

```javascript
import { bodyTags, headTags, svgTags, tags } from '@magic/tags'

console.log(bodyTags) // prints all html body tags
console.log(headTags) // prints all html elements that can only appear outside of the body
console.log(svgTags) // prints all svg elements
console.log(tags) // prints all of the above
```

#### changelog

##### 0.0.1

first commit

##### 0.0.2

remove color-profile and switch tags from svg

##### 0.0.3

required node version is >= 13.5.0

##### 0.0.4

bump required node version to 14.2.0

##### 0.0.5

bump required node version to 14.15.4

##### 0.0.6

add <picture> element

##### 0.0.7

- update @magic/test
- add type: module to package.json

##### 0.0.8

update dependencies

##### 0.0.9

update dependencies

##### 0.0.10

- update dependencies
- add self-closing tag array

##### 0.0.11

update dependencies

##### 0.0.12

update dependencies

##### 0.0.13

- add types
- fix test/spec
- update dependencies

##### 0.0.14

- update dependencies

##### 0.0.15

- update dependencies

##### 0.0.16

- update dependencies

##### 0.0.17

- add @magic/lint
- update dependencies

##### 0.0.18

- update dependencies

##### 0.0.19 - unreleased

...
