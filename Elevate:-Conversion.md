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
  "title":"Conversion",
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

Show the correct answer just like the Tipping animation for incorrect attempt

2. Show hint (if hint provided)

Show the correct answer just like the Tipping animation for incorrect attempt and then show hint using this animation.
![Hint animation](https://s2.gifyu.com/images/ezgif.com-video-to-gifce10aef2d8bbcc2c.gif)