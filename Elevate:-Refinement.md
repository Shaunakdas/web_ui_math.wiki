## Chapters
## Input
### Fields :
* `lives` : 3 
* `time` : _(seconds)_ 
#### `time object`
1. `total` -> If the user doesn't completes the game in this much time, then the game is shut down.
#### `section object`
* `question`: Text that will appear in the background on top.
* `blocks` : (Count Range: 2-4)
#### `block object`
* `question` : Question that will appear on top of the options. Make the height of this question much higher, there will be at max 3 lines of text in here.
* `section_question`: As you can see in refinement, the background question(section_question) changes when any of the block is opened in the bottom. So highlighting some section of section_question will be handled by using TexDraw only. this key will contain the updated section_question text that will appear in section question place when this block is opened.
* `time` : Time allotted to finish each question block
* `hint` : Optional if the user is not able to solve
* `options`: The option height in each block in refinement is very high. you can fix the size of option height same as agility or purchasing depending one the number of options
> If 2 options, show options like the options in UI in agility, one below another. Option height will same as agility options but they will be stuck to the bottom.

> If 3 options, show options like the options in UI in agility, one below another. Option height will same as agility options but they will be stuck to the bottom.

> If 4 options, show options like the UI in Purchasing, 2 options in a row. Option height will same as Purchasing options and they will be stuck to the bottom.
![Purchasing Options](https://s2.gifyu.com/images/Screen-Shot-2019-04-11-at-9.33.45-AM.png)
#### `option object`
* `answer` : Display Text of each option
* `correct` : whether this option is correct or not
### Examples
#### Normal addition and multiplication of integers

```
{
  "title":"Refinement",
  "time":{
    "total" : 120
  },
  "lives": 3,
  "sections": [
    {
      "question": "Suman bought 6 notebooks from the market and the cost was Rs 10 per notebook. Her sister Sama also bought 7 notebooks of the same type. Find the total money they paid.",
      "blocks": [
        {
          "question":"Find the total notebooks bought",
          "section_question":"Suman bought \\vborder\\bg[07c]{6 notebooks} from the market and the cost was Rs 10 per notebook. Her sister Sama also bought \\vborder\\bg[07c]{7 notebooks} of the same type. Find the total money they paid.",
          "time": 20,
          "options":[
              {
                "answer":"13",
                "correct": true
              },
              {
                "answer":"6"
              }
            ]
        },
        {
          "question":"Total notebooks bought = 13. \\n Find the total money",
          "section_question":"Suman bought 6 notebooks from the market and the \\vborder\\bg[07c]{cost was Rs 10 per notebook}. Her sister Sama also bought 7 notebooks of the same type. Find the total money they paid.",
          "time": 20,
          "hint": "Total notebooks bought = 13. \\n cost per notebook = Rs 10 \\n Total money = 13 \\times 10 = 130",
          "options":[
              {
                "answer":"23"
              },
              {
                "answer":"130",
                "correct": true
              }
            ]
        },
        {
          "question":" Find the total money using brackets. \\n (6 + 7) \\times 10",
          "section_question":"Suman bought \\vborder\\bg[07c]{6 notebooks} from the market and the \\vborder\\bg[07c]{cost was Rs 10 per notebook}. Her sister Sama also bought \\vborder\\bg[07c]{7 notebooks} of the same type. Find the total money they paid.",
          "time": 20,
          "hint": "(6 + 7) \\times 10 \\n = 13 \\times 10 = 130",
          "options":[
              {
                "answer":"23"
              },
              {
                "answer":"130",
                "correct": true
              }
            ]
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