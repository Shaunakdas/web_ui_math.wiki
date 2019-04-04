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
* `time` : _(seconds)_ `total` -> Total time allotted for this game. `hint` -> time of no user activity after which hint will be shown
* `block_count`: Total blocks count which will be shown in right hand top side
#### `section object`
* `question`: **Optional** text that will appear above **Rotate the cubes!** text
#### `block object`
* `title` : **Optional** Title of each block which will be visible only in the beginning of the game
* `key` : blocks can be matched with matching keys. _Note: Before beginning game, you should randomize the faces of blocks so that blocks are not matched_
* `type` : `math` for TexDraw element; `text` for Text Element; `sector` for custom circular element
* `hint`: **Optional** if the user is not able to solve 
### Examples
#### **5X4 (Block X Faces)**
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
#### **2X2 and 2X2 (Block X Faces)**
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