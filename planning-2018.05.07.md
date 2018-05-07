## agenda

### notebooks
* https://github.com/minerva-ml/steps/issues/17
* https://github.com/minerva-ml/steps/issues/29

### scope for steps 0.1 (Jun 1st)
* API design
* docstrings (all in `steps` dir) and readthedocs page
* pip package


### project documentation
* write down requirements = Steps Use Cases
* write down desired logic of `Step` behavior and its interface:
* What is pipeline? *(definition)*

### Questions
* How do we handle partitioning into training and test datasets? (just use separate data nodes?)
* Why do we have to define a caching directory for each and every transformer? Is there a better way to do it (Per project? Context handler? Something else?)
* Input has complicated notation.

```
data = {'input':
          {
               'X': X_train,
               'y': y_train,
           }
        }
```

* What problem Steps solves? We need this in writing. *(by Michał Romaniuk)*
       * Useful reading for this:
            * [Machine Learning: The High-Interest Credit Card of Technical Debt](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/43146.pdf) *NIPS 2014*
            * [Hidden Technical Debt in Machine Learning Systems](https://papers.nips.cc/paper/5656-hidden-technical-debt-in-machine-learning-systems.pdf) *NIPS 2015*
            * [What’s your ML Test Score? A rubric for ML production systems](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/45742.pdf) *NIPS 2016*
* new repo name:
    * `steps`, `ml-steps`, `vulcan`


### Development
* https://github.com/minerva-ml/steps/issues/1
* https://github.com/minerva-ml/steps/issues/16
* https://github.com/minerva-ml/steps/issues/24
* https://github.com/minerva-ml/steps/issues/28
* https://github.com/minerva-ml/steps/issues/30
* https://github.com/minerva-ml/steps/issues/31

### Bugs
* https://github.com/minerva-ml/steps/labels/bug

### discussion
* 
