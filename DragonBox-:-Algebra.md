# Play Store Link
[DragonBox Play Store Link](https://play.google.com/store/apps/details?id=com.wewanttoknow.DragonBoxPlus&hl=en_IN)
# Setup:
## Free(Default)
* Addition and Subtraction: [Video Link](https://photos.app.goo.gl/JGLQWvctu8GomqDQ7) 
* Multiplication and Division: [Video Link](https://photos.app.goo.gl/nryJokMJyzjWBCAAA)
## Linear
> Will same as free mode but all the items in left and right will stay in 1 single row and separated by **+** to give an equation look.
* Addition and Subtraction: [Video Link](https://photos.app.goo.gl/kknakFUVaZkyPWL16) 
* Multiplication and Division: [2nd part of Video Link](https://photos.app.goo.gl/dQXBz1x1Yk4owF2k6)
## Equation
> Will same as linear mode but all the items will have transparent background to give an equation look. Thats it.
* Addition and Subtraction: [Video Link](https://photos.app.goo.gl/CumNhuTwPnhzmNw78) 
* Multiplication and Division: [Video Link](https://photos.app.goo.gl/FGh58PVQhS4WWXFXA)
# JSON Structure
## Items Section
* Every Question JSON will have items section which will act as directory of items and the actual question object will refer to `id`s of each item in this items directory
* [Items section JSON](https://github.com/Shaunakdas/web_ui_math/wiki/DragonBox:-Algebra-Items-JSON-section)
## Hints Section
* some of the questions might have hint. All possible combinations are provided in following link
* [Hint section JSON examples](https://github.com/Shaunakdas/web_ui_math/wiki/DragonBox:-Algebra-Hints)
## Question Section
* Goal of each level is to clear the section where there is a variable to clear all the items on that section except that variable.
* JSON examples :
### Addition Examples
1. Null Samples 
![Null Samples](https://s2.gifyu.com/images/Screen-Shot-2019-04-14-at-10.17.50-AM.png)
```
{
  "question" : {
    "mode": "addition",
    "steps": 3,
    "sections":{
      "left":{
        "items": [1,1,1,100]
      },
      "right":{
        "items": [10]
      }
    }
  }
}

```
2. Negative Samples
![Negative Samples](https://s2.gifyu.com/images/Screen-Shot-2019-04-14-at-10.18.13-AM.png)
```

{
  "question" : {
    "mode": "addition",
    "steps": 4,
    "sections":{
      "left":{
        "items": [4]
      },
      "right":{
        "items": [100,8,9,208,209]
      }
    }
  }
}
```

3. Bottom First Example
![Bottom First Example](https://s2.gifyu.com/images/Screen-Shot-2019-04-14-at-10.21.02-AM.png)
```
{
  "question" : {
    "mode": "addition",
    "steps": 3,
    "sections":{
      "left":{
        "items": [2,100]
      },
      "right":{
        "items": [12]
      },
      "bottom":{
        "items" : [3]
      }
    }
  }
}
```
4. Text constants
![Text constants](https://s2.gifyu.com/images/Screen-Shot-2019-04-14-at-10.22.02-AM.png)
```
{
  "question" : {
    "mode": "addition",
    "steps": 3,
    "sections":{
      "left":{
        "items": [100,200]
      },
      "right":{
        "items": [12]
      },
      "bottom":{
        "items" : [201]
      }
    }
  }
}
```
5. x variable
![x variable](https://s2.gifyu.com/images/Screen-Shot-2019-04-14-at-10.34.25-AM.png)
```
{
  "question" : {
    "mode": "addition",
    "steps": 5,
    "sections":{
      "left":{
        "items": [8,200,201]
      },
      "right":{
        "items": [102,12]
      },
      "bottom":{
        "tap": true,
        "items" : [12]
      }
    }
  }
}
```
### Multiplication Examples
1. Division
![Division Example](https://s2.gifyu.com/images/Screen-Shot-2019-04-14-at-11.01.40-AM.png)
```
{
  "question" : {
    "mode": "fraction",
    "steps": 3,
    "sections":{
      "left":{
        "items": [207,100],
        "fractions": [
            {
              "upper" : [10],
              "lower" : [11]
            }
          ]
      },
      "right":{
        "items": [3]
      }
    }
  }
}
```
2. Product
![Product Example](https://s2.gifyu.com/images/Screen-Shot-2019-04-14-at-11.02.58-AM.png)
```
{
  "question" : {
    "mode": "fraction",
    "steps": 1,
    "sections":{
      "left":{
        "fractions": [
            {
              "upper" : [100,206],
              "lower" : []
            }
          ]
      },
      "right":{
        "items": [4]
      }
    }
  }
}
```
3. Complex Fraction
![Complex Fractions Example](https://s2.gifyu.com/images/Screen-Shot-2019-04-14-at-11.04.45-AM.png)
```
{
  "question" : {
    "mode": "fraction",
    "steps": 8,
    "sections":{
      "left":{
        "items": [100],
        "fractions": [
            {
              "upper" : [205,213],
              "lower" : [213]
            },
            {
              "upper" : [210,212,204],
              "lower" : [212,210]
            }
          ]
      },
      "right":{
        "items": [6]
      }
    }
  }
}
```
## Setup Examples
3. Linear Setup
![Linear setup Example](https://s2.gifyu.com/images/Screen-Shot-2019-04-16-at-6.33.30-AM.png)
```
{
  "question" : {
    "mode": "addition",
    "setup": "linear",
    "steps": 8,
    "sections":{
      "left":{
        "items": [10,102,218]
      },
      "right":{
        "items": [202]
      }
      "bottom":{
        "items": [204,218]
      }
    }
  }
}
```

3. Equation Setup
![Equation setup Example](https://s2.gifyu.com/images/Screen-Shot-2019-04-16-at-6.46.35-AM.png)
```
{
  "question" : {
    "mode": "addition",
    "setup": "equation",
    "steps": 8,
    "sections":{
      "left":{
        "items": [205]
      },
      "right":{
        "items": [211,100,10]
      }
      "bottom":{
        "items": [11,210]
      }
    }
  }
}
```
# Tasks
## Animation
1. Draw UI Background
2. Add items to left, right and lower with the help of Input JSON
3. Draw Hint
4. After all other items are removed from section containing `variable`(block item), clearing animation will be drawn.
5. useless tags will be provided to useless item
6. Setting every item in one row for linear mode
7. Transparent items for equation mode.
### Addition
1. Tap Zero : User can tap on `zero` item and it will vanish
2. Drop on negative : User can drag positive item on top of its negative counterpart. Positive fish can be dropped on negative fish
3. Add card from Deck : Cards can be added from bottom deck to any side, after that it has to be added to other side also.
4. Tap Deck Card : Cards in bottom deck can be tapped to become its negative counterpart
### Fraction
5. Divide by itself : Denominator can divide numerator if it is of same value. [Video Link](https://photos.app.goo.gl/q8VKhEnhmUFbc7oYA)
6. Multiple/Divide from deck : Cards from deck can be dragged to get into denominator of a fraction or dragged into being multiplied with a numerator [Division Link](https://photos.app.goo.gl/aXHVPr5cy6yQeddn9) & [Multiplication Link](https://photos.app.goo.gl/qoKuVTL7sWYMiTte8)
7. Multiply with 1 : Card of value 1 dot of dice can be dragged into another item


## Buttons
1. Single Step back
2. Reset to beginning

## Milestones
### Milestone #1 Design Phase
1. Draw UI: Background, All item designs based on JSON List
### Milestone #2 Item JSON Parsing and screen setup
#### UI Tasks:-
1. Add items to left, right and lower with the help of Input JSON
2. Tap Zero : User can tap on `zero` item and it will vanish
3. After all other items are removed from section containing `variable`(block item), clearing animation will be drawn.
4. useless tags will be provided to useless item
### Milestone #3 Free setup, Addition & Subtraction Mode
* [Video Link](https://photos.app.goo.gl/JGLQWvctu8GomqDQ7) 
1. Hint for Addition and subtraction mode
2. Drop on negative : User can drag positive item on top of its negative counterpart. Positive fish can be dropped on negative fish
3. Add card from Deck : Cards can be added from bottom deck to any side, after that it has to be added to other side also.
4. Tap Deck Card : Cards in bottom deck can be tapped to become its negative counterpart
### Milestone #4 Free setup, Multiplication and Division mode
* Multiplication and Division: [Video Link](https://photos.app.goo.gl/nryJokMJyzjWBCAAA)
1. Hint for Multiplication and Division
2. Divide by itself : Denominator can divide numerator if it is of same value. [Video Link](https://photos.app.goo.gl/q8VKhEnhmUFbc7oYA)
3. Multiple/Divide from deck : Cards from deck can be dragged to get into denominator of a fraction or dragged into being multiplied with a numerator [Division Link](https://photos.app.goo.gl/aXHVPr5cy6yQeddn9) & [Multiplication Link](https://photos.app.goo.gl/qoKuVTL7sWYMiTte8)
4. Multiply with 1 : Card of value 1 dot of dice can be dragged into another item
### Milestone #5 Complete product
1. All 3 Setups : Free,Linear and Equation
2. All 4 modes : Addition, Subtraction, Multiplication and Division
#### Buttons
3. Single Step back
4. Reset to beginning
#### Box alternatives
1. Pencil Box
2. Pencil Pouch
3. Makeup bag/Purse
4. Tiffin Box
5. Bag/Polyethene -> vegetables/Fruits
6. School Bag
7. Trolley Bag
8. Sweet Box
## Score Algorithm
```
{
            "limiter": {
                "time": {
                    "per_question": null,
                    "per_game": null
                },
                "options": null,
                "questions": 3,
                "lives": null
            },
            "marks": {
                "normal": {
                    "attempt": null,
                    "time": null
                },
                "speedy": {
                    "time_limit": null,
                    "max_marks": null
                },
                "complete_set": null,
                "remaining_lives": null,
                "actual_answer": null,
                "consistency_bonus": null,
                "remaining_time": null,
                "alone_box": 1200,
                "minimum_steps": 1800,
                "minimum_cards": 1500
            },
            "end_screen": {
                "star_thresholds": {
                    "two_star": 8100,
                    "three_star": 10000
                },
                "display": {
                    "reports": {
                        "accuracy": false,
                        "content": true
                    },
                    "remaining_lives": false,
                    "speedy_answers": false,
                    "perfect_sets": false,
                    "longest_streaks": false,
                    "accurate_answer": false,
                    "errors": false,
                    "remaining_time": false
                }
            }
        }
    }
```
* You can see, only following fields are relevant:-
1. `limiter.questions` (=3) : That means user has to correctly answer 3 section to clear game
2. `marks` : ![Dragonbox Marks](https://i.ibb.co/zGJycpw/Screen-Shot-2019-07-23-at-5-12-03-AM.png)
```
"marks":{
	      "alone_box": 1200,
	      "minimum_steps": 1800,
	      "minimum_cards": 0
        }
```
3. `star_thresholds` : They have same meaning as other games
```
"star_thresholds": {
                    "two_star": 8100,
                    "three_star": 10000
                }
```
4. `end_screen.display.reports.content` : (=true)
You will show following items in content report for each section with corresponding games.
![Dragonbox Marks](https://i.ibb.co/zGJycpw/Screen-Shot-2019-07-23-at-5-12-03-AM.png)
## Attempt Score Structure
* In `section_attempt_data`, `tap_count` is the number of steps user took to finish the game.
```
{
  "game_id": 340,
  "game_attempt_data":{
    "displayed": true,
    "time_spent": 46,
    "passed": true,
    "correct_count": 3,
    "star_count": 2,
    "marks":{
      "alone_box": 3600,
      "minimum_steps": 1800,
      "minimum_cards": 3000
    }
  },
  "sections": [
    {
      "id": 960,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 15,
        "passed": true,
    	"tap_count": 4,
        "marks":{
	      "alone_box": 1200,
	      "minimum_steps": 1800,
	      "minimum_cards": 0
        }
      }
    },
    {
      "id": 961,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 11,
        "passed": true,
    	"tap_count": 8,
        "marks":{
	      "alone_box": 1200,
	      "minimum_steps": 0,
	      "minimum_cards": 1500
        }
      }
    },
    {
      "id": 962,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 11,
        "passed": false,
    	"tap_count": 3,
        "marks":{
	      "alone_box": 0,
	      "minimum_steps": 0,
	      "minimum_cards": 0
        }
      }
    },
    {
      "id": 963,
      "section_attempt_data":{
        "displayed": true,
        "time_spent": 11,
        "passed": true,
    	"tap_count": 3,
        "marks":{
	      "alone_box": 1200,
	      "minimum_steps": 1800,
	      "minimum_cards": 1500
        }
      }
    }
  ]
}
```
* It has 3 new types of marks:
![Dragonbox Marks](https://i.ibb.co/zGJycpw/Screen-Shot-2019-07-23-at-5-12-03-AM.png)
these corresponds to 
```
"alone_box": 1200,
"minimum_steps": 1800,
"minimum_cards": 1500
```