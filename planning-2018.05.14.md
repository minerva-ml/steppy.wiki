## agenda
* library name
    * pip package and readthedocs
* notebooks
    * [tutorial: notebook 4 (advanced concepts: caching/saving)](https://github.com/minerva-ml/steps/issues/17)
    * [tutorial: notebook 5 (Keras)](https://github.com/minerva-ml/steps/issues/29)
* cache/save output
* How do we handle partitioning into training and test datasets? (just use separate data nodes?)
* Why do we have to define a caching directory for each and every transformer? Is there a better way to do it (Per project? Context handler? Something else?)

## high level problems scope for steps 0.1 (Jun 1st)
* API design
* assertions

## in writing
* Steps Use Cases
* desired logic of `Step` behavior and its interface

## Questions
* What is pipeline? *(definition)*
* What problem Steps solves? Useful reading for this:
    * [Machine Learning: The High-Interest Credit Card of Technical Debt](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/43146.pdf) *NIPS 2014*
    * [Hidden Technical Debt in Machine Learning Systems](https://papers.nips.cc/paper/5656-hidden-technical-debt-in-machine-learning-systems.pdf) *NIPS 2015*
    * [What’s your ML Test Score? A rubric for ML production systems](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/45742.pdf) *NIPS 2016*
* new repo name:
    * `steps`, `ml-steps`, `vulcan`
* Input has complicated notation.

```
data = {'input':
          {
               'X': X_train,
               'y': y_train,
           }
        }
```

## Development
* https://github.com/minerva-ml/steps/issues/1
* https://github.com/minerva-ml/steps/issues/16
* https://github.com/minerva-ml/steps/issues/24
* https://github.com/minerva-ml/steps/issues/28
* https://github.com/minerva-ml/steps/issues/30
* https://github.com/minerva-ml/steps/issues/31

## Bugs
* https://github.com/minerva-ml/steps/labels/bug


# Notes
Installation
    remove graphviz from the projects -> use plotly (refactor)
    steps-core only few dependencies

API-design
    nested dicts in input -> simplify interface -> DataStep should merge input_step and input_data into one API piece.


Write down difference and relation between Step and transformer (part of Step)
You add input that is never used -> you see it on the graph.


cache_transformer -> persisted_transformer

Do Not transform twice!!!

Question:
    add single step as input to ensembling.