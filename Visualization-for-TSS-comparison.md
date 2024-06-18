### 1. Visualization tool 
### 2. Ideas for visualization:
#### **Graph with intensity value:**
  - can be taken directly from the .wig file
  - Issue: 
    - Might not be helpful visually if the amount of bases is too big  

![image](https://github.com/Integrative-Transcriptomics/tss-prediction-comparison/assets/148348284/84168210-46b1-454e-8717-304b1b61fe43)

#### **Graph with intensity value (histogram):**
  - vertical lines indicate TSSs
  - bins might visualize TSSs better from a user perspective
  - Issues: 
    - How to scale the graph? What if the user wants to look at say a 1000 bases at time?  
    -> Zooming in and out cant change the number of bins too much because then we would end up with the graph above   
    -> instead more values should make up one bin the more zoomed out the graph is  

![image](https://github.com/Integrative-Transcriptomics/tss-prediction-comparison/assets/148348284/41aaa568-f867-4356-b876-ce3b2228e37a)
#### **Venn diagram:**
  - first type of venn diagram:

![image](https://github.com/Integrative-Transcriptomics/tss-prediction-comparison/assets/148348284/e6ba06da-ba46-4430-ae93-19ca4dd7cbc8)

#### **our TSS comparison vs. TSSpredator Graph:**
  - Graph with complete sequence and TSSs of TSSpredator and our TSSs in different colors for direct comparison  

![image](https://github.com/Integrative-Transcriptomics/tss-prediction-comparison/assets/148348284/410a7ee8-369a-4fc6-9194-4e84a161c00b)
