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
  "id": 214,
  "title":"Refinement",
  "time":{
    "total" : 120
  },
  "lives": 3,
  "sections": [
    {
      "id": "151",
      "question": "Suman bought 6 notebooks from the market and the cost was Rs 10 per notebook. Her sister Sama also bought 7 notebooks of the same type. Find the total money they paid.",
      "blocks": [
        {
          "id": "251",
          "question":"Find the total notebooks bought",
          "section_question":"Suman bought \\vborder\\bg[07c]{6 notebooks} from the market and the cost was Rs 10 per notebook. Her sister Sama also bought \\vborder\\bg[07c]{7 notebooks} of the same type. Find the total money they paid.",
          "time": 20,
          "options":[
              {
                "id": 25101,
                "answer":"13",
                "correct": true
              },
              {
                "id": 25102,
                "answer":"6"
              }
            ]
        },
        {
          "id": "252",
          "question":"\\n Find the total money",
          "section_question":"Suman bought 6 notebooks from the market and the \\vborder\\bg[07c]{cost was Rs 10 per notebook}. Her sister Sama also bought 7 notebooks of the same type. Find the total money they paid. \\n \\vborder\\bg[07c]{Total notebooks bought = 13}",
          "time": 20,
          "hint": "Total notebooks bought = 13. \\n cost per notebook = Rs 10 \\n Total money = 13 \\times 10 = 130",
          "options":[
              {
                "id": 25103,
                "answer":"23"
              },
              {
                "id": 25104,
                "answer":"130",
                "correct": true
              }
            ]
        },
        {
          "id": "253",
          "question":" Find the total money using brackets. \\n (6 + 7) \\times 10",
          "section_question":"Suman bought \\vborder\\bg[07c]{6 notebooks} from the market and the \\vborder\\bg[07c]{cost was Rs 10 per notebook}. Her sister Sama also bought \\vborder\\bg[07c]{7 notebooks} of the same type. Find the total money they paid.",
          "time": 20,
          "hint": "(6 + 7) \\times 10 \\n = 13 \\times 10 = 130",
          "options":[
              {
                "id": 25105,
                "answer":"23"
              },
              {
                "id": 25106,
                "answer":"130",
                "correct": true
              }
            ]
        }
        
      ]
    },
    {
      "id": "152",
      "question": " If the cost of 6 cans of juice is Rs 210, then what will be the cost of 4 cans of juice?",
      "blocks": [
        {
          "id": "254",
          "question":"Find the cost of one can of juice",
          "section_question":"If the \\vborder\\bg[07c]{cost of 6 cans of juice is Rs 210}, then what will be the cost of 4 cans of juice?",
          "time": 20,
          "hint": "The cost of one can of juice = \\frac{210}{6} = Rs 35",
          "options":[
              {
                "id": 25107,
                "answer":"Rs 35",
                "correct": true
              },
              {
                "id": 25108,
                "answer":"Rs 30"
              },
              {
                "id": 25109,
                "answer":"Rs 210"
              },
              {
                "id": 25110,
                "answer":"Rs 40"
              }
            ]
        },
        {
          "id": "255",
          "question":"Find the cost of 4 cans of juice",
          "section_question":"If the cost of 6 cans of juice is Rs 210, then what will be the cost of 4 cans of juice? \\n \\vborder\\bg[07c]{Cost of one can of juice is Rs 35}",
          "time": 20,
          "hint": "The cost of 4 cans of juice = Rs 35 × 4 = Rs 140.",
          "options":[
              {
                "id": 25111,
                "answer":"Rs 35"
              },
              {
                "id": 25112,
                "answer":"Rs 140",
                "correct": true
              },
              {
                "id": 25113,
                "answer":"Rs 210"
              },
              {
                "id": 25114,
                "answer":"Rs 60"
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

## Scoring JSON Upload Structure
* User will take `question_input` object in Game Start Page API response.
1. At game level, send `game_attempt_data` object. On each section level, send `section_attempt_data`. On each block level,  send `section_attempt_data`
```
{
  "game_id": 214,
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
      "id": 151,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 15,
        "passed": true,
        "marks":{
          "normal": 5500,
          "speedy": 100
        }
      },
      "blocks": [
        {
          "id": "251",
          "section_attempt_data":{
            "displayed": true,
            "time_spent": 5,
            "passed": true,
            "marks":{
              "normal": 2750,
              "speedy": 100
            },
            "attempted_option": 25101
          }
        },
        {
          "id": "252",
          "section_attempt_data":{
            "displayed": true,
            "time_spent": 15,
            "passed": true,
            "marks":{
              "normal": 2750,
              "speedy": 0
            },
            "attempted_option": 25104
          }
        },
        {
          "id": "253",
          "section_attempt_data":{
            "displayed": true,
            "time_spent": 15,
            "passed": false,
            "marks":{
              "normal": 0,
              "speedy": 0
            },
            "attempted_option": 25108
          }
        }
      ]
    },
    {
      "id": 152,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 15,
        "passed": true,
        "marks":{
          "normal": 5500,
          "speedy": 100
        }
      },
      "blocks": [
        {
    
    ...
  ]
}
```
## Introduction Design
### Page 1
* Same as Elevate
* Instead of `a category`, use `a question in given order`