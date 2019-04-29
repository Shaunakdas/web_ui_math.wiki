## Chapters
## Input
### Fields :
* `time` : _(seconds)_ 
#### `time object`
1. `total` -> Timer will be shown 
#### `section object`
* `question`: Question Text 
* `title`: Text just below the icon on top
* `mode`: Select icon based on this mode, you can find any good icon for each mode from internet and use it. 
> Mode options - fruit|food|clothing|movie|education|animals|distance|age|relatives|scale|money|sports|counting|geometry|time|weight|petrol|temperature|climate|army
* `options` : 
* `hint`: **Optional** if the user submits wrong answer 
#### `option object`
* `answer` : Display Text of each option
* `correct` : whether this option is correct or not
### Examples
#### Normal addition and multiplication of integers

```
{
  "title":"Purchasing",
  "time":{
    "total" : 120
  },
  "sections": [
    {
      "question":"Cadets are marching in a parade. There are 5 cadets in a row. What is the rule which gives the number of cadets? (Use n for the number of rows.)",
      "title":"Count the cadets!",
      "mode": "army",
      "options": [
          {
            "answer": "n"
          },
          {
            "answer": "n+5",
            "correct":true
          },
          {
            "answer": "5n"
          },
          {
            "answer": "n-5"
          }
        ]
    },
    {
      "question":"If there are 50 mangoes in a box, how will you write the total number of mangoes? Use b for the number of boxes.",
      "title":"Count the mangoes!",
      "mode": "fruit",
      "options": [
          {
            "answer": "b"
          },
          {
            "answer": "b+50"
          },
          {
            "answer": "b-50"
          },
          {
            "answer": "50b",
            "correct":true
          }
        ]
    },
    {
      "question":"The teacher distributes 5 pencils per student. Can you tell how many pencils are needed, given the number of students? (Use s for the number of students.)",
      "hint": "The number of pencils will depend on the number of students. \\n If there is 1 student, there will be 5 pencils. \\n  If there are 2 students,there will be 2 × 5 or 10 pencils and so on. \\n If there are r students, there will be 5r pencils needed;\\n  here, r is a variable which stands for the number of students and so takes on values 1, 2, 3, 4, ... .",
      "title":"Count the pencils!",
      "mode": "education",
      "options": [
          {
            "answer": "s"
          },
          {
            "answer": "s+50"
          },
          {
            "answer": "50-s"
          },
          {
            "answer": "50s",
            "correct":true
          }
        ]
    },
    {
      "question":"A bird flies 1 kilometer in one minute. Can you express the distance covered by the bird in terms of its flying time in minutes? (Use t for flying time in minutes.)",
      "title":"Find the distance!",
      "mode": "distance",
      "options": [
          {
            "answer": "t"
          },
          {
            "answer": "\\frac{t}{60}",
            "correct":true
          },
          {
            "answer": "t-60"
          },
          {
            "answer": "t+60"
          }
        ]
    }
  ]
}
```
### Incorrect attempt behaviour
1. Show correct answer(if hint not provided)
- Title background and option selected background turns red just as animation of purchasing. Then slowly vanish all incorrect option and show correct option as green
2. Show hint (if hint provided)

- Title background and option selected background turns red just as animation of purchasing and then show hint using this animation.
![Hint animation](https://s2.gifyu.com/images/ezgif.com-video-to-gifce10aef2d8bbcc2c.gif)

## Scoring Algo
```
{
            "limiter": {
                "time": {
                    "per_question": null,
                    "per_game": 68
                },
                "options": null,
                "questions": 9,
                "lives": null
            },
            "marks": {
                "normal": {
                    "attempt": 1000,
                    "time": null
                },
                "speedy": {
                    "time_limit": null,
                    "max_marks": null
                },
                "complete_set": null,
                "remaining_lives": null,
                "actual_answer": null,
                "consistency_bonus": 500,
                "remaining_time": 130
            },
            "end_screen": {
                "star_thresholds": {
                    "two_star": 11000,
                    "three_star": 12500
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