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
* `order` : Correct order in which the items should be tapped
### Examples
#### Normal addition and multiplication of integers
```
{
  "title":"Tipping",
  "lives": 3,
  "correct_count": 4,
  "time":{
    "total" : 120,
    "option" : 6
  },
  "sections": [
    {
      "bubble":"Like Fractions",
      "question":"Pop like fraction of \\frac{1}{13}",
      "tip":"Like fractions have same denominator",
      "hint": "Like fractions have same denominator",
      "correct_option_count": 4,
      "options": [
          {
            "answer": "\\frac{1}{13}",
            "correct":true
          },
          {
            "answer": "\\frac{3}{13}",
            "correct":true
          },
          {
            "answer": "\\frac{13}{3}",
            "correct":false
          },
          {
            "answer": "\\frac{4}{13}",
            "correct":true
          },
          {
            "answer": "\\frac{5}{31}",
            "correct":false
          },
          {
            "answer": "\\frac{10}{13}",
            "correct":true
          },
          {
            "answer": "\\frac{13}{13}",
            "correct":true
          }
        ]
    },
    {
      "bubble":"Multiples",
      "question":"Pop multiples of 6",
      "tip":"If number is divisble by 6, then it is a multiple of 6",
      "options": [
          {
            "answer": "12",
            "correct":true
          },
          {
            "answer": "31",
            "correct":false
          },
          {
            "answer": "\\frac{1}{6}",
            "correct":false
          },
          {
            "answer": "60",
            "correct":true
          },
          {
            "answer": "36",
            "correct":true
          },
          {
            "answer": "61",
            "correct":false
          },
          {
            "answer": "3",
            "correct":false
          }
        ]
    }
  ]
}
```
### Incorrect attempt behaviour
1. Show correct answer(if hint not provided)

Show the correct answer just like the Tipping animation for incorrect attempt

2. Show hint (if hint provided)

Show the correct answer just like the Tipping animation for incorrect attempt and then show hint using this animation.
![Hint animation](https://s2.gifyu.com/images/ezgif.com-video-to-gifce10aef2d8bbcc2c.gif)