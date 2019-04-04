## Chapters
### Knowing your numbers (CBSE)
#### Highest and smallest numbers
#### Roman Numerals
### Playing with numbers
#### HCF, LCM
#### Prime Factorization
#### Adding mixed fractions
#### Place Value Table
### Algebraic Expressions
#### Factors of term
#### Coefficients
#### Addition and subtraction of algebraic expressions
### Exponents and Powers
#### Exponents
#### Laws of Exponents
#### Decimal Number system
#### Percentage
## Input
* Option Range : 2 to 5
### Fields :
* `time` : _(seconds)_ `total` -> Total time allotted for this game. 
* `block_count`: Total blocks count which will be shown in right hand top side
#### `section object`
* `question`: Question Text on top
* `mode` : Doesn't affect UI. Will only impact on how to calculate final answer in the middle of screen.
* `hint`: **Optional** if the user submits wrong answer 
#### `option object`
* `display` : Display Text of each option
* `value` : blocks can be matched with matching keys. _Note: Before beginning game, you should randomize the faces of blocks so that blocks are not matched_
* `type` : `int` for integer element; `math` for math element -> `Needed for calculating user's final answer`
### Examples
```
{
  "title":"Division",
  "time":{
    "total" : 120
  },
  "sections": [
    {
      "mode": "addition",
      "question":"3300\\n divided by 11",
      "answer": "33",
      "options": [
          {
            "id" : 1,
            "type": "int",
            "display": "100",
            "value":"100"
          },
          {
            "id" : 2,
            "type": "int",
            "display": "10",
            "value":"10"
          },
          {
            "id" : 3,
            "type": "int",
            "display": "5",
            "value":"5"
          },
          {
            "id" : 4,
            "type": "int",
            "display": "1",
            "value":"1"
          }
        ]
    },
    {
      "mode": "multiplication",
      "question":"48",
      "answer": "48",
      "options": [
          {
            "id" : 1,
            "type": "int",
            "display": "2",
            "value":2
          },
          {
            "id" : 2,
            "type": "int",
            "display": "3",
            "value":3
          },
          {
            "id" : 3,
            "type": "int",
            "display": "5",
            "value":5
          }
        ]
    }
  ]
}
```
```
{
  "title":"Division",
  "time":{
    "total" : 120
  },
  "sections": [
    {
      "mode": "addition",
      "question":"3300\\n divided by 11",
      "answer": "33",
      "options": [
          {
            "id" : 1,
            "type": "int",
            "display": "100",
            "value":"100"
          },
          {
            "id" : 2,
            "type": "int",
            "display": "10",
            "value":"10"
          },
          {
            "id" : 3,
            "type": "int",
            "display": "5",
            "value":"5"
          },
          {
            "id" : 4,
            "type": "int",
            "display": "1",
            "value":"1"
          }
        ]
    },
    {
      "mode": "addition_algebra",
      "question":"(2 + x) + (x + y)",
      "answer": "2 + 2x + y",
      "options": [
          {
            "id" : 1,
            "type": "int",
            "display": "1",
            "value":"1"
          },
          {
            "id" : 2,
            "type": "math",
            "display": "x",
            "value":"x"
          },
          {
            "id" : 3,
            "type": "math",
            "display": "y",
            "value":"y"
          }
        ]
    }
  ]
}
```