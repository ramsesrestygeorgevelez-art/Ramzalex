
# Ramzalex

A programming language like Javascript and Typescript but better!

The code for vars are:
```ramzalex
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
Features:

|Feature| Ramzalex | Javascript / Typescript |
|--|--|--|
| Local / Global functions and Variables | :heavy_check_mark: | :x: |
| Type checking  |  :heavy_check_mark:  | :heavy_check_mark: |

