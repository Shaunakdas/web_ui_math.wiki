## scene_tool
* Basic Math components and their methods

## ui_math
* Math Chapters

## screenplays[TODO]
### Standardwise folders
* Example: `standard_6/`
#### Chapterwise Files
* Example: `chapter_1.html`
* Contains all working rules for that chapter
```
//Code matches to Working Rule slug
<body code='working-rule-for-comparing-multiple-numbers'>
  //First p has the question text
  <p type='comprehension' align='vertical'>
    <line type='text' locationType='top'> Compare following numbers \n 250105, 2496, 255006 </line>
  </p>
  //Later p has all question steps
  <p type='question_step' align='vertical' correctType='single_correct'>
    <line type='text' locationType='top'>Write number of digits in each number</line>
    //Post Submit Text shows after Question Step is finished.
    <line type='post_submit_text'>We know that number with least amount of digits is the smallest</line>
      <line type='table'>
	<trow>
	  <tcell type='text'>250105</tcell>
	  <tcell type='drop_zone' answer='6'></tcell>
	</trow>
      </line>
  </p>
  <p>
    ..
  </p>
</body>
```
### scripts
#### Base_WorkingRule.xlsx
* Base file on whose script will add/modify working rules
#### excel_export.rb
* TODO
1. Script to take `./screenplays/standard_i/chapter_j.html` 
2. Concat all the htmls of screenplays and make a list of all screenplays.Make a array of body tags with their index in list.
3. Then match code of each body with slug of working rule in `Base_WorkingRule.xlsx` 
4. Minify the body block 
5. populate question text with that body block.
## exports
### Excel file for Rails seed
* `WorkingRule_DDMmm_<serial>.xlsx` has game screenplays exported from `screenplays` folder
* Used from Rails repo as super module

