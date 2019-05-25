## Chapters
### Fraction (CBSE)
#### Improper and Mixed Fractions
#### Equivalent Fractions
#### Simplest Form of Fractions
### Decimal (CBSE)
#### Fractions and Decimals
### Percentage (CBSE)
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
  "minimum_correct_count": 3,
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
  "id": 240,
  "title":"Proportion",
  "time":{
    "total" : 120,
    "hint" : 30
  },
  "minimum_correct_count": 3,
  "sections": [
    {
      "id": 803,
      "question":"Match percentage with fraction",
      "blocks": [
        {
          "title":"Percent",
          "type":"math",
          "faces":[
              {
                "id": 2287,
                "value":"20 \\percent",
                "key":1,
                "hint": "\\frac{20\\div2}{100\\div2}=\\frac{1}{5}"
              },
              {
                "id": 2288,
                "value":"40 \\percent",
                "key":2,
                "hint": "\\frac{40\\div2}{100\\div2}=\\frac{2}{5}"
              },
              {
                "id": 2289,
                "value":"60 \\percent",
                "key":3,
                "hint": "\\frac{60\\div2}{100\\div2}=\\frac{3}{5}"
              },
              {
                "id": 2290,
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

## Scoring Algo
```
{
            "limiter": {
                "time": {
                    "per_question": null,
                    "per_game": 110
                },
                "options": null,
                "questions": 6,
                "lives": null
            },
            "marks": {
                "normal": {
                    "attempt": 1300,
                    "time": null
                },
                "speedy": {
                    "time_limit": null,
                    "max_marks": null
                },
                "complete_set": null,
                "remaining_lives": null,
                "actual_answer": null,
                "consistency_bonus": null,
                "remaining_time": 130
            },
            "end_screen": {
                "star_thresholds": {
                    "two_star": 10000,
                    "three_star": 13000
                },
                "display": {
                    "reports": {
                        "accuracy": false,
                        "content": false
                    },
                    "remaining_lives": false,
                    "speedy_answers": false,
                    "perfect_sets": false,
                    "longest_streaks": false,
                    "accurate_answer": false,
                    "errors": false,
                    "remaining_time": true
                }
            }
        }
```
## Scoring JSON Upload Structure
* User will take `question_input` object in Game Start Page API response.
1. At game level, send `game_attempt_data` object. On each section level, `section_attempt_data` based on id. On each face level, send `section_attempt_data` based on keys.
```
{
  "game_id": 803,
  "game_attempt_data":{
    "displayed": true,
    "time_spent": 46,
    "passed": true,
    "correct_count": 4,
    "star_count": 1,
    "marks":{
      "normal": 13000,
      "speedy": 2000
    }
  },
  "sections": [
    "id": 803,
    "section_attempt_data":{
        "displayed": true,
        "time_spent": 37,
        "passed": true,
        "marks":{
          "normal": 2000,
          "speedy": 300
        }
      },
    "faces": [
      {
        "key": 1,
        "section_attempt_data":{
          "displayed": true,
          "time_spent": 15,
          "passed": true,
          "marks":{
            "normal": 1000,
            "speedy": 100
          }
        }
      },
      {
        "key": 2,
        "section_attempt_data":{
          "displayed": true,
          "time_spent": 11,
          "passed": true,
          "marks":{
            "normal": 1000,
            "speedy": 200
          }
        }
      },
      {
        "key": 3,
        "section_attempt_data":{
          "displayed": true,
          "time_spent": 11,
          "passed": false,
          "marks":{
            "normal": 0,
            "speedy": 0
          }
        }
      },
    ]
    
    ...
  ]
}
```
## Introduction Design
### Page 1
* Same as Elevate
### Page 2
* Same as Elevate
### Page 3
* Same as Elevate
* Instead of `30 faces`, use `as many faces`
