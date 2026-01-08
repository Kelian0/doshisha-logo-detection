# FINAL PROJECT: ADVANCED PATTERN RECOGNITION

### Objectif: try to develop a system that can detect Doshisha’s logo in an image

1. Perform selective search to get many regions in an image. Here, each region has a possibility that an object appears. 
2. Extract a feature vector of each region using a pre-trained CNN
3. Perform binary classification using an SVM. That is, each region is classified into “Doshisha logo” or “Others” class based on its feature vector.

## Results

![Results](Results.png)

See the notebook for more details