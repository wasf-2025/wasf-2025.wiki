# Michael Felsberg
Professor, Linköping University  

## 📖 About Me 
My research interests include video object and instance segmentation, classification, segmentation, and registration of point clouds, as well as efficient machine learning techniques for incremental, few-shot, and long-tailed settings. Recent initiatives in my laboratory also tackle problems related to climate change and discovery of new materials, demonstrating how fundamental computer vision research can contribute to pressing global issues. I am a fellow of the IAPR, ELLIS, and AAIA, and part of WASP since its inception.

---

## 💡 Ideas & Open Questions
### RANSAC for triggering qualitative complements

Assume some kind of assessment made by humans ("ground truth") and its prediction by a model. The scatter plot could look like in the drawing below.
![20251003_092658](https://github.com/user-attachments/assets/df95770f-d8a6-43a5-85b7-b5df9b07468c)

RANSAC (RANdom SAmple Consensus, https://en.wikipedia.org/wiki/Random_sample_consensus) can be used to estimate a function between predictions and labels:
1. select (strictly monotonic) regression model 
1. randomly sample minimal set of data points
1. estimate regression model
1. determine inlier set, i.e., points where the uncertainty overlaps with the estimated function
1. if inlier set is larger than previous max, replace max with new (inlier set, paramaters)
1. repeat from step 2. until death
1. points that are not in the final inlier set are outlier and need special attention
1. naiv option: go back to the human annotator and ask why the estimate and the annotation deviate

