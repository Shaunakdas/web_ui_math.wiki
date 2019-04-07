## Chapters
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
### Complete Question JSON object Examples
```
{
  "title":"Inversion",
  "pair_count":20,
  "entry_sequence":[3,3,8,1,1,1,1,1,1],
  "time":{
    "total" : 120
  },
  "question": "Match the mixed fraction with simple fraction",
  "pairs": [
    {
      "options":[ "2\\frac{1}{3}", "\\frac{7}{3}"],
      "hint":"2\\frac{1}{3}=\\frac{3*2 +1}{3}=\\frac{7}{3}"
    },
    {
      "options":[ "2\\frac{2}{3}", "\\frac{8}{3}"],
      "hint":"2\\frac{2}{3}=\\frac{3*2 +2}{3}=\\frac{8}{3}"
    },
    {
      "options":[ "3\\frac{1}{3}", "\\frac{10}{3}"],
      "hint":"3\\frac{1}{3}=\\frac{3*3 +1}{3}=\\frac{10}{3}"
    },
    {
      "options":[ "2\\frac{1}{4}", "\\frac{9}{4}"],
      "hint":"2\\frac{1}{4}=\\frac{4*2 +1}{3}=\\frac{9}{4}"
    },
    {
      "options":[ "2\\frac{3}{4}", "\\frac{11}{4}"],
      "hint":"2\\frac{3}{4}=\\frac{4*2 +3}{4}=\\frac{11}{4}"
    },
    {
      "options":[ "3\\frac{1}{4}", "\\frac{13}{4}"],
      "hint":"3\\frac{1}{4}=\\frac{4*3 +1}{4}=\\frac{13}{4}"
    },
    {
      "options":[ "2\\frac{1}{5}", "\\frac{7}{5}"],
      "hint":"2\\frac{1}{5}=\\frac{5*2 +1}{5}=\\frac{7}{5}"
    },
    {
      "options":[ "3\\frac{1}{5}", "\\frac{16}{5}"],
      "hint":"3\\frac{1}{5}=\\frac{3*5 +1}{5}=\\frac{16}{5}"
    },
    {
      "options":[ "2\\frac{3}{5}", "\\frac{13}{5}"],
      "hint":"2\\frac{3}{5}=\\frac{5*2 +3}{5}=\\frac{13}{5}"
    },
    {
      "options":[ "3\\frac{3}{5}", "\\frac{18}{5}"],
      "hint":"3\\frac{3}{5}=\\frac{3*3 +3}{5}=\\frac{18}{5}"
    },
    {
      "options":[ "5\\frac{3}{5}", "\\frac{28}{5}"],
      "hint":"5\\frac{3}{5}=\\frac{5*5 +3}{5}=\\frac{28}{5}"
    },
    {
      "options":[ "8\\frac{3}{5}", "\\frac{43}{5}"],
      "hint":"2\\frac{1}{3}=\\frac{3*2 +1}{3}=\\frac{7}{3}"
    },
    {
      "options":[ "2\\frac{1}{7}", "\\frac{15}{7}"],
      "hint":"2\\frac{1}{7}=\\frac{7*2 +1}{7}=\\frac{15}{7}"
    },
    {
      "options":[ "3\\frac{1}{7}", "\\frac{22}{7}"],
      "hint":"3\\frac{1}{7}=\\frac{3*7 +1}{7}=\\frac{22}{7}"
    },
    {
      "options":[ "2\\frac{3}{7}", "\\frac{17}{7}"],
      "hint":"2\\frac{3}{7}=\\frac{7*2 +3}{7}=\\frac{17}{7}"
    },
    {
      "options":[ "3\\frac{3}{7}", "\\frac{24}{7}"],
      "hint":"3\\frac{3}{7}=\\frac{3*3 +3}{7}=\\frac{18}{7}"
    },
    {
      "options":[ "5\\frac{3}{7}", "\\frac{38}{7}"],
      "hint":"5\\frac{3}{7}=\\frac{5*7 +3}{7}=\\frac{38}{7}"
    },
    {
      "options":[ "8\\frac{3}{7}", "\\frac{58}{7}"],
      "hint":"2\\frac{1}{7}=\\frac{7*2 +1}{7}=\\frac{58}{7}"
    },
    {
      "options":[ "20\\frac{1}{3}", "\\frac{61}{3}"],
      "hint":"20\\frac{1}{3}=\\frac{3*20 +1}{3}=\\frac{61}{3}"
    },
    {
      "options":[ "20\\frac{1}{4}", "\\frac{81}{4}"]
    }
  ]
}
```