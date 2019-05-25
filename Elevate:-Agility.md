## Chapters
## Input
### Fields :
* `lives` : 3 
* `correct_count`: Total correct question attempts needed to clear this game.
* `time` : _(seconds)_ 
#### `time object`
1. `total` -> It wont be shown in the UI, but if the user doesn't completes the game in this much time, then the game is shut down.
2. `hint` -> time of no user activity after which rocket will go down and out of the screen. hint will be shown 
#### `section object`
* `question`: Question Text on top
* `options` : (Count Range: 2-4)
> If 2 options, show options like the options in UI in agility, one below another.

> If 3 options, show options like the options in UI in agility, one below another.

> If 4 options, show options like the UI in Purchasing, 2 options in a row.
![Purchasing Options](https://s2.gifyu.com/images/Screen-Shot-2019-04-11-at-9.33.45-AM.png)
* `hint`: **Optional** if the user submits wrong answer 
#### `option object`
* `answer` : Display Text of each option
* `correct` : whether this option is correct or not
### Question Input : Examples
#### Normal addition and multiplication of integers
```
{
  "id": 218,
  "title":"Agility",
  "lives": 3,
  "correct_count": 4,
  "time":{
    "total" : 120,
    "hint" : 20
  },
  "sections": [
    {
      "question":"Give expression for \\n 7 added to p",
      "id": 101,
      "options": [
          {
            "answer": "7 + p",
            "id": 10101,
            "correct":true
          },
          {
            "answer": "7p",
            "id": 10102
          }
        ]
    },
    {
      "question":"Give expression for \\n p multiplied by 7",
      "id": 102,
      "options": [
          {
            "answer": "7p",
            "id": 10103,
            "correct":true
          },
          {
            "answer": "7 + p",
            "id": 10104
          }
        ]
    },
    {
      "question":"Give expression for \\n -p divided by 5",
      "id": 103,
      "options": [
          {
            "answer": "-5p",
            "id": 10105
          },
          {
            "answer": "\\frac{-p}{5}",
            "id": 10106,
            "correct":true
          },
          {
            "answer": "5 - p",
            "id": 10107
          }
        ]
    },
    {
      "question":"Identify operation in forming expression: 17y",
      "id": 104,
      "options": [
          {
            "answer": "Addition",
            "id": 10112
          },
          {
            "answer": "Multiplication",
            "id": 10112,
            "correct":true
          },
          {
            "answer": "Division",
            "id": 10113
          },
          {
            "answer": "Subtraction",
            "id": 10114
          }
        ]
    },
    {
      "question":"Give expression for \\n 5 times y from which 3 is subtracted",
      "id": 105,
      "options": [
          {
            "answer": "5y",
            "id": 10115
          },
          {
            "answer": "5y - 3",
            "id": 10116,
            "correct":true
          },
          {
            "answer": "\\frac{5y}{3}",
            "id": 10117
          }
        ]
    },
    {
      "question":"If Sarita's present age is y years, what will be her age 5 years from now?",
      "id": 106,
      "options": [
          {
            "answer": "y - 5",
            "id": 10118
          },
          {
            "answer": "y + 5",
            "id": 10119,
            "correct":true
          },
          {
            "answer": "5y",
            "id": 10120
          }
        ]
    },
    {
      "question":"If Sarita's present age is y years, what was be her age 3 years back?",
      "hint":"If y is the Susan's present age in years,\\n then 3 years ago she was (y - 3) years",
      "id": 107,
      "options": [
          {
            "answer": "y - 5",
            "id": 10121,
            "correct":true
          },
          {
            "answer": "y + 5",
            "id": 10122
          },
          {
            "answer": "5y",
            "id": 10123
          }
        ]
    },
    {
      "question":"Which of the following are expressions with numbers only?",
      "id": 108,
      "options": [
          {
            "answer": "5 (21 - 7) + 14",
            "id": 10124,
            "correct":true
          },
          {
            "answer": "5 - 5n",
            "id": 10125
          },
          {
            "answer": "3x",
            "id": 10126
          }
        ]
    }
  ]
}
```
### Incorrect attempt behaviour
1. Show correct answer(if hint not provided)
![Only Correct answer](https://s2.gifyu.com/images/ezgif.com-video-to-gif-17cff62704f43d4c3.gif)
2. Show hint (if hint provided)

first show correct answer like the last example without any continue button and then show hint using this animation.
![Hint animation](https://s2.gifyu.com/images/ezgif.com-video-to-gifce10aef2d8bbcc2c.gif)

## Scoring Algorithm
* This JSON will come in API from backend
```
{
            "limiter": {
                "time": {
                    "per_question": 10,
                    "per_game": null
                },
                "options": null,
                "questions": null,
                "lives": 3
            },
            "marks": {
                "normal": {
                    "attempt": 450,
                    "time": null
                },
                "speedy": {
                    "time_limit": 5,
                    "max_marks": 40
                },
                "complete_set": null,
                "remaining_lives": 1111,
                "actual_answer": null,
                "consistency_bonus": null,
                "remaining_time": null
            },
            "end_screen": {
                "star_thresholds": {
                    "two_star": 7500,
                    "three_star": 8500
                },
                "display": {
                    "reports": {
                        "accuracy": true,
                        "content": true
                    },
                    "remaining_lives": true,
                    "speedy_answers": true,
                    "perfect_sets": false,
                    "longest_streaks": false,
                    "accurate_answer": false,
                    "errors": false,
                    "remaining_time": false
                }
            }
        }
```

## Scoring JSON Upload Structure
* User will take `question_input` object in Game Start Page API response.
1. At game level, send `game_attempt_data` object. On each section level, send `section_attempt_data`.
```
{
  "game_id": 218,
  "game_attempt_data":{
    "displayed": true,
    "time_spent": 46,
    "passed": true,
    "correct_count": 4,
    "star_count": 1,
    "marks":{
      "normal": 13000,
      "speedy": 2000,
      "remaining_lives": 320
    }
  },
  "sections": [
    {
      "id": 101,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 15,
        "passed": true,
        "marks":{
          "normal": 1000,
          "speedy": 100
        },
      "attempted_option": 10101
      }
    },
    {
      "id": 102,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 11,
        "passed": true,
        "marks":{
          "normal": 1000,
          "speedy": 200
        },
        "attempted_option": 10103
      }
    },
    {
      "id": 103,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 11,
        "passed": false,
        "marks":{
          "normal": 0,
          "speedy": 0
        },
        "attempted_option": 10105
      }
    },
    ...
  ]
}
```
## Introduction Design
* Same as Elevate
### Page 1
* Instead of `thrifty`, use `Predecessor of 20`
* Instead of `frugal`, use `19`
* Instead of `wistful`, use `21`
* Instead of `Tap the matching word to keep the rocket flying.`, use `Tap the correct answer to keep the rocket flying.`
