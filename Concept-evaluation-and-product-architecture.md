# Pugh chart

DESIGN OBJECTIVES | WEIGHTS | DESIGN 1 | DESIGN 2 | DESIGN 3 | DESIGN 4
-- | -- | -- | -- | -- | --
SAFETY | 08 | -| - | - | datum
USER FRIENDLY | 09 | 0 | - | + | datum
USE OF STANDARD PARTS | 07 | + | - | - | datum
COST | 06 | - | - | - | datum
SCORE(+) |   | 15 | 0 | 9 | 0
SCORE(-) |   | -6 | -35 | -21| 0
TOTAL |   | 9 | -35 | -12 | 0

<html>
<body>
<!--StartFragment-->

## JUSTIFICATION OF DESIGN 1 WITH RESPECT TO DATUM

OBJECTIVES | SCORE GIVEN WITH DATUM REFERENCE | JUSTIFICATION
-- | -- | --
SAFETY | - | There is high chance of detaching wheels from the track
EASE TO USE | 0| The model is easy to use as datum
USE OF STANDARD PARTS | + | All parts are replaceable
COST | 0| The model costs same as compared to datum

## JUSTIFICATION OF DESIGN 2 WITH RESPECT TO DATUM

OBJECTIVES | SCORE GIVEN WITH DATUM REFERENCE | JUSTIFICATION
-- | -- | --
SAFETY | - | There is high risk of breaking of window
EASE TO USE | -| Very difficult to operate 
USE OF STANDARD PARTS | + | All the materials can be replaced
COST | +| Compared to datum, its less expensive

## JUSTIFICATION OF DESIGN 3 WITH RESPECT TO DATUM

OBJECTIVES | SCORE GIVEN WITH DATUM REFERENCE | JUSTIFICATION
-- | -- | --
SAFETY | 0| As safety as datum
EASE TO USE | 0| As easy as datum
USE OF STANDARD PARTS | + | Parts are replaceable
COST | -| Very expensive compared to datum

## Selected design




## Functional clustering 

![Function clustering](https://user-images.githubusercontent.com/119474058/209125922-1eb1d604-ba66-4dba-9ed6-6d6d5fb03537.png)

# Product Architecture

### SUBSYSTEMS IDENTIFIED
1.Intimating unit

2.Sensing unit
              
3.Opening/closing unit

4.Indicating unit


## Interaction between subsystems

### SUBSYSTEMS INTERACTION
|SUBSYSTEM 1| SUBSYSTEM 2| SUBSYSTEM 3| SUBSYSTEM 4|
|---------|-----------------|-----------------|-----------------|
|SPATIAL|        yes        |    yes              |    no                   |
|DATA|          no    |      no             |   yes                 |
|MATERIAL|         yes        |   no                |      no                |

|SUBSYSTEM 2|SUBSYSTEM 1| SUBSYSTEM 2| SUBSYSTEM 3|
|---------|-----------------|-----------------|-----------------|
|SPATIAL|        yes        |     yes             |        no                |
|DATA|        no      |   no                |    yes                |
|MATERIAL|    yes             |    yes               |        no              |

|SUBSYSTEM 3| SUBSYSTEM 1| SUBSYSTEM 3| SUBSYSTEM 4| 
|---------|-----------------|-----------------|-----------------|
|SPATIAL|     yes           |       yes           |       no                |
|DATA|      no        |        no           |     yes               |
|MATERIAL|    no             |   yes                |      no                |

|SUBSYSTEM 4|SUBSYSTEM 1| SUBSYSTEM 2| SUBSYSTEM 3|
|---------|-----------------|-----------------|-----------------|
|SPATIAL|       no         |        no          |       no                |
|DATA|       yes       |        yes           |        yes            |
|MATERIAL|    no             |      no             |     no                 |







<!--EndFragment-->
</body>
</html>
