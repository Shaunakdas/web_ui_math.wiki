## Chapters
## Input Fields :
* `time` : _(seconds)_ `total` -> Total time allotted for this game.
* `question` : Question Text that user sees before attempting.
> Dont worry about highlighting the text. TexDraw will take care of highlighting the text. So the correct attempt animation(of blasting around the highlighted text) will be in the centre of TexDraw irrespective of position of highlighted text. 
![TexDraw Highlight](https://i.ibb.co/qC4sfxY/Screen-Shot-2019-04-06-at-6-05-43-PM.png)
* `answer` : Answer whether it is `true`(Valid) or `false`(Error).
* `correct_count` : Total number of questions that user has to answer correctly to get the boat to the other end. So ship movement on each correct question will be `ScreenWidth/correct_count`. 
> Example : If user will clear a level when total correct attempts - total incorrect attempts = correct_count. If correct_count is 4, user can attempt 4 questions correctly to clear the level or attempt 1 incorrectly and 5 correctly to clear it(5-4=1)
### `hint object`
* Hint Object is only used if the user attempts incorrectly.
* `hint.question` : (Optional) Question Text that user sees after attempting
* `hint.solution` : (Optional) Solution Text that user sees 
### `hint Json object examples`
#### Both `hint.question` and `hint.solution` is present
```
   {
      "question":"2200 divided by 11 = 200",
      "answer": true,
      "hint":{
        "question": "2200 divided by 11 = \\vborder\\bg[07c] 200",
        "solution": "\\frac{2200}{11}=\\frac{200*11}{11}=\\vborder\\bg[07c] 200"
        }
    }
```
* So this screen will be shown after the user attempts incorrectly. Top content is `hint.question` and below content is `hint.solution`
![Hint Sample](https://i.ibb.co/zrNHwg3/Screen-Shot-2019-04-06-at-5-29-09-PM.png)
#### Only `hint.solution` is present
* So last screen will be shown after the user attempts incorrectly. Top content is `question` and below content is `hint.solution`
#### Only `hint.question` is present
```
   {
      "question":"2200 divided by 11 = 200",
      "answer": true,
      "hint":{
        "question": "2200 divided by 11 = \\vborder\\bg[07c] 200"
        }
    }
```
* So this screen will be shown after the user attempts incorrectly. This content is `hint.question`
![Incorrect Answer](https://i.ibb.co/gdQD8cV/Screen-Shot-2019-04-06-at-5-35-21-PM.png)
### Complete Question JSON object Examples
```
{
  "id":258,
  "title":"Diction",
  "correct_count":4,
  "time":{
    "total" : 120
  },
  "sections": [
    {
      "id": 401,
      "question":"3300 divided by 11 = 30",
      "answer": false,
      "hint":{
        "question": "3300 divided by 11 = \\vborder\\bg[07c] 30",
        "solution": "\\frac{3300}{11}=\\frac{300*11}{11}=\\vborder\\bg[07c] 300"
        }
    },
    {
      "id": 402,
      "question":"2200 divided by 11 = 200",
      "answer": true,
      "hint":{
        "question": "2200 divided by 11 = \\vborder\\bg[07c] 200",
        "solution": "\\frac{2200}{11}=\\frac{200*11}{11}=\\vborder\\bg[07c] 200"
        }
    },
    {
      "id": 403,
      "question":"8800 divided by 11 = 80",
      "answer": true,
      "hint":{
        "solution": "\\frac{8800}{11}=\\frac{800*11}{11}=\\vborder\\bg[07c] 800"
        }
    },
    {
      "id": 404,
      "question":"495 divided by 11 = 46",
      "answer": false
    },
    {
      "id": 405,
      "question":"253 divided by 11 = 24",
      "answer": true,
      "hint":{
        "question": "253 divided by 11 = \\vborder\\bg[07c] 23"
        }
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
                    "per_game": 60
                },
                "options": null,
                "questions": 7,
                "lives": null
            },
            "marks": {
                "normal": {
                    "attempt": 1200,
                    "time": null
                },
                "speedy": {
                    "time_limit": null,
                    "max_marks": null
                },
                "complete_set": null,
                "remaining_lives": null,
                "actual_answer": null,
                "consistency_bonus": 60,
                "remaining_time": 120
            },
            "end_screen": {
                "star_thresholds": {
                    "two_star": 9000,
                    "three_star": 13000
                },
                "display": {
                    "reports": {
                        "accuracy": true,
                        "content": true
                    },
                    "remaining_lives": false,
                    "speedy_answers": false,
                    "perfect_sets": false,
                    "longest_streaks": true,
                    "accurate_answer": false,
                    "errors": false,
                    "remaining_time": true
                }
            }
        }
```
## Scoring JSON Upload Structure
* User will take `question_input` object in Game Start Page API response.
1. At game level, send `game_attempt_data` object. On each section level, send `section_attempt_data`.
```
{
  "game_id": 258,
  "game_attempt_data":{
    "displayed": true,
    "time_spent": 46,
    "passed": true,
    "correct_count": 4,
    "star_count": 1,
    "marks":{
      "normal": 13000,
      "consistency": 350,
      "remaining_time": 450
    }
  },
  "sections": [
    {
      "id": 401,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 15,
        "passed": true,
        "marks":{
          "normal": 1200
        }
      }
    },
    {
      "id": 402,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 11,
        "passed": true,
        "marks":{
          "normal": 1200
        }
      }
    },
    {
      "id": 403,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 11,
        "passed": false,
        "marks":{
          "normal": 0
        }
      }
    },
    ...
  ]
}
```

## Introduction Design
* Same as Elevate
### Page 1
* Instead of `She swam <b>quickly</b> to shore`, use ` Given two numbers, one with <b>more digits</b> is the greater number.`