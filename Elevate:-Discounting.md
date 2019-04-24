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
  "title":"Discounting",
  "lives": 3,
  "time":{
    "total" : 120,
    "section" : 15
  },
  "sections": [
    {
      "question":"Tap the items in increasing order",
      "hint": "5 - 3 = 2 \\n 2 - 3 = -1 \\n Hence -1 < 1 < 2",
      "items": [
          {
            "upper": "5",
            "lower": "-3",
            "attempted": "2",
            "sequence" : 3
          },
          {
            "upper": "2",
            "lower": "-3",
            "attempted": "-1",
            "sequence" : 1
          },
          {
            "upper": "1",
            "lower": "",
            "attempted": "1",
            "sequence" : 2
          }
        ]
    },
    {
      "question":"Tap the items in increasing order",
      "hint": "\\frac{1-2}{7} = \\frac{-1}{7} \\n \\frac{2+3}{7} = \\frac{5}{7} \\n Hence \\frac{-1}{7} < \\frac{1}{7} < \\frac{5}{7}",
      "items": [
          {
            "upper": "\\frac{1}{7}",
            "lower": "",
            "attempted": "\\frac{1}{7}",
            "sequence" : 2
          },
          {
            "upper": "\\frac{2+3}{7}",
            "lower": "",
            "attempted": "\\frac{5}{7}",
            "sequence" : 3
          },
          {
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