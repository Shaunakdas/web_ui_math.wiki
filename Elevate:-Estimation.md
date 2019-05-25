# Chapters
# Input
## Fields :
* `time` : _(seconds)_ 
### `time object`
1. `total` -> If the user doesn't completes the game in this much time, then the game is shut down.
### `section object`
* `question`: Question Text on top. 
* `tips`: **Optional** will be shown in the drag suggestion . box which starts showing when you open the game at the bottom just like in elevate.
![Tip Box](https://i.ibb.co/TLXYtJp/Screen-Shot-2019-04-27-at-8-44-21-PM.png)
* `hint` : **Optional** Text to show if the user attempts the question incorrectly (using this animation).
![Hint animation](https://s2.gifyu.com/images/ezgif.com-video-to-gifce10aef2d8bbcc2c.gif)
#### `number_line` object
* As a general rule of thumb, we can break the number line into **51** blocks. In elevate, you can see in the left side, the number line is divided into 40 blocks. But in our game, it will be 51 blocks. Starting from 0th index, upto 50th index.  Also you can extend our number line to more closer to topmost edge so that we can get a longer number line. 
![Number Line blocks](https://i.ibb.co/phQKD1b/Screen-Shot-2019-04-27-at-8-44-13-PM.png)
* `mode`: `number|integer|decimal|fractions`
* `marker_gaps` : So in elevate as you can see in above image, there are three kind of markers based on size. `tiny`(signifying 1,2,3, etc),`small`(signifying 5,15,25, etc) and `big`(signifying 10,20,30, etc) . But in our game, its indexes wont be be fixed like that. From API side, you will get marker gaps.
##### Marker Gap Examples
```
 "marker_gaps": {
          "big": 10,
          "small": 5,
          "tiny": 1
        }
```
> Means -> Big: starting from 0th index, big markers will be situated in the gaps of `10` indexes upto 50. So `[0,10,20,30,40,50]`

> Means -> Small: starting from 0th index, big markers will be situated in the gaps of `5` indexes upto 50. So `[0,5,10,15,20,25,30,35,40,45,50]`

> Means -> Tiny: starting from 0th index, big markers will be situated in the gaps of `1` index upto 50. So `[0,1,2,3,4,...,50]`

> Obviously priority order is `Big > Small > Tiny`. That means in case same index comes in multiple types. Example: 10 will come in big, small and tiny index, Big has higher priority, hence will show Big marker there.
```
 "marker_gaps": {
          "big": 4,
          "small": 2
        }
```
> Means -> Big: starting from 0th index, big markers will be situated in the gaps of `4` indexes upto 50. So `[0,4,8,12,16,20,....,48]`

> Means -> Small: starting from 0th index, big markers will be situated in the gaps of `2` indexes upto 50. So `[0,2,4,6,8,10,..,50]`

> Means -> Tiny: we dont need to show any tiny markers.
* `display` object: Will contain array of indexes and corresponding text to display at that index.
#### `display` object examples
```
"display": [
          {
            "index": 0,
            "display": "0"
          },
          {
            "index": 4,
            "display": "1"
          },
          {
            "index": 8,
            "display": "2"
          },
          .
          .
          .
          ]
```
> Means we have to show `0` at the 0th index. `1` at the 4th index, `2` at the 8th index.
* `answer` object: Will contain information regarding correct answer. `index` will give the marker index where user has to drag to to achieve connect answer. `title` to show the heading in final answer box and `sub_title` to show sub heading in final answer box.

![answer box](https://i.ibb.co/7yL1YfH/Screen-Shot-2019-04-27-at-9-08-38-PM.png)
#### `answer` object examples
```
"answer": {
          "index": 32,
          "title": "Actual Product",
          "sub_title": "8"
        }
```
> Means we have to drag to 32nd index to correctly answer the question. In answer box we have to show `Actual Product` on top and `8` as sub heading.
### Examples
#### Normal addition and multiplication of numbers
```
{
  "id": 235,
  "title":"Estimation",
  "time":{
    "total" : 120
  },
  "sections": [
    {
      "id": 701,
      "question":"Round these numbers to nearest ten \\n 28",
      "tips" : "Drag finger to get to nearest ten",
      "hint" : "28 lies between 20 and 30. 28 is closer to 30 compared to 20.",
      "number_line": {
        "mode": "number",
        "marker_gaps": {
          "big": 10,
          "small": 5,
          "tiny": 1
        },
        "display": [
          {
            "index": 0,
            "display": "0"
          },
          {
            "index": 10,
            "display": "10"
          },
          {
            "index": 20,
            "display": "20"
          },
          {
            "index": 30,
            "display": "30"
          },
          {
            "index": 40,
            "display": "40"
          },
          {
            "index": 50,
            "display": "50"
          }
          ],
        "answer": {
          "index": 30,
          "title": "Nearest Ten",
          "sub_title": "30"
        }
      }
    },
    {
      "id": 702,
      "question":"Round these numbers to nearest hundreds \\n 641",
      "tips" : "Drag finger to get to nearest hundreds",
      "hint" : "641 lies between 600 and 700. 641 is closer to 600 compred to 700.",
      "number_line": {
        "mode": "number",
         "marker_gaps": {
          "big": 10,
          "small": 5,
          "tiny": 1
        },
        "display": [
          {
            "index": 0,
            "display": "500"
          },
          {
            "index": 10,
            "display": "600"
          },
          {
            "index": 20,
            "display": "700"
          },
          {
            "index": 30,
            "display": "800"
          },
          {
            "index": 40,
            "display": "900"
          },
          {
            "index": 50,
            "display": "1000"
          }
          ],
        "answer": {
          "index": 10,
          "title": "Nearest Hundred",
          "sub_title": "600"
        }
      }
    },
    {
      "id": 703,
      "question":"Find using the number line. \\n 4 + 5",
      "tips" : "Drag finger to get to the sum",
      "hint" : "Start from 4. Since we add 5 to this number so we make 5 jumps up; from 4 to 5, 5 to 6, 6 to 7 and 8 to 9 as shown above. In the fourth jump we reach at 9.",
      "number_line": {
         "marker_gaps": {
          "big": 4,
          "small": 2
        },
        "display": [
          {
            "index": 0,
            "display": "0"
          },
          {
            "index": 4,
            "display": "1"
          },
          {
            "index": 8,
            "display": "2"
          },
          {
            "index": 12,
            "display": "3"
          },
          {
            "index": 16,
            "display": "4"
          },
          {
            "index": 20,
            "display": "5"
          },
          {
            "index": 24,
            "display": "6"
          },
          {
            "index": 28,
            "display": "7"
          },
          {
            "index": 32,
            "display": "8"
          },
          {
            "index": 36,
            "display": "9"
          },
          {
            "index": 40,
            "display": "10"
          },
          {
            "index": 44,
            "display": "11"
          },
          {
            "index": 48,
            "display": "12"
          }
          ],
        "answer": {
          "index": 36,
          "title": "Actual Sum",
          "sub_title": "9"
        }
      }
    },
    {
      "id": 704,
      "question":"Find using the number line. \\n 4 \\times 2",
      "tips" : "Drag finger to get to the product",
      "hint" : "Start from 0, move 4 units up at a time, make such 2 moves. Where do you reach? You will reach 8. So, we say, 4 \\times 2 = 2.",
      "number_line": {
         "marker_gaps": {
          "big": 4,
          "small": 2
        },
        "display": [
          {
            "index": 0,
            "display": "0"
          },
          {
            "index": 4,
            "display": "1"
          },
          {
            "index": 8,
            "display": "2"
          },
          {
            "index": 12,
            "display": "3"
          },
          {
            "index": 16,
            "display": "4"
          },
          {
            "index": 20,
            "display": "5"
          },
          {
            "index": 24,
            "display": "6"
          },
          {
            "index": 28,
            "display": "7"
          },
          {
            "index": 32,
            "display": "8"
          },
          {
            "index": 36,
            "display": "9"
          },
          {
            "index": 40,
            "display": "10"
          },
          {
            "index": 44,
            "display": "11"
          },
          {
            "index": 48,
            "display": "12"
          }
          ],
        "answer": {
          "index": 32,
          "title": "Actual Product",
          "sub_title": "8"
        }
      }
    }
  ]
}
```
### Incorrect attempt behaviour
* Kindly follow percentages exactly for both following scenarios
1. Show correct answer(if hint not provided)

Show the correct answer just like the Estimation animation

2. Show hint (if hint provided)

Show the correct answer just like the Estimation animation and show hint just like the Agility animation for incorrect attempt 


## Question Examples
* `Integers`
```
...

{
      "question":"Find on the number line. \\n -3",
      "tips" : "Drag finger to get to the integer",
      "hint" : "Start from 0, move 3 units down. Where do you reach? You will reach -3.",
      "number_line": {
        "mode": "integer",
        "marker_gaps": {
          "big": 4,
          "small": 2
        },
        "display": [
          {
            "index": 4,
            "display": "-4"
          },
          {
            "index": 12,
            "display": "-2"
          },
          {
            "index": 20,
            "display": "0"
          },
          {
            "index": 28,
            "display": "2"
          },
          {
            "index": 36,
            "display": "4"
          },
          {
            "index": 44,
            "display": "6"
          }
          ],
        "answer": {
          "index": 8,
          "title": "Actual Position",
          "sub_title": "Between -2 and -4"
        }
      }
    },
    {
      "question":"Find the temperatur of Siachin on the number line. \\n 12\\circC below 0\\circC",
      "tips" : "Drag finger to get to the integer",
      "hint" : "12\\circC below 0\\circC in the form of integer is -12. To show -12 on number line, start from 0, move 12 units down. Where do you reach? You will reach -12.",
      "number_line": {
        "mode": "integer",
         "marker_gaps": {
          "big": 10,
          "small": 5,
          "tiny": 1
        },
        "display": [
          {
            "index": 0,
            "display": "-30"
          },
          {
            "index": 10,
            "display": "-20"
          },
          {
            "index": 20,
            "display": "-10"
          },
          {
            "index": 30,
            "display": "0"
          },
          {
            "index": 40,
            "display": "10"
          },
          {
            "index": 50,
            "display": "20"
          }
          ],
        "answer": {
          "index": 18,
          "title": "Correct position",
          "sub_title": "-12"
        }
      }
    }
...

```

* `Fractions`
```
...
{
      "question":"Find the on the number line. \\n \\frac{3}{5}",
      "tips" : "Drag finger to get to the fraction",
      "hint" : "Suppose we want to show \\frac{3}{5} on a number line. Into how many equal parts should the length between 0 and 1 be divided? We divide the length between 0 and 1 into 5 equal parts and show one part as \\frac{1}{5}",
      "number_line": {
        "mode": "fraction",
         "marker_gaps": {
          "big": 10
        },
        "display": [
          {
            "index": 0,
            "display": "0"
          },
          {
            "index": 10,
            "display": "\\frac{1}{5}"
          },
          {
            "index": 40,
            "display": "\\frac{4}{5}"
          },
          {
            "index": 50,
            "display": "\\frac{5}{5}=1"
          }
          ],
        "answer": {
          "index": 30,
          "title": "Correct position",
          "sub_title": "\\frac{3}{5}"
        }
      }
    }
...

```

## Scoring JSON Upload Structure
* User will take `question_input` object in Game Start Page API response.
1. At game level, send `game_attempt_data` object. On each section level, send `section_attempt_data`.
```
{
  "id": 235,
  "game_attempt_data":{
    "displayed": true,
    "time_spent": 130,
    "passed": true,
    "correct_count": 4,
    "star_count": 1,
    "marks":{
      "normal": 9000,
      "remaining_lives": 1250,
      "actual_answer": 250,
      "remaining_time": 450
    }
  },
  "sections": [
    {
      "id": 701,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 22,
        "user_input": "30",
        "passed": true,
        "marks":{
          "normal": 900,
          "actual_answer": 250,
          "remaining_time": 450
        }
      }
    },
    {
      "id": 702,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 13,
        "user_input": "600",
        "passed": false,
        "marks":{
          "normal": 0,
          "actual_answer": 0,
          "remaining_time": 0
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
* Instead of `6.55`, use `+ 6.55`
* Instead of `Estimate the sum of the numbers`, use `Estimate each question`
### Page 2
* Same as Elevate