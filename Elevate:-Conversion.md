## Chapters
## Input
### Fields :
* `lives` : Total incorrect attempts allowed
* `correct_count` : Total number of items that user has to arrange correctly to clear the level.
* `time` : _(seconds)_ 
#### `time object`
1. `total` -> It wont be shown in the UI, but if the user doesn't completes the game in this much time, then the game is shut down.
2. `section` -> time to answer one section. In this duration, the shadow will go from top to bottom.
#### `section object`
* `question`: Question Text on top
* `items`
#### `item object`
* `upper` : Display Text of each item in upper box
* `lower` : **Optional** Display Text of each item in lower box. To be shown if the item is arranged incorrectly.
* `sequence` : Correct order in which the items should be arranged
### Examples
#### Normal addition and multiplication of integers
```
{
  "title":"Conversion",
  "correct_count":10,
  "lives": 3,
  "time":{
    "total" : 120,
    "section" : 15
  },
  "sections": [
    {
      "question":"Arrange items in increasing order",
      "items": [
          {
            "upper": "382",
            "lower": "3-digit number",
            "sequence" : 2
          },
          {
            "upper": "4972",
            "lower": "4-digit number",
            "sequence" : 4
          },
          {
            "upper": "18",
            "lower": "2-digit number",
            "sequence" : 1
          },
          {
            "upper": "59785",
            "lower": "5-digit number",
            "sequence" : 5
          },
          {
            "upper": "750",
            "lower": "3-digit number",
            "sequence" : 3
          }
        ]
    },
    {
      "items": [
          {
            "upper": "9867",
            "lower": "9 is at thousandth place",
            "sequence" : 5
          },
          {
            "upper": "4972",
            "lower": "4 is at thousandth place",
            "sequence" : 2
          },
          {
            "upper": "1834",
            "lower": "1 is at thousandth place",
            "sequence" : 1
          },
          {
            "upper": "5978",
            "lower": "5 is at thousandth place",
            "sequence" : 3
          },
          {
            "upper": "7508",
            "lower": "7 is at thousandth place",
            "sequence" : 4
          }
        ]
    },
    {
      "items": [
          {
            "upper": "5986",
            "lower": "Thousand place is same. 9 is at hundredth place",
            "sequence" : 5
          },
          {
            "upper": "5497",
            "lower": "Thousand place is same. 4 is at hundredth place",
            "sequence" : 2
          },
          {
            "upper": "5183",
            "lower": "Thousand place is same. 1 is at hundredth place",
            "sequence" : 1
          },
          {
            "upper": "5597",
            "lower": "Thousand place is same. 5 is at hundredth place",
            "sequence" : 3
          },
          {
            "upper": "5750",
            "lower": "Thousand place is same. 7 is at hundredth place",
            "sequence" : 4
          }
        ]
    }
  ]
}
```
### Incorrect attempt behaviour
1. Show correct answer(if hint not provided)

Show the correct answer just like the Conversion animation for incorrect attempt

## Scoring Algorithm
```
{
            "limiter": {
                "time": {
                    "per_question": null,
                    "per_game": 80
                },
                "options": 15,
                "questions": null,
                "lives": null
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
                "complete_set": 1100,
                "remaining_lives": null,
                "actual_answer": null,
                "consistency_bonus": null,
                "remaining_time": 120
            },
            "end_screen": {
                "star_thresholds": {
                    "two_star": 11000,
                    "three_star": 13000
                },
                "display": {
                    "reports": {
                        "accuracy": true,
                        "content": false
                    },
                    "remaining_lives": false,
                    "speedy_answers": false,
                    "perfect_sets": true,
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
1. At game level, send `game_attempt_data` object. On each section level, send `section_attempt_data`. On each option level, send `option_attempt_data`
```

```
 