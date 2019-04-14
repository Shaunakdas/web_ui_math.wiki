# Play Store Link
[DragonBox Play Store Link](https://play.google.com/store/apps/details?id=com.wewanttoknow.DragonBoxPlus&hl=en_IN)
# Modes:
* Addition and Subtraction: [Video Link](https://photos.app.goo.gl/JGLQWvctu8GomqDQ7) 
* Multiplication and Division: [Video Link](https://photos.app.goo.gl/nryJokMJyzjWBCAAA)
# JSON Structure
## Items Section
* Every Question JSON will have items section which will act as directory of items and the actual question object will refer to `id`s of each item in this items directory
* [Items section JSON](https://github.com/Shaunakdas/web_ui_math/wiki/DragonBox:-Algebra-Items-JSON-section)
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
    "steps": 4,
    "sections":{
      "left":{
        "items": [1,2,3]
      },
      "right":{
        "items": [3,5,11]
      },
      "bottom":{
        "tap": true,
        "items" : [4,6]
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
        "items": [1,2,3]
      },
      "right":{
        "items": [3,5,11]
      },
      "bottom":{
        "tap": true,
        "items" : [4,6]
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
    "steps": 4,
    "sections":{
      "left":{
        "items": [1,2,3]
      },
      "right":{
        "items": [3,5,11]
      },
      "bottom":{
        "tap": true,
        "items" : [4,6]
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
    "steps": 4,
    "sections":{
      "left":{
        "items": [1,2,3]
      },
      "right":{
        "items": [3,5,11]
      },
      "bottom":{
        "tap": true,
        "items" : [4,6]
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
    "steps": 4,
    "sections":{
      "left":{
        "items": [1,2,3]
      },
      "right":{
        "items": [3,5,11]
      },
      "bottom":{
        "tap": true,
        "items" : [4,6]
      }
    }
  }
}
```
### Multiplication Examples
1. Product
```
{
  "question" : {
    "mode": "fraction",
    "steps": 4,
    "sections":{
      "left":{
        "items": [1,2,3],
        "fractions": [
            {
              "upper" : [1,2],
              "lower" : [3]
            }
          ]
      },
      "right":{
        "items": [3,5,11]
      },
      "bottom":{
        "tap": true,
        "hint": true,
        "items" : [4,6]
      }
    }
  }
}
```