###  Identified and prioritized Objectives
1.Sorting

2.Portable

3.Automatic

4.User-friendly

5.Compact

### Weightage for the objectives

|SL no|Objectives|	Weightages|
|-----|----------|----------------|                    
|1)   |  Sorting |10|
|2)|Portable|	7|
|3)|Automatic	|6|
|4)|User-friendly	|5|
|5)|Compact	|5|


### PUGH Chart


|sl no.| Objectives| Weightage| Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|------|-----------|----------|--------------|-------------|-------------|-------------|
|1)|Sorting 	|10| Datum|  0| 0|	0|
|2)|Portable|	7|Datum	 |    _|_ _|	    _|
|3)|Automatic|	6|Datum	 |    _	|     0	  |   _|
|4)| User-friendly|5	| Datum	|  _|	_ |+|
|5)|Compact|5	|Datum	|    +|  _ _ |	 0|
|   |(+) Score	||	0|	+5|	0|	+5|
|  |(- )Score	||	0|	-18|	-29|	-13|
||Total	||0|-13	|-29|	-8|




### Justification
|Design Idea No.|	Objective|	Score Given|	Justification|
|---------------|-----------------|-----------------|-----------------|
|2.	|Sorting|	0	|As our objective is to sort, both the designed concepts  sorts.|
|	|Portable|	-7	|  As it is heavier and large it can’t be able to move it from one place to other place.|
|	|Automatic| 	-6	|It is less efficient compared  to our Datum.|
|	|User-friendly|	-5	|It is less user-friendly.|
|	|Compact|	+5	|It is properly arranged than our Datum.|





|Design Idea No.|	Objective|	Score Given	|Justification|
|---------------|----------------|----------------------|-------------|
|    3.      |Sorting|	0	|As our objective is to sort, both the designed concepts  sorts.|
|	|Portable	|-14	|It is difficult to carry and it may break.|
|	|Automatic 	|0	|Both are automatic.|
|	| User-friendly	|-5	|It is more complicated than our Datum.|
|	|Compact	|-10	|As the arrangement of the systems is complicated.|




|Design Idea No.|	Objective	|Score Given	|Justification|       
|---------------|-----------------------|--------------|--------------|
 |4.|	Sorting|	0	|Same sorting techniques.|
|	|Portable	|-7	|Bigger in size.|
|	|Automatic 	|-6	|Some manual control might be needed.|
|	| User-friendly |+5	|The objects used here are easy to use.|
|	|Compact	|0	|Arrangements of the both designs are well.|


## **Selection of design**
According to the PUGH chart, design 1 scores the highest and is the best among the 4 designs .So design 1 is selected


![whatsapp image 2019-02-12 at 8 38 14 pm](https://user-images.githubusercontent.com/46928180/52652189-a6277a80-2f13-11e9-8169-e8ea13c4ec0e.jpeg)


Functional tree
 
![pic 6](https://user-images.githubusercontent.com/46882663/52636566-f8a46f00-2ef2-11e9-8929-58fe48c265b4.png)


Functions and subfunctions

|Sr.no| Function|Sub functions|
|-----|---------|-------------|
|1.   |Colour indication|Detect the colour.|
|     |                 |       glow the LED.|
|2.|Counting the number of marbles of each colour|detect the colour
|||count the number of marbles  of each colour.|
|||store the data.|
|||display.|
|3.|	Store the sorted marble in lanes.|guides the marbles to the respective lanes|
|||store.|### 
|4.|	An indication on completion|sense the remaining marbles.|
|||beep sound.|
|5.|	Colour Sorting|sense the colour.|
|||sort accordingly.|

### COMPONENT HIERARCHY
![screenshot 4](https://user-images.githubusercontent.com/46948689/52928774-763f0380-3367-11e9-8342-3b2c64e0db23.png)


### Clustering of the Systems.
![screenshot 2](https://user-images.githubusercontent.com/46948689/52925049-61f20b00-3355-11e9-9464-79ad7cd34dc0.png)

** Subsystems names**

1. Storage(before sorting)
1. Colour detection unit
1. Marbles are stored in respective lanes
1. Beep

##    Storage(before sorting)
|        |Colour detection unit| Marbles are stored in respective lanes|	Beep|
|------- |---------------------|---------------------------------------|-----|
|Energy Interaction|	            0	|        0	|  0|
|Data Interaction|	           0	        |0	  |1|
|Material Interaction| 	            1	 |       1	  |0|
|Spatial interaction|	            0	|        0	  |0|

Explanation:
                    There is transfer of marble from sub system 1 to sub system 2 and system 3 for colour detec0tion process and marble sorting to its respective lanes.
There is transfer of data(marbles left in storage) from sub system 1 to sub system 4 for indication of completion(beep).


**## Colour detection unit**

|        |Storage(before sorting)| Marbles are stored in respective lanes|	Beep|
|------- |---------------------|---------------------------------------|-----|
|Energy Interaction|	            0	|        0	|  0|
|Data Interaction|	           0	        |1	  |0
|Material Interaction| 	            0	 |       0	  |0|
|Spatial interaction|	            0	|        0	  |0|


**##  Marbles are stored in respective lanes**

|        |Storage(before sorting)| Colour detection unit |	Beep|
|------- |---------------------|---------------------------------------|-----|
|Energy Interaction|	            0	|        0	|  0|
|Data Interaction|	           0	        |0 |0|
|Material Interaction| 	            0	 |       0	  |0|
|Spatial interaction|	            0	|        0	  |0|



**##  Beep**

|        |Storage(before sorting)| Colour detection unit |Marbles are stored in respective lanes	|
|------- |---------------------|---------------------------------------|-----|
|Energy Interaction|	            0	|        0	|  0|
|Data Interaction|	           0	        |0 |0|
|Material Interaction| 	            0	 |       0	  |0|
|Spatial interaction|	            0	|        0	  |0|




