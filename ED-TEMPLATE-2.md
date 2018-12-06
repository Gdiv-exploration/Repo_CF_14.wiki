# **ED TEMPLATE-2**
## **PROBLEM DEFINITION.**
* Design an attractive & efficient automatic clothe folding machine which can be placed indoor to fold only t-shirts/shirts. The size of the t-shirts & shirts should be in between (small-xxl)(46cm chest-59cm chest).The machine should work with less energy consumption. Weight of the machine should not exceed 3-4 kg. The dimensions of the machine should be (50cm broad - 60 cm long). The cost of the machine should not exceed Rs 4000. It should fold only one clothe at a time. It should only fold t-shirts and shirts. 
## * USE CASE DIAGRAM
![](https://user-images.githubusercontent.com/42964233/47271187-e1ccbc00-d593-11e8-93ab-603004306cb9.PNG)
## * BLACK BOX REPRESENTATION
![](https://user-images.githubusercontent.com/42964233/47271216-3e2fdb80-d594-11e8-90b7-042007018089.PNG)
## * GLASS BOX REPRESENTATION
![](https://user-images.githubusercontent.com/42964233/47271247-8e0ea280-d594-11e8-887e-839749c83b5e.PNG)
## *FUNCTIONAL STRUCTURE 
|USE CASES|SUB FUNCTIONS LIST|
|---------|------------------|
|1.User interface|First the machine should be switched on & it will display message to put the clothe inside it. Then after putting clothe the machine make use of IR sensors to detect the clothe presence and display a message to fold the clothe if clothe is detected and the folding starts.|
|2.Clothe identification.|By the use of IR sensors the machine would be able to identify wether the clothe is put in the  machine or not.|
|3.Folding of clothe|After the IR sensors detects the clothe then the machine will start folding the clothe.|
|4.Folding complete|After folding is complete the LED screen displays a message "clothe is folded" & then the user switches off the machine and takes out the folded clothe.|
## MORPHOLOGICAL CHART
|FUNCTIONS|MEAN-1|MEAN-2|MEAN-3|MEAN-4|
|---------|------|------|------|------|
|1.Display message|LED screen|Remotely controlled(wifi or blurtoooth)|mobile app|manually controlled(through paper)|
|2.Selection of operations|buttons|mobile app|touchscreen|voice command|
|3.Clothe identification|IR sensors|mannually|motion sensors|--------|
## CONCEPT-1 
### Clothe folding machine using servo motors along with hinge rods.
![](https://user-images.githubusercontent.com/42964233/47271464-5e14ce80-d597-11e8-8c15-346586980162.jpg)
## CONCEPT-2
### Clothe folding machine using gears with servo motors.
![](https://user-images.githubusercontent.com/42964233/47271470-679e3680-d597-11e8-8a1b-12c753165c92.jpg)
## CONCEPT-3
### Mannual clothe folding machine.
![](https://user-images.githubusercontent.com/42964233/47271475-71279e80-d597-11e8-8c8c-5db38f7f620b.jpg)
## CONCEPT-4
### Cloth folding machine using DC motor with rack and pins
![](https://user-images.githubusercontent.com/42964233/49561789-de707280-f93e-11e8-866d-6877ea556185.jpg)

# **CONCEPT SELECTION**
### Assign weightage to each of the objective
|Objective|Weightage|
|---------|---------|
|Safety|4|
|Easy to use|4|
|cost|3|
|Least mannual influence|5|
|Use of standard parts|4|

##  PUGH CHART
|Objective|Concept-1|Concept-2|Concept-3|Concept-4|
|---------|---------|---------|---------|---------|
|Safety|0|0|Datum|0|
|Easy to use|+|+|Datum|-|
|Cost|--|-|Datum|-|
|Leat mannual influence|++|++|Datum|++|
|Use of standard parts|-|0|Datum|-|

|Objective|Concept-1|Concept-2|Concept-3|Concept-4|
|---------|---------|---------|---------|---------|
|+ Score|14|14|0|10|
|- Score|10|3|0|11|
|Total score|4|11|0|-1|

## Justification
### Since concept-2 has scored the most ,we select concept-2 as our final design idea.