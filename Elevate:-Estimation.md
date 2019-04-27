## Chapters
## Input
### Fields :
* `lives` : Total incorrect attempts allowed
* `time` : _(seconds)_ 
#### `time object`
1. `total` -> If the user doesn't completes the game in this much time, then the game is shut down.
#### `section object`
* `question`: Question Text on top. In contrast to elevate, the animation will happen to whole question instead of just first part of question. So the square box animation will around the whole `10% of 200` instead of just `10%`
![Question animation](https://s2.gifyu.com/images/ezgif.com-crop8c6a131b49b6938a.gif)
* `tips`: **Optional** will be shown be low the question text. In contrast to elevate, in our game, there is no continuous question. So every question will have its own list of tips. Tips can be multiple (1 or 2) and will apear below question
* `numpad` : **Optional** In elevate, the numpad has 10 numerical values, back button and submit button. In our game, there might be extra fields (min: 0, max: 3). These characters will be shown in an extra row on top of 4 rows of numpad.
* `hint` : **Optional** Show hint if user answers the question incorrectly.
* `answer` : When user clicks on any button in numpad, all the button texts are joined together and is compared with this key.
### Examples
#### Normal addition and multiplication of integers
```
{
  "title":"Percentages",
  "lives": 4,
  "time":{
    "total" : 120,
    "question" : 20
  },
  "sections": [
    {
      "question":"Round these numbers to nearest ten \\n 28",
      "tips" : "Drag finger to get to nearest ten",
      "hint" : "28 lies between 20 and 30. 28 is closer to 30 compred to 20.",
      "number_line": {
        "mode": "number",
        "marker_gaps": {
          "big": 10,
          "small": 5,
          "tiny": 1
        },
        "display": [
          {
            "index": 0,
            "display": "0"
          },
          {
            "index": 10,
            "display": "10"
          },
          {
            "index": 20,
            "display": "20"
          },
          {
            "index": 30,
            "display": "30"
          },
          {
            "index": 40,
            "display": "40"
          },
          {
            "index": 50,
            "display": "50"
          }
          ],
        "answer": {
          "index": 30,
          "title": "Nearest Ten",
          "sub_title": "30"
        }
      }
    },
    {
      "question":"Round these numbers to nearest hundreds \\n 641",
      "tips" : "Drag finger to get to nearest hundreds",
      "hint" : "641 lies between 600 and 700. 641 is closer to 600 compred to 700.",
      "number_line": {
        "mode": "number",
         "marker_gaps": {
          "big": 10,
          "small": 5,
          "tiny": 1
        },
        "display": [
          {
            "index": 0,
            "display": "500"
          },
          {
            "index": 10,
            "display": "600"
          },
          {
            "index": 20,
            "display": "700"
          },
          {
            "index": 30,
            "display": "800"
          },
          {
            "index": 40,
            "display": "900"
          },
          {
            "index": 50,
            "display": "1000"
          }
          ],
        "answer": {
          "index": 10,
          "title": "Nearest Hundred",
          "sub_title": "600"
        }
      }
    },
    {
      "question":"Find using the number line. \\n 4 + 5",
      "tips" : "Drag finger to get to the sum",
      "hint" : "Start from 4. Since we add 5 to this number so we make 5 jumps up; from 4 to 5, 5 to 6, 6 to 7 and 8 to 9 as shown above. In the fourth jump we reach at 9.",
      "number_line": {
         "marker_gaps": {
          "big": 4,
          "small": 2
        },
        "display": [
          {
            "index": 0,
            "display": "0"
          },
          {
            "index": 4,
            "display": "1"
          },
          {
            "index": 8,
            "display": "2"
          },
          {
            "index": 12,
            "display": "3"
          },
          {
            "index": 16,
            "display": "4"
          },
          {
            "index": 20,
            "display": "5"
          },
          {
            "index": 24,
            "display": "6"
          },
          {
            "index": 28,
            "display": "7"
          },
          {
            "index": 32,
            "display": "8"
          },
          {
            "index": 36,
            "display": "9"
          },
          {
            "index": 40,
            "display": "10"
          },
          {
            "index": 44,
            "display": "11"
          },
          {
            "index": 48,
            "display": "12"
          }
          ],
        "answer": {
          "index": 36,
          "title": "Actual Sum",
          "sub_title": "9"
        }
      }
    },
    {
      "question":"Find using the number line. \\n 4 \\times 2",
      "tips" : "Drag finger to get to the product",
      "hint" : "Start from 0, move 4 units up at a time, make such 2 moves. Where do you reach? You will reach 8. So, we say, 4 \\times 2 = 2.",
      "number_line": {
         "marker_gaps": {
          "big": 4,
          "small": 2
        },
        "display": [
          {
            "index": 0,
            "display": "0"
          },
          {
            "index": 4,
            "display": "1"
          },
          {
            "index": 8,
            "display": "2"
          },
          {
            "index": 12,
            "display": "3"
          },
          {
            "index": 16,
            "display": "4"
          },
          {
            "index": 20,
            "display": "5"
          },
          {
            "index": 24,
            "display": "6"
          },
          {
            "index": 28,
            "display": "7"
          },
          {
            "index": 32,
            "display": "8"
          },
          {
            "index": 36,
            "display": "9"
          },
          {
            "index": 40,
            "display": "10"
          },
          {
            "index": 44,
            "display": "11"
          },
          {
            "index": 48,
            "display": "12"
          }
          ],
        "answer": {
          "index": 32,
          "title": "Actual Product",
          "sub_title": "8"
        }
      }
    }
  ]
}
```
### Incorrect attempt behaviour
* Kindly follow percentages exactly for both following scenarios
1. Show correct answer(if hint not provided)

Show the correct answer just like the Estimation animation

2. Show hint (if hint provided)

Show the correct answer just like the Estimation animation and show hint just like the Agility animation for incorrect attempt 