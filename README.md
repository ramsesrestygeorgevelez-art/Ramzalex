# Ramzalex

A programming language like Javascript but better!

The code for vars are:
```ramzaweb
Lvar hi = "test"
Logs.print(hi)
```
transpiled into json:
```json
{
   "Lvar": {
       "name": "hi",
       "value": "test"
       "type": "KeywordDeclaration"
   }
}
```
turns to:
```ts
let hi = "test"
console.log(hi)
```
