![Animated illustration of Wine classifier](docs/project-motion.svg)

# Wine type prediction

Can chemical measurements distinguish red wine from white wine? A Keras neural network learns from 1,599 red and 4,898 white samples. Each row includes the recorded quality score alongside chemical measurements.

**[Open the notebook on GitHub](wine/wine.ipynb)**

## Reproduce the experiment

Keep both semicolon-delimited files, [redwinequality.csv](wine/redwinequality.csv) and [whitewinequality.csv](wine/whitewinequality.csv), in the wine folder.

From the repository root, run these commands in a fresh Python 3.12 environment.

```sh
python -m pip install jupyterlab numpy matplotlib seaborn scikit-learn pandas tensorflow
python -m jupyter lab "wine/wine.ipynb"
```

Select the environment’s kernel and run the cells in order. The working directory should be the notebook’s folder.

## Reading the result

The notebook labels red as 1 and white as 0, then reserves 34% of the rows for a stratified test set. Compare the per-class recall in the classification report. The predicted color counts alone cannot tell you how well the classifier performs.

---

<p align="center">
  <a href="https://github.com/rishav-84ya"><img src="https://raw.githubusercontent.com/rishav-84ya/rishav-84ya/main/art/rishav.png" width="54" height="54" alt="Rishav Chaurasiya pixel portrait"></a><br>
  <strong>Rishav Chaurasiya</strong><br>
  <a href="https://github.com/rishav-84ya">GitHub profile · @rishav-84ya</a> &nbsp; · &nbsp; <a href="https://github.com/rishav-84ya/-Wine-Type-Prediction-using-Deep-Learning">Repository</a> &nbsp; · &nbsp; <a href="https://github.com/rishav-84ya?tab=repositories">All projects</a>
</p>
