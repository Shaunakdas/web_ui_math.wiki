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
* Block Range : 2 to 5
* Face Range : 3 to 4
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
  "title":"Proportion",
  "time":{
    "total" : 120,
    "hint" : 30
  },
  "block_count": 5,
  "sections": [
    {
      "blocks": [
        {
          "title":"Percent",
          "type":"math",
          "faces":[
              {
                "value":"20 \\percent",
                "key":1,
                "hint": "\\frac{20\\div2}{100\\div2}=\\frac{1}{5}"
              },
              {
                "value":"40 \\percent",
                "key":2,
                "hint": "\\frac{40\\div2}{100\\div2}=\\frac{2}{5}"
              },
              {
                "value":"60 \\percent",
                "key":3,
                "hint": "\\frac{60\\div2}{100\\div2}=\\frac{3}{5}"
              },
              {
                "value":"80 \\percent",
                "key":4,
                "hint": "\\frac{80\\div2}{100\\div2}=\\frac{4}{5}"
              }
            ]
        },
        {
          "title":"Fraction",
          "type":"math",
          "faces":[
              {
                "value":"\\frac{1}{5}",
                "key":1,
                "hint": "= \\frac{1}{5}"
              },
              {
                "value":"\\frac{2}{5}",
                "key":2,
                "hint": "= \\frac{2}{5}"
              },
              {
                "value":"\\frac{3}{5}",
                "key":3,
                "hint": "= \\frac{3}{5}"
              },
              {
                "value":"\\frac{4}{5}",
                "key":4,
                "hint": "= \\frac{4}{5}"
              }
            ]
        },
        {
          "title":"Circle",
          "type":"sector",
          "sector_type":"shaded",
          "faces":[
              {
                "value":"\\sector{1}{5}",
                "key":1,
                "hint": "= \\frac{1}{5}"
              },
              {
                "value":"\\sector{2}{5}",
                "key":2,
                "hint": "= \\frac{2}{5}"
              },
              {
                "value":"\\sector{3}{5}",
                "key":3,
                "hint": "= \\frac{3}{5}"
              },
              {
                "value":"\\sector{4}{5}",
                "key":4,
                "hint": "= \\frac{4}{5}"
              }
            ]
        },
        {
          "title":"Weight",
          "type":"text",
          "faces":[
              {
                "value":"1gm\\nof 5gm",
                "key":1,
                "hint": "= \\frac{1}{5}"
              },
              {
                "value":"2gm\\nof 5gm",
                "key":2,
                "hint": "= \\frac{2}{5}"
              },
              {
                "value":"3gm\\nof 5gm",
                "key":3,
                "hint": "= \\frac{3}{5}"
              },
              {
                "value":"4gm\\nof 5gm",
                "key":4,
                "hint": "= \\frac{4}{5}"
              }
            ]
        },
        {
          "title":"Decimal",
          "type":"text",
          "faces":[
              {
                "value":"0.2",
                "key":1,
                "hint": "= \\frac{1}{5}"
              },
              {
                "value":"0.4",
                "key":2,
                "hint": "\\frac{4\\div2}{10\\div2}=\\frac{2}{5}"
              },
              {
                "value":"0.6",
                "key":3,
                "hint": "\\frac{6\\div2}{10\\div2}=\\frac{3}{5}"
              },
              {
                "value":"0.8",
                "key":4,
                "hint": "\\frac{8\\div2}{10\\div2}=\\frac{4}{5}"
              }
            ]
        }
      ]
    }
  ]
}
```
#### **2X2 and 2X2 (Block X Faces)**
```
{
  "title":"Proportion",
  "time":{
    "total" : 120,
    "hint" : 30
  },
  "block_count": 4,
  "sections": [
    {
      "question":"Match percentage with fraction",
      "blocks": [
        {
          "title":"Percent",
          "type":"math",
          "faces":[
              {
                "value":"20 \\percent",
                "key":1,
                "hint": "\\frac{20\\div2}{100\\div2}=\\frac{1}{5}"
              },
              {
                "value":"40 \\percent",
                "key":2,
                "hint": "\\frac{40\\div2}{100\\div2}=\\frac{2}{5}"
              },
              {
                "value":"60 \\percent",
                "key":3,
                "hint": "\\frac{60\\div2}{100\\div2}=\\frac{3}{5}"
              },
              {
                "value":"80 \\percent",
                "key":4,
                "hint": "\\frac{80\\div2}{100\\div2}=\\frac{4}{5}"
              }
            ]
        },
        {
          "title":"Fraction",
          "type":"math",
          "faces":[
              {
                "value":"\\frac{1}{5}",
                "key":1,
                "hint": "= \\frac{1}{5}"
              },
              {
                "value":"\\frac{2}{5}",
                "key":2,
                "hint": "= \\frac{2}{5}"
              },
              {
                "value":"\\frac{3}{5}",
                "key":3,
                "hint": "= \\frac{3}{5}"
              },
              {
                "value":"\\frac{4}{5}",
                "key":4,
                "hint": "= \\frac{4}{5}"
              }
            ]
        }
      ]
    },
    {
      "question":"Match sectors with decimal",
      "blocks": [
        {
          "title":"Circle",
          "type":"sector",
          "sector_type":"shaded",
          "faces":[
              {
                "value":"\\sector{1}{5}",
                "key":1
              },
              {
                "value":"\\sector{2}{5}",
                "key":2
              },
              {
                "value":"\\sector{3}{5}",
                "key":3
              },
              {
                "value":"\\sector{4}{5}",
                "key":4
              }
            ]
        },
        {
          "title":"Decimal",
          "type":"text",
          "faces":[
              {
                "value":"0.2",
                "key":1
              },
              {
                "value":"0.4",
                "key":2
              },
              {
                "value":"0.6",
                "key":3
              },
              {
                "value":"0.8",
                "key":4
              }
            ]
        }
      ]
    }
  ]
}
```