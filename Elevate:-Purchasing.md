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
> Mode options 
 - fruit|food|clothing|movie|education|animals|distance|age|relatives|scale|money|sports|counting|geometry|time|weight|petrol|temperature|climate|army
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
          },

        ]
    },
    {
      "question":"If there are 50 mangoes in a box, how will you write the total number of mangoes? Use b for the number of boxes.",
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