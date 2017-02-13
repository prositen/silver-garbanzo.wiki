# String functions

## String length

### Length

    ${#string}
    expr length $string
    expr "$string" : '.*'
    
### Length of matching substring at beginning of string

    expr match "$string" '$substring_regexp'
    expr "$string" : '$substring_regexp'

## Index
    expr index $string $substring
    
## Substring extraction

### Extract from position
Position and length may be variables

    ${string:position[:length]}
    expr substr $string $position $length

### Extract regexp from beginning of string
    expr match "$string" '\($substring_regexp\)'
    expr "$string" : '\($substring_regexp\)'

### Extract regexp from end of string
    expr match "$string" '.*\($substring_regexp\)'
    expr "$string" : '.*\($substring_regexp\)'

## Substring removal

### Delete shortest match of $substring from front of $string

    ${string#substring}

### Delete longest match of $substring from front of $string

    ${string##substring}
    
### Delete shortest match of $substring from end of $string

    ${string%substring}

### Delete longest match of $substring from end of $string

    ${string%%substring}

## Substring replacement

### Replace first match of $substring with $replacement

    ${string/substring/replacement}

### Replace all matches of $substring with $replacement

    ${string//substring/replacement}

### Replace $substring with $replacement in front end of string

     ${string/#substring/replacement}

### Replace $substring with $replacement in back end of string

    ${string/%substring/replacement}

## Split string
Arrays are 0-indexed, and read like this: ${arr[0]}

### Split on space

    read -ra arr <<<"$var"
    
### Split on any delimiter

    IFS=delim read -ra arr <<<"$var"
    
### Accept newlines in variable

    read -ra arr -d '' <<< "$var"