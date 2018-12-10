# Summary
Templates allow writers to put dynamic text into their text.  
They can:
  * Surface the story state
  * Provide random text for repeatedly visited fragments
  * Surface story config settings like character names

# Available Templates

**rnd**: pick a random option from the provided ones
  * _Code_: `Joe {rnd|jumped|kicked}.`  
  * _Rendered_: 
    * Joe kicked.  
    * Joe jumped.  

**ifStateCondition**: display certain text if a state condition is true, fallback text if not.
  * _Code_: `Joe {ifStateCondition|happiness gte 4|smiled|frowned}.`
  * _Rendered_:  
    * Joe smiled.
    * Joe frowned.  

**name**: displays the name of the character. (requires name set in "properties" in character section of scene-config)
  * _Code_: `"Hey!" {name|antagonist} yelled.`
  * _Rendered_: "Hey!" Tracie yelled.  

**nickname**: displays the nickname of the character. (requires nickname set in "properties" in character section of scene-config)
  * _Code_: `"Hey, {nickname|antagonist}."`
  * _Rendered_: "Hey, T."  

**charTrait**: displays the value of a character trait, or a fallback.
  * _Code_: `Zanita loved to eat {charTrait|antagonist|favFood|food, in general}.`
  * _Rendered_: 
    * Zanita loved to eat carnitas.
    * Zanita loved to eat food, in general.  

**ifCharTraitIs**: displays text if a character trait has a certain value, or a fallback.
  * _Code_: `Zanita {ifCharTraitIs|antagonist|boldness gt 5|hollered|whispered}.`
  * _Rendered_:
    * Zanita hollered.
    * Zanita whispered.  

# Templates Nest
You can also nest templates inside each other to do additional state checks, etc. Just put parentheses around them!  

**Example**:  
`{ifState|firstLectureFinished|true|({ifState|firstLectureSuccess|true|You played it and didn't lose your cool! Awesome!|You played it and lost your cool! Oh no!})|First lecture hasn't been played yet!}
`  
  * _If firstLectureFinished is true and firstLectureSuccess is true_: You played it and didn't lose your cool! Awesome!  
  * _If firstLectureFinished is true and firstLectureSuccess is false_: You played it and lost your cool! Oh no!  
  * _If firstLectureFinished is false_: First lecture hasn't been played yet!  

# What Can I Template?
  * **Scene config**:
    * fallbackText
    * introText
    * descriptionText
    * wishlist items
  * **Scene content**:
    * content
    * choiceLabel

# Writing Your Own
New Templates can be written by adding them as properties to the templates variable in the beginning of `\js\StoryAssembler\js\Templates.js`  
In general these are just writing hooks to surface what's put into the characters array in the scene config file. Once you have the pattern down, it's fairly easy to add character-specific traits and surface those in the text!