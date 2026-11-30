# CSC4740Project

This is a fork of the original repo from [https://github.com/bhunn1/CSC4740Project](https://github.com/bhunn1/CSC4740Project). I originally wrote almost all the code contained here, this fork is to add documentation to present the repo on my GitHub.

The dataset can be found [here](https://www.kaggle.com/datasets/ikarus777/best-artworks-of-all-time)

Training routine is run directly with main.py, while visualization functions are exported in visualization.py. The cleaning.py file should be run once before any other processing. 

This project is an from-scratch 40M parameter image diffusion model built in PyTorch trained on a Kaggle dataset containing famous historical artwork. The final images produced were reminiscent of clouds painted in a renaissance style. The training was configured to work with Apache Spark and Uber's Petastorm on multiple GPUs, but training only took place on a single device due to budget constraints and so may not be accurately reflected in multi-device training without debugging. The cosine-beta scheduler and time embeddings were implemented according to the original and followup papers.
