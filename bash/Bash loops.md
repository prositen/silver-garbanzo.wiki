# Loops in bash


## Brace expansion

### Numbers
    $ for a in {1..5}; do echo $a; done
    1
    2
    3
    4
    5
    
### Characters    
    $ for a in {a..d}; do echo $a; done
    a
    b
    c
    d
    
### Step
    $ for a in {a..h..2}; do echo $a; done
    a
    c
    e
    g

## C-style

    $ for ((i=1; i <=5; i++); do echo $i; done
    1
    2
    3
    4
    5

## Nested

    for i in {a..d}; do for j in {1..3}; do echo $i$j; done ; done
    a1
    a2
    a3
    b1
    b2
    b3
    c1
    c2
    c3
    d1
    d2
    d3

## Using seq

    $ for i in `seq -w 1 10`; do echo $i; done
    01
    02
    03
    04
    05
    06
    07
    08
    09
    10

### Steps

    $ for i in `seq -w 1 2 10`; do echo $i; done
    01
    03
    05
    07
    09

## Nested single values + ranges

    $ for i in {1,{3..5},8,{42..52..2}}; do echo $i; done
    1
    3
    4
    5
    8
    42
    44
    46
    48
    50
    52