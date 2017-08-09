Basic values:
```
STRING = a text
ID = a special STRING that only allows lower case letters from a-z, digits 0-9 and underscores _
INT = a whole number (1,2,3,-5,0,...)
NUMBER = any number (0.0,1.5,-3,...)
FORMULA = a value that's computed live, can contain parameters, allows basic operators: +, -, *, /, ()
anything not in caps = a literal, type it one by one
[ something, ... ] means this is a list and can have multiple 'something' elements
```

The root element is `races [ RACE, ... ]`

A Race it consists of:
```
  id: ID # has to be unique across the config
  name: STRING
  description: STRING
  requiredLevel: INT # this is the sum of levels across all races required to switch to this race
  startSkill: INT # the number of skill point you get to start with in this race
  levelXP: FORMULA # accepts parameter: level (race level)
  skills: [ SKILL, ... ] # a max of 5 skills is recommended
```

A Skill is structured like:
```
  id: ID # should be unique across the config
  name: STRING
  description: STRING
  cooldown: INT
  
  # this is the parameter map, each row represents a skill level and has to have the same amount of columns
  # each column can be accessed in a effect string, see below
  parameter: [
    [ INT, ... ]
    ...
  ]
  effects: [ STRING, ... ] # these effect strings have a special format and should be single line, see below 
```

The effect STRINGs are formatted like `TRIGGER (CONDITIONS) OUTPUTS` where Trigger is one of `OnSpawn, OnAttack, OnHit, OnDeath, OnBlock, Active`. Active will automatically assign this effect accordingly to /abillity1-/abillity3 or /ultimate.

From now on `[something]` means `something` is optional, if you see a structure like `something[ ABC something[...]]` this means it's a list of multiple `something` separated with `ABC` where one of the characters (A, B or C) has to be chosen with different results.

`CONDITIONS` are `CONDITION[ &| CONDITION[...]]` <br>
& means both conditions have to be true, | means one of these conditions has to be true. you can additionally group conditions (like mathematical operators) using round brackets.

`CONDITION` is structured `EXPRESSION COMPARATOR EXPRESSION`<br>
The comparator describes the method that's used to compare both expressions, theres:<br>
&bull; `ABOVE` and `BELOW` for numeric expressions<br>
&bull; `TEAMMATE` and `OPPONENT` for livings<br>
&bull; `TYPEOF` and `NOTTYPE` for items

`OUTPUTS` are structured like `OUTPUT[ | OUTPUT[...]]` where a output consists of: <br>
`SKILLACTION [EXPRESSION[ | EXPRESSION[...]]`

Outputs are executed in order until the first output fails.

The available skill actions are defined by WarCraft and companion plugins, the default ones are listed below. The amount of expressions required per skill-action depends on the skill-actions and is also (for the default actions) in the list below.

`EXPRESSION` can be:<br>
&bull; `NUMERIC`, <br>
&bull; `STRING` (pointless for CONDITIONS), <br>
&bull; `PARAMETER`, <br>
&bull; `VARIABLE` or <br>
&bull; `FORMULA` supporting `PARAMETER` and `VARIABLE`, has to start with `=`, does not allow spaces

Where a `PARAMETER` is a `$` followed by a INT indexing the column from the parameter-matrix to use, the row will automatically get selected using the current skill level for the player trying to execute the skill.

A `VARIABLE` is a literal that will be replaced dynamically<br>
&bull; `self` refers to the player triggering the skill<br>
&bull; `target` refers to the living the skill targets if available<br>
&bull; `item` may refer to a item used (e.g. held) by the source for this skill<br>
&bull; `damage` is a value for the `OnAttack`-Trigger that contains the damage that's about to be dealt<br>
&bull; `random` is a random NUMERIC from 0.0 to 100.0<br>
You can append `.hp`, `.mana` or `.xp` to `self` or `target` to get their health, mana-points or xp respectively.

**Default Skill-Actions**<br>
Note that Expressions resolve parameters, variables and formulas to numerics, so when a skill requires a numeric expression as argument you can always just as well use parameters, variables or formulas instead

List is currently in the works, stand by...