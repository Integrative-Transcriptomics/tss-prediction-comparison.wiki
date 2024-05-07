## UML Diagramm:

The following UML Diagram represents our current draft for our Project.

![image](https://github.com/Integrative-Transcriptomics/tss-prediction-comparison/assets/64489382/6c2c2c5c-5463-4452-9628-9905fe9c8aa8)

## Control Flow:

* user enters a input in form of a Wiggle file
* post request of wiggle file
* creation of JobObject which is responsible of processing wiggle file and creating ReturnObject with the help of TSS-prediction and TSS-predator
* Job gets added to Job-Queue
* dequeued jobs compute TSS and create ReturnObjects
* ReturnObjects should contain all relevant information for frontend to visualize
* get request of ReturnObject
* visualization takes place in frontend
