This page is to explain TWx Beatmap format.

# What is TWx?
TWx Beatmap format is a powerful beatmap format which is originally created to support the implementation of THEATER mode in Tempest Wave. TWx is designed to be used in various rhythm games by helping their stable note data implementation.

# Syntax
TWx Beatmap format is equal to JSON file format. (That is, TWx is JSON with different extension.) It means that TWx can be read easily with general JSON parsing tools.

Structure of the TWX looks like this:

    {
        "version": ,
        "notes":[
        {
            "ID": ,
            "Size": ,
            "Color":[ , , , ],
            "Mode": ,
            "Flick": ,
            "Time": ,
            "Speed": ,
            "StartLine": ,
            "EndLine": ,
            "PrevIDs":[ ]
        },
        ...
        ]
    }

## version
Version of the TWx. Currently affords natural number.

## notes
An array of note datas.

### ID
Unique ID of a note.

**Restriction** Should be a whole number. Should be unique.

### Size
Size of a note. Tempest Wave uses whole number from 0 to 2 only, but other game may use their size value freely.

**Restriction** Should be a valid value.

### Color
Color key of a note.

**Restriction** Should be a whole number from 0 to 255. Should input all 4 numbers.

### Mode
Mode of a note. This value determines basic species of notes.

Currently used modes:

    0        Normal tap note
    1        Hold note (a.k.a Long note)
    2        Slide note
    3        Damage note
    4        Hidden note
    11       System note - Scroller
             - In this mode, Speed value determines scroll speed.

Values from 10 and above are allocated to 'System note'. You can add more modes, but please not for 10 and above.

### Flick
Flick direction value of a note.

Currently used values:

    0        None
    1        Left
    2        Right
    3        Up
    4        Down

### Time
Reach time of a note in second (s).

**Restriction** Should have decimals (even if it's whole number).  
**Example** 1.0, 2.3332

### Speed
Speed value of a note.

**Restriction** Should be a positive number having decimals.

### StartLine
Start point of a note.

**Restriction** Should have decimals.

### EndLine
End point of a note.

**Restriction** Should have decimals. (Recommend using positive number.)

### PrevIDs
An array of IDs of notes which are connected with this note.

**Restriction** Should be a valid value. Should be smaller than this note's ID. Cannot connect notes which are not hold/slide notes or flick notes. Indiscreet connecting will cause error.

# Terms of Use
TWx Beatmap format is open to everybody. Everyone can use TWx freely and include TWx to their own program.  
**TWx is waiting to be used by you! :)**
