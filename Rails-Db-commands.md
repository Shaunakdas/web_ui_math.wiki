```
rails generate model Standard name:string slug:string sequence:integer
rails generate model Subject name:string slug:string
rails generate model Stream name:string slug:string sequence:integer subject:references
rails generate model Chapter name:string slug:string seq_stream:integer seq_standard:integer subject:references stream:references 
rails generate model Topic name:string slug:string sequence:integer chapter:references
rails generate model SubTopic name:string slug:string sequence:integer topic:references
rails generate model GameType name:string slug:string image_url:string
rails generate model Game name:string slug:string sequence:integer image_url:string acad_entity:references{polymorphic}:index game_type:references

// * Adding self references
rails generate model Question display:string hint:string tip:string solution:string mode:string parent_question:references
// * Adding self references
rails generate model GameQuestion difficulty:integer time_alloted:integer question:references game:references parent_question:references

rails generate model Option upper:string lower:string hint:string display:string value:string type:string after_attempt:string sequence:integer correct:bool
rails generate model GameOption option:references question:references

rails generate model User first_name:string last_name:string email:string encrypted_password:string reset_password_token:string reset_password_sent_at:date sign_in_count:integer current_sign_in_at:date last_sign_in_at:date current_sign_in_ip:string last_sign_in_ip:string remember_created_at:date confirmation_token:string confirmed_at:date confirmation_sent_at:date
rails generate model UserPhoneNumber number:string user:references

rails generate model GameSession start:date finish:date game:references user:references
rails generate model SessionScore value:decimal time_taken:decimal correct_count:integer incorrect_count:integer seen:boolean passed:boolean failed:boolean game_session:references game:references

rails generate model GameQuestionAttempt time:integer passed:bool attempted:bool game_question:references game_session:references
rails generate model GameOptionAttempt is_attempted:bool is_attempted_correctly:bool user_input:string time_spent:integer game_option:references game_question_attempt:references

rails generate model AcadProfile acad_entity:references{polymorphic}:index user:references
rails generate model AcadStanding acad_entity:references{polymorphic}:index user:references

rails generate model RankName slug:string sequence:integer display_text:string explainer:string 

rails generate model Benefit slug:string title:string explainer:string sequence:integer image_url:string 

rails generate model AuthToken number:string auth_token:string otp:integer device_id:string user:references user_phone_number:references

rails generate model AcadEntityScore average_value:decimal max_value:decimal last_value:decimal time_spent:decimal passed_count:integer failed_count:integer seen_count:integer percentile:decimal acad_entity:references{polymorphic}:index session_score:references

rails generate model Region name:string slug:string display_text:string region_type:string parent_region:references
//Remove "foreign_key true"from migration file, t.references :parent_region
//Add to region.rb 
has_many :sub_regions, class_name: “Region”, foreign_key: “parent_region_id”
belongs_to :parent_region, class_name: “Region”

rails generate model UserRegion registration_date:date user:references region:references
rails generate model RegionPercentileScore percentile_count:integer score:decimal acad_entity:references{polymorphic}:index region:references
//Index name is way too long. Add to migration file
t.references :acad_entity, polymorphic: true, index: {:name => "index_region_percentile_scores_on_acad_entity"} 

rails g model AttemptData attempt_item:references{polymorphic} displayed:boolean time_spent:integer passed:boolean tap_count:integer user_input:string correct_count:integer star_count:integer normal_marks:integer speedy_marks:integer complete_set_marks:integer actual_answer_marks:integer consistency_marks:integer remaining_time_marks:integer remaining_lives_marks:integer

```
* Adding self references
```
//Remove "foreign_key true"from migration file, t.references :parent_region
//Add to region.rb 
has_many :sub_regions, class_name: “Region”, foreign_key: “parent_region_id”
belongs_to :parent_region, class_name: “Region”
```

## DB Changes to existing database
```
rails generate model PracticeType name:string slug:string image_url:string

rails g migration AddAcadEntityToGameHolder acad_entity:references{polymorphic}:index

// * Adding self references
rails generate model Question display:string hint:string tip:string solution:string mode:string parent_question:references title:string
// * Adding self references
rails generate model GameQuestion difficulty:integer time_alloted:integer question:references game_holder:references parent_question:references

rails generate model Option upper:string lower:string hint:string display:string value:string type:string after_attempt:string sequence:integer correct:boolean title:string
rails generate model GameOption option:references game_question:references

rails generate model GameQuestionAttempt time_attempt:integer passed:boolean attempted:boolean game_question:references game_session:references
rails generate model GameOptionAttempt is_attempted:boolean is_attempted_correctly:boolean user_input:string time_attempt:integer game_option:references game_question_attempt:references

rails generate model AcadStanding acad_entity:references{polymorphic}:index user:references

```

```
rails g migration AddTitleToOption title:string
rails g migration AddTitleToQuestion title:string

```

```
rails g model ScoreStructure game_holder:references limiter_time_question:integer limiter_time_game:integer limiter_option:integer limiter_question:integer limiter_lives:integer marks_normal_attempt:integer marks_normal_time:integer marks_speedy_time_limit:integer marks_speedy_max:integer marks_complete_set:integer marks_remaining_lives:integer marks_actual_answer:integer marks_consistency_bonus:integer marks_remaining_time:integer star_threshold_2:integer star_threshold_3:integer display_report_accuracy:boolean display_report_content:boolean display_remaining_lives:boolean display_speedy_answer:boolean display_perfect_set:boolean display_longest_streak:boolean display_accurate_answer:boolean display_errors:boolean display_remaining_time:boolean

```

