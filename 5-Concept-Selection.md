## 5.1 PUGH CHART
|Sl.no|DESIGN OBJECTIVES|WEIGHT|DESIGH 1|DESIGN 2|DESIGN 3|DESIGN 4|
|-----|-----------------|------|--------|--------|--------|--------|
|1|User friendly|6|+|Datum|++|--|
|2|Semi-automatic|8|-|Datum|+|+|
|3|Hygienic|7|--|Datum|++|-|
|4|Smooth and quite|5|-|Datum|-|-|
| |Score(+)| |6|0|34|8|
| |Score(-)| |27|5|0|24|
| |TOTAL| |-21|0|29|-16|

## 5.2 JUSTIFICATIONS
|DESIGN NO.|OBJECTIVE|SCORE ALLOCATED|JUSTIFICATION FOR THE SCORE|
|----------|---------|---------------|---------------------------|
||User friendly|6| It is easy to use that is because their is a LED display and a medium holder. We just need to keep the plates in their places|
||Semi-automatic|-8|It is quite automatic because there is a presence of screen rather than buttons|
||Hygienic|-14|It is not hygienic because, as there are more number of slots for petri plates, so there is a chance of media falling out of the plate's diameter|
||Smooth and quite|-5|There might be some sound due to the presence of chain conveyer|
|||||
||User friendly|0|Datum|
|2|Semi-automatic|0|Datum|
||Hygienic|0|Datum|
||Smooth and quite|0|Datum|
|||||
||User friendly|12| It becomes very easy to use because there is an indication buzzer and buttons for input. Only one petri plate should be placed at a time|
|3|Semi-automatic|8|Yes, it is semi-automatic machine as, we need to place the plates on the machine and there is a presence of buttons for the input of numbers|
||Hygienic|14|It is most hygienic because, there is only one plate holder in a column and there is a sensor to avoid the filling of media out of the plates and also there is tube filling|
||Smooth and quite|-5|There might be some sound produced because of the presence of dry heat and conveyer belt|
|||||
||User friendly|-12| It is not that easy to use because we need to place multiple petri plate at a time and remove them also|
|4|Semi-automatic|8|yes, it is semi-automatic as we need to place the plates and remove the plates by ourselves|
||Hygienic|-7|It cannot be hygienic as there are multiple plate holders in a column and there is a pipe, where there is a chance of leakage|
||Smooth and quite|-5|This machine can make noise as, there is a cooling unit and also the screw conveyer|
## 5.3 Selected Design
![petri plate](https://user-images.githubusercontent.com/83587124/125077425-b640e580-e0de-11eb-8515-b56503c9c0e5.jpeg)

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
