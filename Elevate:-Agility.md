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
### Examples
#### Normal addition and multiplication of integers
```
{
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
      "options": [
          {
            "answer": "7 + p",
            "correct":true
          },
          {
            "answer": "7p"
          }
        ]
    },
    {
      "question":"Give expression for \\n p multiplied by 7",
      "options": [
          {
            "answer": "7p",
            "correct":true
          },
          {
            "answer": "7 + p"
          }
        ]
    },
    {
      "question":"Give expression for \\n -p divided by 5",
      "options": [
          {
            "answer": "-5p"
          },
          {
            "answer": "\\frac{-p}{5}",
            "correct":true
          },
          {
            "answer": "5 - p"
          }
        ]
    },
    {
      "question":"Identify operation in forming expression: 17y",
      "options": [
          {
            "answer": "Addition"
          },
          {
            "answer": "Multiplication",
            "correct":true
          },
          {
            "answer": "Division"
          },
          {
            "answer": "Subtraction"
          }
        ]
    },
    {
      "question":"Give expression for \\n 5 times y from which 3 is subtracted",
      "options": [
          {
            "answer": "5y"
          },
          {
            "answer": "5y - 3",
            "correct":true
          },
          {
            "answer": "\\frac{5y}{3}"
          }
        ]
    },
    {
      "question":"If Sarita's present age is y years, what will be her age 5 years from now?",
      "options": [
          {
            "answer": "y - 5"
          },
          {
            "answer": "y + 5",
            "correct":true
          },
          {
            "answer": "5y"
          }
        ]
    },
    {
      "question":"If Sarita's present age is y years, what was be her age 3 years back?",
      "hint":"If y is the Susan's present age in years,\\n then 3 years ago she was (y - 3) years",
      "options": [
          {
            "answer": "y - 5",
            "correct":true
          },
          {
            "answer": "y + 5"
          },
          {
            "answer": "5y"
          }
        ]
    },
    {
      "question":"Which of the following are expressions with numbers only?",
      "options": [
          {
            "answer": "5 (21 - 7) + 14",
            "correct":true
          },
          {
            "answer": "5 - 5n"
          },
          {
            "answer": "3x"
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
* User will take `question_input` object in 