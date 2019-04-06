## Chapters
### Knowing your numbers (CBSE)
#### Highest and smallest numbers
#### Roman Numerals
### Playing with numbers
#### HCF, LCM
#### Prime Factorization
#### Adding mixed fractions
#### Place Value Table
### Algebraic Expressions
#### Factors of term
#### Coefficients
#### Addition and subtraction of algebraic expressions
### Exponents and Powers
#### Exponents
#### Laws of Exponents
#### Decimal Number system
#### Percentage
## Input Fields :
* `time` : _(seconds)_ `total` -> Total time allotted for this game.
* `question` : Question Text that user sees before attempting.
* `answer` : Answer whether it is `true`(Valid) or `false`(Error).
* `correct_count` : Total number of questions that user has to answer correctly to get the boat to the other end. So ship movement on each correct question will be `ScreenWidth/correct_count`. 
> Example : If user will clear a level when total correct attempts - total incorrect attempts = correct_count. If correct_count is 4, user can attempt 4 questions correctly to clear the level or attempt 1 incorrectly and 5 correctly to clear it(5-4=1)
### `hint object`
* Hint Object is only used if the user attempts incorrectly.
* `hint.question` : (Optional) Question Text that user sees after attempting
* `hint.solution` : (Optional) Solution Text that user sees 
### `hint Json object examples`
#### Both `hint.question` and `hint.solution` is present
```
   {
      "question":"2200 divided by 11 = 200",
      "answer": true,
      "hint":{
        "question": "2200 divided by 11 = \\vborder\\bg[07c] 200",
        "solution": "\\frac{2200}{11}=\\frac{200*11}{11}=\\vborder\\bg[07c] 200"
        }
    }
```
* So this screen will be shown after the user attempts incorrectly. Top content is `hint.question` and below content is `hint.solution`
![Hint Sample](https://i.ibb.co/zrNHwg3/Screen-Shot-2019-04-06-at-5-29-09-PM.png)
#### Only `hint.solution` is present
* So last screen will be shown after the user attempts incorrectly. Top content is `question` and below content is `hint.solution`
#### Only `hint.question` is present
```
   {
      "question":"2200 divided by 11 = 200",
      "answer": true,
      "hint":{
        "question": "2200 divided by 11 = \\vborder\\bg[07c] 200"
        }
    }
```
* So this screen will be shown after the user attempts incorrectly. This content is `hint.question`
![Incorrect Answer](https://i.ibb.co/gdQD8cV/Screen-Shot-2019-04-06-at-5-35-21-PM.png)
### Complete Question JSON object Examples
```
{
  "title":"Diction",
  "correct_count":4,
  "time":{
    "total" : 120
  },
  "sections": [
    {
      "question":"3300 divided by 11 = 30",
      "answer": false,
      "hint":{
        "question": "3300 divided by 11 = \\vborder\\bg[07c] 30",
        "solution": "\\frac{3300}{11}=\\frac{300*11}{11}=\\vborder\\bg[07c] 300"
        }
    },
    {
      "question":"2200 divided by 11 = 200",
      "answer": true,
      "hint":{
        "question": "2200 divided by 11 = \\vborder\\bg[07c] 200",
        "solution": "\\frac{2200}{11}=\\frac{200*11}{11}=\\vborder\\bg[07c] 200"
        }
    },
    {
      "question":"8800 divided by 11 = 80",
      "answer": true,
      "hint":{
        "solution": "\\frac{8800}{11}=\\frac{800*11}{11}=\\vborder\\bg[07c] 800"
        }
    },
    {
      "question":"495 divided by 11 = 46",
      "answer": false
    },
    {
      "question":"253 divided by 11 = 24",
      "answer": true,
      "hint":{
        "question": "253 divided by 11 = \\vborder\\bg[07c] 23"
        }
    }
  ]
}
```