## Chapters
## Input
### Fields :
* `lives` : Total incorrect attempts allowed
* `time` : _(seconds)_ 
#### `time object`
1. `total` -> It wont be shown in the UI, but if the user doesn't completes the game in this much time, then the game is shut down.
2. `section` -> time to answer one section. In this duration, the shadow will go from top to bottom.
#### `section object`
* `question`: Question Text on top
* `hint`: **Optional** if the user couldn't tap on all the options in given time per section.
* `items`
#### `item object`
* `upper` : Display Text of each item in upper box
* `lower` : **Optional** Display Text of each item in lower box
* `attempted` : After each item is tapped in correct sequence, upper text is replaced with tick mark and this value is shown in lower section of item.
* `sequence` : Correct order in which the items should be tapped
### Examples
#### Normal addition and multiplication of integers
```
{
  "id": 215,
  "title":"Discounting",
  "lives": 3,
  "time":{
    "total" : 120,
    "section" : 15
  },
  "sections": [
    {
      "id": 501,
      "question":"Tap the items in increasing order",
      "hint": "5 - 3 = 2 \\n 2 - 3 = -1 \\n Hence -1 < 1 < 2",
      "items": [
          {
            "id": 50101,
            "upper": "5",
            "lower": "-3",
            "attempted": "2",
            "sequence" : 3
          },
          {
            "id": 50102,
            "upper": "2",
            "lower": "-3",
            "attempted": "-1",
            "sequence" : 1
          },
          {
            "id": 50103,
            "upper": "1",
            "lower": "",
            "attempted": "1",
            "sequence" : 2
          }
        ]
    },
    {
      "id": 502,
      "question":"Tap the items in increasing order",
      "hint": "\\frac{1-2}{7} = \\frac{-1}{7} \\n \\frac{2+3}{7} = \\frac{5}{7} \\n Hence \\frac{-1}{7} < \\frac{1}{7} < \\frac{5}{7}",
      "items": [
          {
            "id": 50104,
            "upper": "\\frac{1}{7}",
            "lower": "",
            "attempted": "\\frac{1}{7}",
            "sequence" : 2
          },
          {
            "id": 50105,
            "upper": "\\frac{2+3}{7}",
            "lower": "",
            "attempted": "\\frac{5}{7}",
            "sequence" : 3
          },
          {
            "id": 50106,
            "upper": "\\frac{1-2}{7}",
            "lower": "",
            "attempted": "\\frac{-1}{7}",
            "sequence" : 1
          }
        ]
    }
  ]
}
```
### Incorrect attempt behaviour
1. Show correct answer(if hint not provided)

If an option is tapped in incorrect order, Show the correct answer just like the Discounting animation.

2. Show hint (if hint provided)

If an option is tapped in incorrect order, Show the correct answer just like the Discounting animation. then let user finish tapping all the options. Once he is able to tap all the options, then show hint using this animation.
![Hint animation](https://s2.gifyu.com/images/ezgif.com-video-to-gifce10aef2d8bbcc2c.gif)

## Scoring Algo
```
"score_algo": {
            "limiter": {
                "time": {
                    "per_question": 14,
                    "per_game": null
                },
                "options": null,
                "questions": 5,
                "lives": 4
            },
            "marks": {
                "normal": {
                    "attempt": 480,
                    "time": null
                },
                "speedy": {
                    "time_limit": 7,
                    "max_marks": 140
                },
                "complete_set": null,
                "remaining_lives": 800,
                "actual_answer": null,
                "consistency_bonus": null,
                "remaining_time": null
            },
            "end_screen": {
                "star_thresholds": {
                    "two_star": 9000,
                    "three_star": 13000
                },
                "display": {
                    "reports": {
                        "accuracy": true,
                        "content": false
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
  "id": 215,
  "game_attempt_data":{
    "displayed": true,
    "time_spent": 130,
    "passed": true,
    "correct_count": 4,
    "star_count": 1,
    "marks":{
      "normal": 9000,
      "speedy": 2000,
      "remaining_lives": 320
    }
  },
  "sections": [
    {
      "id": 501,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 45,
        "correct_count": 2,
        "marks":{
          "normal": 900,
          "speedy": 72
        }
      },
      "items": [
        {
            "id": 50101,
            "option_attempt_data":{
              "time_spent": 5,
              "passed": true,
              "marks":{
                "normal": 450,
                "speedy": 32
              }
            }
          },
          {
            "id": 50102,
            "option_attempt_data":{
              "time_spent": 10,
              "passed": false,
              "marks":{
                "normal": 0,
                "speedy": 0
              }
            }
          },
          {
            "id": 50103,
            "option_attempt_data":{
              "time_spent": 10,
              "passed": true,
              "marks":{
                "normal": 450,
                "speedy": 40
              }
            }
          }
        ]
    },
    {
      "id": 502,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 45,
        "correct_count": 4,
        "marks":{
          "normal": 1800,
          "speedy": 32
        }
      },
      "items": [
        {
            "id": 50104,
            "option_attempt_data":{
              "time_spent": 5,
              "passed": true,
              "marks":{
                "normal": 450,
                "speedy": 32
              }
            }
          },
          {
            "id": 50105,
            "option_attempt_data":{
              "time_spent": 10,
              "passed": true,
              "marks":{
                "normal": 450,
                "speedy": 0
              }
            }
          },
          {
            "id": 50106,
            "option_attempt_data":{
              "time_spent": 10,
              "passed": false,
              "marks":{
                "normal": 0,
                "speedy": 0
              }
            }
          }
        ]
    }
    ....
  ]
}
```
## Introduction Design
* Same as Elevate
### Page 1
* Instead of dollar signs, use new ruppee signs
