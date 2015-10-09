**To run:**

* Use the config file provided in this repository called config_dep_train.xml 
* Run with this [dataset](http://mathcs.emory.edu/~choi/courses/cs571/dat/wsj-dep.tgz)
* Run with feature template 1 (when running include the argument '-f 1')
* Use the model file in this repository


**Main Changed Classes:**

* config_train_dep.xml & config_train_dep_ffnn.xml
* DEPFeatureTemplate1 & DEPFeature Template
* DEPState & NLPState
* NLPTrain
* DEPFFNNTrain
* FeedForwardNeuralNetTrain
* StringModel
* NLPComponent
* NLPConfig
* DEPArc
* MultinomialWeightVector
* WeightVector
* DEPStatePrediction
* DEPParser
* Field