```
//Steps in which question should be solved
rails g migration AddStepsToQuestion steps:int setup:string
// Left, right and bottom
rails g migration AddPositionToQuestion position:int
// Reference Id to match with options list
rails g migration AddReferenceIdToOption reference_id:int positive:bool
// OptionType
rails g model OptionType title:string slug:string
// Fraction might have child options. Position indicates numerator, denominator, etc. OptionType to differentiate between fraction, DragonItem
rails g migration AddParentOptionToGameOption parent_option:references position:int option_type:references
```

```
// Hint
rails g model Hint value_type:string acad_entity:references{polymorphic}:index
// HintContent
rails g model HintContent display:string location:integer hint:references
```
```
rails g migration AddDragonBoxToScoreStructure marks_alone_box:integer marks_minimum_steps:integer marks_minimum_cards:integer 
rails g migration AddDragonBoxToAttemptScore alone_box_marks:integer minimum_steps_marks:integer minimum_cards_marks:integer 
```
```
rails g migration AddDifficultyIndexToGameQuestion difficulty_index:integer
rails g migration AddDifficultyIndexToGameSession end_difficulty_index:integer next_difficulty_index:integer
```
```
rails g migration AddStatusToGameOption delete_status:integer
rails g migration AddStatusToGameOption delete_status:integer
```

```
rails g model Weapon name:string slug:string:uniq
rails g model Character name:string slug:string:uniq 
rails g model CharacterDiscussion name:string slug:string:uniq description:string

rails g model CharacterDialog character_discussion:references character:references left_weapon:references left_weapon_colour:string right_weapon:references right_weapon_colour:string count:integer position:integer animation:integer repeat_mode:integer sequence:integer

# Sheet
rails g model GameLevel name:string slug:string:uniq game_holder:references practice_mode:integer nature_effect:integer sequence:integer intro_discussion:references success_discussion:references fail_discussion:references standard_sequence:integer

# Sheet
rails g model VictoryCard name:string slug:string:uniq acad_entity:references{polymorphic}:index title:string description:string max_count:integer sequence:integer 

# Sheet
rails g model GameLevelVictoryCard game_level:references victory_card:references current_count:integer

rails g model UserVictoryCard user:references victory_card:references current_count:integer

rails g migration AddGameLevelToGameSession game_level:references


```

```
1. Add practice_game_levels in topic.rb and chapter.rb
2. v2 folder -> in controller
3. LevelMapSerializer -> Copy of Homepage serilaizer. Add reference to v2/standards_controller above.
4. ChapterLevelSerializer -> Copy of Chapter Serializer.  Add practice_game_levels above.
Test: Hit API v2 homepage API and compare with v1 homepage

1. Add Method level_details in gameholder_controller with API "/api/v1/game/:id/level_details"
2. GameLevelDetailsSerializer copy of GameHolderDetailSerializer with all attribute as object.game_holder.attribute.
Test: Hit "/api/v1/game/:id/level_details" and compare with "/api/v1/game/:id/details"

1. Add Default Values in seed file for 
- Weapon
- Character
- CharacterDiscussion
- CharacterDialog
- GameHolder
- Game
- GameLevel
- VictoryCard
- Question
- Option
2. Putting Sample Values as default in all level details serialiser fields
Test: Hit "/api/v1/game/:id/level_details" and see all sample values

Sheet #1 : Game Levels
1. Add Sheet in BaseWorkingRule file to create Game Level wrt Game Holder
2. Add db seed file to parse above sheet and create GameLevels
4. Add db seed file to parse above sheet and create Game

Sheet #2 : Victory Card -> Acad Entities
1. Add Sheet in BaseWorkingRule file to create Victory Cards
2. Add Sheet in BaseWorkingRule file to map Victory Cards to Game Levels
3. Add db seed file to parse above sheet and create Victory Cards
4. Add db seed file to parse above sheet and map victory cards to game levels

Sheet #3 : Character Discussion -> Character dialogs -> Game Level
5. Add Sheet in BaseWorkingRule file to create Dialogs 
6. Add db seed file to parse above sheet and map dialogs to game levels
7. Add Sheet in BaseWorkingRule file to tag question to game level
5. 
```

`=LOWER(C116)&"-ques-"&CHAR(RANDBETWEEN(97,122))&CHAR(RANDBETWEEN(97,122))&CHAR(RANDBETWEEN(97,122))&CHAR(RANDBETWEEN(97,122))&CHAR(RANDBETWEEN(97,122))&CHAR(RANDBETWEEN(97,122))`
```
rails g migration AddCodeToQuestion code:string:uniq

```

Daily Quiz
```
rails g model quiz_holder title:string question_type:string sequence:integer standard:references day_serial:integer
```

```
rails g model external_quiz_source title:string quiz_type:string grade:string accuracy:integer plays:integer subject:string image_url:string s3_image_url:string source_url:string 
rails g model external_question question:string time:integer image_url:string s3_image_url:string audio_url:string s3_audio_url:string options:string correct_option:integer answer_url:string s3_answer_url:string external_quiz_source:references
```