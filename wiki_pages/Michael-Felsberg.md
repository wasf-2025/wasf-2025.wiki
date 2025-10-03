# Michael Felsberg

## 📖 About Me
Professor, Linköping University  
 
Short introduction (background, research interests).

---

## 📝 Seminar Notes
- Note 1 …
- Note 2 …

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


---

## 🔗 References
- [Relevant paper 1](#)
- [Relevant project link](#)
