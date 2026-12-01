# A decision tree for music genres

I used a small music dataset to trace the steps of a classification model from start to finish. The [CSV](music.csv) has 18 examples with an age, a coded gender, and a genre label. The decision tree learns from 14 rows and predicts the labels for the remaining four.

With only four test examples, changing one prediction moves accuracy by 25 percentage points. That makes the exercise a good way to see how a train/test split works, but a poor basis for generalizing about anyone’s listening habits.

Open [the notebook](HelloWorld.ipynb) in Jupyter with pandas and scikit-learn installed. Keep it in the same folder as `music.csv` and run the cells in order. The split uses a fixed seed so you can reproduce the same four predictions.
