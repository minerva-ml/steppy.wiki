## agenda
* library name
    * `ml-steps`, `lejek`, `gradibus`, `kroki`, `gradus-per-gradus`, `pocmaster`, `minerva-steps`
    * pip package and readthedocs
* notebooks
    * [tutorial: notebook 4 (advanced concepts: caching/saving)](https://github.com/minerva-ml/steps/issues/17)
    * [tutorial: notebook 5 (Keras)](https://github.com/minerva-ml/steps/issues/29)
* tasks
    * [implement make_transformer()](https://github.com/minerva-ml/steps/issues/16)
    * [API for ensembling](https://github.com/minerva-ml/steps/issues/37)
    * [Unintuitive adapter syntax](https://github.com/minerva-ml/steps/issues/28)
* cache/save output
    * Why do we have to define a caching directory for each and every transformer? Is there a better way to do it (Per project? Context handler? Something else?)
    * How do we handle partitioning into training and test datasets? (just use separate data nodes?)
* Input has complicated notation: nested dicts in input -> simplify interface -> DataStep should merge input_step and input_data into one API piece.

```
data = {'input':
          {
               'X': X_train,
               'y': y_train,
           }
        }
```

### notes
* You add input that is never used -> you see it on the graph.
* cache_transformer -> persisted_transformer
* Do not transform twice!