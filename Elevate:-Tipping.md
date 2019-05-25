## Chapters
## Input
### Fields :
* `lives` : Total incorrect attempts allowed 
* `correct_count`: Total correct question attempts needed to clear this game.
* `time` : _(seconds)_ 
#### `time object`
1. `total` -> It wont be shown in the UI, but if the user doesn't completes the game in this much time, then the game is shut down.
2. `option` -> delay time between sending 2 option bubble. After entry, this is the time option bubble take to cover screen(from bottom to top)
* `section` -> It can have multiple sections object. Not like the elevate. In the example video that I have shared, we only have to find equivalent fractions of 25 % to clear one level, but in our game, we can have multiple sections like, 25% and then 10% and then 50% to clear one level. The behaviour is exactly like the game but same repeated multiple times to clear the level. 
#### `section object`
* `bubble` : Text to be shown in the bubble at the start of the game.
* `question`: Question Text on top
* `tip`: **Optional** provided in the bottom of the screen at the start of the screen.
* `hint`: **Optional** if the user attempts 2 options incorrectly in 1 question.
> Incorrect attempt means -> leaving a correct option is 1 incorrect attempt. Also tapping incorrect option is 1 incorrect attempt.
* `correct_option_count` : Total number of correct attempts to clear one section.
> Correct attempt means -> tapping a correct option is 1 correct attempt. Also leaving incorrect option is 1 correct attempt.
* `options`
#### `option object`
* `answer` : Display Text of each option
* `correct` : whether this option is correct or not
### Examples
#### Normal addition and multiplication of integers
```
{
  "id": 223,
  "title":"Tipping",
  "lives": 3,
  "correct_count": 4,
  "time":{
    "total" : 120,
    "option" : 6
  },
  "sections": [
    {
      "id": 626,
      "bubble":"Like Fractions",
      "question":"Pop like fraction of \\frac{1}{13}",
      "tip":"Like fractions have same denominator",
      "hint": "Like fractions have same denominator",
      "correct_option_count": 4,
      "options": [
          {
            "id": 1715,
            "answer": "\\frac{1}{13}",
            "correct":true
          },
          {
            "id": 1716,
            "answer": "\\frac{3}{13}",
            "correct":true
          },
          {
            "id": 1717,
            "answer": "\\frac{13}{3}",
            "correct":false
          },
          {
            "id": 1718,
            "answer": "\\frac{4}{13}",
            "correct":true
          },
          {
            "id": 1719,
            "answer": "\\frac{5}{31}",
            "correct":false
          },
          {
            "id": 1720,
            "answer": "\\frac{10}{13}",
            "correct":true
          },
          {
            "id": 1721,
            "answer": "\\frac{13}{13}",
            "correct":true
          }
        ]
    },
    {
      "id": 627,
      "bubble":"Multiples",
      "question":"Pop multiples of 6",
      "tip":"If number is divisble by 6, then it is a multiple of 6",
      "options": [
          {
            "id": 2721,
            "answer": "12",
            "correct":true
          },
          {
            "id": 2722,
            "answer": "31",
            "correct":false
          },
          {
            "id": 2723,
            "answer": "\\frac{1}{6}",
            "correct":false
          },
          {
            "id": 2724,
            "answer": "60",
            "correct":true
          },
          {
            "id": 2725,
            "answer": "36",
            "correct":true
          },
          {
            "id": 2726,
            "answer": "61",
            "correct":false
          },
          {
            "id": 2727,
            "answer": "3",
            "correct":false
          }
        ]
    }
  ]
}
```
### Incorrect attempt behaviour
1. Tapping incorrect bubble Or not tapping correct bubble(if hint not provided)

Show the animation just like the Tipping animation for both these scenarios

2. Show hint (if hint provided)

If user does 2 mistakes in same section, then after the second incorrect attempt animation(just like Tipping animation) show hint using this animation.
![Hint animation](https://s2.gifyu.com/images/ezgif.com-video-to-gifce10aef2d8bbcc2c.gif)

## Scoring Algo
```
{
            "limiter": {
                "time": {
                    "per_question": null,
                    "per_game": 45
                },
                "options": null,
                "questions": null,
                "lives": 3
            },
            "marks": {
                "normal": {
                    "attempt": null,
                    "time": 111
                },
                "speedy": {
                    "time_limit": 3,
                    "max_marks": 120
                },
                "complete_set": null,
                "remaining_lives": 1111,
                "actual_answer": null,
                "consistency_bonus": null,
                "remaining_time": null
            },
            "end_screen": {
                "star_thresholds": {
                    "two_star": 6000,
                    "three_star": 7500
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
1. At game level, send `game_attempt_data` object. On each section level, send `section_attempt_data`. On each option send `option_attempt_data`.
```
{
  "game_id": 223,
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
      "id": 626,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 15,
        "correct_count": 3,
        "passed": true,
        "marks":{
          "normal": 3000,
          "speedy": 100
        }
      },
      "options": [
        {
          "id": 1715,
          "item_attempt_data":{
            "displayed": true,
            "time_spent": 1,
            "passed": true,
            "marks":{
              "normal": 1000,
              "speedy": 100
            }
          }
        },
        {
          "id": 1716,
          "item_attempt_data":{
            "displayed": true,
            "time_spent": 4,
            "passed": true,
            "marks":{
              "normal": 1000,
              "speedy": 0
            }
          }
        },
        {
          "id": 1717,
          "item_attempt_data":{
            "displayed": true,
            "time_spent": 2,
            "passed": false,
            "marks":{
              "normal": 0,
              "speedy": 0
            }
          }
        },
        {
          "id": 1718,
          "item_attempt_data":{
            "displayed": true,
            "time_spent": 5,
            "passed": true,
            "marks":{
              "normal": 1000,
              "speedy": 0
            }
          }
        },
        ...
      ] 
    },
    ...
  ]
}
```
## Introduction Design
### Page 1
* Same as Elevate
* Instead of `percentage`, use `value`
### Page 2
* Same as Elevate
* Instead of `percentage`, use `value`
* Instead of `percentages`, use `values`
### Page 3
* Same as Elevate