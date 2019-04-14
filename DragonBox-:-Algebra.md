# Play Store Link
[DragonBox Play Store Link](https://play.google.com/store/apps/details?id=com.wewanttoknow.DragonBoxPlus&hl=en_IN)
# Modes:
* Addition and Subtraction: [Video Link](https://photos.app.goo.gl/JGLQWvctu8GomqDQ7) 
* Multiplication and Division: [Video Link](https://photos.app.goo.gl/nryJokMJyzjWBCAAA)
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
    "mode": "fraction",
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
    "mode": "fraction",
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
# Tasks
## Animation
1. Draw Initial UI with the help of Input JSON
2. Draw Hint
3. After all other items are removed from section containing `variable`(block item), clearing animation will be drawn.
4. useless tags will be provided to useless item 
## Interaction
### Addition
1. Tap Zero : User can tap on `zero` item and it will vanish
2. Drop on negative : User can drag positive item on top of its negative counterpart. Positive fish can be dropped on negative fish
3. Add card from Deck : Cards can be added from bottom deck to any side, after that it has to be added to other side also.
4. Tap Deck Card : Cards in bottom deck can be tapped to become its negative counterpart
### Fraction
5. Division : Cards from deck can be dragged to get into denominator of a fraction or dragged into being multiplied with a numerator
6. Multiply with 1 : Card of value 1 dot of dice can be dragged into another item
## Buttons
1. Single Step back
2. Reset to beginning