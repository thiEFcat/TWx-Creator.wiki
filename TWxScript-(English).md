TWxScript version 0.1

# Introduction
This page contains instruction for TWxScript.

# Syntax

## \#
This command defines a 'Block' (a.k.a 'Measure').  
Block does the same role as measure in sheet music.  
Without any additional commands, Beat of the defined block is 4/4 in default.

**Constraint** You can define only one block at a line.  
**Usage** `#`  
**Example** `#`

## BPM
This command sets BPM of current and after blocks.  

**Constraint** This command should be defined before defining first block or right after defining a block.  
**Usage** `BPM [Value]`  
**Example** `BPM 130`

## Beats
This command sets beat of current and after blocks. Default value is 4.  
Beat will be set as (Value)/4.

**Constraint** Value should be a natural number.  
**Usage** `Beats [Value]`  
**Example** `Beats 3`

## Speed
This command sets speed of after notes. Default value is 1.0.

**Usage** `Speed [Value]`  
**Example** `Speed 1.3`

## Color
This command sets color of after notes. Defalut value is R=255, G=255, B=255, A=255.

**Constraint** Values should be a whole number between 0 and 255.  
**Usage** `Color [Red],[Green],[Blue],[Alpha]`  
**Example** `Color 100,213,30,255`

## StartTime
This command sets start time of the beatmap. Defaulu value is 0.  
Value will be accepted as Millisecond(ms). Note that 1000ms = 1s.

**Constraint** Value should be a whole number equal to or above 0. This command should be defined before defining first block.   
**Usage** `StartTime [Value]`  
**Example** `StartTime 200`

## Main data line
Notes are defined in main data line.

**Usage** `(A)=(BBBB...):(C,C,C,C,...):(D,D,D,D,...)`  
**Example** `0=T--th-r-:1.2222,3.7777,5.4444,5.4444:1,4,3,3`

### A
This part sets channel. This value should be a 32bit whole number.

### B
This part define notes. Block will be divided according to the length of this part.  
Notes that can be defined are listed below. 

`-   ` None  
`t, T` Normal tap note  
`h, H` Hold note's start point  
`s, S` Slide note's start point or checkpoint  
`l, L` Left flick note  
`r, R` Right flick note  
`u, U` Up flick note  
`d, D` Down flick note  
`m, M` Damage note  
`i, I` Hidden note  
`p, P` Special note  

Upper letter will be processed as big note, and lower letter will be processed as small note.  
Normal tap note can also be defined as end point of the hold note and slide note.  
In this aspect, flick note is considered as normal note.  
If you want to connect slide notes, they should be in the same channel.  
In TW5 format, if you want to connect flick notes then they should be in the same channel.  
Certain note cannot be connected to two or more next notes.

### C
This part sets start point of the note.

### D
This part sets end point of the note.  

# Useful tips
* In TWx format, you can set start point freely with decimal point.  
    Based on the end point of the game, start point value which represents end point #N is N.0.  
    That is, if the start point is 1.0, it will start right above end point #1.  
    You can set start point precisely using decimal point.  
    For example, if the start point is 1.5, it will start above between end point #1 and #2,  
    if it is 2.3333, it will start above the point, which is 1:2 intrinsic of end point #2 and #3.  
* Start point values which is used usually in 6L THEATER mode are listed below.  
    
        1.0  
        1.5555  
        2.1111 - Used usually as 1st start point.  
        2.6666 - Used usually as 2nd start point.  
        3.2222 - Used usually as 3rd start point.  
        3.7777 - Used usually as 4th start point.  
        4.3333 - Used usually as 5th start point.  
        4.8888 - Used usually as 6th start point.  
        5.4444  
        6.0
       
* If you want to skip blocks, do like this.
    
        #  
        #
        #
        ...
    
    By successively defining blocks, you can skip blocks.
* Match the size value of the connected hold notes and slide notes as possible.
* Flick note is processed as large regardless of its value in Tempest Wave, but the size value is still validate.