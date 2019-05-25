## Chapters
## Input
### Fields :
* `lives` : Total incorrect attempts allowed
* `time` : _(seconds)_ 
#### `time object`
1. `total` -> It wont be shown in the UI, but if the user doesn't completes the game in this much time, then the game is shut down.
2. `question` -> time to answer one question. In last 10 seconds of this time period, timer will be shown above the question, just like Elevate.
#### `section object`
* `question`: Question Text on top. In contrast to elevate, the animation will happen to whole question instead of just first part of question. So the square box animation will around the whole `10% of 200` instead of just `10%`
![Question animation](https://s2.gifyu.com/images/ezgif.com-crop8c6a131b49b6938a.gif)
* `tips`: **Optional** will be shown below the question text.(In above video **1 PERCENT IS 2**) In contrast to elevate, in our game, there is no continuous question. So every question will have its own list of tips. Tips can be multiple (1 or 2) and will apear below question
* `numpad` : **Optional** In elevate, the numpad has 10 numerical values, back button and submit button. In our game, there might be extra fields (min: 0, max: 3). These characters will be shown in an extra row on top of 4 rows of numpad.
* `hint` : **Optional** Show hint if user answers the question incorrectly.
* `answer` : When user clicks on any button in numpad, all the button texts are joined together and is compared with this key.
### Examples
#### Normal addition and multiplication of integers
```
{
  "id": 261,
  "title":"Percentages",
  "lives": 4,
  "time":{
    "total" : 120,
    "question" : 20
  },
  "sections": [
    {
      "id": 901,
      "question":"2 \\times -3",
      "tips": [ "2 \\times 3 = 6"],
      "hint" : "2 \\times -3 \\n = -(2 \\times 3) \\n = -6",
      "answer" : "-6",
      "numpad": ["-"]
    },
    {
      "id": 902,
      "question":"20 \\times -3",
      "tips": [ "20 \\times -1 = -20", "20 \\times 3 = 60"],
      "answer" : "-60",
      "numpad": ["-"]
    },
    {
      "id": 903,
      "question":"1.2 \\times -3",
      "tips": [ "1.2 \\times 3 = 3.6"],
      "answer" : "-3.6",
      "numpad": ["-","."]
    },
    {
      "id": 904,
      "question":"1,200.2 \\times -3",
      "tips": [ "1,200 \\times 3 = 3,600", "0.2 \\times 3 = 0.6"],
      "answer" : "-3,600.6",
      "numpad": ["-",".",","]
    }
  ]
}
```
### Incorrect attempt behaviour
* Kindly follow percentages exactly for both following scenarios
1. Show correct answer(if hint not provided)

Show the correct answer just like the Percentages animation for incorrect attempt

2. Show hint (if hint provided)

Show the correct answer and show hint just like the Percentages animation for incorrect attempt 

## Scoring Algo
```
{
            "limiter": {
                "time": {
                    "per_question": 25,
                    "per_game": null
                },
                "options": null,
                "questions": 12,
                "lives": 3
            },
            "marks": {
                "normal": {
                    "attempt": 550,
                    "time": null
                },
                "speedy": {
                    "time_limit": 5,
                    "max_marks": 100
                },
                "complete_set": null,
                "remaining_lives": 1300,
                "actual_answer": null,
                "consistency_bonus": null,
                "remaining_time": null
            },
            "end_screen": {
                "star_thresholds": {
                    "two_star": 9000,
                    "three_star": 11000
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
  "id": 261,
  "game_attempt_data":{
    "displayed": true,
    "time_spent": 130,
    "passed": true,
    "correct_count": 4,
    "star_count": 1,
    "marks":{
      "normal": 9000,
      "speedy": 50,
      "remaining_lives": 1300
    }
  },
  "pairs": [
    {
      "id": 901,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 5,
        "user_input": "-6",
        "passed": true,
        "marks":{
          "normal": 450,
          "speedy": 50
        }
      }
    },
    {
      "id": 902,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 13,
        "user_input": "600",
        "passed": false,
        "marks":{
          "normal": 0,
          "speedy": 0
        }
      }
    },
    
    ....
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
* Instead of `Use your two previous answers from the set to help solve the final prompt, use `Use tip from the set to help solve the final answer`