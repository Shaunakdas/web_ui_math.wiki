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