## 5.1 PUGH CHART
|Sl.no|DESIGN OBJECTIVES|WEIGHT|DESIGH 1|DESIGN 2|DESIGN 3|DESIGN 4|
|-----|-----------------|------|--------|--------|--------|--------|
|1|User friendly|6|+|Datum|++|-|
|2|Working cost|8|-|Datum|+|-|
|3|Efficiency|7|+|Datum|+|+|
|4|
| |Score(+)| |13|0|27|7|
| |Score(-)| |8|0|0|14|
| |TOTAL| |5|0|27|-7|

## 5.2 JUSTIFICATIONS
|DESIGN NO.|OBJECTIVE|SCORE ALLOCATED|JUSTIFICATION FOR THE SCORE|
|----------|---------|---------------|---------------------------|
||User friendly|6| It is easy to use that is because their is a LED display and a medium holder. We just need to keep the plates in their places|
|1|cost|-8|It becomes expensive, because there is LED display|
||efficiency|7|It is efficient, because there is more output due to number of plates it can hold|
|||||
||User friendly|0|Datum|
|2|cost|0|Datum|
||Efficiency|0|Datum|
|||||
||User friendly|12| It becomes very easy to use because there is an indication buzzer and buttons for input. Only one petri plate should be placed at a time|
|3|cost|8|It is not expensive as there is buzzer instead of LED display|
||Efficiency|7|It’s efficiency is a bit high due to disturbance in the process|
|||||
||User friendly|-6| It is not that easy to use because we need to place multiple petri plate at a time and remove them also|
|4|cost|-8|It becomes costly due to LED display and cooling unit|
||Efficiency|7|It is quite efficient because of holding capacity of petri plate|

## 5.3 Selected Design
![image](https://user-images.githubusercontent.com/83590329/122168465-f0311a00-ce99-11eb-957d-312b6eb68a44.png)
## 5.4 Product Architecture 
### 5.4.1 Function Clustering 
![](https://github.com/J-division-2020-2021-even/Repo-07/blob/main/Screenshot%202021-06-16%20181101.jpg)

### 5.4.2 Sub Systems
  1. Petri plate Handling Unit
  2. Media handling Unit
  3. Indication Unit
### 5.4.3 INTERACTION DETAILS 
|Petri Plate Handling Unit| Media Handling Unit| Indication Unit|
|-------------------------|------------------------|---------------|
|Material Interaction |X|X|
|Data Interaction| X| X|
|Spatial Interaction|✓|X|

|Media Handling Unit| Petri Plate Handling Unit| Indication Unit|
|-------------------------|------------------------|---------------|
|Material Interaction |X|✓|
|Data Interaction |X|✓|
|Spatial Interaction|✓|✓|

|Indication Unit| Media Handling Unit| Petri Plate Handling Unit|
|-------------------------|------------------------|---------------|
|Material Interaction|✓|X|
|Data Interaction|✓|X|
|Spatial Interaction|✓|X|
