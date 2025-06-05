Bombcell will output 3 types of plots that can help you get a very quick idea of how well it is performing and if any of the thresholds need to be tweaked.

### Waveform overview
The plot should look similar to the example one below (but yours will be slightly different!). This plot allows you to quickly see whether the algorithm is classifying noise and non-somatic units correctly. 

![image](https://github.com/user-attachments/assets/f05557b4-5605-461d-805f-56ee24080863)

### Upset plots 

These plots show the intersections and relationships between multiple sets of data, displaying both the size and composition of these intersections in a compact and easily interpretable format. More information on UpSet plots can be found [here](https://upset.app/). Bombcell generates 3: one for units classified as noise, one for units classified as non-somatic and one for units classified as MUA. Looking at them will give you an idea of how well bombcell is performing. (Note: these look slightly different in Python - no colors - but the plots are otherwise the same).

|  | | |
|-----|-------|-----|
|![image](https://github.com/user-attachments/assets/98b2d60f-8ebe-4231-9a8d-5cc1817ec847) | ![image](https://github.com/user-attachments/assets/c95882c3-f8f7-4399-846d-9932733885dd) | ![image](https://github.com/user-attachments/assets/88a5e681-d431-422e-b59a-07bfcc44b280) |


### Histograms of the distributions for each quality metric

The lines at the bottom indicate how the units are classified based on the metric: red for noise, blue for non-somatic, green for good and orange for MUA. (Note: these look slightly different in Python but the plots are otherwise the same).

![image](https://github.com/user-attachments/assets/2be5bcb9-f2ef-4fcc-9960-3799ed6e9edc)
